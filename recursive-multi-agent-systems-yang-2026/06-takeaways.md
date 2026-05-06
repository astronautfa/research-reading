# 06 — Takeaways (additive)

## What I'm keeping in long-term memory
- **"Recursion is a third scaling axis."** Beyond more parameters and more data, you can scale by *iterating the same computation more times* on a latent state. RecursiveMAS extends this from one model to a system. Worth keeping as a mental category alongside "scale params" and "scale data."
- **Frozen backbones + tiny trainable bridges = the modern adapter recipe.** RecursiveMAS trains 0.31% of the system. LoRA trains ~0.4%. Inner-link + outer-link = a more general version of "freeze the expensive thing, learn the connection." The architecture decides what bridges to train.
- **Latent-state communication beats text-mediated communication when humans aren't in the loop.** Text decoding costs `m·|V|·d_h`; latent transfer costs `m·d_h²`. Order-of-magnitude difference. Whenever two neural systems talk and no human reads the intermediate, prefer latent.
- **End-to-end gradient flow is the unlock.** The whole paper is essentially: "if you can build one differentiable graph from input to final answer, you can co-optimize anything in between." Keeping the computation graph alive across recursion rounds is what makes joint training work.
- **The triplet-headline framing.** When a method improves on multiple axes (accuracy + speed + cost), always quote them together. Splitting them invites trade-off attacks.

## Hooks for recall (analogies, mnemonics, mental models)
- **"Agents as transformer layers."** Each agent is one block; the system is the stack; recursion deepens the stack at inference time. The whole paper is one analogy.
- **"L-O-O-P":** Latent thoughts → Outer link → Outer roundtrip → Per-round backprop. The four ideas in order.
- **"R_in is autoregression without decoding; R_out is translation between vocabularies."** Two adapters, two jobs.
- **"Train the rope, not the climbers."** RecursiveLink is the rope; the agents are the climbers. The agents are pretrained and frozen; you only train the rope that ties them together.
- **The triplet: "+8.3 / 2.4× / -75.6%"** — accuracy / speed / tokens. One contrast in three numbers, never split.

## Things I'll apply to my own work
- For any LLM-system I design with multiple components: **identify what flows between components.** Default should be latent (hidden states), not text. Only fall back to text if the channel needs to be human-readable.
- For ablations: **build a saturation plot** (Fig. 8 here) showing *where the parameter stops helping*. Tells reviewers you didn't cherry-pick.
- For training cost stories: **report dollars, not just hours.** Table 5 here shows it can be done credibly.
- For theory in methods papers: **inline the propositions next to the design they justify**, with one-paragraph proofs in main text and full proofs in appendix. Don't ghetto-ize theory in its own section.
- For paper writing: **Fig. 1 = one-figure version of the entire paper.** For an architecture paper, that means a scaling-law landscape. For an application paper, a value contrast. For a methods paper, a schematic. Pick deliberately.
- For multi-component systems where each component is expensive to retrain: **the highest-leverage trainable surface is the connections**, not the components.

## Connections to other papers I've read
- **Ferber 2025 (oncology agent):** uses GPT-4 + tools + RAG with text-mediated communication. RecursiveMAS is the *trainable, latent* version of that architecture pattern. The Ferber paper would benefit from a RecursiveMAS-style training loop if they had open-weight backbones. (They don't; GPT-4 is closed. So the architectures aren't drop-in compatible.)
- **TextGrad (Yuksekgonul et al. 2025):** sister work — same orchestration question, opposite answer (text-as-gradient instead of latent-state-as-message). Both are in the "compound system optimization" cluster.
- **LoRA / adapters more broadly:** RecursiveLink is the *between-models* analogue of LoRA (which is *within-one-model*). Same philosophy, different topology.

## Updates over time
- **2026-05-06 — initial entry.** Read paper end to end + cloned and grokked the released inference code. Wrote `01–07`. The medical-extension file (07) is the most important deliverable for me personally — captures how I'd transplant this framework into my domain.
