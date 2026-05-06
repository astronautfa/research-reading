# 03 — Writing craft

## What kind of paper is this?
A **methods-extension + application + governance** paper. The closest analogue in this folder is Ferber 2025 (clinical AI application of an LLM-tool pattern), but unlike Ferber, RVLM's *primary* novelty is *method-level* (the router) rather than application-level. So the paper sits between Ferber (pure application) and RLM (pure method).

| Paper | Type | Primary novelty | Empirical depth |
|---|---|---|---|
| RecursiveMAS (Yang 2026) | Methods + Theory | Architecture + theorems | Medium (synthetic + ARC) |
| RLM (Zhang 2026) | Methods + Empirical | Reframe + benchmark sweep | High (5 benchmarks, 3 models) |
| Ferber 2025 | Application | RCT-style domain study | High (real clinical data) |
| **RVLM (Mayumu 2026)** | **Methods extension + Application + Governance** | **Vision REPL + RecursionRouter + trust framing** | **Low (3 patients, qualitative)** |

The deliberate trade is **methodological breadth over empirical depth**. The paper makes more contribution claims than it can quantitatively support, and partially redeems this with a trust-by-design framing that converts engineering claims into governance claims.

## Section structure
| Section | Length | Purpose |
|---|---|---|
| Abstract | ~180 words | Names two limitations, names two contributions, names two benchmarks, names backbone model |
| §1 Intro | ~2 pages, 5 subsections | Problem (interpretability + fixed budget) → contributions list → tradeoff disclosure → roadmap |
| §2 Related Work | ~1 page, 6 paragraphs | VLMs / iterative LM / programmatic visual reasoning / adaptive computation / medical VLM / radiology report gen |
| §3 RVLM Methodology | ~3 pages | Architecture + Algorithm 1 + REPL primitives + modality decomposition + cross-modal synthesis + GT grounding + PDF sub-agent + interpretability levels |
| §4 RecursionRouter | ~2 pages | Motivation → 4 features → score formula → budget mapping → stall detection → Algorithm 2 unified loop |
| §5 Trust-by-Design | ~1.5 pages | Regulatory framework citations + Table 2 mapping + auditability + human-in-loop |
| §6 Experiments | ~3 pages | BraTS case studies + multi-run reliability + single-pass comparison + MIMIC-CXR case study + cross-domain table |
| §7 Discussion | ~1.5 pages | Auditability/efficiency interpretation + consistency analysis + generality + limitations + future directions + ethics |
| §8 Conclusion | <1 page | Restate two contributions, three claims, future road |
| Appendix A | <1 page | Condensed system prompt |
| Appendix B | <1 page | One trajectory example (BraTS-MEN-00008-000) |

The body is **~14 pages**, appendices are minimal (~1 page). Compare RLM's ~12 page body + ~22 pages of appendix. RVLM has *less* engineering detail at the back, which is unusual for a methods paper releasing a substantial codebase. The repo is doing the work the appendix would normally do.

## The intro funnel
RVLM's intro funnel is **two-pronged** (one prong per limitation), then converges in §1.3 (contributions) and §1.4 (the precision-latency-complexity tradeoff disclosure):

1. **§1.0 Setup**: VLMs are progressing rapidly but adoption in clinical settings is elusive. Two limitations follow.
2. **§1.1 Interpretability challenge**: Single-pass = black box. Cite Ghassemi 2021. List EU AI Act, ISO 42001, NIST AI RMF.
3. **§1.2 Fixed-budget problem**: ReAct/CoT/REPL all use `max_iterations`. Concrete contrast: a single meningioma needs 3 steps; a multifocal one needs more.
4. **§1.3 Contributions**: Five bullet points (vision primitives / router / governance mapping / PDF sub-agent / two-benchmark eval).
5. **§1.4 Tradeoff disclosure**: *Explicitly says* "RVLM prioritises verifiability and transparency over raw inference speed." Names the deployment archetypes (second-opinion systems, validation pipelines, pre-op planning, education).

**Move to copy:** if your paper has a *deliberate* trade-off (slower than baseline, more expensive, more compute), put a tradeoff-disclosure subsection right after contributions. Naming the trade-off up front pre-empts a whole class of reviewer objections and signals you understood your design space.

## The "Algorithm 1 + Algorithm 2" pattern (inherited from RLM but with a twist)
RLM used Algorithm 1 vs. Algorithm 2 as a **rhetorical foil** — Algorithm 2 was the wrong-answer anti-pattern.

