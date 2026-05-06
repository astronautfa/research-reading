# 05 — Questions & gaps

## Things I didn't follow on first read
- **Why did 6 of 16 runs fail?** §7.3 says "framework-level engineering challenges (scope handling, max-iteration fallback)" but doesn't break down the failure modes. Were these `FINAL_VAR` errors? `pdflatex` errors? Timeouts? Sub-LM rate limits? The 62.5% success rate is the most striking number in the paper and is undocumented.
- **The `should_continue` gate doesn't seem to actually fire in any reported case.** Both BraTS cases ran exactly to budget (3=3, 4=4) — meaning every iteration was productive enough that stall detection never triggered. So the "stall detection saves you from runaway iterations" claim is *theoretical* in this evaluation. When does it actually fire?
- **Why are `llm_query_batched_with_images` calls sequential?** The docstring says batched but the implementation (`rvlm/rvlm.py:373-399`) is a Python `for` loop. Is it sequential because of Gemini API rate limits, or just an unimplemented async path? §7.6 lists parallelism as future work, suggesting the latter.
- **The router pre-flight cap is `min(recommended, max_iterations)` — so the router can only *lower* the budget, never raise it.** But §4.6 says "the router *increases* the budget by up to three iterations" for complex cases. How is this reconciled? Is the user supposed to set `max_iterations=12` (so the router can pick anything in [3, 12])? Or is there a different code path I missed?
- **The PDF sub-agent runs a secondary LLM call (`_extract_sections`) that's not in the REPL log.** For an auditability paper, this seems like a gap — the JSON-extraction prompt and its output exist in `examples/latex_report.py` but aren't part of the trajectory. Is the audit trail meant to stop at the synthesis output?
- **MIMIC subject 10000032 has ground truth that says "no acute cardiopulmonary process," but RVLM identified "reticulonodular infiltrates absent from the GT report."** The paper presents this as a positive (highlighting a finding the human report missed). But the framing matters: this could equally be (a) a real subtle finding RVLM caught, or (b) a hallucinated finding RVLM made up. The paper doesn't have the data to distinguish.
- **The condensed system prompt in Appendix A is not the full prompt.** What's in the omitted parts? The full prompt at `rvlm/prompts.py:7` is 95 lines and includes critical worked examples. Worth a verbatim appendix in v2.

## Claims that feel under-evidenced
- **"100% consistency on salient findings."** True for n=9 successful runs of one patient. The denominator (16 attempts → 9 wins) is also doing a lot of work. *What would convince me:* same number on 50 patients with at least 5 runs each.
- **"The router predicts the right budget."** n=2; 4-bucket output ({3,4,5,6}); the alignment could easily be coincidental. *What would convince me:* held-out validation on 100+ BraTS cases showing predicted-vs-actual correlation.
- **"Cross-modal discrepancy detection is autonomous and absent in single-pass baselines."** One example. The paper *qualifies* this nicely ("emerges unprompted from comparison of independently obtained modality descriptions"), but the claim's strength is bounded by n=1. *What would convince me:* a benchmark of 20+ cases with planted discrepancies, RVLM vs. single-pass detection rates.
- **"Model-agnostic / works without fine-tuning."** Tested on exactly one model (Gemini 2.5 Flash). At minimum, GPT-4o + Claude 3.5 ablation would massively strengthen this.
- **"Generalises across imaging modalities (MRI to CXR) without architectural change."** True at the framework level — same `RVLM` class. But the *prompt* changed substantially, the *router features* are BraTS-only (no CXR router exists), and the *PDF sub-agent* required a separate `CXRLatexReportGenerator` subclass. The claim is technically true but understates how much per-domain engineering is required.
- **"Operationalises EU AI Act Art. 13/14/15 etc."** The mapping in Table 2 is plausible but unaudited by anyone with regulatory expertise. The paper hedges with "we do not claim regulatory compliance" — this is the right hedge, but the reader is left wondering: what would *actual* compliance need on top? A regulator's-eye-view section would be valuable.
- **"~70-80% per-iteration API cost reduction."** Architecturally sound, but no actual cost telemetry in the paper. *What would convince me:* a simple table — "Cost per iteration: full-multimodal-each-turn $X, RVLM $Y, savings Z%."

## What I'd do differently if it were my paper
- **Quantitative evaluation is priority #1.** CheXBERT F1 + RadGraph F1 on the MIMIC-CXR validation set (≈3000 studies); BraTS sub-region characterisation accuracy on the full 1,000-patient cohort. The methods don't change; you just need the run budget.
- **Sweep `max_iterations` per-task.** Show actual-iteration distributions per case. This was missing from RLM too — RVLM has even more reason to publish it because of the router.
- **Add a learned router.** §7.6 lists this as future work but it's the single change that would convert the router from "expert prior in algebraic clothing" to "actual model." Logistic regression on `(features, success_label)` triples is cheap.
- **Multi-backend ablation.** Same prompts, same data, three models (Gemini 2.5 Flash, GPT-4o, Claude 3.5 Sonnet). At minimum this would either confirm or refute "model-agnostic."
- **Adversarial-prompt-injection evaluation.** A medical image filename or an injected text string could potentially exploit the REPL. Critical for a clinical-deployment-targeted paper.
- **Parallel sub-LM calls.** The 4× wall-clock improvement is free engineering — Python `asyncio.gather` over `describe_image` calls. Easy win.
- **A CXR router.** Three features: view count, opacity area (binary thresholding on lung fields), cardiac silhouette ratio. Same piecewise-budget mapping.
- **Audit the PDF sub-agent.** The structured-extraction call should be inside the REPL log so the audit trail covers the whole pipeline.
- **Single-pass VLM baseline as a *quantified* comparison**, not just one qualitative table. Run Gemini 2.5 Flash once per case with a "give me a structured report" prompt; compare CheXBERT F1.
- **Compare router accuracy to a fixed-budget baseline.** "Router-set budget vs. fixed 5 vs. fixed 12" — three columns, one F1 per column. This would be the clearest demonstration the router actually helps.
- **Run with `compaction=True` and `persistent=True`** (inherited from RLM but unused in this evaluation) for multi-study workflows.

