# Development and validation of an autonomous artificial intelligence agent for clinical decision-making in oncology

## Metadata
- **Authors:** Dyke Ferber, Omar S. M. El Nahhas, Georg Wölflein, Isabella C. Wiest, Jan Clusmann, Marie-Elisabeth Leßmann, Sebastian Foersch, Jacqueline Lammert, Maximilian Tschochohei, Dirk Jäger, Manuel Salto-Tellez, Nikolaus Schultz, Daniel Truhn, Jakob Nikolas Kather
- **Venue:** Nature Cancer 6, 1337–1349
- **Year:** Aug 2025 (received Aug 2024, accepted Apr 2025, online Jun 2025)
- **DOI:** 10.1038/s43018-025-00991-6
- **PDF:** `s43018-025-00991-6.pdf`
- **Date read:** 2026-05-06

## One-line: what is this paper?
A proof-of-concept showing that wrapping GPT-4 with a toolbox of medical specialist models (image segmentation, pathology vision transformers, OncoKB, PubMed, Google) plus RAG over ~6,800 oncology guidelines produces clinically usable treatment recommendations far better than GPT-4 alone (87.2% complete vs 30.3%) on 20 simulated multimodal cancer cases.

## Why I'm reading it
- Concrete, recent example of LLM-as-orchestrator + specialist tools in a high-stakes domain.
- Clean Nature-family writing structure — useful as a template to learn paper craft from.
- Tests the "agent + specialists" thesis against the "generalist foundation model" thesis empirically.

## Files in this directory
- `01-summary.md` — TL;DR + headline numbers
- `02-deep-read.md` — Section-by-section + figures
- `03-writing-craft.md` — How the paper is built; what to copy
- `04-glossary.md` — Concepts and vocabulary
- `05-questions.md` — Open questions
- `06-takeaways.md` — Personal learnings (additive)
