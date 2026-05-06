# 04 — Glossary & concepts

## Core paper terms
- **RVLM (Recursive Vision-Language Model):** Vision-extended subclass of RLM. The vision-capable LM operates in a Python REPL where images are first-class objects (`context_images`), and three vision primitives let it programmatically describe / query / batch-query images across iterations. Source: `rvlm/rvlm.py:41`.
- **MV (vision-capable root LM):** The primary vision-capable model (Gemini 2.5 Flash in this paper). Plays dual roles: emits executable code in `repl` blocks AND backs the sub-VLM calls.
- **EV (visual REPL environment):** Extended Python REPL with persistent state across iterations. Stores images, vision functions, and intermediate results. Source: `rvlm/environments/local_repl.py` (inherited from RLM).
- **`context_images`:** A REPL list, populated at initialisation, of dicts with keys `data` (base64 or URL), `media_type` (MIME), `detail` (resolution hint). The LM never sees the raw bytes; it indexes into this list via vision primitives.
- **`describe_image(index, prompt)`:** Single-image sub-VLM call. Bounds-checked. Returns text. Source: `rvlm/rvlm.py:308`.
- **`llm_query_with_images(prompt, image_indices, image_sources)`:** Multi-image vision sub-call. `image_indices` selects from `context_images`; `image_sources` injects new images by path/URL. Source: `rvlm/rvlm.py:323`.
- **`llm_query_batched_with_images(prompts, image_indices, image_sources)`:** Sequential (despite the name) batched variant. Each `prompt[i]` paired with `image_indices[i]` or `image_sources[i]`. Source: `rvlm/rvlm.py:358`.
- **Modality-aware decomposition:** The prompt instructs the model to issue one targeted `describe_image()` call per modality (T1n, T1c, T2w, T2-FLAIR) or per X-ray view (PA, Lateral, AP) with a clinically specific sub-prompt. Section §3.4.
- **Cross-modal synthesis:** A `llm_query_with_images()` call after per-modality descriptions, comparing diagnostically paired images (e.g., T1c + FLAIR for brain MRI; PA + Lateral for chest X-ray). Section §3.5.
- **Ground-truth grounding:** Mask statistics (sub-region volumes in cc) included in the text prompt; segmentation overlay rendered as an additional image. Lets the model reason explicitly about visual-vs-quantitative agreement.
- **Clinical PDF reporting sub-agent:** Two-stage LaTeX generation pipeline that runs after the REPL loop. Source: `examples/latex_report.py:279`.

## RecursionRouter terms
- **`RecursionRouter`:** Adaptive iteration-depth controller. Source: `rvlm/router.py:112`.
- **Complexity score s:** Hand-set linear combination ∈ [0,1] of four normalised features.
- **Label entropy H:** Shannon entropy (bits) of the {NCR, ED, ET} volume distribution. `H = -Σ pₖ log₂ pₖ`. `H = 0` when one region dominates; `Hmax = log₂ 3 ≈ 1.585` when all three are equal.
- **Total tumour volume V (cc):** Sum of all sub-region volumes.
- **Present sub-region count R ∈ {1,2,3}:** Number of sub-regions with volume > 0.01 cc.
- **Tiny region indicator T ∈ {0,1}:** Whether any sub-region has volume ∈ (0, 0.5) cc.
- **Score formula:** `s = 0.35·(H/Hmax) + 0.30·min(V/50,1) + 0.25·(R/3) + 0.10·T`.
- **Iteration budget n*:** Piecewise-constant function of `s`: 3 for `s<0.25`, 4 for `[0.25,0.45)`, 5 for `[0.45,0.65)`, 6 for `s≥0.65`.
- **Stall detection:** An iteration is *productive* if it made ≥1 sub-LM call OR produced ≥20 chars of stdout OR created new non-trivial REPL variables. Two consecutive unproductive iterations *and* current index ≥ recommended-budget − 1 → terminate. Source: `rvlm/router.py:163-203`.
- **Pre-flight cap:** `self.max_iterations = min(router.recommended_max_iterations(), max_iterations)` — user's `max_iterations` is a ceiling the router can only lower. Source: `rvlm/core/rlm.py:104`.

