# 02 — Deep read

## Problem framing (from intro)
- **Two failure modes of current MAS:** (i) prompt-based adaptation refines context but cannot improve any individual agent; (ii) parameter-level training of every agent is heavy, fragile, and serializes generation because each agent has to wait for the previous agent to *finish decoding text* before it can start.
- **Why this matters:** the longer the agent chain, the more the latency compounds (each agent decodes `m` tokens at `O(|V|·d_h)` per token); meanwhile only the textual surface of upstream agents is seen, even though the richest information is in the hidden states.
- **The reframe they propose:** treat the entire MAS as a **recursive language model**. In a normal RLM, the same Transformer block is applied `n` times to a hidden state; here, the "block" is one heterogeneous agent and the recursion runs across the agent loop. This yields a single computation graph that can be trained end-to-end.

## Method — the architecture

### The two RecursiveLink modules
There are exactly two trainable structures in the whole framework. Both are small MLPs (2-layer residual). Both are implemented in `_repos/RecursiveMAS/modeling.py`.

**Inner link (`Adapter` class, modeling.py:121-136):** sits inside one agent. It takes a last-layer embedding `h`, normalizes, projects, and returns it as the next-step *input* embedding for the same agent — i.e., the agent does latent-space autoregression instead of text autoregression for `m` steps. Code:

```python
def forward(self, x):
    h = self.pre_ln(x)
    out = self.proj2(self.act(self.proj1(h)))   # 2-layer
    out = x + out                               # residual
    return self.post_ln(out)
```

**Outer link (`CrossModelAdapter`, modeling.py:139-159):** bridges between two heterogeneous agents (different hidden dims). It learns a projection `W_3` on the residual branch so a Qwen `d_h=2048` representation can be fed into a Llama `d_h=2048` or a Gemma `d_h=2560` etc. Code:

```python
def forward(self, x):
    h = self.ln_source(x)
    out = self.proj2(self.act(self.proj1(h)))
    out = out + self.residual_proj(x)           # learned cross-dim residual
    return self.ln_target(out)
```

### Latent thoughts generation (Eq. 1 in paper)
A standard transformer step computes `h_t = f_θ([E_{≤t}; h_{t-1}])`. RecursiveMAS replaces the next-step input embedding with `e_{t+1} = R_in(h_t)`. So instead of decoding token → re-embedding, it just runs the inner link. This is the **"dense-to-shallow transition"** mentioned in §3.1.

### The agent loop (Fig. 2 in paper)
Conceptually:

```
A_1 → R_in (m times) → R_out_{1→2} → A_2 → R_in (m times) → R_out_{2→3} → ... → A_N
                                                                                 |
                                            ←--------------- R_out_{N→1} <-----+   (closes loop, recurs n rounds)
```

Only after the final round does `A_N` decode actual tokens via its LM head.

This is what the four "styles" look like in code (`load_from_repo.py:5-50` and `inference_utils/`):

| Style | Agents (final config) | Outer links |
|---|---|---|
| `sequential_light` | Planner Qwen3-1.7B → Critic Llama3.2-1B → Solver Qwen2.5-Math-1.5B | `outer_12, outer_23, outer_31` |
| `sequential_scaled` | Planner Gemma3-4B → Critic Llama3.2-3B → Solver Qwen3.5-4B | (same shape) |
| `mixture` | Math (DeepSeek-R1-Distill-Qwen-1.5B) ‖ Code (Qwen2.5-Coder-3B) ‖ Science (BioMistral-7B) → Summarizer (Qwen3.5-2B) | bidirectional (`outer_1s, outer_s1, ...`) |
| `distillation` | Expert Qwen3.5-9B ↔ Learner Qwen3.5-4B | `outer_el, outer_le` |
| `deliberation` | Reflector Qwen3.5-4B ↔ Tool-Caller Qwen3.5-4B (Tavily search + Python interpreter) | `outer_rt, outer_tr` |

The agents are completely off-the-shelf. The whole training touches ~13M parameters total — just the RecursiveLinks.

## Method — the training algorithm

**Stage 1 — Inner-loop (per agent, parallel; Eq. 5):**
For each agent `A_i`, run the agent on the question, get its latent thoughts `H`, and regress them toward the input-embedding-layer projection of the *ground-truth string* `y` using cosine loss:
`L_in = 1 - cos(R_in(H), Emb_θ_i(y))`.
This warms up the inner link to align latent thoughts with the embedding space the agent itself uses.

