# 04 — Glossary & concepts

## Core paper terms
- **Recursive Language Model (RLM):** an inference-time scaffold around a base LM `M`. Treats the prompt `P` as part of an external environment `E`, not as input tokens. `M` interacts with `E` via code, can launch sub-LM calls, and returns the answer via a `Final` variable.
- **Base LM `M`:** the underlying model with a fixed max context size `K`. Could be GPT-5, Qwen3-Coder-480B, Qwen3-8B (in this paper).
- **Root LM:** the top-level instance of `M` driving the RLM loop. In their experiments, the root is the *strongest* model (e.g., GPT-5 root with GPT-5-mini sub-calls).
- **Sub-LM call:** a single LM completion launched from inside the REPL via `llm_query(prompt, model=None)`. No iteration, no REPL — fast and lightweight.
- **Sub-RLM call (`rlm_query`):** a *recursive* call that spawns a child RLM with its own REPL and iteration budget. In this paper, restricted to `max_depth=1` (so sub-calls degrade to plain LM calls).
- **REPL environment `E`:** a Python interpreter (default: in-process `exec`; optional: IPython/Docker/Modal/Prime/Daytona/e2b) where `P` lives as `context` and where injected functions enable sub-calls.
- **`context` variable:** the user prompt, *as a string in the REPL*. The LM never sees its full content directly — only metadata about it (length, prefix, type).
- **`Final` / `FINAL_VAR(name)`:** how the RLM signals it's done. Set the `Final` REPL variable, or call `FINAL_VAR(some_var)` to return an existing REPL variable. The RLM loop terminates and the value is returned to the caller.
- **Symbolic handle / symbolic recursion:** the property that the LM can reference `P` as a variable and write *programs* (loops, conditionals) that operate on it — including launching sub-LM calls programmatically rather than through pre-defined actions.
- **Iteration / RLM loop:** one cycle of `(M emits code → REPL executes → metadata of stdout fed back)`. Capped by `max_iterations` (default 30 in repo).
- **Constant-size metadata:** the only thing `M` ever sees about `P` or `stdout`. Includes length, type, short prefix. *This invariant is what gives the unboundedness property.*

## Concepts from the paper's framing
- **Effective context window:** the prompt length at which a model's quality starts to *degrade* on a specific task — typically much shorter than the *advertised* max context. Task-dependent.
- **Context rot (Hong et al. 2025):** the empirical phenomenon that quality drops smoothly with prompt length, *before* hitting the hard context limit.
- **Complexity scaling of a task** with respect to prompt length: how the *amount of work needed* grows with `|P|`.
  - `O(1)`: needle-in-haystack — answer is one fact regardless of prompt length.
  - `O(|P|)`: linear — every chunk contributes (e.g. OOLONG: classify each line).
  - `O(|P|²)`: quadratic — every *pair* of chunks contributes (OOLONG-Pairs).
- **Information-dense task:** a task where most or all of `P` matters for the answer. RLMs help most here, because retrieval/summarization can't shortcut.

## Tasks / benchmarks used
- **S-NIAH (RULER, Hsieh et al. 2024):** single needle in haystack. Constant-complexity. Modern frontier models solve it at 1M+ tokens.
- **BrowseComp-Plus (1K, Chen et al. 2025):** multi-hop QA over 1000 docs (6M–11M tokens). Gold + evidence + hard-negative docs guaranteed.
- **OOLONG (Bertsch et al. 2025), `trec_coarse` split:** 50 tasks over a labeled question dataset. Each task requires using *nearly all* entries → linear complexity.
- **OOLONG-Pairs:** their construction. 20 new queries that require *aggregating pairs* of chunks → quadratic complexity.
- **LongBench-v2 CodeQA (Bai et al. 2025):** multi-choice code repository understanding (23K–4.2M tokens).
- **LongBenchPro (Chen et al. 2026):** the *training* corpus for `RLM-Qwen3-8B` fine-tuning. Held out from evaluation.

## Methods / scaffolds compared against
- **Base LM**: vanilla `model.completion(P)` call with no scaffold. Fails when `|P| > K`.
- **CodeAct (Wang et al. 2024):** ReAct-style agent that executes code. Loads `P` into the LM's context (Algorithm 2 antipattern).
- **CodeAct + BM25:** above, plus a BM25 retriever that the agent can query for relevant chunks.
- **CodeAct + sub-calls:** ablation that adds an LM-call action but keeps `P` in context.
- **Summary agent (Sun et al. 2025; Wu et al. 2025; Yu et al. 2025):** iteratively accumulates and summarizes context as it grows. *Lossy* — fine details get summarized away.
- **MemWalker (Chen et al. 2023):** tree-of-summaries data structure over the input.
- **MemGPT / Letta (Packer et al. 2024):** explicit memory hierarchy for long-running agents.

