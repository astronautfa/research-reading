# 02 — Deep read

## Problem framing
The paper opens by claiming **two intertwined limitations** of medical VLMs and tries to address both with a single framework:

| Limitation | Example failure | RVLM's response |
|---|---|---|
| **Single-pass black-box inference.** Image+prompt → diagnosis in one forward pass; no inspectable intermediate state. | A radiologist can't audit *which* features supported a diagnosis; conflicts with EU AI Act Art. 13, ISO 42001, NIST AI RMF. | Iterative REPL loop where every claim is grounded in code: `describe_image()`, `llm_query_with_images()`, derived images, named REPL variables. |
| **Fixed iteration budget in iterative scaffolds.** ReAct, CodeAct, RLM all hard-code `max_iterations`; same value applied to easy and hard cases. | Wastes compute on a single-region tumour; under-serves a multifocal one with ambiguous margins. | `RecursionRouter`: pre-flight complexity score → iteration budget; per-iteration stall detector. |

The paper is positioned as filling **both gaps simultaneously**. The unified contribution is "verifiable + adaptive recursive vision reasoning."

## Architecture in three layers

```
┌──────────────────────────────────────────────────────────────┐
│  RVLM(RLM)              ← rvlm/rvlm.py:41 (extends RLM)      │
│   ├─ _setup_prompt_with_images()                             │
│   ├─ _inject_image_support(env, images)                      │
│   │     env.locals["context_images"] = [...]                 │
│   │     env.globals["describe_image"] = ...                  │
│   │     env.globals["llm_query_with_images"] = ...           │
│   │     env.globals["llm_query_batched_with_images"] = ...   │
│   ├─ _completion_with_images()                               │
│   │     for i in range(max_iterations):                      │
│   │       if i == 0:  attach images to multimodal user msg   │
│   │       else:       text-only user msg (images via REPL)   │
│   │       iter = self._completion_turn(...)                  │
│   │       if FINAL/FINAL_VAR found: return                   │
│   │       if router and not router.should_continue: return   │
│   └─ _fallback_answer_with_images()  ← used at max_depth     │
│                                                              │
│  RecursionRouter        ← rvlm/router.py:112                 │
│   ├─ from_mask_stats(mask_stats) → score → iteration budget  │
│   ├─ recommended_max_iterations() → 3..6                     │
│   └─ should_continue(i, iteration, locals)                   │
│                                                              │
│  Clinical PDF Sub-Agent ← examples/latex_report.py:279       │
│   ├─ extract_sections(report_text)  → JSON via sub-LLM       │
│   ├─ build_latex(...)                → .tex                  │
│   └─ compile(...)                    → pdflatex → PDF        │
└──────────────────────────────────────────────────────────────┘
```

The whole system is a **layered extension on top of an unmodified RLM**: `RVLM(RLM)` overrides `completion()` to branch on `images is None` (falling through to `super().completion()`) vs. presence of images (using `_completion_with_images`). All other RLM machinery (LM handler, REPL environment selection, `_completion_turn`, code-block parsing, `find_final_answer`, persistent envs, depth-limit fallback) is reused unchanged.

## Algorithm 1 — RVLM REPL loop (paper version)
The paper's Algorithm 1 (page 5) and Algorithm 2 (page 8 — the unified loop with router) describe what the code actually does. Reduced to its essentials:

```
Input: prompt P, images I = {I_1, ..., I_k}, max iterations T
1.  E_V ← InitREPL(P)
2.  E_V.context_images ← Encode(I)                              # base64-encoded image dicts
3.  InjectVisionFunctions(E_V, I)                               # describe_image, llm_query_with_images, ...
4.  hist ← [SystemPrompt, Metadata(E_V)]
5.  for t = 0 to T-1:
6.      if t == 0:  hist ← hist ∥ MultimodalMessage(P, I)       # ONE multimodal turn
7.      else:       hist ← hist ∥ TextMessage(t)                # subsequent turns text-only
8.      code ← M_V(hist)                                        # vision-capable LM emits Python
9.      (E_V, stdout) ← REPL(E_V, code)
10.     hist ← hist ∥ code ∥ stdout
11.     if E_V[FINAL] is set:  return E_V[FINAL]
12. return DefaultAnswer(hist, M_V)
```