RVLM uses Algorithm 1 + Algorithm 2 as a **layered presentation**:
- **Algorithm 1** (page 5): the base RVLM REPL loop without the router.
- **Algorithm 2** (page 8): the *same* loop with the router added.

This is a different rhetorical move: **show the base method, then show how it composes with the new component**. It tells reviewers "the router is an *additive* contribution; you can use RVLM without it." Backward-compatibility is a literal feature: `router=None` (`rvlm/rvlm.py:75`) restores RLM-with-images behaviour.

**Move to copy:** if your paper has two contributions, one a base method and one an optional addition, present them in two algorithms with the second clearly building on the first. Reviewers can attack each independently and the optional-ness softens "is the second contribution necessary?" objections.

## Headline numbers — how they're deployed
RVLM's headlines are **qualitative more than quantitative** — and the paper is honest about this. The numbers it does cite are deployed carefully:

- **Consistency**: "100% reproducible mass presence across 9 successful runs" — quoted with *both* the consistency rate (100%) and the success rate (9/16) so it can't be misread as 100% overall.
- **Cost**: "≈70-80% per-iteration savings" — qualified as *per-iteration*, with the architectural reason (text-only after iter 0).
- **Router accuracy**: "matched empirically observed iterations in both cases" — the paper does *not* claim this generalises beyond n=2.
- **Iteration ratio**: "4× reduction in worst-case ceiling for simple cases" — careful: this is *ceiling*, not actual.

Compare RLM: "+28.3% transfer improvement, two orders of magnitude beyond context window." Bigger headlines, more risk if they don't hold up in replication.

**Move to copy:** when your evaluation is small, *qualify every number with the denominator*. "100% of 9 runs" is more honest than "100% reproducibility" without context. The reader can tell you've thought about scale.

## Trust-by-design as a writing device
This is the most unusual section in the paper. §5 maps regulatory dimensions (EU AI Act articles, ISO 42001 clauses, NIST AI RMF functions) to specific code-level mechanisms. **Table 2** is the linchpin:

| Trust Dimension | RVLM Mechanism | Governance Implication |
|---|---|---|
| Procedural Transparency | Stepwise REPL with stored intermediate variables | Clinicians audit reasoning path; supports EU AI Act Art. 13 |
| Auditability & Traceability | Complete REPL execution log | Satisfies ISO/IEC 42001 audit requirements |
| Reliability & Verification | Cross-modal independent descriptions then discrepancy detection | Reduces single-source hallucination |
| Human-in-the-Loop | Inspectable variables + clinical PDF + AI disclaimer | Clinician retains authority; supports EU AI Act Art. 14 |
| Explainability | Pixel observation → REPL variable → diagnostic synthesis chain | Reasoning traceable from pixel to conclusion |
| Adaptive Efficiency | RecursionRouter | Scalable deployment without cost explosion |

This is a **rare move for a CS/ML paper** — most ML papers either (a) avoid governance discussion entirely or (b) include a vague "broader impacts" paragraph. RVLM does the opposite: it makes governance language part of the core argument, claiming the mechanisms *operationalise* the obligations.

**Why it works:** the paper's empirical numbers are weak (n=3). The governance argument provides an alternative axis of contribution that doesn't require quantitative metrics. This is a clever asymmetric trade.

**Why it could backfire:** ML reviewers may consider regulatory analysis out-of-scope or hand-wavy. The paper hedges with "we do not claim regulatory compliance" — a careful sentence that protects against the worst over-interpretation.

**Move to copy:** if you can't beat the SOTA on metrics, find an *orthogonal axis of contribution* (regulatory, ethical, data efficiency, energy, latency, deployability) and make *that* the main story. But hedge appropriately — don't claim compliance you haven't verified.

## Figure pattern (visual narrative)
- **Fig. 1**: System architecture diagram. Standard for a methods paper.
- **Fig. 2-3**: Two auto-generated PDF reports (BraTS + CXR) — *the model's own output*, embedded as figures.
- **No Fig. 4+ in body.** No quantitative plots, no scaling curves, no ablation graphs.

Compare:
- **RLM**: 1 big landscape figure + 3 supporting cost/trajectory plots.
- **Ferber**: schematic → workflow → comparison plots.
- **RecursiveMAS**: scaling figure → architecture → mechanism → ablations.
- **RVLM**: schematic → output samples.

The paper visually presents *what the system produces* rather than *how it performs*. This is consistent with the qualitative-evaluation philosophy.

**Lesson:** if your contribution is *what the system does*, show the output. If your contribution is *how well the system does*, show the metric. Don't mix.

