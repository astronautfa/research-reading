# 03 — Writing craft

## What kind of paper is this?
A **methods + empirical** paper with no formal theory and no new architecture. The contribution is a *framing* (treat the prompt as a variable) plus an *engineering substrate* (REPL + sub-LLM calls + system prompt + a small fine-tuning experiment). Compare:

| Paper | Type | Theoretical content |
|---|---|---|
| RecursiveMAS (Yang 2026) | Methods + Theory | Proposition 3.1 + Theorem 4.1 inline |
| **RLM (Zhang 2026)** | **Methods + Empirical** | **None — pure framing + benchmark sweep** |
| Ferber 2025 (oncology) | Application | None — RCT-style domain study |

This paper takes a different rhetorical risk: **no theorem, no proof, no novel architecture**. Its claim to contribution rests entirely on (a) the cleanness of the reframe, (b) the breadth of the benchmark sweep, and (c) the surprise that fine-tuning on RLM trajectories transfers across domains.

## Section structure
| Section | Length | Purpose |
|---|---|---|
| Abstract | ~140 words | Defines RLM, claims orders-of-magnitude scaling, names `RLM-Qwen3-8B` and headline +28.3% |
| §1 Intro | ~1 page, 5 paragraphs | Problem (context rot) → reframe (prompt as environment) → contributions list |
| §2 RLMs | ~1.5 pages | Algorithm 1 + Algorithm 2 (the foil) + the three design choices |
| §3 Tasks | ~1.5 pages | 5 benchmarks chosen for *complexity scaling* with prompt length |
| §3.2 Methods | ~1 page | RLM with REPL, RLM no sub-calls, fine-tuning recipe |
| §4 Results | ~3 pages | Six numbered observations + Table 1 + cost figure |
| §4.1 | ~1 page | Three emergent trajectory patterns (chunking / filtering / stitching) |
| §5 Related | ~1 page | Long-context LM systems + task decomposition agents |
| §6 Limitations | <1 page | Sync-only, max-depth-1, theoretical gaps |
| §7 Conclusion | <1 paragraph | "Recursion as a new axis of scale" |
| Appendices | ~22 pages | Fine-tuning recipe (A), additional figures (F), system prompt (C), trajectory examples (E), OOLONG-Pairs queries (D) |

The body is **short** (≈12 pages); the appendices carry most of the engineering detail. This is a deliberate choice: the paper's argument is conceptual, not numerical.

## The "funnel" — how the intro narrows
The intro is structured as **problem → existing approaches → reframe → contributions**, but it spends an unusually large fraction on *the reframe*:
1. **¶1**: "Frontier models have limited context, and even within their limits exhibit context rot." Names the phenomenon, cites Hong et al. 2025.
2. **¶2**: "We study this through inference-time compute scaling." Hooks into a known thread.
3. **¶3**: The reframe — "treat the prompt as part of the environment, recursively call M over snippets." Names RLM.
4. **¶4**: Concrete description: REPL, sub-RLM, code execution.
5. **¶5**: Contributions — orders-of-magnitude scaling, fine-tuning works, recursion as a scaling axis.

**Move to copy:** if your contribution is a *reframe* of an existing problem, spend most of the intro on the reframe itself, not on motivation. Readers don't need 3 paragraphs telling them long context is hard.

## The "Algorithm 1 vs. Algorithm 2" rhetorical move
The paper does something unusual: it presents *two* algorithms in the methods section — the proposed one (Alg. 1) and a "deceptively similar" anti-pattern (Alg. 2) — to highlight three specific design choices that distinguish them.

This is a **brilliant rhetorical device** for a paper without theoretical results. It does the work that a theorem would do — establishing what the contribution *is* by making explicit what it is *not*. Without Algorithm 2, RLM looks like "CodeAct with sub-calls"; with Algorithm 2, the three design choices snap into focus.

**Move to copy:** for any methods paper where the contribution is a *design pattern*, write down the *closest plausible alternative* explicitly and contrast it. This is the closest non-theoretical analogue to a theorem.

## Headline numbers — how they're deployed
RLM has *multiple* headlines (unlike Ferber's single contrast or RecursiveMAS's triplet):
- **Scale**: "two orders of magnitude beyond model context windows"
- **Quality**: "+28.3% average improvement" (RLM-Qwen3-8B vs. base)
- **Cost**: "comparable cost"
- **Specific**: "GPT-5 0.1% F1 → RLM(GPT-5) 58% F1 on OOLONG-Pairs"

Notably, they **don't unify these into a single number**. The trade-offs are different in flavor (scale ≠ quality ≠ cost), so trying to unify would force false comparison. Instead, they pair each claim with a specific axis: scale-claims cite token counts, quality-claims cite F1/accuracy, cost-claims cite Fig. 3.

**Move to copy:** if your contribution improves multiple incommensurable axes (e.g., latency + accuracy + memory), don't average them — quote them separately and pair each with the right plot.

## Figure pattern (visual narrative)
**Empirical landscape (Fig. 1) → mechanism (Algorithms 1 & 2 inline) → cost variance (Fig. 3) → trajectory examples (Fig. 4 a/b/c) → ablations in appendix.**