**The crucial choice (line 6 vs. 7):** images are sent multimodally **only on the first turn**, after which the LM accesses them through REPL primitives. This is what produces the claimed **70-80% per-iteration cost reduction** vs. resending images each turn. It is also what makes scaling-up viable for `T > 4` — Gemini 2.5 Flash multimodal turns are dominated by image tokens.

Verified in code: `rvlm/rvlm.py:175-186` — the `if i == 0` branch calls `build_user_prompt_with_images()` (multimodal `content` array); the `else` branch calls `build_user_prompt()` (text only).

## Algorithm 2 — RVLM + RecursionRouter unified loop
Adds two router checks around the inner loop body:

```
n ← router.recommended_max_iterations()  if router else T      # pre-flight cap
for i = 0 to n-1:
    r_i, locals ← M_V(H_i); execute REPL block
    if FINAL_VAR(v) or FINAL(t) in r_i:  return locals[v] or t
    H_{i+1} ← H_i ∥ r_i ∥ REPL output
    if router and not router.should_continue(i, r_i, locals):
        return locals["report"] if present else DefaultAnswer(H_{i+1})
return locals["report"] if present else DefaultAnswer(H_n)
```

Code path:
- **Pre-flight cap** (`rvlm/core/rlm.py:104-108`): `self.max_iterations = min(router.recommended_max_iterations(), max_iterations)`. The user's `max_iterations` becomes a *ceiling*; the router can only lower it, never raise it. This is conservative — the paper's framing ("router can *increase* the budget by up to three iterations" §4.6) is a bit loose; in code, the user-set `max_iterations` is a hard cap.
- **Stall check** (`rvlm/rvlm.py:243-261`): after each non-terminal iteration, `router.should_continue(...)` evaluates whether the loop has stalled, and if so, terminates with `_default_answer`. If `report` is in `locals`, the loop earlier in the code path will recover it via the FINAL_VAR error-recovery branch.

## RecursionRouter math, in detail
Score is a hand-set linear combination of four normalised features:

```
score = 0.35 · (entropy / log2 3)
      + 0.30 · min(total_volume_cc / 50, 1)
      + 0.25 · (present_subregion_count / 3)
      + 0.10 · (1 if any_subregion ∈ (0, 0.5) cc else 0)
```

Mapped piecewise to a budget:

| Score | Budget | Intended case |
|---|---|---|
| `< 0.25` | 3 | Single sub-region, small (e.g. MEN-00008-000 at s=0.14) |
| `[0.25, 0.45)` | 4 | Single sub-region large, or 2 small regions |
| `[0.45, 0.65)` | 5 | 2 regions, moderate volume |
| `≥ 0.65` | 6 | 3 regions, large volume, or tiny region present |

Source: `rvlm/router.py:75-109`.

**Productivity check** (`rvlm/router.py:209-225`):

```python
def _is_productive(self, rlm_iteration):
    for cb in rlm_iteration.code_blocks:
        result = cb.result
        if result.rvlm_calls:                                       # any sub-LM call → productive
            return True
        if len(result.stdout.strip()) >= 20:                        # ≥20 chars stdout → productive
            return True
        non_trivial = {k: v for k, v in result.locals.items()
                       if not k.startswith("_") and not callable(v)}
        if non_trivial:                                              # new REPL variables → productive
            return True
    return False
```

**Termination rule:** two consecutive unproductive iterations *and* current iteration index ≥ recommended-budget − 1. So the router never terminates *before* the recommended budget; it only allows over-running the budget if iterations keep being productive.