## Models / providers
- **GPT-5** (medium reasoning, default sampling). 272K context window. OpenAI.
- **GPT-5-mini, GPT-5-nano:** smaller siblings used as sub-call models / for compaction.
- **Qwen3-Coder-480B-A35B (Yang et al. 2025):** open-weight code model used as both base LM and sub-call model in their RLM(Qwen3-Coder) runs. Cost computed at Fireworks rates.
- **Qwen3-8B:** base for the `RLM-Qwen3-8B` fine-tuning experiment. Underperforms as a vanilla base LM, but excels after SFT on RLM trajectories.
- **`RLM-Qwen3-8B`:** their fine-tuned model, +28.3% over base on average.

## Engineering primitives in the released code
- **`llm_query(prompt, model=None)`:** one-shot LM call from inside the REPL. ~500K char context capacity per the system prompt (`prompts.py:12`).
- **`llm_query_batched(prompts, model=None)`:** parallel one-shot LM calls. Used for fan-out chunking strategies.
- **`rlm_query(prompt, model=None)`:** recursive RLM call. Spawns child with its own REPL.
- **`rlm_query_batched(prompts, model=None)`:** parallel recursive RLM calls. Concurrency capped by `max_concurrent_subcalls` (default 4).
- **`SHOW_VARS()`:** introspection helper, returns all REPL variables. Useful before `FINAL_VAR(name)`.
- **`FINAL(answer)` / `FINAL_VAR(name)`:** termination signals for the RLM loop.
- **REPL environments**: `local`, `ipython`, `docker`, `modal`, `prime`, `daytona`, `e2b`. Local `exec` is fastest but unsafe; sandboxed backends are slower but production-safe.
- **Compaction**: `compaction=True` summarizes the *root* model's history at threshold `compaction_threshold_pct` (default 0.85) of context limit. This is a meta-compaction layer *on top of* the RLM scaffold itself.
- **Persistent environments**: `persistent=True` reuses a LocalREPL/IPythonREPL across calls — for multi-turn conversations.

## Acronyms
- **RLM** Recursive Language Model
- **LM** Language Model (base, no scaffold)
- **REPL** Read-Eval-Print Loop
- **NIAH** Needle In A Haystack
- **OOLONG** the long-reasoning benchmark from Bertsch et al. 2025
- **BM25** Okapi BM25 retrieval (Robertson & Zaragoza 2009)
- **SFT** Supervised Fine-Tuning
- **CodeAct** the agent baseline (Wang et al. 2024)
- **ReAct** Reason-and-Act loop (Yao et al. 2023)
- **MoE / A35B** Mixture-of-Experts / "active 35B parameters"

## Concepts to study separately (deferred)
- **Context rot literature** (Hong et al. 2025; Goldman et al. 2025) — the empirical foundation of "effective context ≪ max context".
- **MemGPT / Letta architecture** (Packer et al. 2024) — explicit memory hierarchies vs. implicit-via-RLM.
- **Looped LM / Mixture-of-Recursions** (overlap with the RecursiveMAS paper's references) — recursion at the *architecture* level, vs. RLM's scaffold-level recursion.
- **STaR / Quiet-STaR (Zelikman et al. 2022, 2024)** — bootstrapping reasoning trajectories via self-generated training data. The fine-tuning recipe in Appendix A is conceptually similar.
- **Async LLM serving stacks (vLLM, SGLang)** — the paper hand-waves async; understanding the production substrate matters for real cost numbers.
- **REPL sandboxing (Modal, Daytona, e2b, Prime Sandboxes)** — engineering trade-offs of cloud-isolated code execution. The paper supports them but doesn't compare.
- **Anthropic's "agentic skills" pattern (Anthropic 2025)** — close conceptual cousin (LM writes code that orchestrates LM calls). Worth comparing rhetorically.

## Mental models I'm taking from this paper
- **"Prompt as a programmable variable, not as input."** Generalizes: any time a tool gets too big to fit in working memory, *make it inspectable but not pre-loaded*. (Cf. how IDEs treat large files vs. how grep treats them.)
- **"Constant-size metadata is the unboundedness invariant."** If `M` only ever sees `O(1)` info per loop iteration, then the only bound on what RLM can do is `max_iterations × per-iter-work`. *Bounding the wrong thing is what blows up the others.*
- **"Symbolic recursion ≫ verbalized recursion."** When the LM can write `for x in xs: f(x)`, it can trigger linearly many model calls without verbalizing each one. Verbalizing each one is what limits ReAct/CodeAct.
- **"Output-as-variable removes another implicit cap."** Most agent frameworks let you read unbounded input but cap output at the model's window. RLM caps output by REPL memory instead.
- **"RLM-as-a-skill is trainable and transferable."** The +28.3% out-of-domain transfer suggests being-a-good-RLM is a meta-skill, not a per-task skill. This is the seed of "RLM trajectories as a new training-data category."
