# 06 — Takeaways (additive)

## What I'm keeping in long-term memory
- **The "reasoning engine + knowledge DB + tools" trio.** Any agentic system needs all three explicitly identified. Missing any one = brittle system.
- **Specialist tools beat generalist models in regulated domains.** Easier to validate, update, and approve. Generalizes far beyond medicine.
- **The headline-contrast technique:** 30.3% → 87.2%, repeated four times across the paper. One sticky number is worth ten metrics.
- **Sub-query decomposition for RAG.** Don't query the vector DB with the user's raw question; expand to multiple aspect-specific sub-queries first. Up to 12 here.
- **Subjective metrics need denominators.** "Helpful" is meaningless; "63/67 sub-questions resolved" is auditable.

## Hooks for recall (analogies, mnemonics, mental models)
- **"LLM as orchestrator, not oracle."** The model isn't the source of truth — it's the conductor.
- **"30/87"** — short for the contrast that defines the paper.
- **The visual-narrative pattern:** *schematic → contrast → walkthrough → numbers → comparison.* Five figures, one job each. (Mnemonic: SCWNC, "Schematic, Contrast, Walkthrough, Numbers, Comparison".)
- **Fig. 2 = "the money shot."** Every methods paper needs a single figure that makes the value obvious before any technical detail.

## Things I'll apply to my own work
- For any LLM-tool system I build: define the three components (reasoning engine, knowledge DB, tools) explicitly before writing any code.
- For evaluation design: 4–5 dimensions, blinded multi-rater, majority vote, ties to worst case, denominators on every percentage.
- For paper writing: results subheadings as claims, not topics. Every figure has one job.
- Always cite by `Source [x]:` enumeration when LLM-generated content needs verifiability — and budget for the fact that ~20% of those will be irrelevant.

## Connections to other papers I've read
- (add as I read more — ReAct, Almanac, Med-PaLM M, MedVersa will all connect here)

## Updates over time
- 2026-05-06 — initial entry