## The four design choices (compared to RLM)
| Choice | RLM (Zhang 2026) | RVLM (this paper) | Why |
|---|---|---|---|
| **What's in `context`** | A single text string | Text + a list of base64 image dicts (`context_images`) | Vision input |
| **Available REPL primitives** | `llm_query`, `llm_query_batched`, `rlm_query`, `SHOW_VARS`, `FINAL`, `FINAL_VAR` | Adds `describe_image`, `llm_query_with_images`, `llm_query_batched_with_images` | Vision input |
| **`max_iterations`** | User-set, fixed (default 30) | Router-predicted from input features (3–6) | Adaptive cost |
| **First-iteration message** | Text-only | Multimodal (text + images), then text-only thereafter | Cost optimisation |

Notice that RVLM does **not** add anything analogous to RLM's `rlm_query` (recursive sub-RVLM calls). The paper inherits `max_depth=1` from RLM and never exercises `depth>1`. So the recursion in "Recursive *Vision* Language Model" is, like RLM, almost entirely *iteration-time* recursion with sub-LM calls — not the self-spawning kind.

## The vision-primitives implementation, line-by-line
`_inject_image_support()` (`rvlm/rvlm.py:303-403`) installs three closures into `environment.globals`:

- **`describe_image(image_index, prompt)`** (`:308-321`): bounds-checks `image_index`, builds a multimodal message with the single image, dispatches via `environment._llm_query(messages)`. Returns the model's text. *Use case:* per-modality / per-view targeted description with a clinical sub-prompt ("T2-FLAIR: focus on peritumoral signal").
- **`llm_query_with_images(prompt, image_indices, image_sources)`** (`:323-356`): generic vision sub-call. `image_indices` references `context_images` by index; `image_sources` adds new images by path/URL. If neither is given, defaults to **all** `context_images`. *Use case:* cross-modal queries ("compare T1c and FLAIR for dural tail").
- **`llm_query_batched_with_images(prompts, image_indices, image_sources)`** (`:358-399`): zip-style batched variant; `prompt[i]` paired with `image_indices[i]` (or `image_sources[i]`). Iterative, *not* parallel — the implementation is a Python `for` loop, despite the docstring saying "batched." This matters for cost: iterations N×M sub-calls take N×M × per-call latency, sequential. The paper notes parallel sub-agent execution as a future direction (§7.6).

## How a real BraTS run flows (from `examples/brats_example.py`)
The example wraps everything end-to-end:

1. **Slice selection** (`get_peak_tumor_slice`, `:122`): scan the segmentation mask for the axial slice with the most labelled voxels — guarantees the model sees the most informative cross-section. (Falls back to a *signal-based* proxy `get_signal_peak_slice` `:102` when no mask is available — clever: uses `T1c−T1n` enhancement difference as a "where is the contrast?" heuristic.)
2. **Mask statistics** (`compute_mask_stats`, `:134`): per-sub-region voxel counts → cc volumes, whole-tumour centroid → hemisphere/AP labels. These feed the `RecursionRouter`.
3. **Image preparation** (`prepare_patient_images`, `:288`): each modality (T1n / T1c / T2w / T2-FLAIR) becomes a grayscale PNG; the segmentation overlay (`mask_to_overlay_png`, `:181`) becomes a colour PNG (Red=NCR, Yellow=ED, Green=ET).
4. **Router instantiation** (`:719`): `RecursionRouter.from_mask_stats(mask_stats, verbose=True)`.
5. **RVLM instantiation** (`:725-734`): backend `gemini`, model `gemini-2.5-flash`, `max_depth=1`, router attached.
6. **Prompt assembly** (`run_segmentation_grounded_analysis`, `:398-552`): a long, **highly structured** prompt that *literally writes the REPL code for the model* — the `STEP 1`/`STEP 2`/`STEP 3`/`STEP 4` block is given as a code template the model is told to execute. This is **prompt-as-clinical-protocol** in the most direct possible sense — the prompt encodes the radiology workflow as Python.
7. **PDF generation** (`:738-749`, optional): if `--report`, run `LatexReportGenerator` to produce a clinical PDF.

The prompt for BraTS includes the **ground-truth mask statistics inline**:

