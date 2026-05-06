# Recursive Multi-Agent Systems

## Metadata
- **Authors:** Xiyuan Yang, Jiaru Zou (project lead), Rui Pan, Ruizhong Qiu, Pan Lu, Shizhe Diao, Jindong Jiang, Hanghang Tong, Tong Zhang, Markus J. Buehler, Jingrui He, James Zou
- **Affiliations:** UIUC, Stanford, NVIDIA, MIT
- **Venue:** arXiv preprint (cs.AI)
- **Year:** 2026 (28 Apr 2026)
- **arXiv:** 2604.25917v1
- **PDF:** `2604.25917v1.pdf`
- **Project page:** https://recursivemas.github.io
- **Code:** https://github.com/RecursiveMAS/RecursiveMAS (cloned at `../_repos/RecursiveMAS/`)
- **Models:** https://huggingface.co/RecursiveMAS
- **Date read:** 2026-05-06

## One-line: what is this paper?
A multi-agent system in which heterogeneous LLM agents communicate by passing **last-layer hidden states** instead of decoded text — wired into a **recursive loop** so the whole system can be co-trained end-to-end via a tiny adapter (the RecursiveLink) — yielding +8.3% accuracy, 1.2×–2.4× speedup, and up to 75.6% fewer tokens vs. text-based MAS baselines.

## Why I'm reading it
- It generalizes the agentic-systems pattern I learned from the Ferber 2025 oncology paper (LLM + tools + RAG) into a **trainable, recursive whole**.
- Latent-space inter-agent communication is exactly the kind of architectural idea I want to see whether it works in regulated domains (medicine).
- The accompanying GitHub repo means I can ground every claim in real code.

## Files in this directory
- `01-summary.md` — TL;DR + headline numbers
- `02-deep-read.md` — Architecture, math, experiments, figures, code grounding
- `03-writing-craft.md` — How a *theory + method + benchmarks* paper is built
- `04-glossary.md` — Recursion, latent thoughts, RecursiveLink, MAS topologies
- `05-questions.md` — Open questions, under-evidenced claims, follow-ups
- `06-takeaways.md` — Personal learnings (additive)
- `07-medical-extension.md` — How I'd extend this framework into clinical / medical AI