## Follow-up papers worth reading (from the references)
- **Banino et al. 2021, "PonderNet":** the conceptual ancestor of RecursionRouter. Worth reading for how to *learn* the depth.
- **Raposo et al. 2024, "Mixture-of-depths":** transformer-level adaptive compute.
- **Schwartz et al. 2020, "The right tool for the job":** early-exit networks.
- **Wang et al. 2024, "CodeAct":** the scaffold RLM/RVLM derive from.
- **Surís et al. 2023, "ViperGPT":** programmatic visual reasoning, the closest cousin in the visual-program-synthesis tradition.
- **Wang et al. 2025, "Visual Chain-of-Code":** later work in the same line.
- **Tu et al. 2023, "Med-PaLM M":** SOTA medical VLM RVLM doesn't compare to.
- **Li et al. 2023, "LLaVA-Med":** open-weight medical VLM, would be a natural comparison.
- **Saab et al. 2024, "Med-Gemini":** recent Gemini-derived medical model. Particularly relevant since Gemini 2.5 Flash is the backbone here.
- **Hyland et al. 2024, "VLM-driven CXR report gen":** SOTA CXR report generation.
- **Anthropic 2025, "Agentic skills":** industrial cousin of RVLM's REPL loop.
- **Ghassemi et al. 2021, "False hope of explainable AI in healthcare":** the source motivating quote of §1.1. Worth reading to understand what "interpretability" means in clinical AI literature.
- **EU AI Act Regulation (EU) 2024/1689:** read at least Articles 13, 14, 15 if you're going to claim mappings.
- **Bertsch et al. 2025, "OOLONG":** unrelated to vision, but the long-context companion to RVLM's reasoning paradigm.
- **Hsieh et al. 2024, "RULER":** if you're thinking about structured eval, this is the multi-task long-context analogue worth lifting framework ideas from.
- **Selvaraju et al. 2019, "Grad-CAM":** the post-hoc-explanation baseline RVLM positions against.

## Bigger questions this opens
- **Is the router a model or a prior?** As implemented, it's four hand-set weights. As proposed (§7.6), it should be learned. If the paper had even a 50-case logistic regression, this question would be settled. As-is, the router is interesting *as a framing* but not validated as a *predictor*.
- **What's the right granularity for adaptive compute in agentic systems?** Per-call (RecursionRouter)? Per-token (mixture-of-depths)? Per-skill (different agents for different sub-tasks)? RVLM picks the coarsest granularity (per-task), which is the easiest to interpret.
- **Can the trust-by-design framing actually generate compliance evidence?** The paper hedges but the bigger question is: would a regulator accept a JSONL trajectory log + PDF report as Article 13 evidence? This requires regulator-side validation.
- **Where does prompt-as-clinical-protocol break?** The current BraTS prompt is essentially Python — the model executes a template. What about cases where the protocol *itself* needs to vary (multi-modal multi-region cases where the right description sequence depends on what's found)? Adaptive-prompt-routing is the natural next contribution.
- **Is RVLM a better starting point for fine-tuning than RLM?** Zhang et al. showed +28.3% from SFT on RLM trajectories. Could you do the same with RVLM trajectories on a vision-capable open model (LLaVA, InternVL, Qwen2.5-VL)? My guess: yes, and the resulting model would be a small "vision REPL skill" specialist.
- **How does this compose with image-segmentation tools?** The current pipeline assumes BraTS provides the seg mask. Drop-in MedSAM as a REPL primitive (à la Ferber 2025) would let RVLM *generate* the mask first, then run the router on its own output. End-to-end auditable from raw image to clinical report.
- **What's the failure mode under modality dropout?** Real clinical workflows often have only 1-2 of the 4 BraTS modalities. The current router uses entropy/volume from the seg mask, which is computed from all modalities. Robust degradation to incomplete inputs is unaddressed.
- **Is the PDF sub-agent's structured extraction a hidden source of hallucination?** Free-text radiology reports have ambiguous boundaries; extracting them into rigid JSON sections may force false precision. Worth comparing extracted sections to the original synthesis text — does the JSON faithfully represent the prose?
- **Can the same trust-by-design table be reused for non-medical domains** (legal contracts, financial audit, policy decisions)? The mapping is generic enough to copy-paste. RVLM's contribution may be portable across regulated domains, not just medical.

## Verdict
- **Trust level (1–5):** **3** — qualitative case studies on n=3 patients; honest about limitations; framework-success-rate (62.5%) is concerning but disclosed; trust-by-design framing is novel but unaudited. The codebase is well-engineered and matches the paper.
- **Generalisability of method (1–5):** **4** — `RVLM(RLM)` extension is clean; vision primitives are model-agnostic in principle; router mechanism is domain-agnostic (only features are domain-specific); the substrate could be lifted to legal documents (`context_documents` + `describe_document` + `extract_clauses`) almost immediately.
- **Personal usefulness (1–5):** **5** — directly applicable to my "agent over a patient chart" thinking. The repo is essentially the medical-imaging proof-of-concept I had been mentally sketching from the RLM read. I'd fork this rather than build from scratch.
