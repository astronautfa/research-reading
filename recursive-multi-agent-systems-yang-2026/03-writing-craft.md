# 03 — Writing craft

## What kind of paper is this?
A **theory + method + benchmark** paper at the intersection of architecture and systems. It's not a domain-application paper like the Ferber oncology paper; the rhetorical moves are different. The reader they're writing for is an ML researcher who already knows about MAS, recursion, and LLM scaling — so the intro can dispense with broad framing fast.

## Section structure

| Section | Length | Organization |
|---|---|---|
| Abstract | ~190 words | One question framing → one method name → three numerical headlines (8.3% / 1.2–2.4× / 34.6–75.6%) |
| Intro | ~1.5 pages, 3 long paragraphs | Compress: limits of MAS → limits of training MAS → "recast as RLM" reframe → contributions |
| Preliminary §2 | ~1 page | Defines auto-regressive latent generation, RLM recursion, MAS evolution, 4 collaboration patterns — heavy on notation |
| Method §3 | ~2 pages | RecursiveLink design → loop assembly → complexity proposition |
| Learning §4 | ~1.5 pages | Inner-loop loss → outer-loop loss → gradient-stability theorem |
| Empirical §5 | ~3 pages | Scaling table → broader baseline table → cross-pattern table → efficiency analyses |
| In-depth §6 | ~1.5 pages | Ablations on link design, semantic alignment, length, training cost |
| Related + Conclusion | ~1 page | LLM-MAS, recursive scaling literature; concise wrap |
| Appendices | ~16 pages | Proofs, hyperparameters, additional results, prompt templates, case studies, downstream examples |

**Notable:** They put *theoretical justifications* directly inside §3 (Proposition 3.1) and §4 (Theorem 4.1) as "interleaved analyses," instead of a separate Theory section. This is a recent style for ML papers — keeps theory next to the design choice it justifies.

## The "funnel" — how the intro narrows
1. **¶1:** "single LLM falls short for complex tasks" → broad MAS motivation. Names the existing work in two sub-categories: sequential pipelines vs. mixture topologies. *(One paragraph for two sub-areas.)*
2. **¶2:** "MAS establishes a structural foundation, the next question is how to evolve" → narrows from architecture to optimization. Critiques two existing approaches (prompt adaptation cannot improve agents; agent-level training is expensive and serial).
3. **¶3:** "Instead of improving each agent's capabilities… we adopt a higher-level perspective" → states the reframe (MAS = RLM with agent-as-layer), names the system (RecursiveMAS), describes the architecture in a single sentence.

Then four paragraphs of ¶4–¶7 that read more like a structured "Contributions" expansion: Inner-Outer Loop training, theoretical analyses (runtime + gradient stability), empirical breadth (9 benchmarks × 4 patterns), headline numbers.

**Move to copy:** treating the intro as *(problem → critique of existing solutions → reframe → contributions)* in 4 paragraphs instead of 6 is faster for a sophisticated audience. The Ferber paper used 6 paragraphs because it had to introduce a domain (oncology). RecursiveMAS doesn't need to.

## Headline contrast (theirs)
The single number that does the most work: **+8.3% over the strongest baseline at r=3, with 2.4× speedup and 75.6% token reduction.** It appears in:
- Abstract.
- §1 contribution paragraph.
- Fig. 1 caption.
- §5.1 results paragraph.
- §5.2 (broader-baselines) opening line.
- Conclusion.

But notice: unlike Ferber (which had *one* contrast, 30.3% → 87.2%, repeated 4× in identical form), RecursiveMAS has **a triplet** (accuracy + speed + tokens). They never split them — they always quote all three together. That keeps the message coherent: "more accurate AND faster AND cheaper." Splitting any one of those would let a reviewer poke at trade-offs.

**Move to copy:** if your contribution has multiple axes that all improve, *quote them as a triplet*, never solo.

## Figure pattern (the visual narrative)
**Landscape → architecture → mechanism → training → efficiency×2 → interpretation → ablation.**

Compare to Ferber's pattern (*schematic → contrast → walkthrough → numbers → comparison*): both papers have a schematic early. But Ferber pushed the *value contrast* into the second figure. RecursiveMAS pushes the *scaling-law landscape* into the first figure — because their narrative is "this is a new scaling axis" not "this beats a single baseline."

**General lesson:** Fig. 1 should be your one-figure version of the paper. For an application paper → headline contrast. For a methods paper → schematic. For a scaling/architecture paper → scaling landscape.

