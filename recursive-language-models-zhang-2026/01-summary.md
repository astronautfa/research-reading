# 01 — Summary

## TL;DR (≈150 words)
RLMs reframe the long-context problem: instead of stuffing an arbitrarily long prompt `P` into an LLM `M`'s context window, the *RLM scaffold* puts `P` into a **REPL variable** and gives `M` only metadata (length, prefix, how to access slices). `M` is prompted to write Python code that examines, decomposes, transforms, and *programmatically launches sub-LLM calls* (`llm_query`, `rlm_query`) over slices of `P`. The final answer comes from a `Final` variable in the REPL, not from autoregressive decoding through `M`. This single design — *prompt-as-variable, output-as-variable, symbolic recursion* — lets a vanilla GPT-5 RLM handle inputs **two orders of magnitude beyond its 272K context window** at *cheaper or comparable cost* than the base call. A small fine-tuning experiment (1,000 trajectories, Qwen3-8B) yields **+28.3% average improvement** over the base, even on out-of-domain tasks — suggesting "be a good RLM" is itself a learnable skill.

## One-sentence contribution
*Treating the user prompt as a programmable variable in a REPL — rather than as input tokens — turns near-infinite context handling and unbounded output generation into routine inference-time work for any LLM.*

## Headline numbers
- **2 orders of magnitude** beyond base context window handled (e.g., 6M–11M tokens for GPT-5 with 272K window)
- **+28.3%** average improvement of fine-tuned `RLM-Qwen3-8B` over base Qwen3-8B
- **OOLONG-Pairs F1**: GPT-5 base **<0.1% → RLM(GPT-5) 58.0%**; Qwen3-Coder-480B base **0.1% → 23.1%**
- **OOLONG**: GPT-5 base 44% → 56.5%; Qwen3-Coder 36% → 48%
- **BrowseComp-Plus (1K)**: GPT-5 base 0% (doesn't fit) → RLM 91.3%, beating summarization-agent baseline by **+29%**
- **Cost**: 50th-percentile RLM(GPT-5) is **cheaper than the median base GPT-5 call**, and up to **3× cheaper than the summarization-agent** baseline. *But* tail cost is unbounded — outlier RLM trajectories can be much more expensive.
- **Fine-tuning**: 1,000 filtered Qwen3-Coder-480B trajectories on LongBenchPro → out-of-domain gains on all four held-out benchmarks. Training data is *RLM trajectories*, not task-specific.

## Why this is novel
1. **Prompt as a variable, not as input.** Existing scaffolds (CodeAct, ReAct) all *also load the prompt into the context window* and rely on retrieval/compaction to manage it. RLMs put the prompt in `E` and never let `M` see it directly.
2. **Output as a variable, not as autoregression.** The `Final` variable can be programmatically constructed from many sub-call outputs, so output length is unbounded (like input length).
3. **Symbolic recursion, not just "tools".** `M` can write `for chunk in chunks: results.append(llm_query(...))` — i.e. it can launch `Ω(|P|)` or even `Ω(|P|²)` sub-calls programmatically, not just a fixed handful of explicitly verbalized ones.
4. **Trains as a *general* skill, not a task.** Fine-tuning on RLM trajectories from one domain (LongBenchPro) improves *out-of-domain* RLM behavior — RLM-as-a-skill is transferable.

## Scope of the work
- **Tasks evaluated:** 5 long-context benchmarks of varying complexity scaling — S-NIAH (O(1) needles), BrowseComp-Plus 1K (multi-hop), OOLONG (linear), OOLONG-Pairs (quadratic), LongBench-v2 CodeQA (repo reasoning).
- **Models evaluated:** GPT-5 (root) + GPT-5-mini (sub-calls); Qwen3-Coder-480B-A35B; Qwen3-8B (base + fine-tuned).
- **Recursion depth:** They restrict to `max_depth=1` for experiments — sub-calls are flat LM calls, not nested RLMs. (Repo supports arbitrary depth.)
- **Implementation:** Inference engine in Python; pluggable REPL backends (local/IPython/Docker/Modal/Prime/Daytona/e2b); pluggable LM clients (OpenAI/Anthropic/Gemini/Azure/Portkey); ~3K LOC repo.
- **Out of scope:** No new architecture, no new training method beyond standard SFT, no theoretical guarantees — *this is an inference-engineering paper with a fine-tuning postscript.*

## Verdict — should you read it end-to-end?
**Yes, but selectively.** §1, §2 (the RLM definition + Algorithm 1 vs. 2), and §4 (the six observations) are the load-bearing parts. §3 is benchmark plumbing. §4.1 (emergent patterns) is short and worth reading. Appendix A (fine-tuning recipe), C (system prompt), and E (trajectory examples) are gold for anyone who wants to reproduce or extend. Skip Appendix D (raw OOLONG-Pairs queries).

For someone in your position — interested in extending recursion to medicine — read this **paired** with the RecursiveMAS paper to see the two extremes of the design space:
- **RLM:** inference-only, prompt-level, model-agnostic, closed-API-friendly, no theory.
- **RecursiveMAS:** training-required, latent-level, open-weight-only, theoretical analysis included.