**Stage 2 — Outer-loop (whole system, recursive; Eq. 6):**
Unroll the system for `n` rounds; the final round's text output is graded with cross-entropy against `y`. Crucially, `S^(n)(S^(n-1)(...S^(1)(x)))` keeps the entire computation graph alive, so gradients flow through *every* outer link in *every* round.

The two theoretical results:
- **Proposition 3.1 (runtime):** text-based recursive MAS costs `Θ(N(m|V|d_h + ...))`; RecursiveMAS replaces the `m|V|d_h` term with `m·d_h²`. Since `d_h ≪ |V|` (4096 vs. 150k), this is a multiplicative speedup of order `|V|/d_h`.
- **Theorem 4.1 (gradient stability):** with token entropy `≤ ε`, the gradient norm of text-based SFT during recursion is `O(ε) ≪ 1` (vanishing), but RecursiveLink keeps it `≥ Ω(1 - √(log(1/δ)/d_h))` ≈ 1. This is the formal justification for "you must use latent communication if you want trainable recursion."

## Datasets / experimental setup
- **Math:** MATH500 (HuggingFaceH4), AIME2025, AIME2026 (Pass@10).
- **Science / medicine:** GPQA-Diamond, MedQA.
- **Code:** LiveCodeBench-v6, MBPP Plus.
- **Search QA:** HotpotQA, Bamboogle.
- **Training data sources:** s1K (math), m1k (medicine/science), OpenCodeReasoning (code), ARPO-SFT (tool-augmented).
- **Optimizer:** AdamW, lr `5e-4`, cosine, batch size 4. Top-p 0.95, temp 0.6 for reasoning, 0.2 for code (matches `MBPPPLUS_TEMPERATURE = 0.2` in `run.py:35`).
- **Latent length `m`:** they sweep `{16, 32, 48}` (`LATENT_STEPS_SWEEP` in `run.py:33`); Fig. 8 says performance saturates around `m≈80`.
- **Recursion rounds:** default `n=3` (`run.py:53`); ablation goes up to higher.
- **Variance:** mean over 5 runs, σ≈0.0041 acc, ±26 sec runtime, ±33 tokens. Properly reported.

## Results — claim by claim

| Claim | Evidence | Strength |
|---|---|---|
| Recursion improves accuracy *and* the gain grows with depth | Table 2: Light/Scaled at `r=1, 2, 3` show monotonic +ve trend over text baseline (+3.4, +6.0, +7.2 avg) | **Strong** — table shows it across 6 benchmarks × 2 scales × 3 rounds |
| Whole-system advantage over single-agent SFT, MoA, TextGrad, LoopLM | Table 3: RecursiveMAS beats best baseline by avg +8.3% on 6 benchmarks at `r=3` | **Strong** — same backbones, same training budget controlled |
| Generalizes across 4 MAS topologies | Fig. 1 (bottom), §5.3: +6.2% in mixture, +4.8% in deliberation, +8.0% in distillation | **Moderate** — single-paper instantiations; "agnostic" claim is a broader generalization |
| Latent communication is faster *and* uses fewer tokens | Fig. 5 (1.2×→2.4× speedup), Fig. 6 (34.6%→75.6% token reduction) | **Strong** — direct comparison vs. Recursive-TextMAS, scaling clearly with `r` |
| 2-layer residual link is the right design | Table 4: Res+2-Layer = 88.0% > 2-Layer plain = 85.6% > 1-Layer = 84.4% on MATH500 | **Strong** — clean ablation |
| Latent thoughts are semantically meaningful | Fig. 7: PCA of generated answers progressively aligns with ground truth at `r=1, 2, 3` | **Suggestive** — qualitative; PCA-of-embeddings can be misleading |
| Training cost is much lower than LoRA / full SFT | Table 5: 15.29 GB GPU mem, 13.12M params, $4.27, 74.9% avg acc — best on every column | **Strong** — single setting, but the comparison is fair |
| Gradient stability theorem (4.1) holds in practice | Implicit — they don't actually plot gradient norms over training | **Suggestive** — theory not directly empirically validated |

## Figures — what each one is doing