## Rhetorical moves to copy
1. **Frame the work against an existing scaling axis.** They don't say "we built a new MAS." They say: "recursion is a known scaling axis for *single* models — we extend it to *systems*." Hooks into a thread the reviewer already cares about.
2. **Tiny adapter, frozen backbones.** This is *the* structural elevator pitch: "0.31% trainable parameters." Always quote the parameter ratio prominently when most of the system is frozen — it makes the work feel cheap-to-deploy.
3. **Theory inline, not in an appendix.** Proposition 3.1 is in the architecture section. Theorem 4.1 is in the learning section. Each is short (one paragraph + a remark). Long proofs go to the appendix. This makes the paper feel rigorous without slowing reading.
4. **Numbered Definition, Proposition, Theorem.** They use these labels (`Definition 2.1`, `Proposition 3.1`, `Theorem 4.1`). For a methods paper, this signals "this is theoretically grounded" and gives reviewers something concrete to attack/cite.
5. **Why-Residual-Connection callout box.** They literally have a sub-paragraph titled "Why Residual Connection?" justifying a design choice that would otherwise be a one-liner. *Foreground the smallest, smartest design choices* — they're easy to overlook but reviewers love them.
6. **Cross-style ablation (Table 4 + Fig. 1 bottom).** They generalize from one style to four. This pre-empts the "your method only works in your specific setup" reviewer concern.
7. **Per-domain table layout.** Table 2 lays out (Math500 | AIME25 | AIME26 | GPQA-D | MedQA | Code-Light | Code-Scaled) × (acc | time | tokens) × (RecursiveMAS vs. baseline) × (r=1, 2, 3). Densely informative, but readable because the structure is consistent.
8. **Cost analysis as a table.** Table 5 gives a (GPU mem, trainable params, $ cost, accuracy) summary. *Including dollar figures is unusual in ML papers and adds credibility about deployability.*
9. **Saturation ablation.** Fig. 8 shows where the latent length stops helping — saying "and we found the optimum is around 80" makes the reader trust that the rest of the paper isn't cherry-picked at a sweet spot.
10. **Naming things.** "RecursiveMAS, RecursiveLink, inner-outer loop, latent thoughts" — every concept has a short, memorable name. Increases citation surface and makes the paper easier to talk about.

## Things they did that I would NOT copy
- **Theorem 4.1 as the only piece of theory not directly verified empirically.** A gradient-norm plot during training (one panel of Fig. 5 or Fig. 7) would have closed the gap between the theorem and the runs. As written, the theorem is "trust the proof."
- **The PCA visualization of semantic distribution (Fig. 7) is suggestive at best.** PCA on input-embedding-projected answers is a weak alignment proxy. A sharper analysis would be retrieval @ k or token-level cross-entropy of decoded outputs against ground truth.
- **No ablation on outer-link capacity.** The cross-model adapter has hidden dim `2 × out_dim`. Is that load-bearing? Smaller would be cheaper; bigger could matter for very heterogeneous agent pairs. They don't probe.
- **No qualitative failure modes.** Across 9 benchmarks and 4 styles, the paper rarely shows what *goes wrong*. Appendix F has case studies but they cherry-pick successful corrections. A paper this strong on quantitative analysis can afford to also be honest about residual failures.
- **"Average improvement of 8.3%" framing.** Averaging across heterogeneous benchmarks (where AIME is 30% accuracy and MATH500 is 88%) is statistically suspect. A reviewer who cares would re-do this normalized-per-benchmark.
- **Single-precision improvements without CIs.** "+0.6%" between 87.4 and 88.0 on MedQA — without a confidence interval — would not survive in a more rigorous statistics review.

## If I were to write a paper like this on a different topic, the template is:
1. **Pick a scaling axis already known to work for one object** (e.g., depth in a single model, examples in a single task, agents in a single team).
2. **Extend it to a new object** (e.g., the system, the population, the ensemble) where the same axis hasn't been tried.
3. **Find the smallest possible trainable bridge** between the units (here: the RecursiveLink). 1–10M parameters is the sweet spot for "efficient" without being trivial.
4. **Freeze everything else.** This is your "0.X% trainable" headline.
5. **Build one architectural diagram** (Fig. 2 here) and one training-pipeline diagram (Fig. 4 here). They are not the same figure.
6. **Add two short theoretical results inline:** one cost (complexity, memory, samples) and one stability (gradients, variance, generalization). One-paragraph proofs in main text, full proofs in appendix.
7. **Pick 4 instantiations of your method** to show generalization. Not 1, not 10. Four is the magic number — enough to argue breadth, few enough to fit in a page each.
8. **Pick benchmarks across at least 3 task families** to head off "your method only works on math" concerns.
9. **Build a (settings × metrics × comparison) dense table** as your main result table. Use bold + arrows + improvement deltas to guide the eye. Don't make the reviewer extract numbers.
10. **Always include a cost / efficiency table.** GPU memory, trainable params, dollars, time. This is the boring part most papers skip and it's exactly the part deployers care about.
11. **Saturation / sensitivity ablation as the last figure.** Shows the parameter regime is well-chosen, not cherry-picked.
12. **Code + checkpoints + minimal-runnable command.** The README of `RecursiveMAS/RecursiveMAS` literally has `python run.py --style sequential_light --dataset math500 ...` — anyone can sanity-check the headline.
