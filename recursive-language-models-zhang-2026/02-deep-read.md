# 02 — Deep read

## The problem they're attacking
Frontier LLMs have finite context windows, *and* exhibit "context rot" (Hong et al. 2025) — quality degrades **before** the hard limit is reached, and degrades *faster* on more complex tasks. So the practical ceiling is task-dependent and well below the advertised limit. Existing inference-time scaffolds for long context fall into three buckets:

| Strategy | Mechanism | Ceiling |
|---|---|---|
| Lossy compaction (summarization, truncation) | Throw away parts of the context | Loses fine detail |
| Retrieval (BM25, embeddings) | Pull in relevant chunks | Doesn't help on tasks that need *every* chunk |
| Memory hierarchies (MemWalker, MemGPT) | Tree/graph over context | Engineering complexity grows with task |

**The common bug across all of these:** the user prompt eventually goes *into* the LM's context window, even if compressed. Once it's in there, you inherit the LM's window limits.

**RLM's reframe:** what if the prompt *never enters* the LM's context window, but lives outside it as a programmable object?

## The mechanism
### Algorithm 1 — what an RLM is
Given a prompt `P` and base LM `M` with max context `K`:

```
state ← InitREPL(prompt = P)              # P lives as the variable `context`
state ← AddFunction(state, sub_RLM_M)     # llm_query / rlm_query injected
hist ← [Metadata(state)]                  # only length, prefix, type — constant size

loop:
    code  ← LLM_M(hist)                   # M emits a ```repl block
    state, stdout ← REPL(state, code)     # execute it
    hist ← hist ‖ code ‖ Metadata(stdout) # append code + truncated stdout

    if state[Final] is set:
        return state[Final]