- **Fig. 1 (Performance landscape across training/inference recursion depths):** the *headline figure*. Top half is a heatmap of (training rounds × inference rounds) with accuracy. Bottom half is a polar/radar plot showing 4 collaboration patterns. Job: argue scaling-law-style behavior, *and* breadth, in one composition.
- **Fig. 2 (Architecture):** schematic of one agent loop. Boxes for inner link, outer link, latent thoughts, decode-on-final-round. Job: make the looped structure visually clear in 30 seconds.
- **Fig. 3 (RecursiveLink design):** the inner vs. outer link block diagrams (linear → GELU → linear → residual). Job: anchor the ablation in Table 4.
- **Fig. 4 (Two-stage training pipeline):** inner training (parallel per-agent regression) on left, outer training (recursive system roll-out) on right with backward arrows. Job: separate the two losses clearly so the reader knows what's being optimized when.
- **Fig. 5 (Inference time speedup):** bar chart per benchmark, three rounds. Job: numerical evidence for Proposition 3.1.
- **Fig. 6 (Token reduction):** mirror of Fig. 5 but on tokens. Job: same evidence from a second angle (cost).
- **Fig. 7 (Semantic distribution):** PCA of generated vs. ground-truth embeddings at `r=1, 2, 3` showing alignment improvement. Job: provide the interpretability story for why deeper recursion helps.
- **Fig. 8 (Latent-thought length ablation):** accuracy vs. `m`. Job: defends the choice of `m≈32–80` and shows the optimum is bounded.

The visual narrative pattern is: **landscape (scaling law) → architecture → mechanism → training → efficiency × 2 → interpretation → ablation.** Note that this is a *theory + method* paper, so the structure is different from the Ferber paper's pattern (schematic → contrast → walkthrough → numbers → comparison).

## Limitations

**Theirs (acknowledged in §5/§6):**
- Latent thoughts length `m` saturates at ~80; not a free lunch — there is a real budget.
- Training cost analysis only at the scaled-sequential setting (Table 5); other styles not explicitly compared.
- Recursion depth tested up to `n=3`; behavior at `n=5+` not systematically reported (Fig. 1 hints but doesn't tabulate).
- Tool calls in deliberation style (Tavily) require a third-party API.
- Results are at the *r=3* sweet spot; nothing said about how performance scales when `n` keeps growing.

**Mine (not in the paper):**
- **Outer-link dimension mismatch** is solved with a single linear `residual_proj`. With agents of very different scales (1.5B ↔ 9B), is this enough capacity? They don't ablate residual-proj size.
- **Loss surface and stability:** the gradient-stability theorem assumes confident-token entropy `≤ ε`. Early in training, entropy is *not* low. The theorem applies to *trained* models — there's a chicken-and-egg risk during cold start that they handle by inner-loop warmup but don't analyze.
- **Backbones are frozen** → the whole system inherits whatever miscalibration / hallucination behaviors the base models have. RecursiveLinks can re-route information but can't fix factuality at the source.
- **Domain transfer is opaque.** Inner-loop is trained on s1K/m1k/etc.; the cosine-similarity-to-ground-truth-embedding loss is *task-agnostic-ish*. But how does inner-link generalize to a domain whose vocabulary the base agent didn't see well? They don't probe this.
- **No reproducibility numbers per-style.** σ is reported as "average across 5 runs" — fine for the headline, but per-style stability would matter if I want to deploy mixture-style on something like medicine.
- **The 4 collaboration patterns are hand-designed.** No learning over topology — you choose sequential vs. mixture vs. distillation up-front, and the agent assignments inside each are also fixed. The paper hints at this in §6 but doesn't address it.
- **No human evaluation.** Everything is automatic-graded benchmarks (boxed answers, code execution). Subjective grading or expert-in-the-loop is absent — fine for math, but a problem if you transplant this to medicine.
- **n=20-style sample sizes** are not the issue here (large benchmarks), but Pass@10 on AIME with only 30 problems means single-decimal accuracy improvements have wide CIs. They report no CIs.

## What would I need to actually reproduce / extend
- **Compute:** for the scaled config (4B ×3 agents) at `r=3` and `n=3` outer-loop training, you need at minimum 1×A100/H100 for inference and a multi-GPU setup for outer-loop training (since the unrolled graph holds activations across `n` rounds). Inner-loop training is per-agent, so single-GPU.
- **Data:** s1K, m1k, OpenCodeReasoning, ARPO-SFT — all public.
- **Code:** the GitHub repo `RecursiveMAS/RecursiveMAS` is *inference-only* at this point (checked: `system_loader.py`, `run.py`, `modeling.py`, plus `inference_utils/`). The README says training pipeline is "stay tuned." That's a real gap if you want to extend.
- **Models:** the HuggingFace collection at `https://huggingface.co/RecursiveMAS` ships the agent backbones, the `Adapter` (inner link), and the `CrossModelAdapter` (outer link) weights together for each style.
- **The hidden cost:** *off-the-shelf* base agents must be ones whose *raw last-layer hidden states* you can read out. That rules out closed APIs (GPT-4, Claude, Gemini) — RecursiveMAS is fundamentally an open-weight technique. This is a design property, not a limitation, but worth flagging.
