# 05 — Questions & gaps

## Things I didn't follow on first read
- **What exactly is being passed at the loop closure?** Section 3.2 says the last agent's latent thoughts are passed back to the first agent through "the inner-outer RecursiveLink." Is that *every step* of `H_{A_N}` (i.e., `m` latent vectors) or just the final `h_{t+m}`? The paper is ambiguous, and it materially changes the runtime calculus.
- **The `LATENT_STEPS_SWEEP = (16, 32, 48)` in `run.py:33` doesn't quite match the paper's "saturates around `m=80`" (Fig. 8).** Either the released models were tuned for shorter `m`, or the sweep in the released code is conservative. Worth checking the inference logs.
- **Inner training data composition.** They list four sources (s1K, m1k, OpenCodeReasoning, ARPO-SFT), but how are they mixed during inner-loop training of a *single* sequential-style stack? Per agent? Joint sample? Round-robin? Appendix B.3 might cover this; I should check.
- **Outer-loop CE loss target.** Eq. 6 says `S^(n)(...)`'s output is graded against `y`. Is the *full* answer string graded, or just the boxed answer? For math the boxed answer is unambiguous; for code or open-ended QA, the choice would matter for gradient quality.
- **The "reflector ↔ tool-caller" outer loop in deliberation style.** The reflector calls tools too (per `prompts.py:311-327`). With both agents potentially invoking tools, what stops infinite tool-call cascades? `--max_tool_rounds 5` in `run.py:315` is the cap, but the interaction with recursion rounds is unclear.
- **Does the inner link interfere with KV cache?** Standard LLM inference relies on KV caching across decoded tokens. Latent autoregression replaces decoded tokens with `R_in(h)` — does that invalidate the KV cache, or do they keep the cache and just rewrite the input embedding for the new step? The repo doesn't make this obvious in `modeling.py`; would need to look at `inference_utils/inference_mas.py`.

## Claims that feel under-evidenced
- **Theorem 4.1 ("gradient stability") is asserted but never measured.** They prove it for confident-token-entropy `≤ ε`, then never plot gradient norms during actual training. *What would convince me:* a single panel showing `||∂L/∂R_out||` across recursion depth at, say, epochs 0/5/10 of outer-loop training. Should be cheap to add.
- **"Latent thoughts capture semantically meaningful representations"** (Fig. 7). PCA of input-embedding-projected answers across `r=1, 2, 3` "becomes aligned" with ground truth. PCA is a 2D shadow; nothing prevents the overlap from being coincidental on irrelevant axes. *What would convince me:* k-NN retrieval accuracy of latent → ground-truth-embedding pairs, or token-level cross-entropy decoded *from* the latent thoughts.
- **Mixture-style "+6.2% over the strongest domain specialist"** (§5.3). On *which* benchmark, and does that specialist's domain match? E.g., the math expert (DeepSeek-R1-Distill-Qwen-1.5B) is small; comparing the orchestrated system to a 1.5B math model on AIME is not the strongest baseline. *What would convince me:* comparison vs. a strong same-class single model (Qwen2.5-Math-7B) instead of the within-system specialist.
- **"Generalizes across 4 collaboration patterns."** Each pattern was instantiated and trained from scratch. "Generalize" in ML usually means *transfer* — but here, every pattern got its own training run. The architectural recipe generalizes; the trained system does not. Light framing issue but reviewers would push.
- **"Average improvement of 8.3%"** (Table 3). Heterogeneous benchmark accuracies (30%–88%) averaged un-normalized. A 1% improvement at 88% acc is far harder than a 1% improvement at 30% acc, but they count equally. *What would convince me:* a normalized improvement metric (e.g., relative error reduction) reported alongside.
- **Cost analysis (Table 5) only at scaled-sequential.** The other three styles might have different cost profiles. *What would convince me:* same table for mixture, distillation, deliberation.

## What I'd do differently if it were my paper
- **Plot gradient-norm curves during outer-loop training**, comparing latent vs. text mediation. This is the *direct* empirical version of Theorem 4.1 and would be one of the most compelling figures in the paper.
- **Add an out-of-distribution stress test.** Train on math + science + code, test on a held-out task family (legal QA? medical reasoning beyond MedQA?). Recursive scaling laws should be tested across distributions.
- **Ablate the loop-closure direction.** Always going `A_N → A_1` is a design choice. What about skip connections, partial-loops, learned routing? Is this even necessary, or could one round of `A_1 → A_N` (no closure) get most of the benefit?
- **Probe how much each agent matters per round.** If you ablate the planner's contribution at round 2 (zeroing its latent output before the outer link), how much does accuracy drop? Tells you which agent does the heavy lifting at each depth.
- **Real cost numbers, not estimates.** Table 5's $4.27 / $9.67 are estimated from GPU-hours; actually run it on a measured cluster.
- **Inter-style comparison.** Same problem set, all four styles, head-to-head — does mixture beat sequential on math? Does distillation beat sequential on code? Currently each style is in its own table.
- **Calibration of confidence.** With `n=3` recursion rounds, the system "self-refines." Does later-round confidence track correctness better than earlier? If it does, recursion gives you a calibration signal for free, which would be a big secondary contribution.

