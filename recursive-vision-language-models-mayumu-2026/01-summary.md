# 01 — Summary

## TL;DR (≈170 words)
RVLM is a vision-extension of Zhang et al.'s RLM (the previous paper in this folder), specialised for **medical imaging with regulatory auditability as the primary design constraint**. Three things are added to the RLM base: (1) **first-class image support in the REPL** — `context_images` is a list of base64-encoded image dicts, and three vision primitives (`describe_image`, `llm_query_with_images`, `llm_query_batched_with_images`) are injected into the REPL namespace at initialisation; (2) **`RecursionRouter`** — a hand-weighted linear function over four segmentation-mask features (label entropy, total tumour volume, sub-region count, tiny-region flag) that predicts a per-case iteration budget (3–6 iterations) and a stall detector that terminates early when iterations produce no sub-LM calls and no meaningful stdout; (3) **a clinical PDF reporting sub-agent** that runs after the REPL loop and converts the final synthesis into a structured radiology document via a LaTeX template. Evaluation is qualitative on **two BraTS-MEN patients and one MIMIC-CXR subject** with Gemini 2.5 Flash, no fine-tuning. The framing claim — *"interpretability must be architected in, not added post-hoc"* — is positioned as compliance with EU AI Act / ISO/IEC 42001 / NIST AI RMF.

## One-sentence contribution
*Take RLM, swap the prompt for medical images, hand-engineer a 4-feature complexity scorer that picks `max_iterations`, and ship the whole thing as a regulatory-compliance argument backed by qualitative case studies on BraTS and MIMIC-CXR.*

## Headline numbers (from the paper itself)
- **100% reproducibility** on high-salience findings (mass presence, intense enhancement) across **9 successful runs** of BraTS-MEN-00008-000 (out of 16 attempted; 62.5% framework-level success rate).
- **78% reproducibility** on subtler findings (dural attachment, WHO grade suggestion).
- **3 iterations / 67 s / 13,321 input tokens / 7 sub-VLM calls** for BraTS-MEN-00008-000 — *router predicted 3, the model used 3*.
- **4 iterations** for the more-complex BraTS-MEN-00004-000 — *router predicted 4, the model used 4*.
- **≈70-80% per-iteration API cost reduction** vs. resending images each turn — only iteration 0 is multimodal; subsequent turns are text-only with image access via REPL primitives.
- **4× reduction in worst-case iteration ceiling** for simple cases (router picks 3 vs. fixed 12 default).

## Four contributions, in order
1. **Visual REPL primitives.** `context_images`, `describe_image`, `llm_query_with_images`, `llm_query_batched_with_images`, plus full Python access (PIL, NumPy, Matplotlib) for crops, contrast enhancement, difference maps. Injected via `_inject_image_support()` at `rvlm/rvlm.py:303`.
2. **`RecursionRouter` for adaptive depth.** Pre-flight budget prediction from segmentation features + per-iteration stall detection. The "depth as latent variable" framing is borrowed from PonderNet (Banino et al. 2021), but implemented with hand-set domain weights rather than learned. Source: `rvlm/router.py:112`.
3. **Trust-by-design mapping.** Explicit Table 2 mapping each regulatory dimension (procedural transparency, auditability, reliability, human-in-the-loop, explainability, adaptive efficiency) to a specific RVLM mechanism. *"We do not claim regulatory compliance; we show how design choices can generate audit artefacts."*
4. **Clinical PDF reporting sub-agent.** Two-stage post-processing: structured-extraction sub-call → JSON, then LaTeX template → `pdflatex` → PDF with mandatory AI disclaimer. Bridges "auditable code log" (technical) with "patient report" (clinician-facing). Source: `examples/latex_report.py:279`.

## Scope of evaluation
- **Two benchmarks**: BraTS 2023 Meningioma (4-modality MRI + segmentation overlay) and MIMIC-CXR (PA / Lateral / AP chest X-ray with paired free-text reports).
- **Sample size: 3 patients** (BraTS-MEN-00004-000, BraTS-MEN-00008-000, MIMIC subject 10000032). Plus 16 repeated runs on the two BraTS cases for consistency analysis.
- **One backend**: Gemini 2.5 Flash. No fine-tuning. No comparison to other VLMs (GPT-4o / Claude 3.5 / Med-Gemini / LLaVA-Med).
- **No quantitative metrics** (no CheXBERT F1, no RadGraph F1, no segmentation Dice). The authors flag this in §7.5 as the immediate priority for follow-up work.

## Verdict — should you read the full paper?
**Yes if** you've already read RLM (Zhang 2026) and want to see how a domain team operationalises it; or you care about the *regulatory-compliance framing* of medical AI; or you're considering building on top of `_repos/rvlm/`.
**No if** you want quantitative benchmarks — the paper is qualitative case studies. Wait for v2 with a CheXBERT/RadGraph evaluation on the full validation set.
**Read selectively:** §1 (problem framing), §3 (RVLM extension), §4 (RecursionRouter — the most novel content), §5 (trust-by-design), §6.1 case study 2 (the cross-modal-discrepancy emergent behaviour). Skip §6 numbers and §2 related work unless you want the medical-VLM landscape map. The system prompt in Appendix A is worth reading verbatim if you're going to fork the repo.