> ```
> GROUND TRUTH (from segmentation mask — verify findings against this)
>   Total tumour volume:  9.83 cc
>     NCR (necrotic core):     0.00 cc
>     ED  (peritumoral oedema):0.00 cc
>     ET  (enhancing tumour):  9.83 cc
> ```

This is a strong design choice and one to flag: in the BraTS evaluation, **the model already sees the answer numerically**. The model's job is to *narrate consistent visual evidence and detect cross-modal discrepancies*, not to estimate the volumes. This makes the qualitative "RVLM autonomously detected ED=0 vs FLAIR hyperintensity" finding interesting (an *honest discrepancy* the model surfaced despite the GT prompt), but the system as benchmarked is **not** a tumour-quantification tool. It's a structured-narrative-generation tool with verification against given GT.

## The clinical PDF sub-agent (the under-discussed contribution)
`examples/latex_report.py:279-530` defines `LatexReportGenerator` (BraTS-specific) and `:532-621` extends it to `CXRLatexReportGenerator` (chest X-ray). The pipeline:

1. **Strip markdown** from the RVLM synthesis output (`_strip_markdown`, `:55`).
2. **Extract structured sections** via a *secondary LLM call* (`_extract_sections`, `:93`) that parses the free-text report into JSON fields (Location, Sub-region Analysis, Mass Effect, Key Imaging Features, GT Agreement for BraTS; Lungs, Cardiac Silhouette, Pleural Spaces, Bones & Support Devices, Impression for CXR).
3. **Render LaTeX** template, embedding mask statistics, execution stats (wall-clock, tokens, iterations, sub-calls), and a mandatory AI disclaimer footer.
4. **Compile** with `pdflatex` (`_compile`, `:360`).

Why this matters as a contribution: the RVLM REPL log is *engineer-readable*; the PDF is *clinician-readable*. The two-document philosophy — keep the verifiable trace, but generate a familiar clinical document on top — is rare in academic releases. It's a real productisation step.

## Per-iteration cost claim (70-80%)
The paper says the multimodal-only-on-iteration-0 design produces ≈70-80% per-iteration savings. Sanity check: a Gemini 2.5 Flash multimodal turn with five 256×256 images costs roughly *5 × image-token-count + text tokens*; an image at "high" detail is ≈770 tokens, so 5×770 = 3850 image tokens vs. a few hundred text tokens. By iteration 3, *not* re-sending those 5 images saves ~3850 tokens per turn out of ~4500 — ~85% per-iteration reduction. The paper's 70-80% range is the right order of magnitude. Caveat: this is *per iteration*, not *total cost* — the first multimodal turn still pays the full image-token bill.

## Six observations (as I'd organise them, since the paper doesn't number them)
1. **The architecture works without fine-tuning.** Gemini 2.5 Flash, off-the-shelf, with one prompt template per modality, handles both BraTS MRI and MIMIC-CXR.
2. **Router predictions match observed iterations** for both case studies (3 ≈ 3, 4 ≈ 4) — *n=2*, but the alignment is exact.
3. **Cross-modal discrepancy is an emergent capability.** In MEN-00008-000, the model independently described T2-FLAIR as showing peritumoral oedema *and* described the overlay as showing no yellow ED region; then *autonomously* noted the discrepancy and concluded "ED=0 means the segmentation excludes oedema." This is the kind of behaviour that's structurally impossible in a single multimodal forward pass.
4. **High-salience consistency, low-salience variance.** 100% agreement on mass presence and intense enhancement; 67-78% on dural tail, WHO grade. Mirrors known inter-reader variability in radiology.
5. **62.5% framework-level success rate.** 6/16 runs failed at the framework level (scope handling, max-iteration fallback). This is a substantial issue, candidly admitted in §7.3.
6. **Domain-specific routers are the cost.** Current router features are BraTS-specific; CXR needs an analogous router (view count, opacity area, cardiac silhouette ratio) that doesn't exist yet. The router *mechanism* is general; the *features* are domain-specific.

