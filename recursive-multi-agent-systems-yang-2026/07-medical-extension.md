# 07 — Extending RecursiveMAS to the medical field

The paper is general (math + science + code + search + a sliver of MedQA). The framework, however, is unusually well-suited to **clinical decision-support workflows**, because medical reasoning is naturally multi-agent (radiologist + pathologist + oncologist + pharmacist) and naturally multi-step (history → workup → differential → therapy → follow-up). This file is my plan for what *RecursiveMedMAS* would look like — and what it would take to actually build it.

The plan is grounded in two prior reads: the **Ferber 2025 oncology agent paper** (specialist tools, text-mediated, GPT-4-orchestrated) and **RecursiveMAS** (frozen open-weight agents, latent-mediated, end-to-end trainable). The natural synthesis: **specialist agents (Ferber) co-trained as a recursive system (RecursiveMAS)**.

---

## 1. Why the latent-recursion architecture is a fit for medicine

| Property of medical reasoning | Why RecursiveMAS helps |
|---|---|
| Decisions cross multiple specialties | Multi-agent with role-distinct experts (sequential or mixture style) |
| Each step refines the previous (history → DDx → workup → final) | Inner-outer recursion lets later rounds revise earlier latent thoughts |
| Latency matters (clinic throughput, ED triage) | 1.2×–2.4× speedup vs. text-mediated MAS |
| Strict cost / GPU budgets in hospital deployments | 0.31% trainable parameters; ~$4 estimated training cost per system |
| Many open-weight medical LLMs already exist | RecursiveMAS only works on open-weight (need raw hidden states) — *medicine is one of the few domains where this is fine*, since cloud APIs are blocked by HIPAA/GDPR anyway |
| Need to update knowledge often (guidelines change) | Train RecursiveLinks, not the backbones — fast, cheap, auditable |

**Headline match:** the Ferber paper's biggest practical limitation was *cloud GPT-4 is unsuitable for real patient data due to GDPR/HIPAA*. RecursiveMAS is **architecturally** an open-weight-only method. The constraint becomes the feature.

---

## 2. Proposed system: RecursiveMedMAS

Three concrete instantiations, in increasing ambition. Each maps to one of RecursiveMAS's existing styles.

### Instantiation A — Sequential-style: clinical case workup
Replace the (Planner | Critic | Solver) trio with role-distinct *clinical* agents.

| Role | Suggested base model | Job |
|---|---|---|
| **History-Taker** (Planner) | BioMistral-7B or Meditron-7B | Given a vignette + patient data, produce a structured assessment (HPI / PMH / PE / labs) and propose a workup plan |
| **Differential-Reasoner** (Critic) | OpenBioLLM-8B or MedLlama3-8B | Given the assessment + plan, generate the differential diagnosis, critique the plan, propose what evidence is needed |
| **Therapy-Planner** (Solver) | Qwen3.5-4B fine-tuned on UpToDate / NCCN / ESMO summaries | Produce final treatment plan with dosing, monitoring, follow-up |

The **outer links** wire them in a loop: History → Differential → Therapy → back to History. Three rounds of recursion mean the history-taker can *revise* its initial workup in light of the therapy planner's downstream concerns. (Real clinicians do exactly this — "if I'm planning to start anticoagulation, I need to revisit the bleeding history I glossed over.")

### Instantiation B — Mixture-style: tumor-board simulator
Replace (Math | Code | Science) specialists with **(Pathologist | Radiologist | Molecular | Internist)** specialists, summarized by a (Tumor-Board Coordinator) agent.

| Specialist | Role | Notes |
|---|---|---|
| Pathologist agent | Reads pathology report (and optionally CTranspath features → projected via outer link) | Could mirror Ferber's MSI/KRAS/BRAF transformer tools |
| Radiologist agent | Reads radiology report + optional MedSAM-derived measurements | Latent embeddings of structured imaging |
| Molecular agent | Reads NGS report + OncoKB lookup | Drug evidence reasoning |
| Internist / oncologist agent | Reads clinical history | Comorbidity, performance status, goals of care |
| Coordinator (summarizer) | Aggregates four latent streams → final recommendation | This is where the boxed answer comes from |

