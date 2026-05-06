# 04 — Glossary & concepts

## Core paper terms
- **Recursive language model (RLM):** an LLM where the *same* layer stack `f_θ = M_L ∘ … ∘ M_1` is applied for `n` rounds, `H^(r) = f_θ(H^(r-1))`. Increases reasoning depth without adding parameters. Examples: LoopLM, Mixture-of-Recursions.
- **RecursiveMAS:** the paper's framework. The unit being recursed is no longer a single Transformer layer but an *agent loop*; each agent is treated as one "layer" and the whole system is unrolled `n` times.
- **RecursiveLink:** the small adapter that ferries last-layer hidden states either (i) inside one agent across decoding steps (inner) or (ii) across heterogeneous agents (outer). Two-layer MLP with residual; only ~13M params total per system.
- **Inner link `R_in`:** `R_in(h) = h + W₂·σ(W₁·h)` (Eq. 3). Used so an agent can autoregress in *latent space* — feeding back its own last-layer hidden state as the next-step input embedding. Removes the per-step decoding cost.
- **Outer link `R_out`:** `R_out(h) = W₃·h + W₂·σ(W₁·h)` (Eq. 4). The extra `W₃·h` is a *cross-dim residual* that lets agents with different hidden sizes communicate. Implemented as `CrossModelAdapter` in `modeling.py:139-159`.
- **Latent thoughts:** the sequence of last-layer hidden states `H = [h_t, h_{t+1}, …, h_{t+m}]` produced by an agent during latent autoregression. Dimensions: `m × d_h`.
- **Latent-thought length `m`:** number of latent decoding steps per agent per round. Saturates around 80 (Fig. 8); the released defaults sweep `{16, 32, 48}`.
- **Recursion round `r` / `n`:** one full pass through the agent loop. They use `n=3` by default; performance grows with `r`.
- **Inner-outer loop training:** two-stage paradigm. Inner = per-agent regression of latent thoughts to the embedding-layer projection of the ground-truth string (cosine loss, Eq. 5). Outer = whole-system unrolled CE loss after `n` rounds (Eq. 6).

## MAS collaboration patterns ("styles" in the codebase)
- **Sequential style:** Planner → Critic → Solver. Roles are role-distinct; each agent does a different cognitive step. (Two scales: `sequential_light` with sub-1.5B agents, `sequential_scaled` with 4B agents.)
- **Mixture style:** parallel domain specialists (Math, Code, Science) → Summarizer. Each specialist sees the same problem; the summarizer aggregates. Latent version uses bidirectional outer links (`outer_1s`, `outer_s1`, etc.).
- **Distillation style:** large Expert ↔ small Learner. The expert produces a plan; the learner produces the answer. The recursive loop lets the expert refine its plan based on the learner's previous round.
- **Deliberation style:** Reflector ↔ Tool-Caller. The tool-caller has Tavily search and a Python interpreter. They alternate until consensus; tool-caller produces the final answer.

## Methods / techniques referenced or used
- **LoopLM (Zhu et al. 2025):** pre-trained looped language model; the closest single-model recursive baseline.
- **TextGrad (Yuksekgonul et al. 2025):** uses textual feedback as a "gradient" to optimize compound LLM systems. RecursiveMAS-Text would be analogous but recursive; their actual paper builds on this lineage.
- **Mixture-of-Agents (MoA) (Wang et al. 2025b):** multiple agents reason in parallel, outputs aggregated. RecursiveMAS's mixture style is the recursive descendant.
- **AutoGen (Wu et al. 2024):** dialogue-based multi-agent framework. Not recursive; serves as a "standard MAS" mental model.
- **LoRA (Hu et al. 2022 lineage; Schulman & TML 2025 referenced):** low-rank adapters that add to the base weights. RecursiveLink is conceptually similar (small trainable module, frozen base) but operates *between* models, not inside one.
- **Cosine-similarity inner loss:** `L_in = 1 - cos(R_in(H), Emb_θ_i(y))`. The cosine framing (rather than MSE) is robust to scale differences.
- **Pass@k:** for AIME, they use Pass@10 — the model is allowed 10 sampled completions; it's a hit if any one is correct. Standard for math benchmarks where exact-match dominates.
- **GROBID, MedSAM, OncoKB:** *not* used here; those are from the Ferber paper. Useful to keep in mind for the medical-extension file.
- **Tavily Search API:** used in deliberation style as the search tool. `TAVILY_API_KEY` is required (`README.md:73-76` in the repo).
- **vLLM:** the inference engine used (acknowledged in repo README). Matters for the speed numbers.

## Acronyms
- **MAS** Multi-Agent System
- **RLM** Recursive Language Model
- **CoT** Chain of Thought
- **SFT** Supervised Fine-Tuning
- **CE** Cross-Entropy (loss)
- **ARPO** Agentic Reinforced Policy Optimization (training data source for agentic tool-use)
- **MoA** Mixture-of-Agents
- **LoRA** Low-Rank Adaptation
- **PCA** Principal Component Analysis (used in Fig. 7 for the semantic-alignment visualization)
- **AdamW** the optimizer they use
- **LM head** the linear+softmax head at the end of an LLM that maps `d_h` → `|V|`

## Concepts I should learn separately (deferred)
- **Looped / recurrent-depth Transformers** — why and when this scaling axis works (read LoopLM, Mixture-of-Recursions).
- **Hierarchical Reasoning Models (Wang et al. 2025a):** another recursive architecture in the references; cited as related.
- **TextGrad's optimization mechanics** — backprop through *natural-language* feedback. A different way to optimize compound systems.
- **Latent-space communication between LLMs (Du et al. 2025; Fu et al. 2025; Ye et al. 2025a "KVcomm"; Zheng et al. 2025 "thought communication"):** RecursiveMAS sits in this emerging cluster — there are several adjacent papers I should read to triangulate the landscape.
- **Gradient-vanishing in deep recurrent training** — Theorem 4.1's failure mode for text-mediated SFT. Standard RNN literature.
- **Cosine-similarity loss training stability tricks** — how the inner-loop loss avoids degenerate solutions.

## Mental models I picked up here that will transfer
- **"Recursion is a scaling axis."** Most ML papers scale parameters or data. This paper scales *iteration depth at inference time*. That's a third axis worth keeping on the shelf.
- **"Treat the system as one computation graph."** The paper's whole rhetorical move is: stop optimizing components, start optimizing the graph. The minute you can keep gradients flowing across the whole loop, you can pick an end-to-end objective.
- **"Frozen backbones + small bridges."** When you have multiple powerful pretrained models, the highest-leverage thing to train is *the connections between them*, not the models themselves.
- **"Latent communication is cheaper than text communication."** This is a generalizable rule: when two neural systems need to talk, decoding to symbols and re-encoding is wasteful unless humans are in the loop.
- **"Triplet-headline framing."** When your improvement is multi-axis (accuracy + speed + cost), always quote the triplet. Splitting any axis lets a reviewer pick at trade-offs.
- **"Inner-outer / two-stage warmup."** Many systems with circular dependencies benefit from a parallel per-component warmup before joint training. Worth applying broadly.