## Rhetorical moves to copy
1. **The two-pronged intro funnel.** Two limitations → two contributions, in parallel structure. Easy for reviewers to track which contribution addresses which limitation.
2. **Tradeoff disclosure as its own subsection (§1.4).** Name the trade-off you're making *before* the reader infers it themselves and labels it a weakness.
3. **Algorithm 1 + Algorithm 2 as additive presentation.** Base method first, optional add-on second; backward-compatible by design.
4. **Backward-compatibility as a feature.** `router=None` restores prior behaviour. Stated in the paper, enforced in the code (`rvlm/rvlm.py:75`).
5. **Trust dimension table (Table 2).** Map regulatory obligations to engineering mechanisms. Even if reviewers don't care, *deployers* will.
6. **"We do not claim regulatory compliance" hedge.** Single sentence that prevents 80% of the credibility risk of the trust-by-design argument.
7. **Numbered iterations in trajectory examples.** Appendix B walks through *one specific trajectory* iteration-by-iteration, with the model's actual code shown. Concrete > abstract.
8. **Modality-aware decomposition.** §3.4 — explicit per-modality / per-view sub-prompts. *Naming* this design pattern ("prompt as clinical protocol") is more useful than just describing it.
9. **Honest framework-success-rate disclosure (62.5%).** Even when it weakens the result.
10. **Cross-modal discrepancy as a single concrete example.** §6.1 case 2 — one paragraph with one specific finding (ED=0 vs. FLAIR ring). One vivid example beats five vague ones.

## Things they did that I would NOT copy
- **Three patients total.** Even for a preprint, n=3 is too few. A v2 with the full BraTS-MEN cohort (1000 patients) and a MIMIC-CXR validation slice (thousands) would be far stronger.
- **No quantitative metric.** No CheXBERT F1, no RadGraph F1, no segmentation Dice (even though seg masks are available). Some quantitative result, even if weak, would put a floor on the contribution.
- **Single backend (Gemini 2.5 Flash).** "Model-agnostic" claim with one model tested is risky. At minimum: GPT-4o + Claude 3.5 ablation would have cost a few hundred dollars in API and significantly strengthened the framework claim.
- **The router is hand-tuned with no held-out validation.** Even a small leave-one-out exercise on 20 BraTS cases would have made the four-feature linear model more credible. Without it, the router is *one expert prior in algebraic clothing*.
- **No comparison to medical VLM SOTA.** Med-PaLM M, LLaVA-Med, Med-Gemini, XrayGLM are all cited but not compared. A side-by-side on the same cases would clarify what RVLM uniquely provides.
- **The PDF sub-agent is itself unaudited.** Its sub-LLM call is not in the REPL log. For an auditability-centred paper, this is a small contradiction.
- **Sub-LM calls are sequential.** Inherited from RLM. Parallelism would be a free 4× wall-clock win and is left in §7.6 future work.
- **The "67-78% on subtler features" framing as a strength.** The paper compares this to inter-reader variability in radiology, which is fair but soft. *In radiology, radiologists are often wrong.* "We're as inconsistent as humans" is not necessarily a feature for a system marketed as a verification aid.

## If I were to write a paper like this on a different topic, the template is:
1. **Pick a domain where regulation matters more than benchmarks** (medical, legal, financial, education). Reviewers in those domains will care about the trust-by-design framing.
2. **Find a published general-purpose method** (RLM, CodeAct, ReAct) that you can specialise.
3. **Identify the *two* gaps the general method left open** when applied to your domain. (RVLM picked: no vision support, no adaptive depth.) Two gaps fits the funnel; three is too many.
4. **Build the smallest extension that closes both gaps.** Subclass the general method's main class. Inject domain primitives at initialisation. Add an optional adaptive controller.
5. **Hand-tune the controller using domain priors.** Acknowledge it should be learned, list this as future work.
6. **Map mechanisms to a regulatory framework relevant to the domain.** Table 2 is the model. Hedge with "we do not claim compliance."
7. **Add a *clinician-facing output sub-agent* that converts your audit trail into the document the domain expert actually wants.** This bridges "engineer-readable" and "domain-expert-readable."
8. **Run two qualitative case studies** that demonstrate (a) the system works end-to-end and (b) at least one *emergent capability* you didn't pre-script (RVLM's cross-modal-discrepancy detection is the gold example).
9. **Disclose the trade-off explicitly** in §1.4 of the intro. Name the deployment archetypes where the trade-off is acceptable.
10. **Release a complete repo** with PyPI install, multiple backends, multiple sandboxes, a visualiser, and a non-trivial AGENTS.md / CONTRIBUTING.md. Productisation is part of the argument.
