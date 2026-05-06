# 06 — Takeaways (additive)

## What I'm keeping in long-term memory
- **"The prompt is a variable, not input."** This is the single mental flip RLM is asking you to make. It generalizes far beyond long-context — any time something doesn't fit in working memory but you can program over it, lift it out of the model and let the model write code that touches it.
- **Constant-size metadata is the unboundedness invariant.** If the model only ever sees `O(1)` info per loop iteration, total work is bounded by `iterations × per-iter-work`. *Bounding the wrong thing is what blows up the others.* In RecursiveMAS, the analog was "frozen backbones + tiny bridges." In RLM, it's "constant-size feedback per loop step."
- **Symbolic recursion vs. verbalized recursion.** The LM writing `for x in xs: f(x)` is fundamentally more expressive than the LM having to verbalize each `f(x)` invocation. *Programs > prose*, when the work is repetitive.
- **Output-as-variable removes the hidden cap.** Most agent frameworks let you read unbounded input but cap output by the model's window. RLM caps output by REPL memory instead — orders of magnitude bigger.
- **"RLM-as-a-skill" is trainable and transferable.** The +28.3% out-of-domain transfer suggests being-a-good-RLM is a meta-skill. *Synthetic RLM trajectories may become a new pretraining-data category.*
- **Algorithm 2 as foil > theorem.** When you don't have a theorem, write down the closest plausible alternative explicitly. The contrast does the rhetorical work a theorem would do.
- **Cost reporting needs quartiles, not means**, when the underlying distribution is heavy-tailed (which agentic systems always are).

## Hooks for recall (analogies, mnemonics, mental models)
- **"`import context as variable`."** That's the entire idea. The model's job becomes *write code that processes the variable*, not *digest the variable in your head*.
- **"P-V-R":** Prompt-as-variable, Value-as-variable, Recursion-as-program. The three RLM design choices in three letters.
- **"The window is for thoughts, not for inputs."** Existing scaffolds blow the window on inputs; RLM saves the window for the LM's reasoning about what to do next.
- **"Algorithm 1 vs. Algorithm 2 = the most useful rhetorical pattern in this paper."** Find the closest-but-wrong design and contrast.
- **"Read with the median, plan for the tail."** Cost / latency / quality: report the median, plan deployment for the 95th percentile.
- **"Scaffold first, train later."** RLM's main result is the *paradigm*; fine-tuning is a postscript. This is the right order — show the abstraction works before showing it can be amplified.

## Things I'll apply to my own work
- For any "long X" problem (long doc, long convo, long codebase, long video transcript): **default mental architecture is "X is a variable, model is a program over it."** Fall back to RAG / chunking only if RLM is too expensive.
- For agent designs: **separate the prompt / output / tool calls into three distinct "lives"**. Most agents conflate at least two of them.
- For ablations: **quartile cost plots, not means.** Especially in any system with retries, sub-calls, or variable iteration.
- For methods papers without theorems: **write Algorithm 2 (the foil)**, label the design choices that distinguish it, and let the contrast do the work.
- For benchmarks: **categorize by complexity scaling** — constant / linear / quadratic — so the scaling-law narrative is testable per category.
- For OS releases: **the visualizer is part of the contribution.** A trajectory log file + a UI to inspect it is more compelling than another README. RLM's `visualizer/` is a high bar.
- For training-data work: **trajectories may be more transferable than tasks.** Fine-tune on `(input, RLM-trajectory, output)` triples and see if the meta-skill transfers — the paper's hint is +28.3%.
- For my medical-extension thinking: **RLM is a much better substrate than RecursiveMAS for prototyping.** No training, closed-API-friendly, drop-in for GPT-5 / Claude / Gemini. RecursiveMAS becomes interesting *after* you have a working RLM-based prototype and want to ship it cheaper.

## Connections to other papers I've read
- **RecursiveMAS (Yang 2026):** **same theme, opposite implementation.** RLM and RecursiveMAS are the two endpoints of the recursion-design-space:
  - RecursiveMAS: latent-state recursion, training required, open-weight-only, theoretical guarantees, agents as transformer-layer-analog.
  - RLM: text-and-variable recursion, inference-only, closed-API-friendly, no theory, LM-as-programmer.
  - **The right deployment plan is probably:** RLM for prototyping, RecursiveMAS-style training for scaling once the agent topology stabilizes.
- **Ferber 2025 (oncology agent):** Ferber is an *application* of the same general pattern (LM + tools + iteration) but in a tightly-scoped clinical setting with hand-engineered tools (OncoKB, MedSAM, GROBID). RLM is the *general* substrate Ferber-style work could be rebuilt on. *Lifting Ferber onto RLM* would mean: the patient chart becomes the `context` variable, OncoKB/MedSAM become custom REPL tools, and the LM programmatically queries them per case. The RLM repo has `custom_tools` for exactly this.
- **CodeAct (Wang et al. 2024):** the closest cousin. RLM = CodeAct + (prompt-as-variable + output-as-variable + symbolic recursion). When I see a "CodeAct-style" agent in the wild, I now ask: *is the prompt in the context, or in the environment?* That one question maps the whole design space.
- **TextGrad (Yuksekgonul et al. 2025):** different question (how to optimize) but same era of "treat the LLM ecosystem as a programmable substrate". RLM, RecursiveMAS, and TextGrad together form the current "compound LM systems" cluster.
- **MemGPT / Letta (Packer et al. 2024):** RLM relegates these to a special case — instead of designing an explicit memory hierarchy, *let the LM design its own data structures in the REPL*. RLM's bet is that this is more flexible. MemGPT's bet is that the explicit hierarchy is more efficient. Both might be right at different scales.

## Updates over time
- **2026-05-06 — initial entry.** Read paper end to end. Read repo (`rlm/core/rlm.py`, `prompts.py`, `local_repl.py`, `quickstart.py`) end to end. Wrote 01-06. The biggest takeaway is the *Algorithm 1 vs. Algorithm 2* rhetorical move and the "prompt-as-variable" mental flip — both will outlive the specific paper. The RLM repo is the best engineering substrate I've seen for "agent over a long document" work and is the natural place to prototype any medical-extension idea.