Why this beats a flat "ask Med-PaLM the question" approach: every specialist has its own *frozen* fine-tuned domain model, the coordinator never sees raw text from the specialists (only their latent thoughts), and the recursive loop means the radiologist's latent state at round 2 is informed by what the pathologist said in round 1.

### Instantiation C — Deliberation-style: tool-using clinical agent
Replace the (Reflector ↔ Tool-Caller) pair with **(Clinical-Reasoner ↔ Tool-Operator)**.

| Role | Tools to wire in |
|---|---|
| Clinical-Reasoner | Latent reflection only |
| Tool-Operator | OncoKB lookup, PubMed search, ClinicalTrials.gov search, MedCalc calculators (eGFR, Child-Pugh, MELD), MedSAM segmentation tool, pathology vision transformer (MSI/KRAS/BRAF), structured EHR query |

This is essentially the Ferber 2025 architecture but **trainable end-to-end via the outer link** between reasoner and tool-operator. The reasoner's latent thoughts encode "what should I look up next?"; the tool-operator's latent thoughts encode "given what I found, how should that update the diagnosis?" The recursive loop is exactly the iterative differential-diagnosis process.

---

## 3. Concrete code-level changes from the released RecursiveMAS repo

Starting from `_repos/RecursiveMAS/` (the cloned repo), the changes for Instantiation A would be:

### 3.1 Add a medical-style spec to `load_from_repo.py`
Append to `STYLE_SPECS`:

```python
"sequential_med": {
    "family": "sequential",
    "repos": {
        "planner":  "<myhf>/Med-Sequential-HistoryTaker-BioMistral-7B",
        "critic":   "<myhf>/Med-Sequential-DDxReasoner-MedLlama3-8B",
        "solver":   "<myhf>/Med-Sequential-Therapy-Qwen3.5-4B",
        "outer":    "<myhf>/Med-Sequential-Outerlinks",
    },
},
```

### 3.2 Add a medical dataset arg
In `run.py` the current `--dataset` choices are `{math500, medqa, gpqa, mbppplus}`. The repo already supports MedQA (`load_from_repo.py:60`, `dataset/medqa.json`), so this is the natural starting point. Add:
- `medqa_usmle` (current MedQA, USMLE-format MCQ)
- `mimic_iii_diagnosis` (open-access — needs PhysioNet credentialing)
- `pubmedqa` (binary yes/no/maybe medical reasoning)
- A custom in-house multi-step benchmark of de-identified vignettes (this is where most domain credibility comes from)

### 3.3 New medical prompts in `prompts.py`
Add three new prompt builders mirroring `build_math_planner_prompt` etc.:

```python
def build_med_history_prompt(vignette: str) -> str:
    return (
        "You are a history-taker agent in a recursive medical multi-agent system.\n"
        "Patient vignette:\n"
        f"{vignette}\n"
        "Produce a structured assessment in the format:\n"
        "HPI: ...\nPMH: ...\nPE: ...\nLabs: ...\n"
        "Workup plan: ..."
    )

def build_med_ddx_prompt_with_feedback_slot(vignette: str) -> str:
    return (
        "You are a differential-diagnosis agent in a recursive medical multi-agent system.\n"
        "Therapy planner feedback from the previous round:\n"
        f"{FEEDBACK_SLOT}\n"
        "Use the feedback as a soft correction signal — if the planned therapy depends on info you skipped, surface it.\n"
        f"Vignette:\n{vignette}\n"
        "Produce a ranked differential with one-line rationales and evidence requested."
    )

def build_med_therapy_prompt_with_slots(vignette: str) -> str:
    return (
        "You are a therapy-planner agent in a recursive medical multi-agent system.\n"
        "DDx and assessment:\n"
        f"{REFINED_SLOT}\n"
        f"Vignette:\n{vignette}\n"
        "Produce: top diagnosis, treatment plan with dosing, monitoring, follow-up. "
        "Cite each statement as [Source X]. "
        "Put the final boxed answer in \\boxed{...}."
    )
```

