# Research-reading practice

Personal system for daily skill-building in reading and writing research papers. Each paper trains both: comprehension on the way in, craft on the way out.

## Directory layout

```
research-reading/
├── _PRACTICE.md              ← this file (workflow + cross-paper skills)
├── _TEMPLATES/               ← blank markdown files; copy for each new paper
└── <paper-slug>/             ← one directory per paper
    ├── <paper>.pdf
    ├── README.md             ← metadata + index
    ├── 01-summary.md         ← TL;DR
    ├── 02-deep-read.md       ← section-by-section + figures
    ├── 03-writing-craft.md   ← how the paper is built rhetorically
    ├── 04-glossary.md        ← vocabulary and concepts
    ├── 05-questions.md       ← what I didn't get / want to dig into
    └── 06-takeaways.md       ← personal learnings (additive)
```

## Workflow per paper

1. Drop PDF into `research-reading/`
2. `cp -R _TEMPLATES <paper-slug>` and move the PDF into `<paper-slug>/`
3. Fill files in order 01 → 06
4. Add 1–3 bullets to "Cross-paper skills" below

## Time budget (tunable)

| File | Skill it trains | Time |
|---|---|---|
| 01-summary | Compression — one-paragraph distillation | 15 min |
| 02-deep-read | Comprehension — mechanism, evidence, figures | 45–60 min |
| 03-writing-craft | Imitation — reverse-engineer the rhetoric | 20 min |
| 04-glossary | Vocabulary — domain terms become reading-speed multipliers | 10 min |
| 05-questions | Critical reading — what's missing, what's under-evidenced | 10 min |
| 06-takeaways | Retention — the one or two ideas worth keeping | 5 min |

Total ~2 hours. Single sitting or split across two days. Daily target: one paper.

## The five skills this system builds

1. **Compression** — saying complicated things simply (file 01)
2. **Comprehension** — following an argument across modalities (file 02)
3. **Imitation** — recognizing and copying good rhetorical moves (file 03)
4. **Critical reading** — finding the gaps, not just absorbing the claims (file 05)
5. **Retention** — turning one-time reading into long-term knowledge (file 06)

## Cross-paper skills (additive — grow this every paper)

### Reading techniques I've internalized
- Read the abstract → skim figures → read intro's last paragraph → read Results subheadings → THEN read the paper top-to-bottom. Three passes catch what one pass misses.
- Results subheadings in Nature-family papers are designed to be readable as a standalone argument — read them all first.

### Writing patterns worth copying
- Make every Results subheading a *claim*, not a topic. ("Tool use improves X" not "Tool use".)
- Pick one headline contrast (e.g., 30.3% → 87.2%) and repeat it in abstract, results, discussion.
- Front-load limitations in the discussion. Reviewers respect openness.
- Name every model version, library, hyperparameter in Methods. Link a GitHub repo.

### Common evaluation strategies in the field
- Blinded multi-rater grading; majority vote; ties broken to worst case.
- Build your own benchmark when no existing one fits — but justify loudly why.

### Recurring open questions across papers
- 

### Mistakes I've caught myself making
- 
