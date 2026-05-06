# 05 — Questions & gaps

## Things I didn't follow on first read
- The exact mechanics of the DSPy "assertion" that enforces citation per ≤2 sentences — does it retry the LLM call until satisfied, or post-hoc filter? (Need to read DSPy docs.)
- How CTranspath features are sent to GPT-4 — they say it's "hidden from GPT-4" and the agent "selects targets." Is GPT-4 receiving feature vectors directly, or just calling the tool by name?
- Why temperature 0.2 for tool phase but 0.1 for RAG phase — is that empirical or principled?
- The "12 sub-queries" cap on chain-of-thought decomposition — why 12? How was that tuned?

## Claims that feel under-evidenced
- **"Demographic factors don't drive performance variance"** (Extended Data Fig. 1d). They varied surface features (age, sex, origin) but kept underlying pathology fixed. Real demographic effects in medicine come through differential pathology and access patterns — this analysis can't capture that. *What would convince me:* matched cases at different demographic-adjusted risk profiles.
- **"75.5% citation accuracy is promising"** (Discussion). 23% irrelevant citations means nearly 1 in 4 statements is grounded in a source that doesn't actually say what the model claims. In clinical use this is dangerous, not promising. *What would convince me:* a breakdown by claim severity — are the irrelevant citations on safety-critical claims or background context?
- **"GPT-4 is best for tool calling vs. open-weight models"** (Fig. 5). Same prompt was used across models with only minor edits. Tool-use prompts need model-specific tuning. *What would convince me:* prompt-engineering parity (each model with its own optimized prompt) before declaring GPT-4 superior.
- **n=20 cases — is that enough to claim 87.2%?** Confidence interval on a 95/109 success rate is wide (~80–93%). Worth bootstrapping. They don't report CIs.

## What I'd do differently if it were my paper
- Report inter-rater agreement (Cohen's κ or Krippendorff's α) for the four oncologists. With subjective grading, this is essential.
- Bootstrap CIs on every percentage. n=20 doesn't justify single-decimal precision.
- Include at least one out-of-distribution case (hematologic cancer, pediatric, rare disease) as a stress test.
- Test prompt sensitivity — same case, paraphrased — to estimate variance.
- Build at least one adversarial case (contradictory inputs) and report behavior. They mention this happens organically (patients D and X) but don't make it a systematic test.
- Cost analysis. ~10 tools × 20 cases via GPT-4 + GPT-4V + Cohere isn't cheap. Production viability matters.

## Follow-up papers worth reading (from the references)
- **Ref 4: Ferber et al., NEJM AI 2024** — same first author's earlier work on GPT-4 for oncology guidelines.
- **Ref 10: Moor et al., Nature 2023** — the GMAI paper they're arguing against.
- **Ref 11: Tu et al., NEJM AI 2024** — Med-PaLM M (the generalist alternative).
- **Ref 12: Saab et al., 2024** — Med-Gemini.
- **Ref 16: Zakka et al., NEJM AI 2024** — Almanac, the related RAG-for-medicine paper.
- **Ref 17: Yao et al.** — ReAct, the foundational agent-with-tools paper.
- **Ref 22: MedSAM paper.**
- **Ref 33: Merlin model for 3D CT** — the next-step image-text model they hint at.
- **Ref 40: Zhou et al., MedVersa** — the trainable orchestrator they explicitly point to as the future direction.
- **Ref 49: DSPy.**
- **Ref 50: Xiong et al.** — the sub-query decomposition method they used.

## Bigger questions this opens
- **What's the failure mode when the agent doesn't have the right tool?** Does it fall back to hallucinating, or does it abstain? They don't really test this.
- **How much of the "intelligence" is in GPT-4 vs. the tool design?** If you swapped GPT-4 for Claude or Gemini with the same tools, what would happen? Would be a great paper.
- **At what scale does the tool-routing logic break down?** They have ~10 tools. With 100? 1000? When does the LLM stop being able to plan well?
- **Inter-physician variability is large in oncology — how does the agent's accuracy compare to *human* inter-rater agreement on the same cases?** Without that baseline, "91% correctness" is uncalibrated.
- **Is RAG over guidelines a fundamentally different beast than RAG over papers?** Guidelines are normative; papers are descriptive. The retrieval problem may need different solutions.

## Verdict
- **Trust level (1–5):** 3.5 — well-written, blinded eval is good, but small n, no CIs, no inter-rater stats, optimistic framing of citation accuracy.
- **Generalizability (1–5):** 2.5 — GI-only, 20 fictional cases, GPT-4 dependent. The architecture generalizes; the specific results don't yet.
- **Personal usefulness (1–5):** 5 — strong template for both architecture and paper-writing craft.