### 3.4 No code change needed in `modeling.py`
The `Adapter` (inner link) and `CrossModelAdapter` (outer link) are model-agnostic. They only depend on the *hidden dimensions* of the agents — which the inner adapter resolves from the model config at load time. This is the strength of the framework: **swapping in domain backbones requires zero changes to the adapter machinery.**

### 3.5 Inner-loop training data: `m1k`-equivalent
`m1k` (Huang et al. 2025, "m1: Unleash the potential of test-time scaling for medical reasoning") is the same source the original paper used for medical inner-loop training. Plus:
- **MedQA training split** (USMLE-style)
- **PubMedQA labeled subset**
- **MIMIC-IV diagnosis-prediction** (with credentialed access)
- **HEALTH-related slices of m1k**
- **In-house de-identified clinical notes** (the highest-leverage data, the hardest to get)

### 3.6 Outer-loop training: who grades the answers?
For math, ground truth is a boxed numeric answer. For medicine, ground truth is harder. Three options:
1. **MCQ benchmarks (MedQA, MedMCQA, USMLE-Step):** boxed-letter answer, easy CE loss.
2. **Outcome-anchored labels (MIMIC):** "did the patient receive treatment X" or "was diagnosis Y assigned" — noisy but real.
3. **Expert-graded free-form answers:** rubric scoring (correctness, completeness, citation accuracy, helpfulness, tool-use accuracy — exactly Ferber's 5 dimensions). Most expensive but most realistic. Could be done with a *frozen LLM judge* + a calibration set graded by humans.

A pragmatic plan: **train inner-loop on m1k + MedQA. Train outer-loop on MedQA-USMLE (auto-graded, cheap) plus outcome-anchored MIMIC subsets. Evaluate on a held-out expert-graded vignette set.**

---

## 4. Things I'd need to handle that the original paper doesn't address

### Safety and abstention
The original paper has no notion of "the system should refuse." Medicine demands an explicit abstention head. Add a small classifier on top of the final round's latent state that triggers "refer to specialist" / "insufficient information" before decoding any clinical recommendation. This is a *5th adapter* trained jointly with the outer-link CE loss.

### Citation grounding
Ferber 2025 enforces inline citations via DSPy assertions. With latent communication, citations are harder — only the final agent decodes. Solution: **cite via a retrieval bank**, not via the LLM. Wire a retriever as a tool in deliberation style; the tool returns `(passage_id, score)` and the final decoded answer must include the IDs the tool returned. The system can be trained to *use* citations because the IDs leak into the final-round decoded output.

### Auditability
Latent communication is opaque by default. To deploy in a hospital, you need a way to *decode every intermediate latent state* on demand — for chart auditing, M&M conferences, FDA inspections. **Implementation:** at any recursion round, you can run the per-agent LM head on the latent state to get a "what was the model thinking at this point" trace. This is *not* used during training — just on inspection. The paper's `inference_utils/` has `--quiet_tools` and similar flags; an `--audit_latent_decode` flag would be the right addition.

### Distribution shift / continual updating
Guidelines change (NCCN updates twice a year; ASCO has new abstracts every June). The RecursiveLinks are tiny — re-training them on new guideline corpora overnight is feasible. Build a CI pipeline that: (1) fetches the latest guideline diff, (2) re-runs inner-loop training of the affected agents, (3) re-runs a held-out eval, (4) gates deployment on threshold accuracy.

### Multi-modal inputs
RecursiveMAS as published is text-only. Medical reasoning is multi-modal (images, NGS, vitals time series). Two integration points:
- **Pathology / radiology features as tool outputs** (deliberation style). The tool returns a feature vector; the outer link projects it into the agent's input embedding space. This is how MedSAM / CTranspath / radiology VTs would plug in.
- **A vision agent in mixture style.** A vision-LLM (e.g., Qwen2.5-VL, MedVersa) becomes a fourth specialist; its last-layer hidden state goes through an outer link into the coordinator's input space. *Same framework, different agent.*

### Evaluation rigor (lifted from Ferber)
- **Blinded multi-rater evaluation** (4 clinicians, majority vote, ties → worst case).
- **Five rubric dimensions:** tool-use accuracy, correctness, completeness, citation accuracy, helpfulness. Each with a denominator (e.g., 56/64 required tools called).
- **Inter-rater reliability** (Cohen's κ or Krippendorff's α) — a thing Ferber skipped, which I should not.
- **Bootstrap CIs** on every percentage; medicine demands them.
- **Out-of-distribution stress tests** (rare diseases, pediatric, obstetric — domains the training set under-represents).
- **Adversarial cases** (contradictory inputs, missing data, atypical presentations) explicitly constructed.

---

## 5. What I'd build first — the minimum viable experiment

If I had a 4-week sprint, my MVE would be:

1. **Week 1:** clone `RecursiveMAS/RecursiveMAS`. Get `python run.py --style sequential_light --dataset medqa` working end-to-end on a single GPU. Verify the released MedQA accuracy reproduces.
2. **Week 2:** swap the (Planner / Critic / Solver) backbones for (BioMistral-7B / MedLlama3-8B / Qwen3.5-4B). The adapters' `Adapter` class is hidden-dim-flexible, but the released *outer-link weights* are tied to the original Qwen/Llama dim pair, so I'd need to **train new outer links** from scratch — about 13M params, half a day on 1×H100.
3. **Week 3:** inner-loop train each medical backbone on m1k + MedQA training split. Then outer-loop train the system on MedQA. Evaluate on MedQA test, GPQA-Diamond medical subset.
4. **Week 4:** run a small (n=20–30) expert eval with the rubric from §4 above. Compare against (a) Med-PaLM 2 (closed API baseline), (b) BioMistral-7B alone (open-weight single model), (c) text-mediated version of the same multi-agent stack.

**Headline numbers I'd hope to see:**
- +3–5% absolute on MedQA over the strongest single open-weight medical model.
- 2× faster end-to-end at `r=2` than text-mediated multi-agent equivalent.
- Citation accuracy ≥80% (the Ferber paper got 75.5% — I'd consider beating them a meaningful contribution).
- κ between expert raters ≥0.6 (signals the rubric itself is reproducible).

If those land, the paper writes itself: **"RecursiveMedMAS: Recursive multi-agent medical reasoning with frozen domain backbones, trained end-to-end via 13M parameter latent-space adapters, achieves SoTA on MedQA at 2× lower latency and full HIPAA-compliance — because everything runs on-prem, on open weights."**

---

## 6. Risks and what could kill this

- **Latent communication is interpretability-hostile.** Hospitals will resist a system whose intermediate reasoning steps no one can read. Mitigation: the audit-decode trick (§4), but the political question outranks the technical one.
- **Medical inner-loop loss may need redesign.** Cosine similarity to the input-embedding projection of the ground-truth string assumes the ground-truth is a *short* canonical string. Medical answers are often long and heterogeneous. May need: cosine to the *first sentence*, or to the *boxed-conclusion* substring, or token-level CE on the canonical answer.
- **Heterogeneous-agent outer links may not have enough capacity.** Mapping a 7B BioMistral hidden state into a 4B Qwen3.5 input space via one linear layer + small MLP is a tight squeeze when the semantics are domain-specific. May need a higher-dim hidden in the outer link than the paper's `2 × out_dim`.
- **Regulatory:** in the US, an autonomous treatment-plan generator is an FDA-regulated medical device. The same isn't true of "decision support" tools that always require physician sign-off. The system has to be designed *as a tool* not as an oracle — exactly the framing Ferber 2025 uses ("LLM as orchestrator, not oracle"; *kept in `06-takeaways.md` of that paper*).
- **The released RecursiveMAS code is inference-only at this writing.** Their training pipeline is not public. So I'd be re-implementing the inner-outer training myself from §3 and §4 of the paper. ~1 week of additional work — non-trivial but tractable.

---

## 7. One-paragraph elevator pitch (for myself, future me, or a co-author)

> *Modern clinical reasoning crosses specialties and iterates. Today's medical LLM systems either run a single big model (Med-PaLM, BioMistral) — fast but flat — or chain specialist tools through a closed-API orchestrator (Ferber 2025) — capable but not deployable on patient data. We propose **RecursiveMedMAS**, a recursive multi-agent system in which frozen open-weight specialist agents (history-taker, differential-reasoner, therapy-planner, with optional pathology / radiology / molecular tools) communicate entirely in latent space through 13M-parameter trainable adapters, looped for `n` rounds of iterative refinement. Inner-outer loop training co-optimizes the system end-to-end while keeping all clinical backbones frozen, supporting on-prem HIPAA-compliant deployment, fast guideline-update cycles, and audit-by-latent-decode. We expect SoTA on MedQA + a 5-dimension expert-graded vignette benchmark, at 2× the speed of text-mediated baselines.*

---

## 8. Useful starting points (links + papers + datasets)

**Papers:**
- Ferber et al. 2025 (Nature Cancer) — `../autonomous-ai-agent-for-clinical-oncology-ferber-2025/` — already filed.
- Yang et al. 2026 (this paper) — RecursiveMAS — `2604.25917v1.pdf`.
- Huang et al. 2025 — m1, medical test-time scaling; the dataset RecursiveMAS used for medical inner-loop.
- Yang et al. 2024a — LLM-MedQA — the MedQA-with-cases benchmark.
- Tu et al. 2024 (NEJM AI) — Med-PaLM M; closed-API frontier baseline.
- Saab et al. 2024 — Med-Gemini; closed-API frontier baseline.
- Zakka et al. 2024 (NEJM AI) — Almanac; the previous-gen RAG-for-medicine baseline.
- Zhou et al. — MedVersa; the trainable orchestrator the Ferber paper points at as the future. *MedVersa + RecursiveMedMAS = closely related; check overlap.*
- Du et al. 2025; Ye et al. 2025a; Fu et al. 2025; Zheng et al. 2025 — the latent-communication cluster (cite as related work).

**Open-weight models worth surveying as candidate agents:**
- BioMistral-7B (used in the original RecursiveMAS mixture style — already a known-good choice).
- Meditron-7B / -70B.
- OpenBioLLM-8B / -70B.
- MedLlama3-8B.
- ClinicalCamel.
- BiomedGPT (multimodal).
- Qwen2.5-VL / MedVersa for vision.

**Datasets:**
- MedQA (USMLE-format MCQ; already in the repo at `dataset/medqa.json`).
- m1k (Huang et al. 2025).
- PubMedQA.
- MedMCQA.
- MIMIC-III/IV (PhysioNet credentialing required).
- AKI-Net / sepsis benchmarks for time-series clinical reasoning.

**Tools to wire in (deliberation style):**
- OncoKB API (drug-evidence lookup; same as Ferber).
- PubMed E-utilities (literature search).
- ClinicalTrials.gov API.
- MedCalc calculator endpoints (eGFR, MELD, CHA₂DS₂-VASc, etc.).
- MedSAM (segmentation, given image + bbox).
- CTranspath features (pathology embeddings).
- Local de-identified EHR query endpoint (FHIR).

**Engineering substrate:**
- vLLM for inference (the original paper acknowledges it; the released code already integrates).
- HuggingFace `transformers` + `peft` for the inner/outer adapters.
- WandB or MLFlow for tracking inner-loop vs. outer-loop training metrics separately.