Compare:
- **Ferber**: schematic → contrast → walkthrough → numbers → comparison.
- **RecursiveMAS**: scaling landscape → architecture → mechanism → training → efficiency×2 → interpretation → ablation.
- **RLM**: empirical landscape → algorithm boxes → cost variance → behavioral examples.

The RLM paper is the *least visually dense* of the three. It has one big take-home figure (Fig. 1: GPT-5 vs RLM(GPT-5) across 3 tasks × 8 lengths), and the rest of the figures are supporting detail. This works because the algorithm itself is simple — a complex schematic would be misleading.

**Lesson:** match figure complexity to method complexity. A simple method should have a simple Fig. 1.

## Rhetorical moves to copy
1. **"Algorithm 2" as foil.** Write down the closest plausible alternative explicitly. Contrast crystallizes contribution.
2. **Numbered observations in §4.** Six "Observation N: <claim>. <evidence>." paragraphs. Each is independently citable. Reviewers can attack each one in isolation rather than re-reading the whole results section.
3. **Cost analysis as quartile plot.** Fig. 3 plots 25th/50th/75th/95th percentile cost. *This is the right way to report cost when the distribution has a heavy tail* — means hide the tail, quartiles expose it.
4. **Honest about regime: "RLM loses on small inputs."** Buried in §4 Obs. 3 footnote, but the paper admits the crossover. Adds credibility.
5. **The fine-tuning result is a *postscript*, not the main result.** They could have made `RLM-Qwen3-8B` the headline. Instead they front-load the inference-only paradigm and treat fine-tuning as Observation 6. This is strategic: it argues "the paradigm itself works", and *also* "training amplifies it."
6. **Examples of emergent trajectories (§4.1).** Three named patterns (chunking, filter-by-prior, stitching), each with a figure subpanel. This grounds the abstract framework in concrete model behavior.
7. **System prompt in the appendix, verbatim.** Anyone can lift Appendix C and use it. The paper is reproducible without further explanation.
8. **Trajectory visualizer in the released repo.** A `.jsonl` log + a Next.js viewer. *This is rare in academic releases.* Sets a high bar for tooling.
9. **Categorize tasks by complexity scaling.** S-NIAH (constant), OOLONG (linear), OOLONG-Pairs (quadratic), CodeQA (multi-file). Forces the reader to think about *which* tasks each method should excel at, rather than treating "long context" as one thing.
10. **Constant-size metadata as the linchpin invariant.** They emphasize that *only* metadata of `P` and `stdout` ever enters `M`'s context. This invariant is what gives the unboundedness guarantee. *Naming the invariant* is more powerful than just describing the algorithm.

## Things they did that I would NOT copy
- **No theoretical analysis.** A complexity bound on cost-per-token, or a guarantee on convergence given decomposable tasks, would have raised the rigor floor without much extra work. The paper leaves this on the table.
- **All sub-LM calls are sequential.** They acknowledge this is an implementation choice, but their *runtime* numbers (Fig. 7, 8 in Appendix F) are misleading without async. A version with async would show different cost-vs-time trade-offs.
- **Max recursion depth fixed to 1.** Restricting the experiments to depth=1 makes the contribution feel more like "agents-with-tools" than "recursion." A single ablation at depth=2 (RLMs calling RLMs) would have meaningfully extended the claim.
- **Cost comparison across providers.** GPT-5 OpenAI prices vs. Qwen3-Coder Fireworks prices isn't apples-to-apples. A normalized "cost per accuracy point" or per-token comparison would be cleaner.
- **No human evaluation.** All metrics are exact-match / F1 / multi-choice. For tasks like LongBench CodeQA, single-correct-answer is brittle.
- **Single-base-model fine-tuning study.** The "+28.3% generalizes" claim rests on Qwen3-8B alone. Replicating with Llama-3-8B / Mistral-7B / Phi-4 would massively strengthen the transfer claim.

## If I were to write a paper like this on a different topic, the template is:
1. **Pick a problem where everyone agrees the bottleneck is the LM's context window** (or some other "obvious" architectural limit).
2. **Find the single design move that *side-steps the bottleneck entirely*** — not "expand the window 10×" but "make the window irrelevant." Here it's "prompt as variable."
3. **Write Algorithm 1 (your method) and Algorithm 2 (the closest plausible alternative).** Highlight three specific design choices that distinguish them. This is your "contribution" without a theorem.
4. **Pick benchmarks of *varying complexity scaling*** (constant / linear / quadratic / etc.) so your method's scaling-law claim is testable per task family.
5. **Write the results as numbered observations**, each with one evidence pointer. Reviewers can attack each independently.
6. **Plot cost as a quartile/percentile distribution**, not a mean. Heavy-tailed costs are the norm in agentic systems.
7. **Demonstrate behavior with specific trajectory examples** (figures with actual code snippets or model outputs). Concrete > abstract.
8. **Add a small fine-tuning postscript** showing the framework can be made cheaper / better via SFT on its own trajectories. This implies "this method has training-side compounding," even if you don't push it.
9. **Release a *complete* engineering artifact**: pip-installable, multi-backend, with a visualizer. The repo's polish is part of the argument.
10. **Be honest about the regime where your method *loses***. Adds credibility, doesn't cost much.
