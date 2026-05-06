# 03 — Writing craft

## Section structure

| Section | Length | Organization |
|---|---|---|
| Abstract | ~200 words | Problem (1 sentence) → method (1 sentence) → numbers (3 numbers) → comparison (1 number) → significance (1 sentence) |
| Intro | ~1.5 pages, 6 paragraphs | Funnel from broad LLM progress to specific oncology agent gap |
| Results | ~3 pages, 4 subsections | Each subheading is a *claim*, supported by one figure or one table |
| Discussion | ~2 pages | Significance → limitations (front-loaded) → future work (paragraph per direction) |
| Methods | ~3 pages | Data → preprocessing → architecture → evaluation → statistics → reproducibility caveats |
| References | 54 numbered | Heavy use of recent preprints (arXiv) alongside landmark journal papers |

**Notable:** Methods section names every model version (`gpt-4-0125-preview`, `text-embedding-3-large`), every hyperparameter (temperature 0.2 / 0.1), every library (DSPy, Chroma, GROBID), every API endpoint. This is non-negotiable in modern AI publishing.

## The "funnel" — how the intro narrows

1. **¶1:** LLMs have advanced rapidly; GPT-4 passes USMLE → broad hook.
2. **¶2:** But medicine is multimodal; multimodal medical AI is an active field → narrower domain context.
3. **¶3:** Generalist foundation models exist (Med-PaLM M, Med-Gemini) but face challenges: regulatory (single-purpose devices), update cadence → narrows to a *specific tension*.
4. **¶4:** RAG and fine-tuning partially help but treat LLMs as info extractors, not assistants. Outside medicine, agents-with-tools work well → introduces the alternative.
5. **¶5:** Existing benchmarks are single-task closed-form; doesn't fit real clinical workflows → identifies the evaluation gap.
6. **¶6:** "In this study, we build…" → the contribution.

Paragraphs 3 and 4 are doing double duty: they motivate *both* the architectural choice (agent) and the evaluation choice (multimodal cases). Notice the intro spends ~50% of its space on what's wrong with alternatives, only ~20% on what they did. That's the move.

## Headline contrast
**30.3% → 87.2%** appears in:
- Abstract (line: "drastically improved decision-making accuracy from 30.3% to 87.2%")
- Fig. 2 (the bar chart)
- Results subsection 1 ("we show that GPT-4 alone only provided 30.3%…")
- Discussion (paragraph 1 — opening line)

One number, four times. This is how a paper has a "thesis" instead of a "list of findings."

## Figure pattern (the visual narrative)
**Schematic → contrast → walkthrough → numbers → comparison.**

- Fig. 1 builds intuition (schematic).
- Fig. 2 shows the *value* (contrast).
- Fig. 3 makes it concrete (walkthrough).
- Fig. 4 quantifies (numbers).
- Fig. 5 defends against the obvious objection — "what about other models?" (comparison).

Steal this. It works for almost any methods paper.

## Rhetorical moves to copy
1. **Frame your method against a clearly named alternative.** "Generalist foundation model" is the foil throughout.
2. **Pick one headline contrast and repeat it** in abstract, results, discussion, and a figure caption.
3. **Quantify the squishy.** "Helpfulness" → "fraction of sub-questions resolved" (94.0%, 63/67). "Correctness" → "fraction of statements that are factually accurate" (91.0%, 223/245). The denominators make it auditable.
4. **Blinded multi-rater eval with explicit tie-breaking.** Four oncologists, majority vote, ties broken to worst case. This is how you make subjective grading defensible.
5. **Build your own benchmark when none fits — and *justify the construction loudly.*** They explicitly argue why existing benchmarks are inadequate, then create their own. Without that justification, reviewers reject custom benchmarks as cherry-picked.
6. **Front-load limitations in the discussion.** "Our work has several limitations. The most notable is…" Reviewers respect this far more than burying limitations.
7. **Future work paragraphs as a roadmap, not filler.** Each one names a specific next paper someone could write — multiturn, open-weight, hybrid retrieval, MedVersa-style, etc.
8. **Anchor every claim to a citation or to your own data.** Almost no paragraph in this paper lacks either a numbered reference or a metric with denominator.

## Things they did that I would NOT copy
- The 23% citation-irrelevance rate is mentioned as "limited," then largely papered over. In a clinical setting that's a serious safety issue worth more than one sentence.
- No inter-rater agreement statistics (κ, Krippendorff's α). With four raters and majority vote, agreement metrics would have substantially strengthened the eval.
- Robustness analysis (Extended Data Fig. 1) varies demographic surface features but not the actual patient pathology — calling that "robustness" oversells.
- The Llama/Mixtral comparison reused GPT-4's prompt with minor edits. Tool-use prompts are model-sensitive; this likely undersells open-weight performance.

## If I were to write a paper like this on a different topic, the template is:
1. **Pick a domain** with high stakes, multimodal data, and existing specialist tools that don't talk to each other.
2. **Build the orchestrator** — LLM + RAG + tool-calling. Use DSPy or LangChain for plumbing; the contribution is integration, not infrastructure.
3. **Curate ~10–30 realistic, multistep cases** with ground-truth annotations.
4. **Define 4–5 evaluation dimensions** — at minimum: correctness, completeness, tool-use accuracy, citation accuracy.
5. **Recruit 3–4 domain experts** for blinded grading. This is the bottleneck — start early.
6. **Compare against** (a) the LLM alone, (b) at least one open-weight alternative.
7. **One figure per claim. Five figures total.** Schematic, contrast, walkthrough, numbers, comparison.
8. **Front-load limitations.** Be the harshest critic of your own work.
9. **Code on GitHub, data where possible, model versions named explicitly.**