## Follow-up papers worth reading (from the references)
- **Zhu et al. 2025, "Scaling latent reasoning via looped language models" (LoopLM):** the closest single-model recursive baseline. Read first.
- **Geiping et al. 2025, "Scaling up test-time compute with latent reasoning":** another latent-recursion paper at the architecture level.
- **Bae et al. 2025, "Mixture-of-recursions: Learning dynamic recursive depths":** dynamic recursion depth (vs. RecursiveMAS's fixed `n`). Worth understanding for adaptive deployment.
- **Jolicoeur-Martineau 2025, "Less is more: Recursive reasoning with tiny networks":** tiny recursive nets — extreme parameter efficiency.
- **Wang et al. 2025a, "Hierarchical reasoning model":** another recursive structure in the same lineage.
- **Yuksekgonul et al. 2025, TextGrad (Nature):** text-as-gradient optimization. The "natural language feedback" alternative to RecursiveMAS's latent-state approach.
- **Zou et al. 2025, "Latent collaboration in multi-agent systems" (arXiv:2511.20639):** likely the precursor / sibling paper from the same group (Jiaru Zou is project lead on both). Should clarify the lineage.
- **Du et al. 2025, "Enabling agents to communicate entirely in latent space":** the closest concurrent work on latent inter-agent communication.
- **Ye et al. 2025a "KVcomm"; Fu et al. 2025 "Cache-to-cache"; Zheng et al. 2025 "Thought communication":** the cluster of "what should agents pass to each other?" papers — read together for taxonomy.
- **Subramaniam et al. 2025, "Multiagent finetuning":** baseline framework for training each agent separately, which RecursiveMAS argues against.
- **Motwani et al. 2024, MALT:** multi-agent training reference, similar critique target.
- **Yang et al. 2024a, LLM-MedQA:** their MedQA evaluation source, useful for the medical-extension file.

## Bigger questions this opens
- **How does this compose with tools?** Deliberation style only has two agents. What if a sequential-style + tool-caller + reflector (5+ agents) loop existed? Does the recursion still close cleanly? Tools are inherently text-mediated (you call an API and get text back), which seems to break the latent-only-communication principle.
- **What's the failure mode of latent communication?** Text has the safety property that humans can read intermediate steps and intervene. RecursiveMAS hides everything until the last round. In high-stakes domains, this is a *regression* in interpretability. Can you decode latent thoughts at intermediate rounds *just for inspection*, without using them as inputs?
- **Does this method work with closed-API LLMs at all?** No — you need raw hidden states. So the gap between "best open-weight system" and "best closed-API system" can grow if frontier capability is closed. RecursiveMAS implicitly bets on open-weight progress.
- **Inner-outer loop training requires backprop through `n` unrolled rounds.** Memory cost grows linearly with `n`. With `n=10+`, can you still train end-to-end, or do you need gradient checkpointing / truncated BPTT?
- **Could RecursiveMAS be extended to *online* learning from production traffic?** The whole framework is offline. Inner-loop trains per agent on (x, y) pairs. If you had production logs with verified outcomes, you could in principle do continual training of just the RecursiveLinks — keeping all agents and their licenses untouched. This would be a deployment story worth writing up.
- **Inter-rater / inter-system reliability:** if I run RecursiveMAS twice with different random seeds on the same problem, how often does it produce the same answer? They report variance over 5 runs in the headline, but per-instance answer stability isn't reported.
- **Is the trained system *interpretable*?** Each RecursiveLink is 13M params. Can we probe what each round's latent thoughts encode? At `r=1` vs. `r=3`, do they correspond to "draft" vs. "refined" semantics, or something less interpretable?

## Verdict
- **Trust level (1–5):** **4** — well-written, rigorous, theoretically grounded. The two issues are (a) Theorem 4.1 is not directly empirically validated and (b) the PCA-based interpretation is weak. Otherwise tight.
- **Generalizability (1–5):** **3.5** — the framework generalizes architecturally; the *trained checkpoints* are per-style and per-domain. Open-weight-only is a real constraint.
- **Personal usefulness (1–5):** **5** — the core idea (small adapter + frozen agents + latent loop) is directly transplantable to my domain interest (medical AI). See `07-medical-extension.md`.