```

`M` only ever sees: (a) the system prompt teaching it to act as an RLM, (b) constant-size metadata about `P`, (c) the code it has emitted so far, and (d) constant-size metadata about prior stdout.

Concretely, here's how this maps to the codebase:
- `_repos/rlm/rlm/core/rlm.py:42` — `class RLM` is the orchestrator.
- `_repos/rlm/rlm/core/rlm.py:276` — `completion()` is Algorithm 1: it spawns the environment, builds the system prompt + metadata, and loops calling `_completion_turn` (line 590) until either `Final` is set or `max_iterations` is reached.
- `_repos/rlm/rlm/utils/prompts.py:7` — `RLM_SYSTEM_PROMPT` is the prompt that *teaches* an off-the-shelf LLM (no fine-tuning required) to behave like the root LM in Algorithm 1. **This is the linchpin** — without this prompt, GPT-5 has no idea what an RLM is.
- `_repos/rlm/rlm/environments/local_repl.py:122` — `class LocalREPL` is the default `E`. It exec's code in a controlled namespace with `context`, `llm_query`, `llm_query_batched`, `rlm_query`, `rlm_query_batched`, `SHOW_VARS`, and `FINAL` / `FINAL_VAR` injected.
- `_repos/rlm/rlm/core/rlm.py:650` — `_subcall()` handles `rlm_query`: spawns a *child* RLM with `depth+1`, its own LocalREPL, its own LM client. When `next_depth >= max_depth`, it falls back to a plain LM call (line 678). Currently the paper sets `max_depth=1` so sub-calls are LM-flat.

### Algorithm 2 — the "deceptively similar" anti-pattern
The paper explicitly contrasts RLM with a "standard agent scaffold" that has three flaws:
1. **Flaw #1**: starts with `hist = [Metadata(actions), P]` — i.e. the prompt *is* in the LM's context. Inherits all window limits.
2. **Flaw #2**: returns via a `Finish` action, which is autoregressive. Output length bounded by `K`.
3. **Flaw #3**: code execution and sub-LLM calls are *separate* primitives that the LM picks between, not *composable* — the LM can't write a `for` loop that calls a sub-LLM per chunk.

**This contrast is the rhetorical core of the paper.** Without Algorithm 2 as a foil, Algorithm 1 looks like "a CodeAct agent with extra steps." With the contrast, the three design choices feel essential.

## The three design choices, restated in your own words
| Choice | Without it | With it |
|---|---|---|
| **Symbolic handle to prompt** | Prompt fights for tokens with reasoning + tool outputs | Prompt is `context` variable; LM reasons in code over slices |
| **Output as a variable** | Output length capped by model context window | Output built up in REPL and returned via `FINAL_VAR` (unbounded) |
| **Symbolic (programmatic) recursion** | LM can call sub-LLMs only as discrete actions, in fixed-size loops | LM writes `for chunk in chunks: out.append(llm_query(chunk))` — `Ω(\|P\|)` or `Ω(\|P\|²)` calls per RLM iteration |

## What the LM actually sees and does (concrete example)
From `_repos/rlm/rlm/utils/prompts.py:60-79` — the system prompt literally teaches the LM this pattern by example:

```python
chunk_size = len(context) // 10
chunks = [...]                                       # split the prompt
prompts = [f"answer ... context:\n{chunk}" for chunk in chunks]
answers = llm_query_batched(prompts)                 # 10 parallel sub-LM calls
final_answer = llm_query(f"aggregate: {answers}")    # one final aggregation call
```

When the input is ~1M chars, this strategy fans out into 10 sub-calls of 100K each, then aggregates — all without `M` ever seeing the full prompt.

## The fine-tuning experiment (Appendix A, summarized in §4 Obs. 6)
- **Data**: 1,000 filtered RLM trajectories from `RLM(Qwen3-Coder-480B-A35B)` on LongBenchPro tasks.
- **Filtering**: keep trajectories where the final answer is correct; remove malformed ones.
- **Model**: SFT on Qwen3-8B.
- **Result**: `RLM-Qwen3-8B` outperforms `RLM(Qwen3-8B)` (i.e., base prompted Qwen3-8B in RLM scaffold) by **+28.3% on average** across all four held-out tasks (CodeQA / BrowseComp+ / OOLONG / OOLONG-Pairs), with **lower inference cost** because the fine-tuned model makes fewer mistakes per iteration.
- **Key insight (Appendix A)**: the bottleneck is the *root* model's ability to drive the REPL and decide when to recurse, *not* the sub-call model's reasoning quality. Sub-calls can stay as the same general-purpose Qwen3-8B; only the root learns the meta-skill.

## Empirical findings, condensed
The paper structures §4 as six numbered observations. They roughly map to:

| Obs. | Claim | Evidence |
|---|---|---|
| 1 | RLMs scale to 10M+ tokens, beating base + scaffold baselines | Table 1, Fig. 1 |
| 2 | REPL alone (no sub-calls) handles long inputs; sub-calls are critical for *information-dense* inputs | Table 1's "RLM (no sub-calls)" rows; +10–59% gap |
| 3 | Base LM degrades faster on complex tasks; RLM degrades slowly | Fig. 1 (S-NIAH/OOLONG/OOLONG-Pairs at 8K–1M) |
| 4 | RLM cost ≈ base LM cost (median), but high variance | Fig. 3 (quartile cost plot) |
| 5 | Model-agnostic, but model-dependent behavior | RLM(GPT-5) ≫ RLM(Qwen3-Coder) on BrowseComp+ |
| 6 | RLM skill transfers across domains via SFT | RLM-Qwen3-8B trained on LongBenchPro, evaluated on 4 unrelated tasks |

**One hidden result that deserves more attention:** in the *small-input* regime, the base LM *outperforms* the RLM (§4 Obs. 3 footnote). RLMs have a fixed overhead (system prompt + REPL setup + at least one iteration), so for short prompts they're slower and less accurate. The paper is honest about this but doesn't quantify the crossover point.

## §4.1 emergent trajectory patterns (interesting!)
The authors describe three patterns observed in trajectories *without* fine-tuning:

1. **Chunking + recursive sub-call.** RLM splits `context` into newline-delimited chunks and runs `llm_query_batched` over them (Fig. 4b).
2. **Filter-by-prior.** RLM uses regex code to narrow the search space based on the model's *prior* about what's relevant (e.g., grep for "festival" or "La Union" before launching sub-calls; Fig. 4a). This is the part that makes RLM cost stay bounded — the LM uses cheap code to skip 99% of the haystack before paying for any sub-call tokens.
3. **Long-output via stitching.** For tasks where the *output* is also long (OOLONG-Pairs), the RLM accumulates sub-call outputs into a buffer variable, then does a final `FINAL_VAR(buffer)` (Fig. 4c). Output length is now bounded by REPL memory, not by model context.

## Trade-offs the paper is honest about
- **Tail cost is unbounded.** Median is fine, but the 95th-percentile RLM trajectory can be 5–10× more expensive than a base call. They show this clearly in Fig. 3.
- **No async / no pipelining.** All sub-LM calls in the released code are sequential — they note this is an implementation choice and runtime numbers are misleading without async (§Limitations).
- **Recursion depth restricted to 1.** Sub-calls are LM-flat in all reported experiments. The framework supports arbitrary depth (`_repos/rlm/rlm/core/rlm.py:56-57`, `max_depth` param), but they didn't push on this.
- **Crossover regime: small inputs hurt.** RLM is strictly more expressive than LM, but in practice has worse short-input performance due to scaffold overhead.

## What's actually in the released code (vs. what's in the paper)
The repo is more complete than the paper suggests:
- **Compaction** of the root model's history at a configurable threshold (`compaction=True`, `compaction_threshold_pct=0.85`) — the root LM never blows its own window.
- **Persistent environments** for multi-turn conversation reuse (`persistent=True`).
- **Multiple sandbox backends** for production isolation: Docker / Modal / Prime / Daytona / e2b. The paper only describes the local Python `exec` backend.
- **Budget / token / timeout / error-count tracking** with structured exceptions (`BudgetExceededError`, etc.).
- **Live tree-display callbacks** for visualizing nested sub-calls.
- **A standalone visualizer** (`visualizer/` is a Next.js + shadcn/ui app that consumes JSONL trajectories).

The repo is engineering-rich; the paper is methodology-focused. **For implementation work, read the repo first, paper second.**

## Strength-of-evidence audit (claim → supporting evidence)
| Claim | Strength | Notes |
|---|---|---|
| RLMs handle 10M+ tokens | **Strong** | BrowseComp-Plus has 6M–11M token inputs; RLM(GPT-5) gets 91.3%, base gets 0% (doesn't fit) |
| RLMs beat baselines on long-context | **Strong** | Table 1 across 5 tasks × 3 models, with cost. Cleanly tabulated. |
| Cost comparable to base | **Medium** | True at median (Fig. 3), but tail is unbounded. The honest framing — "comparable median, wide variance" — is what the paper actually says. |
| RLMs degrade slower on complex tasks | **Medium-Strong** | Fig. 1 is convincing for the three OOLONG-family tasks; less clear how this generalizes to other complexity classes. |
| Fine-tuning generalizes across domains | **Medium** | n=4 held-out tasks, single base model, single training corpus. The +28.3% average is impressive, but generalization claims would benefit from multi-seed / multi-base-model. |
| REPL alone (no sub-calls) is sufficient for long context | **Medium** | Some tasks RLM-no-subcalls > RLM (CodeQA Qwen3-Coder 66 vs 56). The story is more nuanced than the paper's framing — *sometimes more orchestration hurts.* |
| Sub-calls are critical for info-dense | **Strong** | OOLONG-Pairs F1: 17.3 → 23.1 with sub-calls (Qwen3-Coder); 43.9 → 58.0 (GPT-5). |

## Limitations the paper acknowledges
- Synchronous-only sub-calls in their implementation.
- Max recursion depth = 1 in experiments.
- No theoretical guarantees on convergence or accuracy.
- Tail cost can be very high.

## Limitations *I* would add
- **The system prompt is a third research object.** The whole framework is sensitive to whether `RLM_SYSTEM_PROMPT` is well-crafted. The paper treats this as fixed (Appendix C) but doesn't ablate it. Different system prompts could produce wildly different behavior.
- **No human evaluation.** All metrics are exact-match / F1 / multi-choice. For open-ended long-output tasks (which is much of medicine), these don't capture quality.
- **No safety analysis of `exec`.** The default LocalREPL runs LM-generated code in the host process. The repo *does* support sandboxing (Docker/Modal/etc.), but the paper doesn't discuss prompt-injection attacks where adversarial context content tries to escape the REPL.
- **No analysis of RLM-vs-RLM behavior at depth>1.** The paper restricts itself to depth=1; the recursive flavor of the framework is unevaluated. The repo supports it but with very different cost dynamics.
- **No comparison to retrieval-augmented LMs at very long context.** They compare against CodeAct+BM25 (a *retrieval agent*), but not against pure RAG (vector index over chunks + base model). Some readers will want that baseline.
- **Cost comparison across providers is awkward.** GPT-5 costs are computed at OpenAI rates; Qwen3-Coder costs at Fireworks rates. Apples-to-oranges; the *cost-per-quality* curve depends on the provider you choose.

## What I would need to reproduce
- API keys for at least one of: OpenAI, Anthropic, Fireworks (for Qwen3-Coder).
- The pip install (`pip install rlms`), the system prompt (`Appendix C` or `_repos/rlm/rlm/utils/prompts.py:7`), one of the example scripts (`_repos/rlm/examples/quickstart.py` for a 50K-line NIAH demo).
- For fine-tuning: 1,000 trajectories from `RLM(Qwen3-Coder-480B-A35B)` on LongBenchPro + standard Qwen SFT recipe. Compute: not specified in the paper text I read, but small (single-node, 8B model, 1K samples — likely a few hundred GPU-hours).
- The benchmarks: S-NIAH (RULER), BrowseComp-Plus (Chen et al. 2025), OOLONG (Bertsch et al. 2025), OOLONG-Pairs (their construction, in Appendix D), LongBench-v2 CodeQA (Bai et al. 2025).
