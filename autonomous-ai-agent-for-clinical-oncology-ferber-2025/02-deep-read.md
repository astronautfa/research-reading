# 02 — Deep read

## Problem framing (from intro)
- **The gap they claim:** existing biomedical LLM benchmarks evaluate single-task closed-form questions (e.g., USMLE-style MCQs), but real oncology decisions require multistep reasoning across multimodal data (text + CT/MRI + pathology + genomics).
- **Why it matters:** rare mutations, millimeter-scale disease tracking, fast-changing guidelines — all things a generalist model handles poorly and a specialist model handles narrowly.
- **The alternative they argue against:** the "generalist multimodal foundation model" vision (Med-PaLM M, Med-Gemini) — they say it has problems with regulatory approval (devices need a single purpose), update cadence (knowledge changes faster than retraining), and explainability (black box).

## Method — the pipeline
**Inputs:** patient vignette (text, ~1 page) + radiology images + pathology features + a multi-part user question.

**Architecture (Fig. 1):**
1. **Strategy:** GPT-4 reads the case and generates an action plan.
2. **Tool calls:** up to 10 invocations per round; parallel or sequential. Tools available:
   - **MedSAM** — image segmentation (returns area in pixels for a bounding box)
   - **GPT-4V** — radiology report generation
   - **Vision transformers** (in-house, trained on TCGA via CTranspath features) — MSI vs. MSS, KRAS mut/wt, BRAF mut/wt
   - **OncoKB** — drug-evidence database (HUGO symbol + alteration → JSON of approved/investigational drugs)
   - **Google search + PubMed** — web/literature lookup
   - **Calculator** — Python interpreter for arithmetic (e.g., percent change for RECIST)
3. **RAG:** chain-of-thought decomposes the query into ≤12 sub-queries; for each, top-40 chunks retrieved by cosine similarity over `text-embedding-3-large` embeddings (Chroma DB) → reranked by Cohere Rerank 3 → top 10 kept → deduplicated → passed back to LLM with `Source [x]:` enumeration for citation.
4. **Generation:** GPT-4 produces a structured strategy, then writes the answer with inline citations enforced via DSPy assertions (each statement = ≤2 sentences cited).

**Key design choices and reasons:**
- **Specialist tools, not a generalist model** → individually validatable, replaceable, and regulator-friendly.
- **Sequential tool chaining** → mirrors clinical reasoning (segment → measure → compare → look up).
- **DSPy for orchestration** → modular composition, programmatic citation enforcement.
- **Pre-extracted CTranspath features** → time/compute optimization, hidden from GPT-4 (so it doesn't affect the reasoning evaluation).
- **Tool specs as JSON** → standard function-calling interface, model-agnostic.

## Datasets / experimental setup
- **Patient cases:** 20 fictional, multimodal, gastrointestinal-cancer focused (colorectal, pancreatic, cholangiocellular, hepatocellular). Each case = vignette + 1–2 imaging slices + optional molecular report + 3–4 sub-questions.
- **Radiology images:** mostly in-house from University Hospital Aachen (selected by a blinded radiologist), some from the Cancer Imaging Archive.
- **Pathology images:** TCGA.
- **Knowledge base:** ~6,800 documents from MDCalc, UpToDate, MEDITRON, ASCO, ESMO, Onkopedia. Extracted via GROBID for structure preservation.
- **Baselines:** GPT-4 alone (no tools, no RAG); Llama-3 70B + tools; Mixtral 8×7B + tools.
- **Ground truth:** human-defined per case — required tools, expected keywords for completeness, expected sub-question answers.
- **Robustness check:** 300 patient variants (15 random combinations of age/sex/origin × 20 base cases) to test whether demographic factors affect performance.

## Results — claim by claim

| Claim | Evidence | Strength |
|---|---|---|
| Tools+RAG dramatically improve LLM responses | Fig. 2: 30.3% → 87.2% completeness | **Strong** — large effect size, blinded grading |
| GPT-4 successfully chains tools sequentially | Fig. 3 + Supplementary Note 2 (patients G, W) | **Moderate** — qualitative + a few worked examples |
| Agent uses appropriate tools 87.5% of the time | Fig. 4 (56/64 required, 0 failures among required) | **Strong** — explicit count + denominator |
| Responses are factually correct 91.0% of the time | Fig. 4 (223/245 statements) | **Moderate** — depends on definition of "statement" |
| Citations are accurate 75.5% | Fig. 4 (194/257) | **Moderate** — 23% irrelevant is non-trivial |
| Demographic variation does not drive performance variance | Extended Data Fig. 1 | **Suggestive** — n=300 variants, but same 20 base cases |
| GPT-4 ≫ open-weight models for tool calling | Fig. 5: GPT-4 87.5% vs Llama 39.1% vs Mixtral 7.8% | **Strong** for the time of writing — likely outdated soon |

## Figures — what each one is doing for the argument
- **Fig. 1:** System overview schematic. Job: make the architecture readable in 30 seconds. Boxes for knowledge DB, tools, agent loop. Indispensable in any methods paper.
- **Fig. 2:** Headline contrast — three cases shown side-by-side, GPT-4 (red, generic/wrong) vs. Agent (green, specific/correct), plus the 30.3% vs 87.2% bar chart. Job: make the value of the method *visceral* before any technical detail.
- **Fig. 3:** Single full worked example (patient X with cholangiocellular carcinoma). Shows every tool call in sequence. Job: make the abstract pipeline concrete; one of these makes a methods paper feel real.
- **Fig. 4:** All quantitative metrics in one figure (tool use, correctness, helpfulness, citation, completeness). Job: numerical evidence consolidated into one referenceable visual.
- **Fig. 5:** Comparison with open-weight baselines. Job: pre-empt the "did you compare with X?" reviewer comment.

Pattern: **schematic → contrast → walkthrough → numbers → comparison.**

## Limitations
**Theirs (acknowledged):**
- n=20 cases, proof-of-concept only.
- Single-turn evaluation, no human-in-the-loop.
- Cloud GPT-4 unsuitable for real patient data (GDPR/HIPAA).
- Single-slice 2D images, not full volumes.
- Possible TCGA / online radiology image leakage into GPT-4V pretraining.
- Static agent architecture; no learned tool selection.
- Generalist embedding/reranking; domain-specific would help.
- Reproducibility caveat: OpenAI silently changes models.

**Mine (not in the paper):**
- The "expected tool" ground truth was set by the authors — a circular validation risk. Whose definition of "required" is right?
- Fictional patient cases means no real-world distribution shift evidence.
- GI-only — performance on, say, hematologic cancers totally untested.
- The 23% "irrelevant citation" rate is glossed over — that's nearly 1 in 4 sources not actually supporting the claim, which would be career-ending in clinical practice.
- No inter-rater reliability (Cohen's κ etc.) reported across the four oncologists.
- Llama/Mixtral comparison was on the *exact same prompt*; tool-use prompts often need to be model-specific, so the comparison may understate open-weight capability.

## What I'd need to actually reproduce this
- **Data:** 20 patient cases (provided in supplementary), TCGA pathology features, in-house imaging (NOT shared — partial reproducibility blocker).
- **Compute:** modest — most heavy lifting is API calls; CTranspath feature extraction needs a GPU but is one-time.
- **Code:** GitHub `Dyke-F/LLM_RAG_Agent` (linked in paper).
- **API access:** OpenAI (GPT-4, GPT-4V, embeddings), Cohere (rerank), OncoKB (license), Google Search API, PubMed (free).
- **Other:** four blinded oncologists for evaluation — the actual bottleneck.