## Tasks / benchmarks
- **BraTS 2023 Meningioma (LaBella et al. 2023):** 1,000 patients with 4 MRI modalities (T1n, T1ce, T2w, T2-FLAIR), voxel-level seg masks, supplementary clinical metadata. Used here for sub-region characterisation (n=2 patients evaluated, 16 runs total).
- **MIMIC-CXR (Johnson et al. 2019):** 227,827 imaging studies, 64,588 patients, paired free-text reports. PA / Lateral / AP views. Used here for structured Findings + Impression generation (n=1 subject evaluated).
- **BraTS-MEN-00004-000:** WHO Grade 1 meningioma; 57-year-old male; ET=1,954 voxels; ED=628 voxels. Router: s=?; budget=4; actual=4.
- **BraTS-MEN-00008-000:** Pure ET case; ET=9.83 cc, NCR=0, ED=0; complexity score s=0.14; budget=3; actual=3 iterations, 7 sub-calls, 67s, 13,321 input tokens.
- **MIMIC subject 10000032:** Single AP portable CXR, normal study. RVLM: 3 iterations, 5 sub-calls, 29s, 5,507 input tokens.

## BraTS segmentation labels
- **NCR (label 1):** Necrotic Core. Dark on T1c, non-enhancing. Rendered red in overlays.
- **ED (label 2):** Peritumoral Edema. Bright on T2w / FLAIR. Rendered yellow.
- **ET (label 3, sometimes 4):** Enhancing Tumour. Bright on T1c, NOT bright on T1n. Rendered green. The repo merges label 4 into label 3 (`brats_example.py:226`).

## MRI modality vocabulary
- **T1n (T1-weighted native):** Anatomy + fat appears bright. Baseline structure.
- **T1c (T1-contrast-enhanced):** Vascular / enhancing tissue bright. Tumour delineation.
- **T2w (T2-weighted):** Fluid + edema bright. Oedema detection.
- **T2-FLAIR (Fluid-Attenuated Inversion Recovery):** Edema visible without CSF brightness. Perilesional edema.
- **Dural tail sign:** Linear thickening of the dura adjacent to a meningioma; a meningioma-specific finding on T1c.
- **CSF cleft:** Cerebrospinal-fluid gap between an extra-axial mass and adjacent brain parenchyma.
- **Mass effect:** Distortion / compression of adjacent structures by a tumour.

## CXR view vocabulary
- **PA (posteroanterior):** Standard upright view; X-ray traverses back-to-front; cardiac silhouette accurate.
- **Lateral:** Side view; useful for retrosternal space and posterior costophrenic angles.
- **AP (anteroposterior, portable):** Bedside view; X-ray traverses front-to-back; magnifies cardiac silhouette (artifact).
- **Findings + Impression:** Standard CXR report sections — observations vs. clinical conclusion.

## Methods compared against
- **Single-pass VLM:** Vanilla model.completion(prompt, images=[...]) with no scaffold. Used as the qualitative baseline in Table 7.
- **CodeAct (Wang et al. 2024):** ReAct-style agent with code execution, no vision sub-calls.
- **ViperGPT (Surís et al. 2023):** Program synthesis for visual QA via modular primitives. Cited as conceptual precursor.
- **Visual Program (Shlapentokh-Rothman et al. 2025), Visual Chain-of-Code (Wang et al. 2025):** Other code-augmented vision approaches.
- **Med-PaLM M, LLaVA-Med, Med-Gemini, XrayGLM:** Cited as single-pass medical VLMs not compared directly.
- **PonderNet (Banino et al. 2021):** Treats compute steps as a latent variable trained end-to-end. RecursionRouter borrows the framing but uses domain features instead of learned states.