## Strength-of-evidence audit
| Claim | Evidence | My read |
|---|---|---|
| "Iterative code-grounded reasoning produces richer/more auditable diagnostics than single-pass" | Qualitative comparison Table 7 (one patient, single-pass partial vs. RVLM detailed) | Plausible but based on n=1; *no quantitative metric* on a held-out set |
| "Router predicts the right budget" | Two cases match exactly (3=3, 4=4) | Suggestive only; n=2; could be coincidental given the router only outputs 4 buckets {3,4,5,6} |
| "RVLM detects cross-modal discrepancies absent from single-pass baselines" | One concrete example (MEN-00008 ED=0 vs FLAIR ring) | Genuinely interesting; would benefit from a systematic discrepancy-detection benchmark |
| "100% consistency on salient findings" | 9 successful runs of MEN-00008-000 | Reasonable but n=9 from a 16-run pool with 6 failures is a small effective sample |
| "≈70-80% per-iteration cost reduction" | Architectural argument (text-only after iter 0) | Verifiable; the math checks out |
| "Compliant with EU AI Act / ISO 42001 / NIST AI RMF" | The paper carefully says "we do not claim regulatory compliance" — the actual claim is that artefacts *support* the obligations | Honest framing |

## Limitations (theirs, plus mine)
**Acknowledged in §7.5:**
- Evaluation scale: 3 patients, qualitative.
- Router features are BraTS-specific.
- 2D slice reasoning, no full volumetric navigation.
- Not validated by board-certified radiologists.

**Mine, on top:**
- **The router has 4 buckets and 4 features hand-tuned with no held-out validation.** It's a 4-parameter model fit by intuition. The paper is honest that §7.6 wants this learned — but as published, the router is essentially *one set of expert priors*, not a model.
- **Prompt-as-clinical-protocol is doing a lot of the heavy lifting.** The BraTS prompt literally writes the Python the model should execute. The "discovered" trajectory shape (survey → describe → synthesise → return) is partly an artefact of the prompt structure, not pure model behaviour.
- **Single backend (Gemini 2.5 Flash).** No comparison to GPT-4o, Claude 3.5, Med-Gemini, LLaVA-Med. The paper's "model-agnostic" claim is unsubstantiated — only one model has been tested.
- **No quantitative comparison to standard medical-VLM benchmarks** (CheXpert, RadGraph F1, CheXBERT). The paper recognises this as priority #1 for follow-up.
- **62.5% framework success rate is buried.** This is the most striking number in the paper and is mentioned in passing — production deployment would need to fix this before anything else.
- **Sub-LM calls are sequential.** Same blind spot as RLM. §7.6 lists parallelism as future work, but a 4× wall-clock improvement is on the table for free if independent describe_image calls were parallelised.
- **The PDF sub-agent is a separate LLM call with no audit trail itself.** The structured-extraction step is *not* logged in the REPL — its prompt and output exist only in `examples/latex_report.py`. Ironic for a paper centred on auditability.

## Reproducibility
- **Repo:** complete, MIT-licensed, includes `tests/`, `Makefile`, pre-commit, GitHub Actions, AGENTS.md guide for collaborators (15kB).
- **Backends:** Gemini, OpenAI, Anthropic, Azure OpenAI, Portkey, LiteLLM, HF local — broader than RLM's set; HF local + LiteLLM matter for self-hosted clinical deployments.
- **Environments:** local, Docker, Modal, Daytona — same set as RLM (sans IPython, e2b, prime).
- **Data:** BraTS-MEN and MIMIC-CXR both require credentialed access. The repo expects `data/BraTS-MEN-Train/` and `data/MIMMIC/official_data_iccv_final/`; not bundled.
- **Visualizer:** `visualizer/` — a Next.js trajectory inspector (same pattern as RLM). README references it but I haven't run it.
- **Cache:** `rvlm/cache.py` (312 lines) — sub-LM call cache; useful for reruns of the same trajectory while iterating on prompts.
