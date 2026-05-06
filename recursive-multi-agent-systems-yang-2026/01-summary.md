# 01 — Summary

## TL;DR (≤150 words)
Multi-agent systems (MAS) usually wire LLM agents together by passing **decoded text** between them and either fine-tune each agent separately or prompt-tune them as a black box. RecursiveMAS instead treats the whole system as a single **recursive computation in latent space**: each agent emits last-layer hidden states ("latent thoughts") that flow through a tiny two-layer residual adapter ("RecursiveLink") into the next agent, looping back from the last to the first for `n` recursion rounds before any text is finally decoded. Only the RecursiveLink is trained — backbones stay frozen. Across 9 benchmarks (math, science, medicine, search, code) and 4 collaboration topologies (sequential, mixture, distillation, deliberation), this delivers +8.3% accuracy over the strongest baseline, 1.2×–2.4× end-to-end speedup, and 34.6%–75.6% token reduction.

## One-sentence contribution
Frame an LLM multi-agent system as a recursive language model whose "layers" are heterogeneous LLM agents linked by lightweight latent-space adapters, and co-optimize the whole system through inner-loop and outer-loop training over recursion rounds.

## Headline numbers
- **+8.3%** average accuracy over the strongest baseline at recursion round `r=3`.
- **1.2× → 1.9× → 2.4×** end-to-end inference speedup at `r=1, 2, 3`.
- **34.6% → 65.5% → 75.6%** token-usage reduction over Recursive-TextMAS as recursion deepens.
- **0.31% trainable parameters** (13.12M) — vs. 100% (4.21B) for full SFT — at $4.27 estimated training cost vs. $9.67 for SFT.
- **1.5× speed advantage** over the expert in distillation style; **+8.0% absolute** over the standalone learner.
- Tested across **9 benchmarks**: MATH500, AIME2025, AIME2026, GPQA-Diamond, MedQA, MBPP+, LiveCodeBench-v6, HotpotQA, Bamboogle.

## Novelty
- First paper to extend the **recursive / looped-LLM** scaling axis from a single model to a **multi-agent system**.
- Latent-space inter-agent transfer (the outer RecursiveLink) — agents with different hidden dims (Qwen 1.7B → Llama 3.2-1B → Qwen2.5-Math-1.5B) talk via a single bridging linear projection, no text in between.
- Co-training method (inner-outer loop) backpropagates through the entire recursion graph while keeping all backbones frozen.
- Theoretical contributions: complexity analysis (replaces `m·|V|·d_h` decoding cost with `m·d_h²`) and a gradient-stability theorem showing why text-mediated SFT collapses gradients during recursion while latent-mediated does not.

## Scope / not-scope
- **In:** sequential, mixture-of-experts, expert-learner distillation, and tool-using deliberation MAS topologies; reasoning-style benchmarks; off-the-shelf 1B–9B LLMs.
- **Out:** open-ended dialog, multi-turn human-in-the-loop, vision/multimodal inputs, agents with persistent memory beyond the latent loop, online learning.

## "Should I read this?" verdict
**Yes — read end to end** if you build agentic systems and care about (a) efficiency, (b) trainability, or (c) the architectural question of *what* should flow between agents. The framework is general enough to copy into a new domain (this is the angle for the medical extension in `07-medical-extension.md`). The proofs in Appendix A are short and worth scanning.