## Engineering primitives
- **`RVLM(backend, environment, max_depth, max_iterations, router=None, persistent=False, ...)`:** Constructor. Source: `rvlm/rvlm.py:60`.
- **`completion(prompt, images=None, root_prompt=None)`:** Main entry point. If `images is None`, falls through to `RLM.completion()` (text-only). Source: `rvlm/rvlm.py:114`.
- **`_completion_with_images(prompt, images, root_prompt)`:** The full RVLM loop. Source: `rvlm/rvlm.py:147`.
- **`_inject_image_support(env, images)`:** Installs `context_images`, `describe_image`, `llm_query_with_images`, `llm_query_batched_with_images` into the REPL namespace. Source: `rvlm/rvlm.py:303`.
- **`_setup_prompt_with_images(prompt, images)`:** Builds the system prompt + appends image-availability info. Source: `rvlm/rvlm.py:283`.
- **`_fallback_answer_with_images(prompt, images)`:** Used at `depth >= max_depth` — a single multimodal LM call, no REPL. Source: `rvlm/rvlm.py:405`.
- **`build_user_prompt_with_images(images, root_prompt, iteration, ...)`:** Builds the *first-iteration* multimodal user message with embedded images. Source: `rvlm/prompts.py:130`.
- **`build_image_message_content(text, images)`:** Builds OpenAI-compatible multimodal `content` arrays (text + image_url entries). Source: `rvlm/prompts.py:98`.
- **`encode_image(src)`:** Path/URL → `ImageInput` (base64+MIME). Source: `rvlm/image_utils.py`.
- **`RecursionRouter.from_mask_stats(mask_stats, verbose=False)`:** Build a router from BraTS-style mask stats dict. Source: `rvlm/router.py:134`.
- **`router.recommended_max_iterations()`:** Returns the budget (3-6). Source: `rvlm/router.py:159`.
- **`router.should_continue(i, iteration, locals)`:** Per-iteration stall check. Returns False to terminate. Source: `rvlm/router.py:163`.
- **Backends supported:** `openai`, `anthropic`, `gemini`, `azure_openai`, `portkey`, `litellm`, `hf_local`. Last two are new vs. RLM and matter for self-hosted clinical deployment.
- **Environments supported:** `local`, `docker`, `modal`, `daytona`. (RLM also has `ipython`, `prime`, `e2b`; RVLM dropped these.)
- **`RLMLogger`:** Records each iteration's code, stdout, locals, sub-calls, timing into a JSONL trajectory log. Source: `rvlm/logger/rvlm_logger.py`.
- **`InferenceCache`:** Caches sub-LM calls by (model, prompt, image-hash). Source: `rvlm/cache.py` (312 lines). Useful for prompt-iteration loops.

## Regulatory acronyms
- **EU AI Act (Regulation (EU) 2024/1689):** Classifies medical AI as high-risk. Art. 13 = transparency; Art. 14 = human oversight; Art. 15 = robustness; Art. 17 = quality management.
- **ISO/IEC 42001 (2023):** AI Management System standard. Requires impact assessment, traceability, audit.
- **NIST AI RMF (2023):** Risk Management Framework. Four functions: Govern / Map / Measure / Manage. Centred on trustworthiness.
- **HITL (Human-In-The-Loop):** Design pattern preserving human decision authority. RVLM's "AI-generated" label + clinician PDF + inspectable REPL = three HITL surfaces.

## Concepts to study separately (deferred)
- **PonderNet (Banino et al. 2021):** the canonical "compute-as-latent-variable" architecture. RecursionRouter is a hand-set discrete cousin.
- **Mixture-of-depths (Raposo et al. 2024):** another adaptive-compute approach — variable transformer depth per token.
- **Early-exit networks (Teerapittayanon 2016, Schwartz 2020):** classical adaptive-compute literature.
- **CheXBERT / RadGraph F1:** the standard quantitative metrics for CXR report generation; absent from this paper but priority #1 for v2.
- **Gemini 2.5 Flash multimodal pricing & token model:** to actually verify the 70-80% per-iteration cost claim end-to-end.
- **MedSAM, BraTS challenge history:** for context on the segmentation-mask side of the BraTS pipeline.
- **Anthropic Claude tool-use / agentic skills patterns:** the closest non-academic cousin to the RVLM REPL loop, worth comparing for design intuitions.
- **EU AI Act Art. 13/14/15 text:** to actually verify the trust-by-design mapping is well-grounded.

## Mental models I'm taking from this paper
- **"Prompt-as-clinical-protocol."** The paper hands the model a Python template encoding the radiology workflow. The model isn't *discovering* the survey-describe-synthesise-return shape; the prompt *encodes* it as code the model executes. Useful pattern: when you can write the workflow as code, do — the model becomes a *workflow runner with reasoning gaps*, not an autonomous agent.
- **"Iteration depth as a latent variable."** Don't pick `max_iterations` once; predict it per input. Even a hand-set 4-feature score is better than one global hyperparameter — it forces you to think about *what* makes a task hard in your domain.
- **"Trust-by-design as orthogonal contribution axis."** When metrics are weak, regulatory mapping is a way to claim contribution without quantitative evidence. Use sparingly and hedge precisely.
- **"Two-document philosophy."** Keep the verifiable trace (engineer-readable). Generate a familiar document on top (domain-expert-readable). Both matter; neither alone is enough.
- **"Backward-compatible additive contributions."** When extending an existing method, make the addition `optional=None` and document that disabling restores the original. Reviewers attack additions independently.
- **"First turn multimodal, rest text-only."** A simple architectural choice that 4-5x's the per-iteration efficiency for vision pipelines. The image is in the REPL — you don't need to keep sending it to the LM.
