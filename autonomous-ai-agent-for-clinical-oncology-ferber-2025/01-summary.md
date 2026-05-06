# 01 — Summary

## TL;DR
Clinical decision-making in oncology requires integrating text, radiology, pathology, and molecular data — a job no single AI model does well. The authors built an agent: GPT-4 acting as a reasoning orchestrator, equipped with tools (MedSAM for segmentation, vision transformers for MSI/KRAS/BRAF detection, GPT-4V for radiology reports, OncoKB, PubMed, Google, calculator) and RAG over ~6,800 curated oncology guidelines. On 20 simulated multimodal gastrointestinal-cancer cases, four blinded oncologists graded outputs across five dimensions. The agent reached "complete" treatment recommendations 87.2% of the time vs. 30.3% for GPT-4 alone, used the right tool 87.5% of the time, and produced factually correct statements 91.0% of the time. Open-weight models (Llama-3 70B, Mixtral 8×7B) failed badly at the same tool-calling task.

## The contribution in 1 sentence
Demonstrates empirically that an LLM-orchestrator-plus-specialist-tools architecture outperforms a standalone LLM by a wide margin on realistic multimodal oncology cases, and introduces a multidimensional clinician-graded evaluation methodology to measure it.

## Headline numbers
- **30.3% → 87.2%** completeness (GPT-4 alone vs. agent) — the headline contrast
- **87.5%** correct tool selection (56/64 required calls)
- **91.0%** factually correct statements (223/245)
- **75.5%** citation accuracy (194/257)
- **94.0%** sub-questions answered (63/67)
- Open-weight baselines: Llama-3 70B 39.1%, Mixtral 8×7B 7.8% on tool-calling

## What's new vs prior work
- Combines RAG, tool use, and multimodal specialist models into a single autonomous oncology agent (prior work did 1–2 of these in isolation).
- New evaluation: realistic multistep multimodal cases scored on five dimensions by four clinicians, instead of single-task closed-form benchmarks.
- Empirical evidence for "specialist tools + reasoning LLM" over "single generalist foundation model" — at least with current models.

## What it doesn't claim / scope boundary
- Not deployable today (cloud GPT-4 + GDPR/HIPAA = no patient data).
- 20 cases — explicitly proof-of-concept, not validation.
- Single-turn only, no human-in-the-loop yet.
- 2D single-slice images only, not full 3D volumes.
- Only gastrointestinal oncology; generalization untested.

## If a colleague asked "should I read this?"
- **Read it if:** you're building agentic pipelines in medicine, designing evaluation frameworks for LLM-tool systems, or learning how to structure a Nature-family AI paper.
- **Skip if:** you want novel ML methodology — the components are off-the-shelf; the contribution is integration and evaluation.
