# Papers — Choosing and Implementing Large Language Models for Chatbots

**A Practitioner's Suite from Novice to Mastery** · Version 1.0 — December 2026

This folder collects a six-part practitioner's suite on one deceptively simple question:
*which large language model should you use for your chatbot?* The suite's honest answer is
that the question is incomplete — **model quality, latency, memory, cost, and licensing trade
off differently for each chatbot type and deployment constraint**, so "best model" is
meaningless without both. The six papers supply the context, vocabulary, comparisons, working
code, economics, and evaluation protocol needed to answer it responsibly.

It covers open-weight families (**Qwen, Llama, Gemma, Phi, Mistral, DeepSeek**) and proprietary
systems (**GPT, Gemini, Claude, Grok**) across four deployment contexts: **CPU-only,
GPU-local, cloud API, and on-device**.

> **A standing warning, stated up front:** rankings can invert between closed-book and
> retrieval-augmented settings, and they can invert again between cloud and CPU deployments.
> Any comparison that ignores these inversions is answering a different question than the one
> you asked.

---

## The six papers

Read them in order — each builds on the one before it. A reader who reads only Paper 2
(*Foundations*) will still understand every term used in Papers 3–6.

| # | Paper | What it covers |
|---|-------|----------------|
| 1 | [Master Positioning and Reading Contract](01-master-positioning-and-reading-contract.md) | Scope (five chatbot types), six evaluation criteria, four review lenses, and the seven rules governing every claim in the suite. **Read first.** |
| 2 | [Foundations: Chatbots, Models, and the Vocabulary of Choice](02-foundations.md) | Self-contained primer: next-token prediction, dense vs. mixture-of-experts, inference (prefill/decode), quality metrics, quantization, context length, deployment, economics, and the retrieval-augmentation inversion. |
| 3 | [Head-to-Head Model Comparison Across Five Chatbot Types](03-head-to-head-model-comparison.md) | Per-type comparison tables with verdicts, ranking inversions explained, per-type recommendations, a do-not-deploy table, and limitations of the evidence. |
| 4 | [Implementation Playbook with Working Code Snippets](04-implementation-playbook.md) | Runnable Python for three patterns — minimal conversational, RAG, and tool-using customer support — plus backend swapping (Ollama / llama.cpp / cloud), a quantization decision rule, hardware sizing, and troubleshooting. |
| 5 | [Total Cost of Ownership and Throughput Engineering](05-total-cost-of-ownership-and-throughput.md) | The TCO formula, the memory-bandwidth throughput ceiling, a worked cloud-vs-on-premise example, prompt-caching economics, a decision rule, and re-evaluation triggers. |
| 6 | [Evaluation Protocol, Skeptic's Checklist, and Final Recommendations](06-evaluation-protocol-and-recommendations.md) | Per-type evaluation protocols and thresholds, LLM-as-judge caveats, A/B and production-readiness testing, a 15-question skeptic's checklist, blocking issues, final recommendations, and a pre-deployment re-test list. |

---

## Paper-by-paper overview

### 1. Master Positioning and Reading Contract

Sets the terms for everything that follows:

- **Five chatbot types in scope:** RAG, open-ended conversational, customer support,
  code assistant, and edge/on-device — defined by what the system must succeed at, not by
  its interface.
- **Six evaluation criteria:** quality, latency, memory footprint, cost, licensing, and
  deployment fit — each with its per-type meaning and failure mode.
- **Four review lenses** applied to every paper: *great teacher* (catches confusion),
  *researcher* (catches unverifiable claims), *skeptic* (catches what breaks), and
  *subject-matter expert* (catches domain errors).
- **The reading contract:** source traceability; numeric labels (*measured*,
  *vendor-published*, *projected*, *illustrative assumption*); mandatory hardware and
  quantization assumptions; verified licences; explicit ranking inversions; stated
  deployment context; labelled pass thresholds (*sourced* or *illustrative*).

### 2. Foundations

The vocabulary paper — model versus system, parameters as capacity rather than knowledge,
and why CPU decode is memory-bandwidth-bound (`decode tok/s ≈ effective_bandwidth / model_bytes`).
It explains:

- dense vs. mixture-of-experts and why **active parameters size compute but total parameters
  size memory**;
- prefill (compute-bound) vs. decode (memory-bandwidth-bound), and latency vs. throughput;
- perplexity, faithfulness, hallucination, closed-book vs. retrieval-augmented performance;
- quantization levels and their uneven, model-dependent quality costs;
- context length, deployment contexts (on-device, local server, cloud API), and TCO basics;
- the **retrieval-augmentation inversion**: closed-book recall and retrieval-augmented
  utilisation are different capabilities, so a leaderboard winner can lose under RAG.

### 3. Head-to-Head Model Comparison

Compares model families per chatbot type using the six criteria, and is explicit that
**there is no global ordering** — only per-type orderings with stated hardware and
quantization assumptions. It includes:

- comparison tables for RAG, conversational, customer-support, code-assistant, and
  edge/on-device use;
- explanations of seven observed ranking inversions (closed-book vs. RAG; faithfulness vs.
  verbosity; 9B vs. 14B in tool workflows; repo-level vs. standalone code; batching vs.
  latency; fit as a cliff, not a slope; and more);
- a **do-not-deploy table** naming concrete failure modes;
- a candid limitations section: benchmark performance is not production performance,
  quantization is a moving target, judge agreement is limited, and model identity changes
  faster than independent evidence.

### 4. Implementation Playbook

Takes a reader from "I chose a model" to "I have a working chatbot." All three patterns use
the same OpenAI-compatible SDK, so switching between Ollama, llama.cpp, and a cloud API is
a configuration change, not a code change.

- **Pattern 1 — minimal conversational chatbot:** streaming chat loop with explicit session
  memory and the `if not chunk.choices: continue` usage-chunk guard.
- **Pattern 2 — RAG chatbot:** loading, recursive chunking, normalized embeddings, FAISS
  `IndexFlatIP` search, a **similarity floor plus early abstain path** before any model
  call, and a grounding prompt that cites passages.
- **Pattern 3 — tool-using customer-support chatbot:** JSON-schema tools, validation and
  structured errors, a step-capped tool loop, and **policy guardrails enforced in code**
  rather than trusted to the prompt.
- Quantization decision rule (default **Q4_K_M**, never below Q4 for instruction/tool use),
  hardware-sizing table, and a troubleshooting table.

### 5. TCO and Throughput Engineering

- **The TCO formula:** monthly cost = hardware amortization + electricity + cooling/space +
  engineering labor + software licensing + token charges (for cloud).
- **Throughput fundamentals:** decode is memory-bandwidth-bound; quantization shrinks weight
  bytes and raises the per-request ceiling; batching raises aggregate throughput but not
  per-request latency; CPU bandwidth is far lower than accelerators.
- **Worked example** (customer-support RAG): cloud API ≈ **$405/month** vs. local GPU server
  ≈ **$2,375/month** at 10,000 queries/day — labor is 79% of the on-premise total.
- **Sensitivity and caching:** the crossover depends on volume, token prices, utilisation,
  and prompt-cache hit rate; an 88% caching discount requires input dominance, a high hit
  rate, and a stable prompt prefix.
- **Decision rule** for cloud vs. on-premise vs. on-device, plus three signals that force
  re-evaluation (utilisation below 30% of nameplate, spend crossing amortized platform cost,
  cache hit rate above 70%).

### 6. Evaluation Protocol, Skeptic's Checklist, and Final Recommendations

Closes the loop on "does the system actually work?"

- **Per-type evaluation protocols** with primary/secondary metrics, dataset requirements
  (including ≥20% unanswerable questions for RAG), and thresholds labelled *sourced* or
  *illustrative*.
- **LLM-as-judge caveats:** judge choice changes verdicts; validate the judge against human
  labels; watch position and verbosity bias; outcome logs matter for tool calls.
- **Production readiness:** shadow traffic, small-split A/B tests with pre-registered
  metrics, load testing at 1.5× peak concurrency, and failure injection (sever retrieval,
  revoke a credential, truncate context).
- **A 15-question skeptic's checklist**, a multi-role blocking-issues table, the final
  per-type recommendation table, and eight things to re-test before any production launch.

---

## The five chatbot types at a glance

| Chatbot type | Primary success metric | Binding constraint |
|---|---|---|
| **RAG** | Faithfulness to retrieved context | Prompt budget: context + prompt + history |
| **Open-ended conversational** | Multi-turn coherence | Streaming latency; growing history |
| **Customer support** | Policy adherence | Tool sandbox and audit trail |
| **Code assistant** | Repository-level pass rate | Large context window; IDE/CI integration |
| **Edge / on-device** | Task success within the memory/thermal envelope | Hard memory ceiling and memory bandwidth |

## Default recommendations at a glance

> From Papers 3 and 6. Every default assumes **4-bit quantization** unless stated, and every
> hardware figure is a projection to verify on your own stack. These are starting points,
> not universal answers — each has a stated condition for changing it.

| Chatbot type | Default choice | Quality-tier alternative | Hardware assumption |
|---|---|---|---|
| **RAG** | Compact 4B-class instruction-tuned model (Qwen family) at Q4_K_M; Llama-3 8B at 4-bit if corpus reasoning dominates | 8B–14B same family or 30B if budget allows | CPU or single consumer GPU, 8–16 GB RAM |
| **Open-ended conversational** | 7–9B instruction-tuned open model (Qwen/Llama/Gemma class) at Q4_K_M | Proprietary frontier API | Single GPU, 16–24 GB VRAM |
| **Customer support** | Qwen3.5-9B at Q4_K_M | Proprietary API with native tool calling | Single GPU, 16–24 GB VRAM |
| **Code assistant** | Repository-level leader in the 7–14B class at Q4_K_M | DeepSeek-V4-Pro / Qwen3.6-27B, or proprietary frontier | GPU, 24 GB VRAM or hosted API |
| **Edge / on-device** | 1–4B class (Llama 3.2 3B, Qwen3 1.7B/4B, Gemma 3 4B) at INT4/Q4_K_M | 7–8B on a local server over network | 4–8 GB unified memory |

### Ranking inversions to remember

- **Closed-book ≠ retrieval-augmented:** within the Qwen family, the smaller 4B model beat
  larger siblings under retrieval-augmented evaluation — retrieval shifts the job from
  recall to utilisation.
- **Bigger is not always better:** in the agentic customer-support benchmark, Qwen3.5-9B
  outperformed larger 14B open models under every judge.
- **Repository-level ≠ standalone code:** SWE-bench Verified and LiveCodeBench rank models
  differently; choose the benchmark that matches your use case and never average them.
- **Fit is a cliff, not a slope:** a 30B-class 4-bit model overflowed an 8 GB edge board
  entirely while running GPU-resident on a 16 GB unified-memory device.
- **Open-weight models lag closed models by roughly 2–6 months at release** (2024–2026
  analysis) and are substantially cheaper — often the economically correct choice.

---

## How this suite relates to this repository

The FAQ chatbot in this repository is deliberately **LLM-free in V1**: it uses
`sentence-transformers` embeddings, FAISS inner-product search on normalized vectors, and
SQLite as the system of record, with confidence bands and an honest fallback instead of
generation. The suite is background research for the roadmap's later directions — document
ingestion (V3) and a local LLM + RAG (V4) — and several of its engineering patterns echo
this codebase's design choices:

- **FAISS `IndexFlatIP` + L2 normalization** for cosine similarity (Paper 4, Pattern 2;
  see the walk-through's [FAISS chapter](../docs/walkthrough/05-faiss-and-the-index.md)).
- **A similarity floor and an explicit abstain path** before answering — the RAG analogue
  of this project's `SIMILARITY_THRESHOLD_LOW` fallback and unanswered-question logging
  (Paper 4, Pattern 2; see [Retrieval & Confidence](../docs/walkthrough/06-retrieval-and-confidence.md)).
- **Retrieval quality and faithfulness are separate failures:** this repo curates answers
  so it cannot fabricate; Paper 2 explains why a generative RAG system needs its own
  grounding and abstain safeguards.

If you extend this project toward a local LLM + RAG, start with Paper 3 for model choice,
Paper 4 for an implementation skeleton, Paper 5 for the cost and hardware envelope of CPU
inference, and Paper 6 for how to evaluate faithfulness and abstention before shipping.

---

## Selected external sources cited across the suite

The full reference list lives at the end of each paper. These are the most load-bearing
external works and documentation:

**Evaluation and benchmarks**

- [RAGAS: Automated Evaluation of Retrieval Augmented Generation](https://aclanthology.org/2024.eacl-demo.16/) (EACL 2024)
- [Holistic Evaluation of Language Models (HELM)](https://crfm.stanford.edu/helm/)
- [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685) (NeurIPS 2023)
- [G-Eval: NLG Evaluation using GPT-4 with Better Human Alignment](https://arxiv.org/abs/2303.16634) (EMNLP 2023)
- [SWE-bench: Can Language Models Resolve Real-World GitHub Issues?](https://arxiv.org/abs/2310.06770) (ICLR 2024)
- [LiveCodeBench: Holistic and Contamination Free Evaluation of LLMs for Code](https://arxiv.org/abs/2403.07974)
- [Evaluating LLMs as Agentic Workflow Executors in Real-World Customer Support Skills](https://export.arxiv.org/abs/2610.14346) (arXiv:2610.14346, 2026)
- [TruthfulQA: Measuring How Models Mimic Human Falsehoods](https://arxiv.org/abs/2109.07958) (ACL 2022)

**Quantization and inference performance**

- [LLM.int8(): 8-bit Matrix Multiplication for Transformers at Scale](https://arxiv.org/abs/2208.07339) (NeurIPS 2022)
- [GPTQ: Accurate Post-Training Quantization for Generative Pre-trained Transformers](https://arxiv.org/abs/2210.17323) (ICLR 2023)
- [AWQ: Activation-aware Weight Quantization for LLM Compression and Acceleration](https://arxiv.org/abs/2306.00978)
- [Roofline: An Insightful Visual Performance Model for Multiclass Computing Architectures](https://doi.org/10.1145/1498765.1498785) (CACM)
- [Efficiently Scaling Transformer Inference](https://arxiv.org/abs/2211.05102) (MLSys 2023)
- [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://arxiv.org/abs/2309.06180) (SOSP 2023)
- [DeepSpeed-Inference: Enabling Efficient Inference of Transformer Models at Unprecedented Scale](https://arxiv.org/abs/2207.00032) (SC22)
- [Sometimes Painful but Promising: Feasibility and Trade-Offs of On-Device Language Model Inference](https://doi.org/10.1145/3788870) (ACM TECS, 2026)

**Governance, tooling, and model documentation**

- [NIST AI Risk Management Framework (AI RMF 1.0)](https://doi.org/10.6028/NIST.AI.100-1)
- [NIST Generative Artificial Intelligence Profile (AI 600-1)](https://doi.org/10.6028/NIST.AI.600-1)
- [OWASP Top 10 for Large Language Model Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
- [Ollama](https://ollama.com/) · [llama.cpp](https://github.com/ggml-org/llama.cpp) · [FAISS](https://github.com/facebookresearch/faiss)
- Model cards: [Qwen](https://qwenlm.github.io/) · [Llama](https://www.llama.com/) · [Gemma](https://ai.google.dev/gemma) · [Mistral](https://mistral.ai/) · [Phi](https://huggingface.co/microsoft) · [DeepSeek](https://www.deepseek.com/)

---

## Provenance and caveats

- These six papers were split verbatim from the suite document *Choosing and Implementing
  Large Language Models for Chatbots* (Version 1.0, December 2026) and are kept in this
  folder for reference.
- Numeric targets in the suite carry one of four labels — **measured**,
  **vendor-published**, **projected**, or **illustrative assumption**. Treat projections as
  hypotheses to verify on your own hardware and workload.
- Licence terms should be verified against each publisher's current terms, per model size;
  benchmark performance is not evidence of production readiness.
- Paper 3's limitations section is the best summary of what the evidence cannot settle:
  fixed corpora and decoder settings, quantization moving targets, limited judge agreement,
  contamination concerns, aggregate leaderboards, and fast-changing model identities. Paper 6
  exists to close that gap with your own evaluation.

---

*Source: the `chatbot-papers.md` suite attachment · Suite version 1.0 (December 2026).*
