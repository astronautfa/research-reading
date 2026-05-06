# Recursive Language Models (RLMs)

**Authors:** Alex L. Zhang, Tim Kraska, Omar Khattab (MIT CSAIL — OASYS lab)
**Venue:** arXiv preprint, January 2026
**arXiv:** [2512.24601](https://arxiv.org/abs/2512.24601) (v2)
**Code:** https://github.com/alexzhang13/rlm  •  [minimal version](https://github.com/alexzhang13/rlm-minimal)
**Blogpost (precursor, Oct 2025):** https://alexzhang13.github.io/blog/2025/rlm/
**PyPI:** `pip install rlms`
**Docs:** https://alexzhang13.github.io/rlm/
**Read date:** 2026-05-06

---

## One-line summary
A general inference-time paradigm where the LLM is given the prompt **only as a REPL variable**, and must write code that slices/queries it (and recursively spawns sub-LLM calls over chunks) before returning a `Final` variable — letting any LLM handle near-infinite contexts at comparable cost to a single base call.

## Why I'm reading this
- Direct lineage from the **RecursiveMAS** paper I just finished: both papers extend recursion as a scaling axis, but to different objects (latent computation vs. LLM calls themselves). This one is the *inference-only, closed-API-friendly* dual.
- Practical / deployable: works with GPT-5 today, no training required. The opposite trade-off from RecursiveMAS.
- The repo (`rlm/core/rlm.py`) is small and self-contained — a good substrate to fork or extend for medical long-context tasks (e.g., reasoning over a full patient chart, full protein corpus, full guidelines library).
- **Mental category for me:** "what if the LLM could `import context as variable` and grep it programmatically?" — that's the entire idea, and it generalizes.

## Files in this folder
- [`README.md`](README.md) — this file (metadata + index)
- [`01-summary.md`](01-summary.md) — TL;DR + headline numbers + verdict
- [`02-deep-read.md`](02-deep-read.md) — architecture, algorithm, repo-grounded explanation
- [`03-writing-craft.md`](03-writing-craft.md) — how a method-paper-with-no-theory is written
- [`04-glossary.md`](04-glossary.md) — RLM, REPL, sub-calls, symbolic handle, etc.
- [`05-questions.md`](05-questions.md) — gaps, what I'd do differently, follow-up reading
- [`06-takeaways.md`](06-takeaways.md) — long-term lessons + connections to prior reading

## Repo cloned at
`../_repos/rlm/` (referenced from the deep-read).

## Connection to other papers in this folder
- **`recursive-multi-agent-systems-yang-2026/`** — same theme (recursion as scaling axis), opposite implementation (latent + trained vs. textual + inference-only). Both papers in the same week is not a coincidence; this is the current frontier.
- **`autonomous-ai-agent-for-clinical-oncology-ferber-2025/`** — the same "LLM + tools + iteration" pattern, but Ferber's tools are domain APIs (OncoKB, MedSAM, GROBID); RLM's tool is *the prompt itself, as code*.
