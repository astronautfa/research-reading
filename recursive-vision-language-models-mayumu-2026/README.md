# RVLM: Recursive Vision-Language Models with Adaptive Depth

**Authors:** Nicanor Mayumu, Zeenath Khan, Patrick Mukala, Farhad Oroumchian (U. Wollongong in Dubai); Melodena Stephens (Mohammed Bin Rashid School of Government)
**Programme:** Yathiqu — Trustworthy AI in Healthcare (UOWD)
**Venue:** arXiv preprint, March 2026
**arXiv:** [2603.24224](https://arxiv.org/abs/2603.24224) (v1, 25 Mar 2026)
**Code:** https://github.com/nican2018/rvlm
**PyPI:** `pip install rvlms`
**Read date:** 2026-05-06

---

## One-line summary
A direct **vision extension of Zhang et al.'s RLM** (the previous paper in this folder) for medical imaging: images become first-class REPL objects (`context_images`), three new vision primitives (`describe_image`, `llm_query_with_images`, `llm_query_batched_with_images`) join the standard RLM toolkit, and a **`RecursionRouter`** turns `max_iterations` from a hyperparameter into a latent variable predicted from segmentation-mask-derived complexity features (label entropy, tumour volume, sub-region count, tiny-region flag).

## Why I'm reading this
- **Direct continuation of yesterday's RLM read.** RVLM is the second paper to cite Zhang et al. 2026 by name and treat it as a base substrate to extend. Reading them back-to-back lets me see how a general inference-time scaffold gets specialised for a clinical domain.
- **Medical-imaging RVLM is the prototype I was already imagining.** In `recursive-language-models-zhang-2026/06-takeaways.md` I explicitly proposed: *"the patient chart becomes the `context` variable, OncoKB/MedSAM become custom REPL tools, and the LM programmatically queries them per case. The RLM repo has `custom_tools` for exactly this."* RVLM is the imaging version of that thought, executed.
- **Adaptive computation matters.** `RecursionRouter`'s "predict iteration depth from input features" is *the* missing piece in RLM — RLM left `max_iterations` as a free hyperparameter and didn't sweep it. RVLM closes that loop and makes it the second contribution.
- **The trust-by-design framing** (EU AI Act Art. 13/14/15, ISO/IEC 42001, NIST AI RMF) is unusual for an arXiv preprint and worth studying as a writing/positioning move for any future medical-AI paper I might write.
- **Connects all three prior papers in this folder.** RVLM = (RLM substrate) + (Ferber-style clinical specialisation) + (a tiny PonderNet-flavoured controller). It is the synthesis paper of this stack.

## Files in this folder
- [`README.md`](README.md) — this file (metadata + index)
- [`01-summary.md`](01-summary.md) — TL;DR + contributions + verdict
- [`02-deep-read.md`](02-deep-read.md) — architecture, Algorithm 1+2, Router math, repo-grounded explanation
- [`03-writing-craft.md`](03-writing-craft.md) — application+extension paper structure, trust-by-design framing
- [`04-glossary.md`](04-glossary.md) — vision primitives, complexity features, BraTS labels, regulatory acronyms
- [`05-questions.md`](05-questions.md) — gaps, what I'd do differently, follow-up reading
- [`06-takeaways.md`](06-takeaways.md) — long-term lessons + connections to RLM / Ferber / RecursiveMAS

## Repo cloned at
`../_repos/rvlm/` — fully includes a *vendored copy* of the RLM core (`rvlm/core/rlm.py`, `rvlm/core/lm_handler.py`, etc.), with `RVLM` itself at `rvlm/rvlm.py:41` extending `RLM`. The router lives at `rvlm/router.py:112`.

## Connection to other papers in this folder
- **`recursive-language-models-zhang-2026/`** — RVLM literally subclasses RLM. The relationship is `class RVLM(RLM)` (`rvlm/rvlm.py:41`). Read the RLM folder *first*; this paper assumes the RLM mental model.
- **`autonomous-ai-agent-for-clinical-oncology-ferber-2025/`** — same domain (clinical AI), different design philosophy. Ferber hand-engineered domain tools (OncoKB, MedSAM, GROBID); RVLM hand-engineered *prompts* and reuses a generic REPL substrate. Two opposite cuts at "trustworthy clinical AI."
- **`recursive-multi-agent-systems-yang-2026/`** — RVLM's `RecursionRouter` is conceptually the discrete cousin of RecursiveMAS's adaptive depth (PonderNet-style), but implemented as a hand-set linear scoring function rather than learned end-to-end. Section 7.6 explicitly frames the future-direction as making the router learned.
