# 04 — Glossary & concepts

## Domain terms (oncology + clinical)
- **MSI / MSS:** microsatellite instability vs. stability. A tumor genomic phenotype; MSI-high tumors often respond to immunotherapy (e.g., pembrolizumab). Detectable from H&E pathology slides via vision transformers.
- **KRAS / BRAF (V600E):** common oncogenic mutations in colorectal and other cancers. Determine eligibility for targeted therapies (e.g., BRAF V600E → dabrafenib + trametinib).
- **RECIST:** Response Evaluation Criteria In Solid Tumors. Standard radiological criteria for "progressive disease" / "stable" / "partial response," based on percentage change in lesion size.
- **NED:** No Evidence of Disease.
- **R0 resection:** complete surgical removal with negative margins.
- **ECOG performance status:** 0–5 scale of patient functional status (0 = fully active, 4 = bedridden).
- **HUGO symbol:** standardized human gene name (used as the lookup key for OncoKB).
- **Tumor board / molecular tumor board:** multi-specialty meeting to decide complex cancer treatment plans. Where these AI tools would actually plug into the workflow.
- **TCGA:** The Cancer Genome Atlas — public multi-omics cancer dataset, used to train the pathology vision transformers here.
- **Cholangiocellular / hepatocellular / colorectal / pancreatic:** bile duct / liver / colon / pancreas cancers. The four GI cancers in the paper's case set.

## Methods / techniques
- **LLM agent:** an LLM that, given a goal, autonomously selects and invokes external tools (functions) and integrates their outputs into its reasoning.
- **RAG (retrieval-augmented generation):** retrieve relevant text chunks from a vector database, inject them into the LLM's context window so its output is grounded in retrieved evidence and can cite sources.
- **Embedding model:** a model that maps text to a fixed-dimension vector. Here: OpenAI `text-embedding-3-large`, 3,072 dims.
- **Vector database (Chroma):** stores embeddings + metadata; supports nearest-neighbor lookup by cosine similarity.
- **Reranking (Cohere Rerank 3):** a second-stage model that re-orders retrieved chunks by semantic relevance to the query. Filters out chunks that are similar in embedding space but contextually irrelevant (e.g., "Drug A is *not* approved" matching a query about approval).
- **MedSAM:** medical-domain adaptation of Segment Anything Model. Given an image + bounding box, returns a segmentation mask. Used here to compute lesion area in pixels.
- **Vision transformer (ViT) for histology:** a transformer trained on patch-level pathology features (here from CTranspath self-supervised features) to predict mutational status from H&E images.
- **CTranspath:** transformer pretrained via self-supervised learning on histopathology; produces feature embeddings for downstream tasks.
- **GROBID:** ML library that converts unstructured PDF (especially scientific papers) into structured TEI XML. Used here to preserve guideline document hierarchy during text extraction.
- **DSPy:** library for programming with LLMs as composable modules; supports declarative pipelines, signatures, and assertions (used here to enforce inline citations).
- **Chain-of-thought (CoT):** prompting technique where the model writes intermediate reasoning before its final answer. Used here to decompose user queries into sub-queries for retrieval.
- **Function calling / tool use:** model interface where the LLM emits structured JSON specifying which function to call with which arguments; the runtime executes and returns results.

## Acronyms
- **LLM** Large Language Model
- **RAG** Retrieval-Augmented Generation
- **API** Application Programming Interface
- **CT / MRI** Computed Tomography / Magnetic Resonance Imaging
- **MSI / MSS** Microsatellite Instability / Stability
- **TCGA** The Cancer Genome Atlas
- **ASCO / ESMO** American / European Society of (Medical) Clinical Oncology
- **GMAI** Generalist Medical AI (Moor et al. 2023)
- **GDPR / HIPAA** EU / US health data privacy laws

## Concepts I should learn separately
- **DSPy assertions and signatures** — looks like a more disciplined alternative to prompt engineering; worth a deep dive separately.
- **MedSAM internals** — bounding-box prompting for segmentation; how it differs from SAM.
- **Cohere Rerank vs. cross-encoder rerankers** — when to use rerankers vs. tuning embeddings.
- **MedVersa (Zhou et al.)** — referenced as the next-gen "trainable orchestrator" version of this paper's idea.
- **OncoKB API schema** — what mutation/drug evidence levels mean.

## Mental models I picked up here that will transfer
- **"Reasoning engine + knowledge DB + tools" trio.** When designing any agentic system, identify all three explicitly.
- **Specialist-vs-generalist trade-off in regulated domains.** Specialist models are easier to validate, update, and approve — generalists are harder. This generalizes beyond medicine (law, finance, etc.).
- **Subjective metrics need denominators.** Saying "the system is helpful" is meaningless; "63 of 67 sub-questions resolved" is auditable.
- **Prompt-decomposition for retrieval.** Don't query the vector DB with the user's raw question; decompose into sub-queries first. Multi-aspect questions benefit dramatically.
