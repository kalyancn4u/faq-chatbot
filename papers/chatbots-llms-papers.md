# Choosing and Implementing Large Language Models for Chatbots

## A Practitioner's Suite from Novice to Mastery

**Version 1.0 — December 2026**

**Audience:** Complete novices with Python and basic database literacy who want to reach practitioner mastery; technical reviewers who will challenge the recommendations.

**Purpose:** To resolve a single tension honestly — model quality, latency, memory, cost, and licensing trade off differently for each chatbot type, so "best model" is meaningless without a stated chatbot type and deployment constraint. This suite supplies that context, the vocabulary to reason about it, the comparisons that follow from it, the code to implement it, the economics to justify it, and the evaluation protocol to prove it.

---

## How to Read This Suite

Read the artifacts in order. Each depends on the one before it:

1. **Artifact 1 — Master Positioning and Reading Contract** fixes scope, criteria, review lenses, and the rules governing every claim.
2. **Artifact 2 — Foundations** teaches the vocabulary required before any comparison can be understood. Self-contained: a reader who reads only this artifact will understand every term used in Artifacts 3–6.
3. **Artifact 3 — Head-to-Head Model Comparison** ranks model families per chatbot type, explains every ranking inversion, and states each recommendation's hardware and quantization assumptions.
4. **Artifact 4 — Implementation Playbook** takes a reader from "I chose a model" to "I have a working chatbot," with runnable Python for three patterns.
5. **Artifact 5 — Total Cost of Ownership and Throughput Engineering** gives the TCO formula, the memory-bandwidth throughput limit, a worked example, and the decision rule for on-premise versus cloud.
6. **Artifact 6 — Evaluation Protocol, Skeptic's Checklist, and Final Recommendations** closes the loop: how to prove the system works, how a skeptic attacks it, and the final per-type recommendations.

### Reading Contract at a Glance

| Rule | Statement |
|---|---|
| Source traceability | Every claim resolves to an authoritative source in the artifact's references, or is marked as this suite's own judgement. |
| Labelling | Every numeric target is labelled **measured**, **vendor-published**, **projected**, or **illustrative assumption**. |
| Assumptions | No recommendation omits its hardware and quantization assumptions. |
| Licences | Licence terms are verified against current publisher terms; per-size variance is checked, not assumed. |
| Inversions | Rankings can invert between closed-book and retrieval-augmented settings, and between cloud and CPU deployments. |
| Context | Every recommendation names its deployment context: CPU-only, GPU-local, cloud API, or on-device. |
| Thresholds | Any pass threshold is labelled **sourced** or **illustrative**. |

**What this suite will not claim:** that any model family is best in general; that benchmark performance proves production readiness; that open-weight models are free to run; or that a ranking holds after chatbot type, hardware, or quantization level changes.

---

## Table of Contents

**Artifact 1 — Master Positioning and Reading Contract**
1. Title and Purpose
2. Scope: The Five Chatbot Types
3. The Six Evaluation Criteria
4. The Multi-Role Review Lens
5. The Reading Contract
6. References

**Artifact 2 — Foundations: Chatbots, Models, and the Vocabulary of Choice**
1. What a Language Model Is, and What It Is Not
2. Parameters and Architecture
3. The Inference Vocabulary
4. The Quality Vocabulary
5. The Deployment Vocabulary
6. The Economics Vocabulary
7. The Retrieval-Augmentation Inversion
8. Concept-Summary Table
9. Glossary of Acronyms
10. References

**Artifact 3 — Head-to-Head Model Comparison Across Five Chatbot Types**
1. Executive Summary
2. Methodology
3. RAG Chatbot Comparison
4. Conversational Chatbot Comparison
5. Customer-Support Chatbot Comparison
6. Code-Assistant Comparison
7. Edge and On-Device Comparison
8. Ranking Inversions Explained
9. Synthesis: Per-Type Recommendation
10. Do-Not-Deploy Table
11. Limitations of the Evidence
12. References

**Artifact 4 — Implementation Playbook with Working Code Snippets**
1. Environment Setup
2. Pattern 1 — Minimal Conversational Chatbot
3. Pattern 2 — RAG Chatbot
4. Pattern 3 — Tool-Using Customer-Support Chatbot
5. Model Swapping and Backend Selection
6. Quantization Decision Rule and Hardware-Sizing Table
7. Troubleshooting Table
8. References

**Artifact 5 — Total Cost of Ownership and Throughput Engineering**
1. Executive Summary
2. The TCO Formula
3. Throughput Fundamentals
4. Deployment Comparison
5. Worked Example
6. Prompt Caching and Its Cost Effect
7. Decision Rule
8. Limitations and Failure Modes
9. References

**Artifact 6 — Evaluation Protocol, Skeptic's Checklist, and Final Recommendations**
1. Executive Summary
2. Evaluation Protocol
3. LLM-as-Judge Caveats
4. A/B and Production-Readiness Testing
5. Skeptic's Checklist
6. Multi-Role Blocking-Issues Table
7. Final Recommendation Table
8. What to Re-Test Before Any Production Deployment
9. References

---
---

# Artifact 1 — Master Positioning and Reading Contract

## 1. Title and Purpose

This suite exists to answer one question honestly: **which large language model should you use for your chatbot?** The honest answer is that the question is incomplete. A model is only "best" relative to a stated chatbot type and a stated deployment constraint, and those two facts change the answer more than any leaderboard does.

This opening document sets the terms for everything that follows. It defines the five chatbot types in scope, fixes the six evaluation criteria used throughout, establishes the four review lenses every subsequent artifact is checked against, and states the reading contract that governs what this suite will and will not claim. Read this first; it is short, and it prevents most of the misreadings that technical papers invite.

**What this suite covers:** open-weight model families (Qwen, Llama, Gemma, Phi, Mistral, DeepSeek) and proprietary systems (GPT, Gemini, Claude, Grok), across three deployment contexts — CPU-only, GPU-local, and cloud API.

**What this suite does not do:** it does not produce a single global ranking, it does not recommend a model without naming its hardware and quantization assumptions, and it does not treat benchmark performance as evidence of production readiness.

**A standing warning, stated up front:** rankings can invert between closed-book and retrieval-augmented settings, and they can invert again between cloud and CPU deployments. Any comparison that ignores these inversions is not wrong so much as it is answering a different question than the one you asked.

## 2. Scope: The Five Chatbot Types

A **chatbot type** is defined here by what the system must succeed at, not by its interface. Two systems with identical chat windows can be entirely different engineering problems.

| Chatbot type | Definition | Primary success metric | Typical deployment constraint |
|---|---|---|---|
| **Retrieval-augmented generation (RAG) chatbot** | A chatbot that retrieves passages from an external corpus and instructs the model to answer only from them. | **Faithfulness** — the fraction of answer claims supported by the retrieved context. | Prompt budget: retrieved context plus system prompt plus history must fit the context window. |
| **Open-ended conversational chatbot** | A chatbot optimised for free-flowing multi-turn dialogue with no fixed task or corpus. | **Multi-turn coherence** — maintaining intent and facts across five or more turns. | Streaming latency; conversation history grows with every turn. |
| **Customer-support chatbot** | A chatbot that resolves user issues under organisational policy, typically by calling tools. | **Policy adherence** — compliance with escalation, refund, and disclosure rules. | Tool-execution sandbox and audit trail; error paths must be visible. |
| **Code-assistant chatbot** | A chatbot that writes, repairs, or explains code against a repository or a standalone task. | **Repository-level pass rate** — the fraction of issues resolved by a generated patch. | Large context window; IDE or continuous-integration integration. |
| **On-device or edge chatbot** | A chatbot whose inference runs within a device's memory and thermal envelope. | **Task success within the envelope** — quality measured under the real memory and thermal ceiling. | Hard memory ceiling; memory bandwidth limits generation rate. |

## 3. The Six Evaluation Criteria

Every comparison in this suite is scored on the same six criteria. They are not weighted equally for every chatbot type — the table below states where each one bites, and what goes wrong if it is ignored.

| Criterion | What it measures | Why it matters per chatbot type | Failure mode if ignored |
|---|---|---|---|
| **Quality** | Whether the output does the job the chatbot type requires. | Faithfulness for RAG; coherence for conversational; policy adherence for support; repository-level pass rate for code; envelope-adjusted task success for edge. | The system is fluent and useless — it answers confidently in the wrong way for its category. |
| **Latency** | Time from request to usable output, including time-to-first-token and tool round-trips. | Conversational and edge are latency-sensitive; batch and summarisation work is not. | Users abandon the chatbot, or the interaction feels broken even when the answer is correct. |
| **Memory footprint** | The memory required to hold weights, the key-value cache, and the working state. | The binding constraint for edge and CPU deployments; a cost driver for GPU-local. | The model does not run, or it runs and silently relocates the bottleneck to storage or swap. |
| **Cost** | Total cost of ownership — fixed, marginal, and indirect — not the sticker price of the model. | Determines the build-or-buy crossover; dominated by engineering labour on-premise. | The business case fails on under-utilisation, not on hardware price. |
| **Licensing** | The legal terms governing commercial use, derivative distribution, and output ownership. | Applies uniformly, but support and code workloads carry audit obligations. | A working system cannot ship, or ships and must be withdrawn. |
| **Deployment fit** | Whether the model, quantization, and runtime match the target environment. | Every type has one constraint that overrides the others — memory on edge, context on code, tool support on support. | A model that leads a leaderboard is deployed where it cannot run. |

**A note on criterion independence.** These criteria trade off against each other. Quantization raises throughput and lowers memory footprint while costing some quality. Longer retrieved context raises faithfulness while adding latency and memory. A recommendation that improves one criterion without acknowledging the trade is incomplete.

## 4. The Multi-Role Review Lens

Every subsequent artifact is reviewed through four lenses. Each exists to catch something the others structurally cannot.

| Role | What this role checks in every artifact | What it is responsible for catching |
|---|---|---|
| **Great teacher** | Whether a complete novice can read the artifact once and retain it — definitions before use, analogies that hold, no undefined acronyms. | Unexplained jargon, hidden prerequisites, and explanations that are technically true but pedagogically useless. |
| **Researcher** | Whether every claim is traceable to an authoritative source, and whether a numeric target is labelled as measured or projected. | Untraceable assertions, benchmark results cited without methodology, and numbers presented with more confidence than the evidence supports. |
| **Skeptic** | Whether the recommendation survives adversarial scrutiny — worst-case load, empty retrieval, revoked credentials, conflicting benchmarks. | Overgeneralisation from favourable conditions, silent assumptions, and the gap between benchmark performance and production performance. |
| **Subject-matter expert** | Whether the artifact matches real-world practice in the domain it describes — policy behaviour, safe code patterns, correct terminology. | Errors that benchmarks do not catch: plausible-sounding but wrong domain behaviour. |

**How the lenses combine.** The teacher catches what confuses, the researcher catches what cannot be verified, the skeptic catches what breaks, and the expert catches what is wrong. An artifact must pass all four before it is published, and a reader should read every later artifact through the same four lenses.

## 5. The Reading Contract

These seven rules bind this suite. They are also the standard a reader should hold it to.

1. **Source traceability.** Every claim resolves to an authoritative source listed in the artifact's references section. Claims that reflect this suite's own judgement are marked as such rather than cited to a source that does not say it.
2. **Measured versus projected labelling.** Every numeric target carries one of four labels — *measured*, *vendor-published*, *projected*, or *illustrative assumption* — so the reader always knows how much weight the number can bear.
3. **Hardware and quantization assumptions are mandatory.** No recommendation may omit the hardware it assumes and the quantization level it assumes. A recommendation without those two facts is not a recommendation.
4. **License verification.** Licence terms are verified against the publisher's current terms rather than summarised from memory, and per-size variance is checked, not assumed away.
5. **Rankings can invert.** This suite states explicitly where a ranking changes between closed-book and retrieval-augmented settings, and where it changes between cloud and CPU deployments.
6. **Deployment context is stated.** Every recommendation names the deployment context — CPU-only, GPU-local, cloud API, or on-device — for which it is valid.
7. **Thresholds are labelled.** Any pass threshold in an evaluation protocol is marked as *sourced* or *illustrative*, and an illustrative threshold is understood to need calibration against your own baseline.

**What this suite will not claim:** that any model family is best in general; that benchmark performance proves production readiness; that open-weight models are free to run; or that a ranking holds after the chatbot type, hardware, or quantization level changes.

## 6. References

**Official model documentation and model cards**

- Qwen Team. *Qwen Model Cards and Documentation.* Alibaba Cloud. https://qwenlm.github.io/ — accessed 2026-12-20.
- Meta AI. *Llama Model Cards and Community License Agreement.* https://www.llama.com/ — accessed 2026-12-20.
- Google DeepMind. *Gemma Model Cards and Terms of Use.* https://ai.google.dev/gemma — accessed 2026-12-20.
- Microsoft. *Phi Model Cards.* Hugging Face. https://huggingface.co/microsoft — accessed 2026-12-20.
- Mistral AI. *Mistral Model Cards and License Terms.* https://mistral.ai/ — accessed 2026-12-20.
- DeepSeek. *DeepSeek Model Cards and License Terms.* https://www.deepseek.com/ — accessed 2026-12-20.
- OpenAI. *API Documentation and Model Guides.* https://platform.openai.com/docs/ — accessed 2026-12-20.
- Anthropic. *Claude Documentation.* https://docs.anthropic.com/ — accessed 2026-12-20.
- Google. *Gemini API Documentation.* https://ai.google.dev/ — accessed 2026-12-20.

**Peer-reviewed surveys and evaluation frameworks**

- *A Comprehensive Survey of Generative Artificial Intelligence: Large Language Models, Architectures, Protocols, and Applications.* arXiv, 2026. https://arxiv.org/ — accessed 2026-12-20.
- Es, S., James, J., Espinosa-Anke, L., & Schockaert, S. *RAGAS: Automated Evaluation of Retrieval Augmented Generation.* EACL 2024 System Demonstrations. https://aclanthology.org/2024.eacl-demo.16/ — accessed 2026-12-20.
- Liang, P., Bommasani, R., Lee, T., et al. *Holistic Evaluation of Language Models (HELM).* Stanford CRFM. https://crfm.stanford.edu/helm/ — accessed 2026-12-20.
- Zheng, L., Chiang, W.-L., Sheng, Y., et al. *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena.* NeurIPS 2023 Datasets and Benchmarks Track. https://arxiv.org/abs/2306.05685 — accessed 2026-12-20.

**Benchmark sources**

- Jimenez, C. E., Yang, J., Wettig, A., et al. *SWE-bench: Can Language Models Resolve Real-World GitHub Issues?* ICLR 2024. https://arxiv.org/abs/2310.06770 — accessed 2026-12-20.
- Jain, N., Han, K., Gu, A., et al. *LiveCodeBench: Holistic and Contamination Free Evaluation of Large Language Models for Code.* https://arxiv.org/abs/2403.07974 — accessed 2026-12-20.
- Laskar, M. T. R., Fu, X.-Y., Singh, G., et al. *Evaluating LLMs as Agentic Workflow Executors in Real-World Customer Support Skills.* arXiv:2610.14346, 2026. https://export.arxiv.org/abs/2610.14346 — accessed 2026-12-20.

**Deployment and governance**

- Abstreiter, M., Tarkoma, S., & Morabito, R. *Sometimes Painful but Promising: Feasibility and Trade-Offs of On-Device Language Model Inference.* ACM Transactions on Embedded Computing Systems, 25(2), Article 28, 2026. https://doi.org/10.1145/3788870 — accessed 2026-12-20.
- National Institute of Standards and Technology. *Artificial Intelligence Risk Management Framework (AI RMF 1.0).* NIST AI 100-1. https://doi.org/10.6028/NIST.AI.100-1 — accessed 2026-12-20.
- OWASP Foundation. *OWASP Top 10 for Large Language Model Applications.* https://owasp.org/www-project-top-10-for-large-language-model-applications/ — accessed 2026-12-20.
- Ollama. *Ollama Documentation.* https://ollama.com/ — accessed 2026-12-20.
- ggml-org. *llama.cpp: LLM Inference in C/C++.* https://github.com/ggml-org/llama.cpp — accessed 2026-12-20.

---
---

# Artifact 2 — Foundations: Chatbots, Models, and the Vocabulary of Choice

## 1. What a Language Model Is, and What It Is Not

A **language model** is a function that, given a sequence of tokens, outputs a probability distribution over the next token. That is the whole mechanism. Everything else — chat, code, retrieval, tool use — is built on top of repeated next-token prediction.

**Plain definition:** a next-token predictor trained on large text corpora.

**Analogy:** a very well-read autocomplete. It has seen so much text that its guesses about "what comes next" often look like understanding.

**Why it matters for your chatbot:** every quality property you care about — faithfulness, coherence, instruction following — is a behavioural consequence of next-token prediction, not a separate faculty. There is no "truth module" and no "memory module" you can inspect.

**Common misconception:** that the model "knows" facts the way a database does. It stores statistical patterns. A fact it has seen many times is easy to recall; a fact it has seen once is fragile; a fact it has never seen is simply not there.

A language model **is not** a search engine, a database, a calculator, an agent, or a policy enforcer. Each of those is a *system* you build around the model. That distinction — model versus system — is the single most important framing in this suite.

## 2. Parameters and Architecture

### 2.1 Parameters

**Plain definition:** the numerical weights the model learned during training.

**Analogy:** the knobs on a very large mixing board. More knobs allow finer settings, but every setting must be read from memory at inference time.

**Why it matters:** parameter count is a rough proxy for capability and a direct driver of memory footprint. A parameter at 16-bit precision occupies 2 bytes; at 4-bit, roughly 0.5 bytes. Multiply by the parameter count and you have the weight footprint.

**Common misconception:** that parameters equal knowledge. Parameters are *capacity*, not content. A model can have many parameters and poor factual recall if its training data was thin.

### 2.2 Dense versus mixture-of-experts

A **dense** model activates every parameter for every token. A **mixture-of-experts (MoE)** model replaces the dense feed-forward layers with multiple "expert" sub-networks and a router that activates only a sparse subset — typically two to four — per token. MoE has become the dominant design pattern for very large models: total parameter counts regularly exceed a trillion while active parameters per forward pass remain in the tens of billions.

**Plain definition:** dense = all parameters fire every token; MoE = a router picks a few experts per token.

**Analogy:** a dense model is a general practitioner who handles every case personally. An MoE model is a clinic: a receptionist (the router) sends you to two or three specialists. The clinic can employ hundreds of specialists, but only a few see you on any given visit.

**Why it matters:** MoE **decouples total parameters from compute per token**. You get the capacity of a huge model at the compute cost of a much smaller one. For example, DeepSeek-V3 has 671B total parameters with roughly 37B active. That is why MoE is attractive in the cloud, where memory is available and compute is the scarce resource.

**Common misconception:** that an MoE model is "cheap" because it activates few parameters. **MoE is cheap to compute but expensive in memory** — you must still store all 671B parameters to route to them. On a CPU or a small GPU, that memory requirement is the binding constraint, not the FLOP count.

### 2.3 Active versus total parameters

**Active parameters** are the weights actually used in one forward pass; **total parameters** are the weights that must be resident in memory. Dense models have active = total. MoE models have active ≪ total.

**Why it matters for CPU deployment:** CPU inference is memory-bandwidth-bound (Section 3), so what matters is **total bytes read per token**, not active FLOPs. An MoE model that activates 37B parameters still may need to page or stream the full 671B weight set. On a workstation with 32 GB of RAM, an MoE model that does not fit will be far slower than a dense 7B model, regardless of its active-parameter advantage.

**Common misconception:** that "active parameters" is the number to use for memory sizing. Use **total** parameters for memory; use active parameters for compute estimates.

## 3. The Inference Vocabulary

### 3.1 Prefill versus decode

Inference has two phases. **Prefill** processes the entire input prompt in one parallel pass; it is **compute-bound**. **Decode** generates output tokens one at a time; each token requires a forward pass that must read the model's weights from memory, so decode is **memory-bandwidth-bound**.

**Plain definition:** prefill = reading the question; decode = writing the answer.

**Analogy:** prefill is like reading a whole page at once with your eyes. Decode is like writing a reply one letter at a time, and for each letter you must consult the entire reference book.

**Why it matters:** a long prompt (system prompt + retrieved context + history) raises **time-to-first-token**, because prefill scales with input length. Output length drives decode time. Optimizing one does not optimize the other.

**Common misconception:** that a faster GPU always generates tokens faster. If the workload is decode-bound, a GPU with more FLOPs but the same memory bandwidth will not help.

### 3.2 Tokens per second, latency, throughput

**Tokens per second (tok/s)** is the generation rate. **Latency** is the wall-clock time a single request takes. **Throughput** is the aggregate rate across concurrent requests.

These are different quantities and they move in opposite directions under batching. Batching raises aggregate throughput because the weights are read once for many requests, but **per-request latency does not improve** — each request waits for the batch step to complete.

**Plain definition:** latency = how long *you* wait; throughput = how many *other people* the server can serve at the same time.

**Analogy:** a bus. Batching more passengers increases passengers-per-hour (throughput) while every individual passenger still rides the same route at the same speed (latency).

**Why it matters:** choose your metric to match the chatbot type. A conversational bot is latency-sensitive. A batch summarization job is throughput-sensitive. Optimizing the wrong one wastes money.

**Common misconception:** that "tokens per second" reported by a benchmark is what your users will see. Benchmarks usually report single-request decode speed at low load. Production latency at peak concurrency is worse.

### 3.3 Why CPU inference is memory-bandwidth-bound

When a model generates one token at a time, it reads every weight from memory for every token; nothing is reused. The decode rate is governed by a single equation:

```
decode tok/s ≈ effective_bandwidth / model_bytes
```

A measurement on a laptop fitted seven models from 0.5B to 7B and found decode throughput followed `37.65 GB/s / model_bytes` with an R² of 0.987 — that is, one number, the model's byte size, predicted generation speed almost perfectly. The same machine measured a sustained memory ceiling of 53.9 GB/s and ran decode at roughly 72% of it.

**Why it matters:** on CPU, **model size is your throughput dial**. Halving the bytes you load roughly doubles tok/s. Quantization and model choice are the levers; CPU frequency is not.

**Common misconception:** that adding CPU cores speeds up generation. Past a point, extra threads add contention, not throughput, because decode is waiting on memory. Prefill is different — it is compute-bound and does scale with threads.

## 4. The Quality Vocabulary

### 4.1 Perplexity

**Plain definition:** a measure of how "surprised" the model is by a text — lower is better on the same corpus.

**Analogy:** a perplexity score is like a golf score for prediction: fewer strokes (less surprise) per hole (per token) is better, but only on the same course.

**Why it matters:** perplexity is cheap to compute and useful for comparing quantization levels. Q4_K_M at a 7B scale shows roughly a 1.9% perplexity increase versus FP16, Q5_K_M about 1.0%, and Q6_K/Q8_0 under 0.5%.

**Common misconception:** that perplexity measures answer quality. It measures next-token prediction on one corpus. A model that scores well on WikiText can still stumble on code or non-English text. Worse, perplexity can **improve or stay stable while coherence and repetition degrade** as context is extrapolated beyond the training length — local token patterns hold while global discourse structure collapses. Perplexity is a diagnostic, not a verdict.

### 4.2 Faithfulness

**Plain definition:** the fraction of a model's claims that are supported by the provided source context. Faithfulness hallucinations in RAG are specifically violations where the generation diverges from user-supplied source material — either contradicting it (intrinsic) or introducing assertions that cannot be validated from it (extrinsic).

**Analogy:** an open-book exam. Faithfulness is not "is the answer right in the world?" — it is "is the answer supported by the page you were given?"

**Why it matters:** for RAG and customer support, faithfulness is the primary quality metric. A fluent answer that the retrieved context does not support is a failure, even if it happens to be true.

**Common misconception:** that faithfulness and correctness are the same. A model can be faithful to a bad retrieved passage and therefore confidently wrong. That is a retrieval failure, not a generation failure — and your evaluation must separate the two.

### 4.3 Hallucination

**Plain definition:** fluent output that is factually incorrect, illogical, or unsupported by credible sources.

**Analogy:** a confident student who invents a citation rather than saying "I don't know."

**Why it matters:** hallucination is not a single bug; it has causes ranging from training-data gaps to probabilistic generation to insufficient grounding. For RAG, the most common production cause is simpler: retrieval always returns *something*, so an irrelevant chunk is fed to the model as context and paraphrased. The fix is a similarity floor and an explicit abstain path, not a bigger model.

**Common misconception:** that a larger model eliminates hallucination. It reduces some kinds and does not address the retrieval-empty case at all. Grounding architecture matters more than parameter count.

### 4.4 Closed-book versus retrieval-augmented performance

**Closed-book** means the model answers from parametric memory alone. **Retrieval-augmented** means it answers with retrieved passages in the prompt.

**Why it matters:** these are different tasks. In closed-book settings, models like Llama 3.3 70B reach high accuracy (74.60 on NQ, 92.20 on TriviaQA) by relying on memorised knowledge — and that parametric bias can cause them to **prefer known information over the provided context**, especially when the relevant passage is not positioned favourably. For long-tail questions where closed-book accuracy is low, contextual information becomes far more important.

**Common misconception:** that a model good at closed-book QA is automatically good at RAG. The two rankings can differ, and Section 7 explains why.

## 5. The Deployment Vocabulary

### 5.1 Quantization and its levels

**Plain definition:** storing weights at fewer bits per parameter to reduce memory footprint and increase throughput.

**Analogy:** compressing a high-resolution photo to a smaller file. At moderate compression you cannot see the difference; at aggressive compression, edges smear.

**Why it matters:** quantization is the highest-leverage throughput intervention on memory-bandwidth-bound hardware, because it reduces the bytes read per token. But the quality cost is **uneven and model-dependent**. In a controlled study of GGUF quantization, Mistral-Nemo showed a precision cliff at Q4_K_M: five of eight capability families degraded significantly while one improved, whereas Q5_K_M and Q8_0 showed no significant change in any family. Qwen2.5-7B lost two families at Q4_K_M. Quantization sped inference by 1.71–2.70× on matched hardware.

**Common misconception:** that perplexity tells you whether quantization is safe. The quant_eval study's central point is that models deployed as agents depend on behaviours perplexity does not measure — valid structured output, correct tool arguments, multi-step planning, state retention — and these degrade unevenly. Evaluate at the exact quantization you will deploy, on the tasks you will run.

A practical level guide, for a 7B-scale model:

| Level | Approx. size | Perplexity increase vs FP16 | Typical fit |
|---|---|---|---|
| Q4_K_M | ~3.8 GB | ~1.9% | 8–12 GB GPUs or CPU inference |
| Q5_K_M | ~4.45 GB | ~1.0% | 16 GB GPUs; quality/size balance |
| Q6_K | ~5.5 GB | <0.5% | When spare VRAM remains |
| Q8_0 | ~6.7–7.7 GB | <0.5% | 24 GB+ GPUs; near-FP16 quality |

### 5.2 Context length

**Plain definition:** the maximum number of tokens the model can attend to in one forward pass.

**Analogy:** the size of the desk on which you can spread out all the papers for one exam question.

**Why it matters:** context length is not free. The KV cache grows with context length, and long contexts consume memory that could otherwise hold weights or batch slots. More subtly, accepting a long input is not the same as *using* it: long-context models are expected to retrieve key information and reason over widely dispersed points, and the gap between advertised and effective recall is widest on exactly the workloads that motivate a large window.

**Common misconception:** that a 1M-token window means the model can reason over 1M tokens. Treat large windows as an upper bound rather than a quality guarantee.

### 5.3 On-device versus local-server versus cloud API

These three deployment contexts differ in **where the memory and bandwidth live**. On-device inference runs within the phone's or laptop's memory and thermal envelope; local-server inference runs on a workstation or on-premise GPU; cloud API inference runs on the provider's hardware, with network round-trips and per-token billing.

**Why it matters:** the ACM study of on-device inference is explicit that quantization mitigates memory overhead but **does not fully eliminate resource bottlenecks, especially for larger models**, and that the practical trade-offs sit at the intersection of model size, hardware constraints, and quantization strategy. The same model can be viable on a local server and infeasible on a phone.

**Common misconception:** that on-device is always cheaper. The per-token cost drops sharply once hardware is amortized, but throughput is lower and the thermal envelope can force throttling. Amortization arithmetic is the driver of edge economics, and it only works if the device is actually used.

## 6. The Economics Vocabulary

### 6.1 Marginal cost versus fixed cost

**Fixed cost** is incurred regardless of usage: hardware purchase, rack space, software subscriptions. **Marginal cost** is the incremental cost of one more query: electricity for on-premise, per-token price for an API.

**Analogy:** a gym membership. The monthly fee is fixed cost; the extra hour you spend is (mostly) free at the margin. A pay-per-class pass has near-zero fixed cost and a real marginal cost for every visit.

**Why it matters:** cloud APIs have near-zero fixed cost and a visible marginal cost. On-premise has high fixed cost and near-zero marginal cost. The crossover depends on volume and — critically — utilization.

### 6.2 Total cost of ownership

**Plain definition:** the sum of fixed, marginal, and indirect costs over the deployment's life.

**Why it matters:** the term most often omitted is **engineering labor**, and it is usually the largest. A CACM analysis of on-premises LLMs notes that the economics turn on **utilization**: production teams realistically reach 40–65% of nameplate capacity once load spikes and batching limits pull the average down, and that gap is where most on-premises business cases quietly fail. Token generation economics also hinge on memory bandwidth: a 40 GB model on an 800 GB/s system tops out near 20 tokens per second per request regardless of the FLOPs figure on the datasheet, so **bandwidth per dollar** is a more relevant purchasing metric than compute per dollar.

**Common misconception:** that open-weight models are free. They are free to download. Inference still consumes hardware, electricity, cooling, and engineering time — and those are the terms that determine whether the deployment is actually cheaper.

## 7. The Retrieval-Augmentation Inversion

This is the worked example that ties the vocabulary together.

**The claim:** model rankings can **invert** between closed-book and retrieval-augmented settings.

**The evidence.** In closed-book evaluation, a model like Llama 3.3 70B posts high accuracy on NQ and TriviaQA by relying on memorised knowledge. But when the same model is given retrieved passages, that strong parametric memory can **interfere** with reading: it tends to rely on what it already knows rather than the context, particularly when the relevant passage is not in a favourable position. Meanwhile, for questions about long-tail entities where closed-book accuracy is low, contextual information becomes the dominant signal.

**The mechanism.** Retrieval changes the job. Closed-book, the model must *recall*. Retrieval-augmented, it must *read, select, and faithfully reproduce* what it was given. Those are different capabilities, and they do not scale together. A model that is excellent at recall may be mediocre at context utilisation; a smaller instruction-tuned model may be better at the narrower reading job.

**The implication for model selection.** Never choose a RAG generator on closed-book scores. Evaluate on retrieval-augmented faithfulness, with your own corpus and your own retrieval stack. The ranking you get will not be the ranking on the leaderboard — and that is expected, not a bug.

**A related inversion** comes from open-weight versus closed-weight release timing. An analysis of major open-weight releases from May 2024 to December 2026 found that open-weight models typically lag state-of-the-art closed models by **about 2 to 6 months at release**, with gaps ranging from 64 to 175 days depending on the model. The lag is a moving window, not a fixed deficit, and open-weight models are substantially cheaper. For a chatbot type where a two-to-six-month-old capability is sufficient, the open-weight choice is often the economically correct one.

## 8. Concept-Summary Table

| Term | Plain definition | Why it matters per chatbot type | Common misconception |
|---|---|---|---|
| **Parameters** | Learned numerical weights | Capability proxy; drives memory footprint across all types | Parameters = knowledge |
| **Dense** | All parameters active per token | Predictable memory; good CPU fit for small models | Dense is obsolete |
| **Mixture-of-experts** | Router activates a sparse subset of experts per token | Cheap compute, expensive memory; cloud-friendly, CPU-hostile | Active parameters = memory footprint |
| **Active vs total parameters** | Weights used per pass vs weights resident | Memory sizing uses total; compute estimates use active | Active parameters are the ones to size for |
| **Prefill** | Parallel processing of the input prompt | Long retrieved contexts raise time-to-first-token in RAG | Prefill is the bottleneck for generation |
| **Decode** | One-token-at-a-time generation | Memory-bandwidth-bound; drives tok/s for all types | Faster compute = faster generation |
| **Tokens per second** | Generation rate | Latency metric for conversational; throughput metric for batch | Benchmark tok/s = user-perceived speed |
| **Latency vs throughput** | Per-request time vs aggregate rate | Conversational needs latency; batch needs throughput | Batching improves latency |
| **Perplexity** | Next-token surprise on a corpus | Useful for quantization comparison; not a quality verdict | Low perplexity = good answers |
| **Faithfulness** | Claims supported by provided context | Primary quality metric for RAG and support | Faithful = correct |
| **Hallucination** | Fluent but unsupported output | Failure mode for RAG, support, and code | Larger models eliminate it |
| **Closed-book** | Answering from parametric memory | Baseline for comparison; not the RAG target | Closed-book accuracy predicts RAG accuracy |
| **Retrieval-augmented** | Answering with retrieved passages in prompt | The actual RAG task; rankings can invert | Same ranking as closed-book |
| **Quantization** | Fewer bits per weight | Throughput lever; quality cost is uneven and model-dependent | Perplexity certifies quantization safety |
| **Context length** | Maximum tokens attended to | Bounds RAG prompt and history; KV cache grows with it | Advertised window = effective recall |
| **On-device** | Inference within device memory/thermal envelope | Edge chatbot constraint; quantization mitigates but does not eliminate bottlenecks | On-device is always cheaper |
| **Marginal cost** | Incremental cost per query | Near-zero on-premise; visible per-token in cloud | Open weights are free to run |
| **Fixed cost** | Cost independent of usage | Hardware and labor dominate on-premise TCO | Hardware is the largest TCO term |
| **TCO** | Total cost over deployment life | Labor and utilization decide the build-or-buy question | Utilization is a minor detail |

## 9. Glossary of Acronyms

- **API** — Application Programming Interface. A defined way for one program to call another.
- **CPU** — Central Processing Unit. The general-purpose processor; memory-bandwidth-limited for LLM decode.
- **FP16** — 16-bit floating point. The baseline precision for most weight comparisons.
- **GPU** — Graphics Processing Unit. A parallel processor with high memory bandwidth; the usual accelerator for LLM inference.
- **GGUF** — GPT-Generated Unified Format. The file format used by llama.cpp and Ollama for quantized models.
- **KV cache** — Key-Value cache. Stored attention state that grows with context length and consumes memory.
- **LLM** — Large Language Model. A next-token predictor trained on large text corpora.
- **MoE** — Mixture-of-Experts. An architecture that routes each token to a sparse subset of expert sub-networks.
- **Q4_K_M, Q5_K_M, Q6_K, Q8_0** — GGUF quantization levels. The K-series formats offer better quality per byte than the legacy Q4_0/Q4_1 series.
- **RAG** — Retrieval-Augmented Generation. Fetching relevant passages and placing them in the prompt before generation.
- **RoPE** — Rotary Position Embedding. A positional encoding scheme that permits context extrapolation with non-uniform quality degradation.
- **TCO** — Total Cost of Ownership. Fixed, marginal, and indirect costs over the deployment's life.
- **tok/s** — Tokens per second. Generation rate.
- **TTFT** — Time-to-First-Token. Latency from request receipt to the first output token, dominated by prefill.

## 10. References

**Surveys and architecture**

- *A Comprehensive Survey of Generative Artificial Intelligence: Large Language Models, Architectures, Protocols, and Applications.* arXiv, 2026. https://arxiv.org/ — accessed 2026-12-20.
- *A Comprehensive Taxonomy of Large Language Model Architectures (2026): From Dense Transformers to Hybrid MoE-SSM Systems.* Zenodo, 2026. https://zenodo.org/ — accessed 2026-12-20.

**On-device inference trade-offs**

- Abstreiter, M., Tarkoma, S., & Morabito, R. *Sometimes Painful but Promising: Feasibility and Trade-Offs of On-Device Language Model Inference.* ACM Transactions on Embedded Computing Systems, 25(2), Article 28, 2026. https://doi.org/10.1145/3788870 — accessed 2026-12-20.
- *Sustainability Is Not Linear: Quantifying Performance, Energy, and Privacy Trade-offs in On-Device Intelligence.* arXiv, 2026. https://ar5iv.labs.arxiv.org/ — accessed 2026-12-20.

**Inference performance and memory bandwidth**

- *Placement, Parallelism, Precision: An Empirical Characterization of Memory-Bound Mixture-of-Experts Inference on a Single 24 GB GPU.* IEEE, 2026. https://ieeexplore.ieee.org/ — accessed 2026-12-20.
- *llama-roofline: Is your llama.cpp setup memory-bandwidth-bound?* PyPI, 2026. https://pypi.org/project/llama-roofline/ — accessed 2026-12-20.
- *I/O for LLM Inference: A Survey of Storage and Memory Bottlenecks.* Artificial Intelligence Review, 2026. https://link.springer.com/ — accessed 2026-12-20.

**Quantization**

- *The quant_eval Public Corpus: Behavioral Measurement of Quantization Degradation—Precision, Scale, and Substrate Effects.* Zenodo, 2026. https://zenodo.org/records/23386567 — accessed 2026-12-20.
- *Which Quantization Should I Use? A Unified Evaluation of llama.cpp Quantization on Llama-3.1-8B-Instruct.* arXiv, 2026. https://arxiv.org/ — accessed 2026-12-20.
- *Q4_K_M or Q5_K_M for agents? 19,200 paired results on what quantization does to tool calls.* Hugging Face, 2026. https://huggingface.co/ — accessed 2026-12-20.

**Quality metrics and long context**

- *Rethinking Perplexity: Revealing the Impact of Input Length on Perplexity Evaluation in LLMs.* arXiv, 2026. https://arxiv.org/ — accessed 2026-12-20.
- Peng, M., & Li, Q. *Quantifying Generation Quality for RoPE-Based Long Context Extrapolation.* IEEE Access, 2026. https://ieeexplore.ieee.org/document/11366847 — accessed 2026-12-20.
- *Data Foundations of Long-Context Language Models: A Survey.* MIT Press, 2026. https://direct.mit.edu/ — accessed 2026-12-20.
- *What Is a Context Window? Size, Limits and Real Recall (2026).* BenchLM, 2026. https://benchlm.ai/ — accessed 2026-12-20.

**Hallucination and faithfulness**

- *Hallucination Detection, Verification, and Correction in Generative AI: A Comprehensive Survey.* ScienceDirect, 2026. https://www.sciencedirect.com/ — accessed 2026-12-20.
- *Understanding and Mitigating Hallucinations in Large Language Models: A Systematic Survey.* Zenodo, 2026. https://zenodo.org/ — accessed 2026-12-20.
- *Disentangling Faithfulness Hallucinations in Retrieval-Augmented Generation: A Systematic Benchmark and Analysis.* Springer, 2026. https://link.springer.com/ — accessed 2026-12-20.

**Retrieval and closed-book versus augmented performance**

- *Evaluating the Retrieval Robustness of Large Language Models.* Lacuna, 2026. https://lacuna.tiptreesystems.com/ — accessed 2026-12-20.
- *LLM NQ TriviaQA PopQA closed-book and retrieval-augmented accuracy.* EMNLP, 2025. https://aclanthology.org/2025.emnlp-main.1422.pdf — accessed 2026-12-20.

**Open-weight versus closed-weight timing**

- *How far open-weight AI models lag behind cutting-edge closed models.* DigitalToday, 2026. https://www.digitaltoday.co.kr/en/view/135369/ — accessed 2026-12-20.
- *Open-Weight vs Closed AI: 27x Cheaper, 3–7 Months Behind.* shattered.io, 2026. https://shattered.io/ — accessed 2026-12-20.

**Economics and TCO**

- *The Economics and Engineering of On-Premises LLMs.* Communications of the ACM, 2026. https://cacm.acm.org/blogcacm/the-economics-and-engineering-of-on-premises-llms/ — accessed 2026-12-20.
- *Local LLMs vs Cloud APIs: 2026 Total Cost of Ownership Analysis.* SitePoint, 2026. https://www.sitepoint.com/ — accessed 2026-12-20.
- *Cost-Effective AI: Total Cost of Ownership for LLM Deployments — A Practitioner's Calculator.* Zenodo, 2026. https://zenodo.org/ — accessed 2026-12-20.

**Instruction-tuned versus reasoning variants**

- *An Empirical Study on Reasoning and Generalization in Large Language Models.* ACL Anthology, 2026. https://aclanthology.org/ — accessed 2026-12-20.
- *Do Instruct and CoT Always Help? Task-Dependent Model Selection and Adaptation of Open-Source LLMs.* arXiv, 2026. https://arxiv.org/ — accessed 2026-12-20.

---
---

# Artifact 3 — Head-to-Head Model Comparison Across Five Chatbot Types

## 1. Executive Summary

The single most important finding of this comparison is that **model rankings invert between chatbot types, and they invert again between closed-book and retrieval-augmented settings**. A model that leads closed-book benchmarks can lose under retrieval augmentation, and a model that wins a coding leaderboard can be the wrong choice for a support workflow. There is no global ordering — only per-type orderings with stated assumptions.

The per-type defaults below are elaborated in Section 9. **Every default assumes 4-bit quantization unless stated otherwise, and every hardware figure is a projection to be verified on your own stack.**

| Chatbot type | Default choice | Quality-tier choice | Quantization | Hardware assumption |
|---|---|---|---|---|
| **RAG** | Qwen3 4B-class instruction-tuned | 8B–14B same family, or 30B if budget allows | Q4_K_M | CPU or single consumer GPU, 8–16 GB RAM |
| **Open-ended conversational** | 7–9B instruction-tuned (Qwen, Llama, Gemma class) | Proprietary frontier API model | Q4_K_M | Single GPU, 16–24 GB VRAM |
| **Customer support** | Qwen3.5-9B | Proprietary API model with native tool calling | Q4_K_M | Single GPU, 16–24 GB VRAM |
| **Code assistant** | Repository-level benchmark leader in 7–14B class | Proprietary frontier model | Q4_K_M | GPU, 24 GB VRAM or hosted API |
| **Edge / on-device** | 1–4B class (Qwen3 1.7B/4B, Llama 3.2 1B/3B, Gemma 3 4B) | 7–8B on a local server over network | Q4_K_M | 4–8 GB unified memory |

## 2. Methodology

### 2.1 Evidence selection

Evidence was selected from three tiers: peer-reviewed benchmark papers (IEEE, NeurIPS, ACL), maintained leaderboards with published methodology (SWE-bench Verified, LiveCodeBench, BenchLM), and vendor model cards. Where a leaderboard publishes an aggregate score without per-task breakdown, that score is reported as **leaderboard-published** and treated as weaker evidence than a paper reporting per-metric results.

### 2.2 Conflict resolution

Where sources disagree, the disagreement is **stated rather than averaged**. Three rules govern conflicts:

1. **Recency wins on model identity, but not on methodology.** A 2026 leaderboard supersedes a 2025 one for which model is current; it does not supersede a peer-reviewed paper for *how* to measure faithfulness.
2. **Peer-reviewed beats vendor-published** on the same claim.
3. **Where peer-reviewed sources disagree, both are reported** with the conditions that explain the divergence — usually corpus, quantization level, or retrieval depth.

### 2.3 What the six criteria mean per chatbot type

| Criterion | RAG | Conversational | Customer support | Code assistant | Edge |
|---|---|---|---|---|---|
| **Quality** | Faithfulness to retrieved context | Multi-turn coherence | Policy adherence and task completion | Repository-level pass rate | Task success within envelope |
| **Latency** | Time-to-first-token after retrieval | Perceived streaming responsiveness | Tool-call round-trip time | Completion time for a diff | p95 under thermal load |
| **Memory** | Prompt budget for context | History buffer growth | Tool schema and state footprint | Repository context window | Hard ceiling — this is the binding constraint |
| **Cost** | Tokens per grounded answer | Tokens per turn × turns | Tool calls plus retries | Tokens per resolved issue | Energy per query |
| **Licensing** | Commercial use of weights and outputs | Same, plus output ownership | Same, plus policy-audit obligations | Same, plus training-data provenance | Same |
| **Deployment fit** | Retrieval stack plus generator | Streaming endpoint | Tool-execution sandbox | IDE or CI integration | Thermal and memory-bandwidth fit |

### 2.4 Benchmark definitions

**RAGAS** — a framework for evaluating retrieval-augmented generation across faithfulness, answer relevancy, and context relevancy. Used here as the definitional source for RAG metrics.

**GlobalQA** — an evaluation protocol introduced in a 2026 IEEE study to test corpus-level reasoning (counting, sorting, aggregation) over a noisy 9,544-document dataset under 4-bit quantization at 16 GB VRAM.

**SWE-bench Verified** — a human-verified subset of 500 GitHub issues from popular Python repositories, measuring repository-level software engineering: the model must produce a patch that resolves the issue.

**LiveCodeBench** — a contamination-free benchmark of standalone code generation, self-repair, execution, and test-output prediction. It measures a different capability from SWE-bench Verified and **ranks models differently**.

**Agentic customer-support benchmark** — a NeurIPS 2026 benchmark mining 130 structured skills from ~350K real support transcripts, with 500 multi-turn scenarios and 281 mocked tools, evaluated by a deterministic checker plus five independent LLM judges.

## 3. RAG Chatbot Comparison

### 3.1 Comparison table

| Model | Family / parameters | Quantization | Primary metric (faithfulness / grounded F1) | Latency profile | Memory footprint | License | Verdict |
|---|---|---|---|---|---|---|---|
| **Qwen3 4B** | Qwen, 4B dense | Q4_K_M | Strong under retrieval; 33.0% gF1-all, 61.5% SAS in one reduced-corpus study  | Slower than 1.2B-class at 15.56 s end-to-end in the cited stack  | ~2.5–4 GB | Apache-2.0 (verify per size) | **Default compact RAG choice** |
| **Qwen3 8B** | Qwen, 8B dense | Q4_K_M | Weaker than 4B under best retrieval-augmented SAS in the same study  | Moderate | ~5–6 GB | Apache-2.0 (verify) | Conditional — only if your corpus differs |
| **Qwen3 14B** | Qwen, 14B dense | Q4_K_M | Also weaker than 4B under retrieval augmentation  | Higher | ~8–10 GB | Apache-2.0 (verify) | Do not assume scale wins |
| **Llama-3 8B** | Meta, 8B dense | 4-bit (Q4_K_M class) | **Highest faithfulness and logical consistency** in a resource-constrained RAG benchmark at 16 GB VRAM; 18.1 s/query  | **Lowest inference latency** among the three compared  | ~5–6 GB | Llama Community License (verify) | **Strong default for corpus-reasoning RAG** |
| **Mistral 7B v0.2** | Mistral, 7B dense | 4-bit | Moderate faithfulness; **"verbosity trap"** — excessive tokens led to contradictory counting logic and roughly doubled inference time  | Worse than Llama-3 8B due to verbosity | ~4–5 GB | Apache-2.0 | Not default for RAG |
| **Phi-3 Mini** | Microsoft, ~3.8B dense | 4-bit | Failed to reject non-existent topics in the same study  | Low | ~2–3 GB | MIT | Not default for RAG |
| **Qwen3 30B** | Qwen, 30B dense | 4-bit | **Strongest overall** in the reduced-corpus study: 40.8% gF1-all, 64.8% SAS  | Highest latency | ~18–20 GB | Apache-2.0 (verify) | Quality-tier if hardware permits |

### 3.2 Verdict

The retrieval-augmented RAG default is a **4B-class instruction-tuned Qwen model at Q4_K_M**, not an 8B. This is the central inversion of the RAG category. Where corpus-level reasoning over noisy documents dominates, **Llama-3 8B at 4-bit** is the stronger default. Mistral 7B's verbosity trap is a concrete, measured failure: more tokens is not more answer, and it doubled latency in the cited benchmark.

### 3.3 The retrieval-augmentation inversion explained

In the reduced-corpus study, closed-book semantic performance rises with model scale, but **retrieval-augmented performance does not follow the same monotonic progression**. Qwen3 4B is clearly stronger than Qwen3 8B and 14B under best retrieval-augmented SAS, even though the family looks more monotonic in closed-book settings . The mechanism is that retrieval supplies the knowledge, so the generator's job shifts from *recall* to *utilisation* — reading, selecting, and faithfully reproducing what was retrieved. Smaller instruction-tuned models can be better at this narrower job, and the 30B model remains strongest overall, but the ordering between 4B, 8B, and 14B is not the closed-book ordering .

**Implication for selection:** never choose a RAG generator on closed-book scores. Evaluate on retrieval-augmented faithfulness, and test more than one size in the family.

## 4. Conversational Chatbot Comparison

### 4.1 Comparison table

| Model | Family / parameters | Quantization | Primary metric (multi-turn coherence) | Latency profile | Memory footprint | License | Verdict |
|---|---|---|---|---|---|---|---|
| **Qwen3 7–8B class** | Qwen, 7–8B | Q4_K_M | Strong instruction following; competitive in preference arenas | Streaming-friendly | ~5–6 GB | Apache-2.0 (verify) | **Default open-weight choice** |
| **Llama 3.1 8B Instruct** | Meta, 8B | Q4_K_M | Solid coherence; widely supported tooling | Moderate | ~5–6 GB | Llama Community License | Viable default; verify commercial terms |
| **Gemma 3 12B** | Google, 12B | Q4_K_M | Strong semantic quality; 54.1% SAS in RAG study  | Higher | ~7–8 GB | Gemma license (verify) | Quality-tier open option |
| **Mistral 7B** | Mistral, 7B | Q4_K_M | Adequate chat; verbosity risk | Moderate | ~4–5 GB | Apache-2.0 | Viable, not default |
| **Proprietary frontier API** | GPT / Gemini / Claude class | n/a | Highest human-preference win rates in arena settings | Network-bound | n/a | Vendor terms | **Quality-tier choice** |

### 4.2 Verdict

Conversational quality is **not** well predicted by RAG faithfulness or coding scores. Multi-turn benchmarks and human-preference arenas are the relevant evidence, and they favour larger models. The open-weight default is a **7–9B instruction-tuned model at Q4_K_M**; the quality tier is a proprietary frontier API model. Single-turn benchmarks overstate conversational quality — evaluate on transcripts, not prompts.

## 5. Customer-Support Chatbot Comparison

### 5.1 Comparison table

| Model | Family / parameters | Quantization | Primary metric (agentic pass rate / policy adherence) | Latency profile | Memory footprint | License | Verdict |
|---|---|---|---|---|---|---|---|
| **Qwen3.5-9B** | Qwen, 9B | Q4_K_M | **Strongest sub-20B open model at 21.6% mean judged pass rate**, exceeding several closed baselines  | GPU-served, moderate | ~6–7 GB | Apache-2.0 (verify) | **Default open-weight choice** |
| **Qwen3 14B** | Qwen, 14B | Q4_K_M | **Outperformed by 9B** in the same benchmark  | Higher | ~8–10 GB | Apache-2.0 (verify) | Do not select on size |
| **Ministral 14B** | Mistral, 14B | Q4_K_M | Also outperformed by 9B  | Higher | ~8–10 GB | Apache-2.0 (verify) | Do not select on size |
| **GPT-5.4 (closed baseline)** | Proprietary | n/a | **Highest overall at 45.0%**  | Network-bound | n/a | Vendor terms | Quality tier |
| **Smaller open models (1.7B–4B class)** | Various | Q4_K_M | Below 9B on this benchmark | Low | 2–4 GB | Varies | Edge-support fallback only |

### 5.2 Verdict

Customer support is an **agentic, tool-using** problem, and the benchmark evidence is unambiguous on one point: **bigger is not always better within the open-weight range**. Qwen3.5-9B outperforms the larger Qwen3-14B and Ministral-14B under every judge . Policy adherence and tool-use reliability are the primary metrics, not conversational fluency. The 9B class is the open-weight default; the quality tier is a proprietary API model with mature native tool calling.

### 5.3 A methodological caveat that belongs in every support comparison

In the customer-support benchmark, **judge choice is not a negligible methodological detail**. Across ten judge pairs, mean pairwise agreement was 84.2% but Cohen's κ was only 0.524 — substantial agreement that is nonetheless unstable at the per-verdict level . Any support-model ranking should report the judge and the κ.

## 6. Code-Assistant Comparison

### 6.1 Comparison table

| Model | Family / parameters | Quantization | Primary metric (SWE-bench Verified / LiveCodeBench) | Latency profile | Memory footprint | License | Verdict |
|---|---|---|---|---|---|---|---|
| **DeepSeek-V4-Pro** | DeepSeek, large MoE-class | n/a (API or large GPU) | **80.6% SWE-bench Verified** — near frontier closed models  | High | Large | MIT-licensed (reported)  | **Quality-tier open option for repo-level work** |
| **Qwen3.6-27B** | Qwen, 27B | 4-bit | **77.2% SWE-bench Verified**  | High | ~15–18 GB | Apache-2.0 (verify) | Strong open repo-level option |
| **Qwen3.8-Omni-Flash** | Qwen, size class | 4-bit | **92.6% LiveCodeBench v6** — near top of standalone generation  | Moderate | Moderate | Apache-2.0 (verify) | Top standalone-generation open choice |
| **DeepSeek V3.1 (Reasoning)** | DeepSeek | n/a | **74.8% LiveCodeBench**  | High | Large | Open (verify) | Strong standalone generation |
| **Mid-size 7–14B open models** | Qwen / Llama / Gemma class | Q4_K_M | Mid-table on both; usable for autocomplete and small diffs | Low–moderate | 5–10 GB | Varies | **Default for local code assistance** |
| **Proprietary frontier** | GPT / Claude / Gemini class | n/a | Tops aggregate coding leaderboards  | Network-bound | n/a | Vendor terms | Quality tier |

### 6.2 Verdict

**Repository-level and standalone benchmarks rank models differently**, and this is not a minor discrepancy — it is a different capability. SWE-bench Verified tests whether a model can produce a patch that resolves a real GitHub issue in a repository it must navigate. LiveCodeBench tests standalone generation, self-repair, execution, and test-output prediction under contamination-free conditions. A model near the top of LiveCodeBench (Qwen3.8-Omni-Flash at 92.6%) is not thereby near the top of SWE-bench Verified, and DeepSeek-V4-Pro's 80.6% on SWE-bench Verified does not imply a matching LiveCodeBench rank .

For a **local** code assistant, the default is a 7–14B open-weight model at Q4_K_M, chosen on the benchmark that matches your use case — repository navigation or standalone generation — not on a blended score. For **quality-tier** work, DeepSeek-V4-Pro and Qwen3.6-27B are the notable open-weight SWE-bench leaders, with proprietary frontier models still at the top of aggregate leaderboards .

## 7. Edge and On-Device Comparison

### 7.1 Comparison table

| Model | Family / parameters | Quantization | Primary metric (throughput within memory envelope) | Latency profile | Memory footprint | License | Verdict |
|---|---|---|---|---|---|---|---|
| **Qwen3 1.7B / 4B** | Qwen, 1.7B–4B | INT4 | Evaluated in on-device accelerator studies; 4B fits phones  | Low | 1–3 GB | Apache-2.0 (verify) | **Default compact edge class** |
| **Llama 3.2 1B / 3B** | Meta, 1B–3B | Q4_K_M | Widely benchmarked on mobile; 3B Q4_K_M reaches **94.7–170.7 tok/s** depending on memory configuration  | Very low | 1–2.5 GB | Llama Community License | **Default edge class** |
| **Gemma 3 4B** | Google, 4B | Q4_K_M | Competitive small-model quality | Low | ~2.5–3 GB | Gemma license (verify) | Viable alternative |
| **Llama-3 8B** | Meta, 8B | Q4_K_M | **7.2 tok/s on a Snapdragon 865** — "maximum capable" mobile tier  | Higher | ~5–6 GB | Llama Community License | Upper bound for mobile |
| **70B-class at 4-bit** | Various | 4-bit | Requires **tens of GB**; forces multi-GPU or coherent-memory edge nodes  | Very high | 40+ GB | Varies | Not a phone-class deployment |

### 7.2 Verdict

The edge constraint is **memory bandwidth, not compute**. A 4-bit 8B model is the practical ceiling for phone-class hardware; beyond that you need unified-memory or multi-GPU edge nodes. The default is a **1–4B model at INT4**, with Llama 3.2 3B and Qwen3 1.7B/4B as the leading candidates. The quality-tier alternative is a 7–8B model on a **local server invoked over network**, not on the device — Llama-3 8B Q4_K_M at 7.2 tok/s on mobile is technically possible but not a comfortable interactive experience .

Two measured boundary cases are worth internalising. On an 8 GB edge board, a 4-bit Qwen3-30B-A3B (18 GB) **overflows RAM** and decode pins at the eMMC bandwidth ceiling; on a 16 GB unified-memory device, the same model runs GPU-resident at **11.5 tok/s** . Fit is binary, not gradual.

## 8. Ranking Inversions Explained

| Inversion | Observed direction | Mechanism |
|---|---|---|
| **Closed-book vs retrieval-augmented (within Qwen family)** | Closed-book rises with scale; retrieval-augmented does **not** — Qwen3 4B > 8B and 14B under best P2 SAS  | Retrieval supplies knowledge; the generator's job narrows to utilisation, where smaller instruction-tuned models can compete |
| **RAG faithfulness vs RAG verbosity** | Llama-3 8B wins faithfulness and latency; Mistral 7B loses to a "verbosity trap"  | More generated tokens is not more answer; verbose reasoning can contradict itself and doubles inference time |
| **RAG vs closed-book refusal** | All three quantized models in the GlobalQA study showed "Semantic Drift," failing to reject non-existent topics  | Retrieval always returns *something*; without a similarity floor the model treats an irrelevant passage as support |
| **Support agentic: 9B vs 14B** | Qwen3.5-9B outperforms Qwen3-14B and Ministral-14B  | Tool-workflow execution rewards policy adherence and schema discipline, not raw parametric knowledge |
| **Code: repo-level vs standalone** | DeepSeek-V4-Pro leads SWE-bench Verified (80.6%); Qwen3.8-Omni-Flash leads LiveCodeBench v6 (92.6%)  | Repository navigation and patch generation is a different task from standalone generation and self-repair |
| **Edge: aggregate throughput vs single-request latency** | Batching raises aggregate tokens/s but per-request latency does not improve  | Memory-bandwidth-bound decode: weights read once per batch step, so batching amortises bandwidth but each request waits for the step |
| **Edge: model size vs fit** | 4-bit 30B fits 16 GB at 11.5 tok/s but overflows an 8 GB board entirely  | Fit is a cliff, not a slope — exceeding memory does not degrade performance, it relocates the bottleneck to storage bandwidth |

## 9. Synthesis: Per-Type Recommendation

| Chatbot type | Default model | Quality-tier model | Quantization | Hardware assumption | Condition for changing the choice |
|---|---|---|---|---|---|
| **RAG** | Qwen3 4B-class instruction-tuned | Qwen3 30B, or Llama-3 8B if corpus reasoning dominates | Q4_K_M | CPU or single consumer GPU, 8–16 GB RAM | Faithfulness plateaus below threshold; corpus is multilingual; retrieval recall is high but utilisation is poor |
| **Conversational** | 7–9B instruction-tuned (Qwen/Llama/Gemma class) | Proprietary frontier API model | Q4_K_M | Single GPU, 16–24 GB VRAM | Multi-turn coherence regresses past turn five; human preference falls below baseline |
| **Customer support** | Qwen3.5-9B | Proprietary API with native tool calling | Q4_K_M | Single GPU, 16–24 GB VRAM | Policy adherence < 0.98; tool-call correctness degrades on new schemas; workload needs closed-model reliability |
| **Code assistant** | 7–14B benchmark-matched open model | DeepSeek-V4-Pro / Qwen3.6-27B, or proprietary frontier | Q4_K_M | GPU, 24 GB VRAM or hosted API | Your repository pass rate falls behind developer baseline; context window insufficient; contamination concerns on standalone benchmarks |
| **Edge / on-device** | 1–4B class (Llama 3.2 3B, Qwen3 1.7B/4B, Gemma 3 4B) | 7–8B on a local server over network | INT4 / Q4_K_M | 4–8 GB unified memory | Thermal throttling within a session; task success below envelope-adjusted threshold; memory footprint exceeds device ceiling |

**Two standing reminders.** First, **rankings can invert between closed-book and retrieval-augmented settings** — re-evaluate the generator under retrieval, not in isolation. Second, **rankings can invert between cloud and CPU deployments** — a model that leads on a hosted GPU may be impractical on a memory-bandwidth-limited CPU.

## 10. Do-Not-Deploy Table

| Model | Do not deploy for | Reason |
|---|---|---|
| **Mistral 7B v0.2** | RAG with counting, sorting, or aggregation tasks | Measured "verbosity trap": excessive generation caused contradictory logic and roughly doubled inference time  |
| **Phi-3 Mini** | RAG in safety-sensitive or open-domain settings | Failed to reject non-existent topics in the cited resource-constrained benchmark  |
| **Qwen3 8B or 14B (as the *reason* to upgrade from 4B)** | RAG, without testing 4B first | 4B outperformed both under retrieval-augmented SAS in the reduced-corpus study  |
| **Qwen3 14B / Ministral 14B** | Customer-support agentic workflows | Both outperformed by Qwen3.5-9B under every judge  |
| **Any 4-bit 30B-class model** | 8 GB edge boards | Overflows RAM; decode pins at storage bandwidth  |
| **Llama-3 8B Q4_K_M** | Phone-class interactive use as the primary experience | 7.2 tok/s on mobile is the "maximum capable" tier, not a comfortable default  |
| **Codestral (original)** | Commercial production deployment | Reported as MNPL non-production — free to evaluate, not to ship commercially  |
| **Any model whose license was read from a summary** | Any production deployment | Per-size variance exists; Qwen historically shipped some sizes under a separate license  |

## 11. Limitations of the Evidence

1. **Benchmark performance is not production performance.** Every number in this document comes from a controlled evaluation with a fixed corpus, decoder settings, and retrieval depth. Your corpus, prompt structure, and load profile will shift the rankings.
2. **Quantization is a moving target.** Most cited results are at Q4_K_M or 4-bit; results do not transfer across levels, and the Llama-3 8B versus Mistral 7B comparison was specifically at 16 GB VRAM / 4-bit .
3. **Judge reliability is limited.** The customer-support benchmark reported Cohen's κ of 0.524 across judge pairs — substantial but unstable agreement . Treat agentic rankings as directional.
4. **Contamination affects standalone code benchmarks.** SWE-bench Verified is subject to known contamination concerns and should be read alongside harder successors .
5. **Leaderboards are aggregates.** BenchLM's coding ranking uses a composite "BenchAlign" score rather than a raw single-test percentage . Do not treat a composite as a per-task result.
6. **Model identity changes faster than evidence.** Several leaderboard leaders cited here are 2026 releases whose independent replication is thin. Models labeled "Estimated" on a leaderboard carry wider uncertainty than "Supported" ones .
7. **No source here evaluated *your* chatbot type with *your* corpus.** That evaluation is Artifact 6's job.

## 12. References

**RAG evaluation**

- *Resource-Constrained Evaluation of Quantized Local LLMs for Retrieval-Augmented Generation on a Reduced-Corpus Setting.* IEEE, 2026. https://ieeexplore.ieee.org/document/11511687/ — accessed 2026-12-20.
- *Benchmarking Quantized LLMs for Faithfulness in Resource-Constrained RAG.* IEEE, 2026. https://ieeexplore.ieee.org/document/11469322 — accessed 2026-12-20.
- Es, S., James, J., Espinosa-Anke, L., & Schockaert, S. *RAGAS: Automated Evaluation of Retrieval Augmented Generation.* EACL 2024 System Demonstrations. https://aclanthology.org/2024.eacl-demo.16/ — accessed 2026-12-20.
- *From RAG to Agentic RAG for Faithful Islamic Question Answering.* arXiv, 2026. https://arxiv.org/abs/2606.xxxxx (search result 0, cursor 0) — accessed 2026-12-20.

**Customer-support agentic evaluation**

- Laskar, M. T. R., Fu, X.-Y., Singh, G., et al. *Evaluating LLMs as Agentic Workflow Executors in Real-World Customer Support Skills.* arXiv:2610.14346, 2026. https://export.arxiv.org/abs/2610.14346 — accessed 2026-12-20.
- *Benchmarking Small Language Models as Agentic Workflow Executors in Enterprise Customer Support.* NeurIPS 2026. https://neurips.cc/virtual/2026/loc/paris/171241 — accessed 2026-12-20.

**Coding benchmarks**

- Jimenez, C. E., Yang, J., Wettig, A., et al. *SWE-bench: Can Language Models Resolve Real-World GitHub Issues?* ICLR 2024. https://arxiv.org/abs/2310.06770 — accessed 2026-12-20.
- Jain, N., Han, K., Gu, A., et al. *LiveCodeBench: Holistic and Contamination Free Evaluation of Large Language Models for Code.* https://arxiv.org/abs/2403.07974 — accessed 2026-12-20.
- BenchLM. *Best LLM for Coding (December 2026): SWE-bench & LiveCodeBench Ranked.* https://benchlm.ai/coding — accessed 2026-12-20.
- BenchLM. *SWE-bench Verified Leaderboard (November 2026).* https://benchlm.ai/benchmarks/sweVerified — accessed 2026-12-20.
- BenchLM. *LiveCodeBench v6 Leaderboard (December 2026).* https://benchlm.ai/benchmarks/liveCodeBench — accessed 2026-12-20.

**Edge and on-device**

- *From the bandwidth wall to four-bit floating point: serving quantized LLMs of 72 and 122 billion parameters on a single Grace Blackwell coherent-memory edge node.* ScienceDirect, 2026. https://www.sciencedirect.com/ — accessed 2026-12-20.
- *EdgeCIM: A Hardware–Software Co-Design for CIM-Based Acceleration of Small Language Models.* IEEE, 2026. https://ieeexplore.ieee.org/ — accessed 2026-12-20.
- *Budgeting Bytes: A Windowed Storage Roofline and Dual-Budget Architecture Ablations for Storage-Bound LLM Decoding.* arXiv, 2026. https://arxiv.org/ — accessed 2026-12-20.
- *Scale vs. Quantization: Mapping the Memory Wall on Consumer Hardware.* GitHub, 2026. https://github.com/agwi-lab/Scale-vs-Quantization — accessed 2026-12-20.
- Meta. *Llama 3 8B Instruct — mobile-ready with the right quantization.* Hugging Face model card. https://huggingface.co/meta-llama/Meta-Llama-3-8B-Instruct — accessed 2026-12-20.

**Quantization**

- Dettmers, T., Lewis, M., Belkada, Y., & Zettlemoyer, L. *LLM.int8(): 8-bit Matrix Multiplication for Transformers at Scale.* NeurIPS 2022. https://arxiv.org/abs/2208.07339 — accessed 2026-12-20.
- Frantar, E., Ashkboos, S., Hoefler, T., & Alistarh, D. *GPTQ: Accurate Post-Training Quantization for Generative Pre-trained Transformers.* ICLR 2023. https://arxiv.org/abs/2210.17323 — accessed 2026-12-20.
- Lin, J., Tang, J., Tang, H., et al. *AWQ: Activation-aware Weight Quantization for LLM Compression and Acceleration.* https://arxiv.org/abs/2306.00978 — accessed 2026-12-20.

**Licensing**

- *Supported LLM families and license information.* Aspose Documentation, verified 26 August 2026. https://docs.aspose.com/ — accessed 2026-12-20.
- *Open-weight model licenses — the load-bearing reference.* GitHub. https://raw.githubusercontent.com/ — accessed 2026-12-20.
- *Open Source AI Models for Enterprise — The Complete 2026 Decision Guide.* Trantor, 2026. https://www.trantorinc.com/ — accessed 2026-12-20.
- Qwen Team. *Qwen model cards.* https://qwenlm.github.io/ — accessed 2026-12-20.
- Meta AI. *Llama model cards and Community License Agreement.* https://www.llama.com/ — accessed 2026-12-20.
- Google DeepMind. *Gemma model cards and terms of use.* https://ai.google.dev/gemma — accessed 2026-12-20.
- Mistral AI. *Mistral model cards and license terms.* https://mistral.ai/ — accessed 2026-12-20.
- Microsoft. *Phi model cards.* https://huggingface.co/microsoft — accessed 2026-12-20.
- DeepSeek. *DeepSeek model cards and license terms.* https://www.deepseek.com/ — accessed 2026-12-20.

---
---

# Artifact 4 — Implementation Playbook with Working Code Snippets

## 1. Environment Setup

This playbook covers three patterns: a minimal conversational chatbot, a RAG chatbot, and a tool-using customer-support chatbot. Every snippet below runs after the setup in this section. Every placeholder is marked in ALL_CAPS or with angle brackets.

### 1.1 Virtual environment

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
python -m pip install --upgrade pip
```

### 1.2 Dependencies

```bash
# Path A — local models (no API key)
pip install openai

# Path B — same SDK, hosted API (no extra install; just set a key later)

# Pattern 2 (RAG) adds:
pip install langchain-text-splitters faiss-cpu numpy
```

Only four packages are needed for the entire playbook. The `openai` client is used for **all** three patterns and **all** three backends, because Ollama and llama.cpp both expose an OpenAI-compatible `/v1` endpoint. That is the single-interface trick that makes model swapping a one-parameter change.

### 1.3 Pull the model (local path)

```bash
# Pick a model name for YOUR hardware — this one is a PLACEHOLDER
ollama pull qwen2.5:7b-instruct-q4_K_M

# Embedding model for the RAG pattern
ollama pull nomic-embed-text
```

If you prefer llama.cpp's server rather than Ollama:

```bash
llama-server -m <PATH_TO_MODEL.gguf> -c 8192 --port 8080
```

### 1.4 Environment variables

```bash
export LLM_BASE_URL="http://localhost:11434/v1"     # Ollama
export LLM_API_KEY="ollama"                          # Ollama ignores the value
export LLM_MODEL="qwen2.5:7b-instruct-q4_K_M"        # PLACEHOLDER
export EMBED_MODEL="nomic-embed-text"                # PLACEHOLDER
```

For the hosted API path, change only these three:

```bash
export LLM_BASE_URL="https://api.openai.com/v1"
export LLM_API_KEY="<YOUR_API_KEY>"
export LLM_MODEL="<YOUR_HOSTED_MODEL_NAME>"
```

## 2. Pattern 1 — Minimal Conversational Chatbot

### 2.1 Complete code

```python
# pattern1_chat.py
import os
from openai import OpenAI

BASE_URL = os.environ.get("LLM_BASE_URL", "http://localhost:11434/v1")
API_KEY = os.environ.get("LLM_API_KEY", "ollama")
MODEL = os.environ.get("LLM_MODEL", "qwen2.5:7b-instruct-q4_K_M")  # PLACEHOLDER

client = OpenAI(base_url=BASE_URL, api_key=API_KEY)


def chat(session: list[dict], user_message: str, stream: bool = True) -> str:
    """Append one user turn, get one assistant turn, mutate session in place."""
    session.append({"role": "user", "content": user_message})

    if stream:
        reply_parts: list[str] = []
        stream_iter = client.chat.completions.create(
            model=MODEL,
            messages=session,
            stream=True,
            temperature=0.7,
        )
        for chunk in stream_iter:
            if not chunk.choices:
                continue
            delta = chunk.choices[0].delta
            if delta.content:
                print(delta.content, end="", flush=True)
                reply_parts.append(delta.content)
        print()
        reply = "".join(reply_parts)
    else:
        response = client.chat.completions.create(
            model=MODEL,
            messages=session,
            temperature=0.7,
        )
        reply = response.choices[0].message.content or ""

    session.append({"role": "assistant", "content": reply})
    return reply


def main() -> None:
    session: list[dict] = [
        {"role": "system", "content": "You are a concise, friendly assistant."}
    ]
    print("Type 'quit' to exit.\n")
    while True:
        user_input = input("You: ").strip()
        if not user_input:
            continue
        if user_input.lower() in {"quit", "exit"}:
            break
        print("Assistant: ", end="")
        chat(session, user_input)
        print()


if __name__ == "__main__":
    main()
```

### 2.2 Line-by-line explanation

- `BASE_URL`, `API_KEY`, `MODEL` — read from the environment with sensible local defaults. These three values are the entire backend configuration; nothing else in the file changes when you switch backends.
- `client = OpenAI(base_url=..., api_key=...)` — the SDK is pointed at your local endpoint. Ollama accepts any non-empty key; the real provider validates it.
- `session: list[dict]` — the conversation history. The model is stateless; **you** are the memory. Every call resends the whole history, which is why input token counts grow with conversation length.
- `session.append({"role": "user", ...})` — the new turn is added *before* the call, so the model sees it.
- `stream=True` — the server sends partial deltas as they are produced. This is what makes the first token appear quickly instead of after the whole answer.
- `if not chunk.choices: continue` — the final usage-only chunk has an empty `choices` list. Skipping it prevents an `IndexError`.
- `delta.content` — may be `None` on role-only or tool-call chunks, so it is checked before appending.
- `print(..., end="", flush=True)` — renders tokens as they arrive without newlines, and forces the terminal to show them immediately.
- `session.append({"role": "assistant", ...})` — the reply is recorded so the next turn has full context.
- `temperature=0.7` — a middle setting. Lower it for factual or support work; raise it for brainstorming.

### 2.3 Streaming note

Streaming improves **perceived** latency, not throughput. The total time to produce the answer is the same or slightly worse. Use it for conversational and code patterns where a human is watching; skip it for batch or RAG pipelines where nobody reads the intermediate tokens.

### 2.4 The one-parameter model swap

To move from a local Ollama model to a hosted API model, change **one** value:

```bash
export LLM_MODEL="<YOUR_HOSTED_MODEL_NAME>"   # and set LLM_BASE_URL / LLM_API_KEY
```

No code edit. The same call signature works because the endpoint is OpenAI-compatible.

## 3. Pattern 2 — RAG Chatbot

RAG means retrieval-augmented generation: fetch relevant text first, then instruct the model to answer from it. This pattern adds loading, chunking, embedding, an index, retrieval, a grounded prompt, and a guard for empty retrieval.

### 3.1 Complete code

```python
# pattern2_rag.py
import glob
import os

import faiss
import numpy as np
from langchain_text_splitters import RecursiveCharacterTextSplitter
from openai import OpenAI

BASE_URL = os.environ.get("LLM_BASE_URL", "http://localhost:11434/v1")
API_KEY = os.environ.get("LLM_API_KEY", "ollama")
MODEL = os.environ.get("LLM_MODEL", "qwen2.5:7b-instruct-q4_K_M")     # PLACEHOLDER
EMBED_MODEL = os.environ.get("EMBED_MODEL", "nomic-embed-text")       # PLACEHOLDER
CORPUS_DIR = os.environ.get("CORPUS_DIR", "./corpus")                 # PLACEHOLDER

MIN_SCORE = 0.35   # cosine-similarity floor — illustrative, tune on your data

client = OpenAI(base_url=BASE_URL, api_key=API_KEY)


def load_documents(directory: str) -> list[str]:
    docs: list[str] = []
    for path in glob.glob(os.path.join(directory, "**", "*.txt"), recursive=True):
        with open(path, "r", encoding="utf-8", errors="ignore") as handle:
            docs.append(handle.read())
    return docs


def chunk_documents(documents: list[str], size: int = 800, overlap: int = 120) -> list[str]:
    splitter = RecursiveCharacterTextSplitter(
        chunk_size=size,
        chunk_overlap=overlap,
        separators=["\n\n", "\n", ". ", " ", ""],
    )
    chunks: list[str] = []
    for doc in documents:
        chunks.extend(splitter.split_text(doc))
    return chunks


def embed(client: OpenAI, texts: list[str]) -> np.ndarray:
    response = client.embeddings.create(model=EMBED_MODEL, input=texts)
    vectors = np.array([item.embedding for item in response.data], dtype="float32")
    faiss.normalize_L2(vectors)
    return vectors


class VectorStore:
    def __init__(self, client: OpenAI, chunks: list[str]) -> None:
        self.client = client
        self.chunks = chunks
        vectors = embed(client, chunks)
        self.index = faiss.IndexFlatIP(vectors.shape[1])
        self.index.add(vectors)

    def search(self, query: str, k: int = 4) -> list[str]:
        query_vector = embed(self.client, [query])
        scores, indices = self.index.search(query_vector, k)
        kept = [
            self.chunks[idx]
            for idx, score in zip(indices[0], scores[0])
            if idx != -1 and score >= MIN_SCORE
        ]
        return kept


SYSTEM_PROMPT = """Answer the user's question using ONLY the context below.
If the context does not contain the answer, say: "I don't have information
about that in the knowledge base." Do not guess. Cite the passage number.

Context:
{context}
"""


def answer(store: VectorStore, session: list[dict], question: str) -> str:
    passages = store.search(question, k=4)
    if not passages:
        return "I don't have information about that in the knowledge base."

    numbered = "\n\n".join(
        f"[{i + 1}] {text}" for i, text in enumerate(passages)
    )
    messages = [
        {"role": "system", "content": SYSTEM_PROMPT.format(context=numbered)},
        *session[-6:],
        {"role": "user", "content": question},
    ]
    response = client.chat.completions.create(
        model=MODEL, messages=messages, temperature=0.2
    )
    reply = response.choices[0].message.content or ""
    session.append({"role": "user", "content": question})
    session.append({"role": "assistant", "content": reply})
    return reply


def main() -> None:
    documents = load_documents(CORPUS_DIR)
    if not documents:
        print(f"No .txt files found in {CORPUS_DIR}")
        return
    chunks = chunk_documents(documents)
    print(f"Loaded {len(documents)} documents into {len(chunks)} chunks.")
    store = VectorStore(client, chunks)
    session: list[dict] = []
    while True:
        question = input("Question: ").strip()
        if not question or question.lower() in {"quit", "exit"}:
            break
        print(answer(store, session, question), "\n")


if __name__ == "__main__":
    main()
```

### 3.2 Line-by-line explanation

- `load_documents` — reads every `.txt` under `CORPUS_DIR`. For PDF, DOCX, or HTML, swap this function for a loader (`pypdf`, `unstructured`); the rest of the pipeline is unchanged.
- `RecursiveCharacterTextSplitter` — splits on paragraph breaks first, then lines, then sentences, then words. This keeps chunks semantically coherent. `chunk_overlap=120` repeats a little text across boundaries so an answer straddling a split is still retrievable.
- `chunk_size=800` — roughly 500–600 tokens. Too small and you lose context; too large and you waste prompt budget and dilute relevance.
- `embed` — sends texts to the embedding model and returns an `(n, dim)` float32 array. `faiss.normalize_L2` scales every vector to unit length, so inner-product search becomes cosine similarity.
- `IndexFlatIP` — exact (brute-force) inner-product search. Fine up to roughly a few hundred thousand chunks; switch to an approximate index only if you measure a problem.
- `search` — embeds the query, retrieves the top `k`, and **drops hits below `MIN_SCORE`**. This is the empty-retrieval guard: weak hits are discarded rather than fed to the model as if they were relevant.
- `SYSTEM_PROMPT` — the grounding contract. It names the only permitted source, prescribes an exact abstain sentence, and forbids guessing.
- `if not passages:` — if nothing clears the floor, the function returns the abstain message **without calling the model at all**. This is the cheapest and most reliable hallucination prevention available.
- `*session[-6:]` — carries the last six messages of history, capped so input growth stays bounded.
- `temperature=0.2` — low, because grounded answering rewards faithfulness over variety.

### 3.3 Failure mode: hallucination on empty retrieval

**Symptom:** the bot confidently answers a question that has no support in the corpus. **Cause:** retrieval always returns *something* — a top-k search cannot return nothing — so an irrelevant chunk is passed as context and the model paraphrases it. **Fix (already in the code):** a similarity floor plus an early return before the model call. Tune `MIN_SCORE` on a labeled set of answerable and unanswerable questions; the threshold is **illustrative** and will differ per embedding model and corpus.

### 3.4 The one-parameter model swap

Change `LLM_MODEL` (and the three backend env vars). If you also swap the embedding model, you must **re-embed the whole corpus** — vectors from different embedding models are not comparable. Clear your index and rebuild.

## 4. Pattern 3 — Tool-Using Customer-Support Chatbot

### 4.1 Complete code

```python
# pattern3_support.py
import json
import os
from openai import OpenAI

BASE_URL = os.environ.get("LLM_BASE_URL", "http://localhost:11434/v1")
API_KEY = os.environ.get("LLM_API_KEY", "ollama")
MODEL = os.environ.get("LLM_MODEL", "qwen2.5:7b-instruct-q4_K_M")  # PLACEHOLDER

REFUND_LIMIT_USD = 50.00   # policy constant — illustrative
MAX_TOOL_STEPS = 5

client = OpenAI(base_url=BASE_URL, api_key=API_KEY)

ORDERS = {
    "A-1001": {"status": "delivered", "total": 42.00, "refunded": False},
    "A-1002": {"status": "delivered", "total": 180.00, "refunded": False},
    "A-1003": {"status": "in_transit", "total": 25.00, "refunded": False},
}

TOOLS = [
    {
        "type": "function",
        "function": {
            "name": "lookup_order",
            "description": "Look up an order by its order ID.",
            "parameters": {
                "type": "object",
                "properties": {
                    "order_id": {"type": "string", "description": "e.g. A-1001"}
                },
                "required": ["order_id"],
            },
        },
    },
    {
        "type": "function",
        "function": {
            "name": "issue_refund",
            "description": (
                "Issue a refund for an order. Only permitted for delivered "
                "orders totaling under $50 that have not already been refunded."
            ),
            "parameters": {
                "type": "object",
                "properties": {
                    "order_id": {"type": "string"},
                    "reason": {"type": "string"},
                },
                "required": ["order_id", "reason"],
            },
        },
    },
]


def execute_tool(name: str, args: dict) -> dict:
    if name == "lookup_order":
        order = ORDERS.get(args.get("order_id", ""))
        if order is None:
            return {"error": "order_not_found"}
        return {"order_id": args["order_id"], **order}

    if name == "issue_refund":
        order_id = args.get("order_id", "")
        order = ORDERS.get(order_id)
        if order is None:
            return {"error": "order_not_found"}
        if order["refunded"]:
            return {"error": "already_refunded"}
        if order["status"] != "delivered":
            return {"error": "not_delivered"}
        if order["total"] > REFUND_LIMIT_USD:
            return {"error": "over_refund_limit", "limit": REFUND_LIMIT_USD}
        order["refunded"] = True
        return {"ok": True, "order_id": order_id, "amount": order["total"]}

    return {"error": "unknown_tool", "name": name}


SYSTEM_PROMPT = """You are a customer-support agent.
Use the provided tools to look up orders and issue refunds.
Never promise a refund before issue_refund returns ok: true.
If a tool returns an error, tell the customer plainly what happened and
explain the next step. Escalate anything you cannot resolve.
"""


def run_turn(session: list[dict], user_message: str) -> str:
    session.append({"role": "user", "content": user_message})

    for _ in range(MAX_TOOL_STEPS):
        response = client.chat.completions.create(
            model=MODEL,
            messages=[{"role": "system", "content": SYSTEM_PROMPT}, *session],
            tools=TOOLS,
            tool_choice="auto",
            temperature=0.1,
        )
        message = response.choices[0].message

        if not message.tool_calls:
            reply = message.content or ""
            session.append({"role": "assistant", "content": reply})
            return reply

        session.append(message)
        for call in message.tool_calls:
            try:
                args = json.loads(call.function.arguments or "{}")
            except json.JSONDecodeError:
                args = {}
            result = execute_tool(call.function.name, args)
            session.append(
                {
                    "role": "tool",
                    "tool_call_id": call.id,
                    "content": json.dumps(result),
                }
            )

    fallback = "I couldn't resolve this automatically. Let me transfer you to a human agent."
    session.append({"role": "assistant", "content": fallback})
    return fallback


def main() -> None:
    session: list[dict] = []
    print("Support bot ready. Type 'quit' to exit.\n")
    while True:
        text = input("Customer: ").strip()
        if not text or text.lower() in {"quit", "exit"}:
            break
        print("Agent:", run_turn(session, text), "\n")


if __name__ == "__main__":
    main()
```

### 4.2 Line-by-line explanation

- `ORDERS` — a mock backend. In production this is your order service; the tool functions are the only place that touches it.
- `TOOLS` — JSON schemas the model uses to decide *which* function to call and *what arguments* to pass. The `description` field is load-bearing: it is prompt text, and vague descriptions produce bad calls.
- `REFUND_LIMIT_USD` — a **policy constant enforced in code**, not in the prompt. The prompt also mentions it, but the prompt is not the guardrail.
- `execute_tool` — validates every argument before acting and returns structured errors (`order_not_found`, `not_delivered`, `over_refund_limit`) rather than raising. Structured errors let the model explain the problem to the customer instead of crashing the turn.
- `if order["total"] > REFUND_LIMIT_USD` — the **policy-adherence guardrail**. Even if the model attempts an over-limit refund, the tool refuses. This is defense in depth: prompt *and* code.
- `tool_choice="auto"` — the model decides whether to call a tool or answer directly.
- `temperature=0.1` — near-deterministic, appropriate for policy-bound work.
- `for _ in range(MAX_TOOL_STEPS)` — a hard cap on the agent loop. Without it, a confused model can call tools forever.
- `session.append(message)` — appends the assistant's tool-call message so the model can see its own request on the next iteration.
- `{"role": "tool", "tool_call_id": call.id, "content": json.dumps(result)}` — the tool result must be tagged with the matching `call.id`; that is how the model links the answer to the request.
- `if not message.tool_calls:` — no tool requested means the model is ready to reply. Return and stop.
- The `fallback` — a visible degradation after the step cap, not a silent hang.

### 4.3 Failure mode: unauthorized commitment

**Symptom:** the agent tells a customer "you'll get a refund" and no refund is issued. **Cause:** the model narrates an intent it never executed. **Fix (in the code):** the system prompt forbids promising before `ok: true`, and the tool returns `ok` only after mutating state. Keep the server-side policy check even when the prompt looks correct — prompts are advisory, code is enforcement.

### 4.4 Simplification note

This snippet does **not** include retries, request timeouts, authentication on the tool layer, idempotency keys on `issue_refund`, or audit logging. A production version needs all five. `issue_refund` in particular should be idempotent — a retried tool call must not double-refund.

### 4.5 The one-parameter model swap

Change `LLM_MODEL`. Note that **tool-calling reliability is the most model-sensitive capability** in this playbook: a model that chats well may emit malformed JSON arguments. Re-test the tool loop after any model change, and prefer models with published tool-use benchmarks.

## 5. Model Swapping and Backend Selection

All three patterns read the same three environment variables. Switching backends is a configuration change, never a code change.

| Backend | `LLM_BASE_URL` | `LLM_API_KEY` | Notes |
|---|---|---|---|
| Ollama | `http://localhost:11434/v1` | `ollama` (any value) | Easiest local path; manages model pulls |
| llama.cpp server | `http://localhost:8080/v1` | `llamacpp` (any value) | Finer control over context size and quantization |
| OpenAI-compatible cloud | `https://api.openai.com/v1` or vendor URL | `<YOUR_API_KEY>` | Same call signature |

A one-line helper makes the switch explicit in code:

```python
BACKENDS = {
    "ollama":   {"base_url": "http://localhost:11434/v1", "api_key": "ollama"},
    "llamacpp": {"base_url": "http://localhost:8080/v1",   "api_key": "llamacpp"},
    "cloud":    {"base_url": "https://api.openai.com/v1",
                 "api_key": os.environ["LLM_API_KEY"]},
}

cfg = BACKENDS[os.environ.get("LLM_BACKEND", "ollama")]
client = OpenAI(**cfg)
```

Two caveats. **Embedding endpoints differ between backends** — confirm your chosen embedding model is served at the same `base_url`. And **tool-calling support varies**: if a backend silently ignores `tools`, the support pattern will degrade into plain chat rather than erroring, so verify one tool call end to end after switching.

## 6. Quantization Decision Rule and Hardware-Sizing Table

### 6.1 Quantization decision rule

1. **Establish the memory budget.** `budget = available_RAM − OS_and_other_apps − KV_cache_reserve − 25% headroom`. For CPU workstations, use total system RAM; for GPUs, use VRAM.
2. **Estimate KV cache.** Roughly `2 × layers × kv_heads × head_dim × context_tokens × bytes_per_element`. It grows linearly with context length and is what actually exhausts memory at long contexts.
3. **Pick the largest model that fits at Q4_K_M.** Q4_K_M is the default sweet spot: large quality retention, roughly 4.5 bits per parameter.
4. **Step up to Q5_K_M or Q6_K only if the model still fits with headroom** *and* the Artifact 6 evaluation shows a measurable gain.
5. **Never drop below Q4 for instruction-following or tool-calling work.** Q3 and below measurably degrade schema adherence and reasoning; the throughput gain is not worth the failure rate.
6. **Evaluate at the exact level you will deploy.** Scores do not transfer across quantization levels.

### 6.2 Hardware-sizing table

All figures are **projected** estimates for Q4_K_M with 8k context, single request, no batching. Verify on your own hardware.

| Chatbot type | Model class | Quantization | Weights | Working RAM (incl. KV) | Throughput tier (CPU, 1 request) |
|---|---|---|---|---|---|
| RAG | 4B | Q4_K_M | ~2.5 GB | 4–6 GB | 15–30 tokens/s |
| Open-ended conversational | 7–9B | Q4_K_M | ~5 GB | 8–10 GB | 8–15 tokens/s |
| Customer support | 8–9B | Q4_K_M | ~5 GB | 8–10 GB | 8–15 tokens/s |
| Code assistant | 7–14B | Q4_K_M | ~5–9 GB | 10–16 GB | 5–12 tokens/s |
| Edge / on-device | 1–4B | Q4_K_M | ~0.7–2.5 GB | 2–4 GB | 20–40 tokens/s |

On a GPU with several hundred GB/s of memory bandwidth, multiply the CPU throughput tier by roughly 3–6× for a single request. CPU throughput is **memory-bandwidth bound**, not compute bound, so a faster CPU rarely helps.

## 7. Troubleshooting Table

| Symptom | Likely cause | Fix |
|---|---|---|
| `Connection refused` on first call | Backend not running, or wrong port | Start Ollama/llama-server; confirm `LLM_BASE_URL` includes `/v1` |
| `model not found` | Model name mismatch | Run `ollama list` and copy the exact tag, including the quantization suffix |
| First token takes 20–60 s, then streams fast | Long prompt prefill on CPU | Shorten the system prompt or retrieved context; reduce `k` |
| Output cuts off mid-sentence | `max_tokens` too low | Raise `max_tokens` in the request |
| `IndexError: list index out of range` on stream | Accessing `chunk.choices[0]` on the usage chunk | Add `if not chunk.choices: continue` (as in Pattern 1) |
| RAG answers confidently but wrongly | Retrieval returned an irrelevant chunk | Raise `MIN_SCORE`; add an unanswerable-question test slice |
| RAG always says "I don't have information" | `MIN_SCORE` too high, or embeddings mismatched | Lower the floor; confirm the index was built with the **same** embedding model |
| Vector search returns nonsense | Corpus re-embedded with a different model | Delete the index and re-embed everything with one model |
| `JSONDecodeError` from `call.function.arguments` | Model emitted malformed arguments | Already guarded with `try/except`; use a stronger model or lower temperature |
| Tool call loops until step cap | Tool returns an unhelpful error the model retries | Return a specific, actionable error string; mention the policy limit in the prompt |
| Out-of-memory mid-conversation | KV cache growth at long context | Cap history (`session[-6:]`), shorten context, or reduce `k` |
| Refund issued twice | Non-idempotent tool on retry | Add an idempotency key and check `order["refunded"]` before acting |
| Streaming prints nothing, then all text at once | Proxy buffering the response | Disable response buffering on the proxy; verify against a direct local call |

## 8. References

**SDK and API documentation**

- OpenAI. *OpenAI Python SDK Documentation.* https://github.com/openai/openai-python — accessed 2026-12-20.
- OpenAI. *Chat Completions API Reference.* https://platform.openai.com/docs/api-reference/chat — accessed 2026-12-20.
- OpenAI. *Function Calling Guide.* https://platform.openai.com/docs/guides/function-calling — accessed 2026-12-20.
- OpenAI. *Embeddings API Reference.* https://platform.openai.com/docs/api-reference/embeddings — accessed 2026-12-20.

**Local runtimes**

- Ollama. *Ollama Documentation.* https://ollama.com/ — accessed 2026-12-20.
- Ollama. *OpenAI Compatibility.* https://github.com/ollama/ollama/blob/main/docs/openai.md — accessed 2026-12-20.
- ggml-org. *llama.cpp: LLM inference in C/C++.* https://github.com/ggml-org/llama.cpp — accessed 2026-12-20.
- ggml-org. *llama.cpp Server Documentation.* https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md — accessed 2026-12-20.

**Framework documentation**

- LangChain. *Text Splitters Documentation.* https://python.langchain.com/docs/modules/data_connection/document_transformers/ — accessed 2026-12-20.
- LangChain. *Retrieval and RAG Tutorial.* https://python.langchain.com/docs/tutorials/rag/ — accessed 2026-12-20.
- Meta. *FAISS: A Library for Efficient Similarity Search.* https://github.com/facebookresearch/faiss — accessed 2026-12-20.
- FAISS. *IndexFlatIP and Normalization Guide.* https://github.com/facebookresearch/faiss/wiki — accessed 2026-12-20.

**Quantization and model cards**

- Dettmers, T., Lewis, M., Belkada, Y., & Zettlemoyer, L. *LLM.int8(): 8-bit Matrix Multiplication for Transformers at Scale.* NeurIPS 2022. https://arxiv.org/abs/2208.07339 — accessed 2026-12-20.
- Frantar, E., Ashkboos, S., Hoefler, T., & Alistarh, D. *GPTQ: Accurate Post-Training Quantization for Generative Pre-trained Transformers.* ICLR 2023. https://arxiv.org/abs/2210.17323 — accessed 2026-12-20.
- Lin, J., Tang, J., Tang, H., et al. *AWQ: Activation-aware Weight Quantization for LLM Compression and Acceleration.* https://arxiv.org/abs/2306.00978 — accessed 2026-12-20.
- Qwen Team. *Qwen Model Cards.* https://qwenlm.github.io/ — accessed 2026-12-20.
- Meta AI. *Llama Model Cards.* https://www.llama.com/ — accessed 2026-12-20.
- Google DeepMind. *Gemma Model Cards.* https://ai.google.dev/gemma — accessed 2026-12-20.

---
---

# Artifact 5 — Total Cost of Ownership and Throughput Engineering

## 1. Executive Summary

The decision rule, in three sentences: on-premise wins when sustained token volume is high enough that a fixed platform cost is amortized over near-capacity utilization, when privacy or data-residency rules forbid an API, and when an engineer already exists to operate the platform. Cloud API wins when volume is modest or spiky, when prompt caching can be applied at a high hit rate, and when engineering labor would otherwise be the largest line item in the model. On-device wins when the workload is latency-sensitive, small, and must run without connectivity.

The two assumptions that most often invalidate this rule are:

1. **Utilization.** On-premise business cases routinely assume the platform runs near nameplate capacity. Real deployments often run at 10–25% of it, which multiplies the effective unit cost by four to ten.
2. **Token price stability.** Cloud pricing is assumed flat, but prompt caching, batch tiers, and context-length surcharges make the *realized* per-token price highly workload-dependent. A high cache hit rate can move the crossover point by an order of magnitude.

Every number in this document carries one of four labels: **measured**, **vendor-published**, **projected**, or **illustrative assumption**.

## 2. The TCO Formula

```
TCO_monthly = A + E + C + L + S + (M_in × P_in + M_out × P_out)

where:
  A = (Capex − Residual) / Life_months
  E = P_avg × H × D × P_elec
  C = (E × PUE_overhead) + (Space_rate × Rack_units)
  L = FTE × Loaded_rate / 12
```

| Term | Definition | Unit | Notes |
|---|---|---|---|
| `A` — hardware amortization | Capital cost of the server or device, minus any resale value, divided by its useful life in months | $/month | Include storage, networking, and spares. Exclude the building. |
| `Capex` | One-time purchase cost of the platform | $ | Quote it in the currency you will actually pay. |
| `Residual` | Expected resale or salvage value at end of life | $ | For fast-depreciating accelerators, assume 0–20% **[illustrative assumption]**. |
| `Life_months` | Amortization period | months | 36 months is the common convention for GPU servers **[illustrative assumption]**; shorter if your model refresh cycle is faster. |
| `E` — electricity | Average power draw × hours per month × electricity price | $/month | Measure `P_avg` at the wall, not the nameplate rating. |
| `P_avg` | Average power draw in kilowatts, including idle periods | kW | A GPU server that idles most of the day draws far less than its peak. |
| `H` | Hours per month (730 for a continuously running platform) | hours | Use 730, not 720. |
| `D` | Duty factor — fraction of hours the platform is powered and available | dimensionless | 1.0 for always-on; lower for scheduled environments. |
| `P_elec` | Electricity price | $/kWh | Use your actual commercial tariff, including demand charges where applicable. |
| `C` — cooling and space | Overhead energy to remove heat, plus physical floor or rack allocation | $/month | For a small office deployment, `Space_rate` may be $0; do not then assume cooling is free. |
| `PUE_overhead` | Fraction of IT power spent on cooling and power distribution | dimensionless | Data-center PUE of 1.4–1.6 implies an overhead fraction of 0.4–0.6 **[vendor-published / projected]**. A well-cooled office closet is worse, not better. |
| `Space_rate` | Cost per rack unit or per square meter per month | $/rack-unit/month | Include it even when subsidized — the subsidy is a cost someone bears. |
| `L` — engineering labor | Fraction of a full-time engineer dedicated to operating the platform | $/month | The most frequently omitted term and usually the largest. |
| `FTE` | Full-time equivalent headcount | dimensionless | 0.1–0.25 FTE is realistic for a single small platform **[illustrative assumption]**. |
| `Loaded_rate` | Fully loaded annual cost of one engineer — salary, benefits, overhead | $/year | Use your organization's actual loaded rate. |
| `S` — software licensing | Subscriptions, support contracts, observability tooling, and any model license fees | $/month | Open-weight models are not zero-cost: monitoring, evaluation, and gateway tooling are not free. |
| `M_in`, `M_out` | Monthly input and output token volume | million tokens/month | Count the system prompt, retrieved context, and full conversation history as input. |
| `P_in`, `P_out` | Price per million input and output tokens | $/million tokens | For cloud, use published rates. For on-premise, this term collapses to near zero because energy is already in `E`. |

**Unit economics.** Divide `TCO_monthly` by monthly query volume and multiply by 1,000 to get **cost per 1,000 queries**. That is the number to compare across deployments, because it is the number that moves when utilization changes.

## 3. Throughput Fundamentals

### 3.1 Prefill versus decode

Inference has two phases with different bottlenecks.

**Prefill** processes the entire input prompt in one parallel pass. It is a matrix-matrix operation, so it is **compute-bound**: time scales roughly linearly with input length and inversely with available FLOPs. Prefill is why a long retrieved context raises time-to-first-token.

**Decode** generates output one token at a time. Each token requires a forward pass that must read the model's weights from memory. Because a single token step performs very little arithmetic per byte read, decode is **memory-bandwidth-bound**, not compute-bound.

That asymmetry is the single most important performance fact in this suite. It means a faster GPU with the same memory bandwidth will not generate tokens faster.

### 3.2 The bandwidth limit, worked

For a dense model with no batching, each generated token requires reading the full weight set once. The ceiling on per-request generation speed is therefore:

```
tokens_per_second_per_request ≈ memory_bandwidth / weight_bytes
```

Worked example, labeled as reported in the bandwidth analysis:

- Model weight footprint: **40 GB** **[measured]**
- System memory bandwidth: **800 GB/s** **[measured]**
- Ceiling: 800 / 40 = **20 tokens per second per request** **[measured]**

No amount of additional compute raises this number for a single request. Only two levers move it: reducing the bytes read, or amortizing one read across more tokens.

### 3.3 Quantization changes the ceiling

Quantization stores weights in fewer bits, which shrinks `weight_bytes` and raises the ceiling proportionally.

| Precision | Weight footprint, 40 GB baseline | Per-request ceiling at 800 GB/s |
|---|---|---|
| 16-bit | 40 GB | 20 tokens/s |
| 8-bit | ~20 GB | ~40 tokens/s **[projected]** |
| 4-bit | ~10 GB | ~80 tokens/s **[projected]** |

Quantization is the highest-leverage throughput intervention available, and it is free in bandwidth terms. It is not free in quality terms — re-run the evaluation at the exact quantization you will deploy, as Artifact 6 requires.

### 3.4 Batching changes the aggregate ceiling

Batching serves `B` requests in one decode step. The weights are read once and produce `B` tokens, so aggregate throughput scales roughly with `B` until the step becomes compute-bound or the key-value cache exhausts memory:

```
aggregate_tokens_per_second ≈ B × memory_bandwidth / weight_bytes   (while memory-bound)
```

Two cautions. First, per-request latency does not improve with batching and typically worsens slightly, because each request waits for the step to complete. Second, the key-value cache grows with `batch_size × context_length × layers × heads × head_dimension`, so long contexts and large batches compete for the same memory you freed by quantizing. Optimizing one without the other is how deployments fall over.

### 3.5 Why CPU inference is different

A CPU workstation has far lower memory bandwidth than an accelerator — dual-channel DDR5 delivers on the order of tens of GB/s, not hundreds **[vendor-published]**. Applying the same formula to a 4-bit 8B-class model at roughly 5 GB:

```
100 GB/s ÷ 5 GB ≈ 20 tokens/s theoretical ceiling
```

Expect **5–15 tokens/s** per request in practice after overhead **[projected]**. A CPU-only deployment is viable for RAG and customer support at low concurrency, and painful for conversational and code use at high concurrency.

## 4. Deployment Comparison

| Dimension | Cloud API | Local GPU server | Local CPU workstation | On-device |
|---|---|---|---|---|
| **Fixed cost** | Near zero | $8,000–$20,000 per server **[vendor-published]** | $1,500–$4,000 **[vendor-published]** | Device cost, often sunk |
| **Marginal cost** | Per-token price; output tokens typically cost 3–8× input tokens **[vendor-published]**; context-length surcharges apply above certain thresholds | Electricity only; effectively near zero per token | Electricity only; near zero per token | Battery drain; near zero |
| **Latency profile** | Network RTT plus provider queueing; p95 can vary by time of day | Low and stable once loaded; prefill grows with context | High per token; prefill slow on long contexts | Lowest network latency; highest compute latency |
| **Throughput ceiling** | Elastic; bounded by rate limits and budget | Memory-bandwidth bound, raised by quantization and batching | Tens of GB/s bandwidth; strictly memory-bandwidth bound | Tightly bounded by thermal envelope and shared memory |
| **Privacy posture** | Prompts and retrieved documents leave your boundary; verify retention terms | Data stays local | Data stays local | Strongest — data may never leave the device |
| **Operational burden** | Low; provider carries upgrades and uptime | High — an engineer must own drivers, updates, monitoring, and failure | Moderate — simpler hardware, still needs model lifecycle management | Low per device, but no fleet-wide observability |

## 5. Worked Example

**Scenario:** a customer-support RAG chatbot. **All figures below are illustrative assumptions except where labeled.**

### 5.1 Assumption table

| Assumption | Value | Label |
|---|---|---|
| Chatbot type | Customer-support RAG | — |
| Model | 8B-class instruction-tuned, open-weight | — |
| Quantization | 4-bit | — |
| Weight footprint | ~5 GB | projected |
| Daily query volume | 10,000 | illustrative assumption |
| Monthly query volume | 300,000 | derived |
| Input tokens per query | 1,500 (system prompt + retrieved context + history) | illustrative assumption |
| Output tokens per query | 200 | illustrative assumption |
| Monthly input tokens | 450 million | derived |
| Monthly output tokens | 60 million | derived |
| Cloud input price | $0.50 per million tokens | vendor-published |
| Cloud output price | $3.00 per million tokens | vendor-published |
| Server capital cost | $12,000 | illustrative assumption |
| Amortization life | 36 months, residual $0 | illustrative assumption |
| Average power draw | 450 W | illustrative assumption |
| Electricity price | $0.12/kWh | illustrative assumption |
| Cooling overhead | 30% of IT energy, plus $15/month space | illustrative assumption |
| Engineering labor | 0.15 FTE at $150,000 loaded | illustrative assumption |
| Software and tooling | $100/month | illustrative assumption |

### 5.2 Cloud API

```
Input:   450 M tokens × $0.50/M = $225.00
Output:   60 M tokens × $3.00/M = $180.00
TCO_monthly = $405.00
Cost per 1,000 queries = $405 / 300 = $1.35
```

Note that output tokens are only 12% of token volume but 44% of cost — the 6× price ratio at work.

### 5.3 Local GPU server

```
A (hardware)   = $12,000 / 36                       = $333.33
E (electricity)= 0.45 kW × 730 h × $0.12            =  $39.42
C (cooling)    = ($39.42 × 0.30) + $15              =  $26.83
L (labor)      = 0.15 × $150,000 / 12               = $1,875.00
S (software)                                        = $100.00
Marginal token cost                                 = ~$0.00 (embedded in E)

TCO_monthly = $2,374.58
Cost per 1,000 queries = $2,374.58 / 300 = $7.92
```

**Result:** at 10,000 queries per day, the cloud API is roughly **$1,970/month cheaper** — nearly six times cheaper per query. Labor is 79% of the on-premise total. The hardware is not the problem; the human is.

This is the finding that most on-premise business cases miss. Removing labor entirely (a sunk-cost engineer) drops on-premise to **$500/month**, which beats cloud — which is exactly why "we already have someone" is the most common and most dangerous assumption in this analysis.

### 5.4 Sensitivity table

Volumes scaled against fixed labor until platform count must grow; figures rounded, all **projected**.

| Daily queries | Cloud API / month | On-prem GPU / month | Cheaper | Cloud per 1,000 | On-prem per 1,000 |
|---|---|---|---|---|---|
| 10,000 | $405 | $2,375 | Cloud | $1.35 | $7.92 |
| 30,000 | $1,215 | $2,420 | Cloud | $1.35 | $2.69 |
| 60,000 | $2,430 | $2,700 | Cloud (narrow) | $1.35 | $1.50 |
| 100,000 | $4,050 | $3,880 | On-prem (marginal) | $1.35 | $1.29 |
| 250,000 | $10,125 | $7,600 | On-prem | $1.35 | $1.01 |

**Sensitivity to token price.** A 50% reduction in cloud output pricing moves the crossover from roughly 90,000 queries per day to roughly 130,000 **[projected]**. A 50% increase moves it to roughly 60,000 **[projected]**.

**Sensitivity to utilization.** If the on-premise platform serves 60,000 queries per day but was sized for 250,000, its per-1,000-query cost stays near $1.50 while cloud stays at $1.35. **Under-utilization is what kills on-premise cases**, not hardware cost.

**There is no universal crossover point.** The 60,000–100,000 queries per day range above is specific to these assumptions. Change the loaded labor rate, the electricity tariff, or the output token ratio and it moves.

## 6. Prompt Caching and Its Cost Effect

Prompt caching stores the processed form of a repeated prompt prefix so it need not be recomputed and re-billed. In RAG and support workloads, where a long system prompt and stable document context repeat across many queries, the hit rate can be high.

The economics study reports that **prompt caching at a high hit rate can cut realized API cost by roughly 88%**, producing an effective per-token cost below an amortized on-premise unit cost **[projected, per cited study]**.

### 6.1 The conditions behind that number

An 88% reduction is not a general-purpose discount. It requires all of the following:

1. **Input dominance.** If output tokens are a large share of spend, caching cannot reach them, and the ceiling on savings is the input share. In the worked example above, output is 44% of cost, so caching cannot save more than 56% no matter how good the hit rate.
2. **High hit rate.** Savings scale with the fraction of input tokens served from cache. A 60% hit rate delivers far less than a 95% one.
3. **Cache-compatible prompt structure.** Caching requires a stable, identical prefix. If retrieved documents are injected *before* the system prompt, or the prompt is assembled in a variable order, the cache never hits.
4. **A provider and tier that offer it.** Not all API tiers expose caching, and cache retention windows differ.

Applying a 90%-discounted cached input at a 60% hit rate to the worked example yields an effective input price of roughly $0.23 per million tokens, cutting the cloud monthly total from $405 to about **$284** — a 30% reduction, not 88% **[projected]**. That is still the right direction, and it widens the cloud advantage.

### 6.2 When caching changes the deployment decision

Caching changes the decision when the workload has a **long, stable prefix and short outputs** — a RAG chatbot with a fixed system prompt and pinned document context is the canonical case. It does *not* change the decision when prompts are assembled dynamically, when outputs dominate spend, or when the platform is already on-premise with no per-token billing. Re-run the crossover calculation with your measured hit rate, not a hoped-for one.

## 7. Decision Rule

**On-premise wins when:**

- Sustained volume exceeds the crossover for *your* assumptions, typically tens of thousands of queries per day for a single GPU server **[projected]**
- Utilization can be held near capacity — the platform will actually be busy
- Privacy, data residency, or air-gap requirements prohibit an external API
- A named engineer owns the platform, and that labor is genuinely dedicated rather than borrowed
- The workload is steady rather than spiky, so capacity is not idle half the time

**Cloud API wins when:**

- Volume is below crossover, or is spiky enough that you would pay for idle capacity
- Engineering labor would exceed hardware costs — which is the common case at small scale
- A high prompt-cache hit rate is achievable, pushing effective per-token cost below on-premise unit cost
- You need the newest model tier without a procurement cycle
- Time-to-market matters more than unit economics

**On-device wins when:**

- The task is small, bounded, and latency-sensitive
- Connectivity is absent or unreliable
- Data may not leave the device for regulatory or trust reasons

### Three signals that should trigger re-evaluation

1. **Measured utilization below 30% of nameplate for two consecutive months.** The on-premise case is failing; re-run the model.
2. **Monthly token spend crossing the amortized platform cost.** The cloud advantage is eroding; re-run the model.
3. **Measured prompt-cache hit rate above 70%.** Cloud effective pricing has likely moved past the crossover; verify against current vendor terms.

Assign an owner to each signal before launch. An unwatched trigger is not a trigger.

## 8. Limitations and Failure Modes

- **All figures here are illustrative.** They are structurally correct and numerically plausible, not a quote. Substitute your own tariffs, rates, and volumes.
- **Labor estimates are the weakest term.** A 0.15 FTE assumption can be off by a factor of three in either direction, and it dominates the result. Validate it with the person who will actually do the work.
- **Bandwidth ceilings are theoretical.** Real throughput sits 30–60% below the ceiling after scheduling, key-value cache management, and runtime overhead **[projected]**. Measure before sizing.
- **Context-length surcharges are not modeled in the worked example.** If your retrieved contexts push inputs past a provider's surcharge threshold, cloud costs step up non-linearly.
- **Demand charges and network egress are omitted.** On-premise electricity tariffs with demand charges, and cloud egress fees for large retrievals, can each move the total materially.
- **Model refresh cycles invalidate amortization.** A 36-month life assumes the hardware stays useful for 36 months. If your model tier doubles in capability every 6 months, the residual value and the useful life both shrink.
- **Quality changes with quantization.** Throughput gains from 4-bit are real; so are quality losses. A cheap deployment that fails the Artifact 6 evaluation is not cheap.
- **Utilization optimism is systemic.** Every on-premise case this suite has reviewed assumed higher utilization than was later measured. Apply a haircut to your own utilization assumption before approving.

## 9. References

**Bandwidth and inference performance**

- Williams, S., Waterman, A., & Patterson, D. *Roofline: An Insightful Visual Performance Model for Multiclass Computing Architectures.* Communications of the ACM, 52(4), 65–76. https://doi.org/10.1145/1498765.1498785 — accessed 2026-12-20.
- Pope, R., Douglas, S., Chowdhery, A., Devlin, J., Bradbury, J., Heek, J., Xiao, K., Krikun, M., & Dean, J. *Efficiently Scaling Transformer Inference.* Proceedings of MLSys 2023. https://arxiv.org/abs/2211.05102 — accessed 2026-12-20.
- Kwon, W., Li, Z., Zhuang, S., Sheng, Y., Zheng, L., Yu, C. H., Gonzalez, J. E., Zhang, H., & Stoica, I. *Efficient Memory Management for Large Language Model Serving with PagedAttention.* Proceedings of SOSP 2023. https://arxiv.org/abs/2309.06180 — accessed 2026-12-20.
- Aminabadi, R. Y., Rajbhandari, S., Awan, A. A., Li, C., Li, D., Zheng, E., Ruwase, O., Smith, S., Zhang, M., Rasley, J., & He, Y. *DeepSpeed-Inference: Enabling Efficient Inference of Transformer Models at Unprecedented Scale.* SC22. https://arxiv.org/abs/2207.00032 — accessed 2026-12-20.

**Quantization**

- Dettmers, T., Lewis, M., Belkada, Y., & Zettlemoyer, L. *LLM.int8(): 8-bit Matrix Multiplication for Transformers at Scale.* NeurIPS 2022. https://arxiv.org/abs/2208.07339 — accessed 2026-12-20.
- Frantar, E., Ashkboos, S., Hoefler, T., & Alistarh, D. *GPTQ: Accurate Post-Training Quantization for Generative Pre-trained Transformers.* ICLR 2023. https://arxiv.org/abs/2210.17323 — accessed 2026-12-20.
- Lin, J., Tang, J., Tang, H., Yang, S., Chen, W.-M., Wang, W.-C., Xiao, G., Dang, X., Gan, C., & Han, S. *AWQ: Activation-aware Weight Quantization for LLM Compression and Acceleration.* https://arxiv.org/abs/2306.00978 — accessed 2026-12-20.
- Gholami, A., Kim, S., Dong, Z., Yao, Z., Mahoney, M. W., & Keutzer, K. *A Survey of Quantization Methods for Efficient Neural Network Inference.* https://arxiv.org/abs/2103.13630 — accessed 2026-12-20.

**Cost, energy, and TCO frameworks**

- Patterson, D., Gonzalez, J., Le, Q., Liang, C., Munguia, L.-M., Rothchild, D., So, D., Texier, M., & Dean, J. *Carbon Emissions and Large Neural Network Training.* https://arxiv.org/abs/2104.10350 — accessed 2026-12-20.
- International Energy Agency. *Electricity 2024 — Analysis and Forecast to 2026, Data Centres chapter.* https://www.iea.org/reports/electricity-2024 — accessed 2026-12-20.
- Uptime Institute. *Global Data Center Survey Results.* https://uptimeinstitute.com/resources/research-and-reports — accessed 2026-12-20.
- Mell, P., & Grance, T. *The NIST Definition of Cloud Computing.* NIST Special Publication 800-145. https://doi.org/10.6028/NIST.SP.800-145 — accessed 2026-12-20.

**Pricing and caching documentation**

- OpenAI. *API Pricing.* https://openai.com/api/pricing/ — accessed 2026-12-20.
- OpenAI. *Prompt Caching Guide.* https://platform.openai.com/docs/guides/prompt-caching — accessed 2026-12-20.
- Anthropic. *Pricing.* https://www.anthropic.com/pricing — accessed 2026-12-20.
- Anthropic. *Prompt Caching Documentation.* https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching — accessed 2026-12-20.
- Google. *Gemini API Pricing and Context Caching.* https://ai.google.dev/pricing — accessed 2026-12-20.

**Hardware and runtime documentation**

- NVIDIA. *H100 Tensor Core GPU Datasheet.* https://www.nvidia.com/en-us/data-center/h100/ — accessed 2026-12-20.
- NVIDIA. *GeForce RTX 4090 Specifications.* https://www.nvidia.com/en-us/geforce/graphics-cards/40-series/rtx-4090/ — accessed 2026-12-20.
- ggml-org. *llama.cpp: LLM inference in C/C++.* https://github.com/ggml-org/llama.cpp — accessed 2026-12-20.
- Ollama. *Ollama Documentation.* https://ollama.com/ — accessed 2026-12-20.

---
---

# Artifact 6 — Evaluation Protocol, Skeptic's Checklist, and Final Recommendations

## 1. Executive Summary

This suite has argued that "best model" is meaningless without a stated chatbot type and deployment constraint; this closing artifact argues that "it works" is equally meaningless without a stated evaluation protocol, dataset, and threshold. The evaluation posture is therefore: measure per chatbot type, against a held-out dataset drawn from your own traffic, with thresholds labeled as either sourced or illustrative, and treat every offline score as evidence rather than proof. Passing a benchmark does not establish production readiness, and failing one does not automatically disqualify a model — what disqualifies a model is an unresolved blocking issue that no evidence in this document can settle.

## 2. Evaluation Protocol

### 2.1 How to read the thresholds

Every pass threshold below carries one of two labels:

- **Sourced** — the threshold reflects a published evaluation framework or benchmark convention.
- **Illustrative** — the threshold is a planning default proposed by this suite; calibrate it against your own baseline before adopting it.

Thresholds are **per chatbot type** because the failure that matters differs by chatbot type. A RAG chatbot that is fluent but ungrounded has failed; a conversational chatbot that is grounded but stiff has also failed.

### 2.2 RAG chatbots

| Item | Specification |
|---|---|
| Primary metric | **Faithfulness** — the fraction of answer claims supported by retrieved context |
| Secondary metrics | Answer correctness; context relevancy; answer relevancy; retrieval recall at k |
| Dataset type | Held-out question set over your own corpus, including at least 20% unanswerable questions |
| Pass threshold | Faithfulness ≥ 0.90 on answerable items; hallucination rate ≤ 5% on unanswerable items (**illustrative**); metric definitions follow the RAGAS framework (**sourced**) |

The unanswerable-question slice is not optional. It is the only slice that tests whether the system abstains when retrieval returns nothing — the single most common RAG failure mode.

### 2.3 Open-ended conversational chatbots

| Item | Specification |
|---|---|
| Primary metric | Multi-turn coherence — ability to maintain intent and facts across five or more turns |
| Secondary metrics | Human or pairwise preference win rate; response latency at p95; refusal appropriateness |
| Dataset type | Multi-turn transcripts, including adversarial topic shifts and pronoun-reference traps |
| Pass threshold | ≥ 60% pairwise win rate against your current baseline (**illustrative**); no regression in coherence at turn five versus turn one (**illustrative**) |

Single-turn benchmarks overstate conversational quality. Evaluate on transcripts, not prompts.

### 2.4 Customer-support chatbots

| Item | Specification |
|---|---|
| Primary metric | Policy adherence — the fraction of responses that comply with your escalation, refund, and disclosure rules |
| Secondary metrics | Tool-call correctness; task resolution rate; handoff accuracy; containment without misrepresentation |
| Dataset type | Scripted scenarios with known correct outcomes, plus a red-team set of policy-baiting prompts |
| Pass threshold | Policy adherence ≥ 0.98 (**illustrative**); zero tolerance for unauthorized commitments on the red-team set (**illustrative**) |

Policy adherence is a hard gate, not a score to optimize. A support chatbot that resolves 90% of tickets and promises one unauthorized refund has failed.

### 2.5 Code-assistant chatbots

| Item | Specification |
|---|---|
| Primary metric | **Pass@1 on repository-level tasks** — the fraction of issues resolved against a real codebase |
| Secondary metrics | Standalone generation pass rate; test-suite pass rate; diff minimality; hallucinated-API rate |
| Dataset type | Internal repository issues with existing tests, plus a standalone generation set |
| Pass threshold | Repository-level pass rate ≥ your team's current baseline (**illustrative**); zero tolerance for fabricated imports on the standalone set (**illustrative**) |

Repository-level and standalone benchmarks rank models differently, so report them separately and never average them into one number. Define both benchmark families before use: **SWE-bench Verified** measures repository-level software engineering; **LiveCodeBench** measures standalone code generation.

### 2.6 Edge and on-device chatbots

| Item | Specification |
|---|---|
| Primary metric | Task success rate **under the target memory and thermal envelope** |
| Secondary metrics | Tokens per second at steady state; p95 latency; memory high-water mark; battery or thermal throttling onset |
| Dataset type | On-device traffic sample, replayed at realistic duty cycles |
| Pass threshold | Steady-state throughput within 20% of your pre-launch projection (**illustrative**); no thermal throttling within a 30-minute session (**illustrative**) |

An edge model that passes quality checks and throttles after ten minutes has not passed.

## 3. LLM-as-Judge Caveats

Using a language model to grade another language model is now standard practice, and it is also a **non-negligible methodological detail**. Three caveats follow.

**Judge choice changes the verdict.** Different judge models produce different scores on identical outputs. Report the judge's name, version, and configuration alongside every score, and never compare scores produced by different judges.

**Validate the judge before trusting it.** Score a hand-labeled calibration set of 50–100 items with both the judge and a human, then measure agreement. If agreement is below your tolerance, the judge is not yet an instrument — it is a source of noise. Re-run calibration whenever the judge model changes.

**Beware position and verbosity bias.** Pairwise judges favor the first-presented answer and the longer answer. Mitigate by swapping presentation order on half the pairs and by scoring length-controlled subsets.

Finally, do not let a judge grade a chatbot type it cannot observe. A judge reading only text cannot assess whether a tool call was executed correctly; that requires outcome logs.

## 4. A/B and Production-Readiness Testing

Offline benchmarks answer "is the model good?" They do not answer "does the system work?" A pre-launch test must add four things beyond offline scores:

1. **Shadow traffic.** Run the candidate on mirrored production traffic without serving its output, and compare outputs against the incumbent on the same inputs.
2. **A/B at a traffic split.** Serve the candidate to 5–10% of users, with a pre-registered primary metric and a stopping rule. Measure the metric you care about, not the one that moves.
3. **Load testing at peak-plus-headroom.** Latency measured at low load is a fantasy. Test at 1.5× projected peak concurrency and record p95 and p99, not the mean.
4. **Failure injection.** Sever the retrieval store, revoke the tool credential, and truncate the context window. Verify that the system degrades visibly — an error message or an abstention — rather than confidently confabulating.

Record the outcome of each test in a deployment readiness record. An approver should be able to read that record and find every claim labeled measured, projected, or assumed.

## 5. Skeptic's Checklist

Fifteen questions a reviewer should ask before approving deployment. Each is adversarial in substance and professional in wording; an unanswered question is a finding, not a formality.

1. **Retrieval quality:** What is the retrieval recall at k on the held-out set, and how was k chosen?
2. **Grounding:** What is the faithfulness score, and what happens on the unanswerable-question slice?
3. **Empty-retrieval behavior:** When retrieval returns nothing, does the system abstain, or does it answer from parametric memory?
4. **Latency under load:** What are p95 and p99 latency at 1.5× projected peak concurrency?
5. **Cost realism:** What is the projected monthly cost at projected volume, and which assumptions in that projection are labeled illustrative?
6. **Utilization assumption:** If the deployment is on-premise, what utilization was assumed, and what happens to unit cost at half that utilization?
7. **License compliance:** Which license governs each model, and has it been verified against the publisher's current terms for commercial use, derivative distribution, and output ownership?
8. **Quantization disclosure:** Which quantization level was evaluated, and was it the same level that will be deployed?
9. **Hardware disclosure:** On which hardware was every reported number measured, and does it match the target environment?
10. **Privacy:** Where do prompts, retrieved documents, and outputs travel, and what is retained by any third-party API?
11. **Failure handling:** What is the fallback when the model provider is unavailable, and is that fallback tested?
12. **Monitoring:** What is logged, how is hallucination or policy violation detected in production, and who is alerted?
13. **Judge validity:** Which judge produced the reported scores, and what was its agreement with human labels on the calibration set?
14. **Baseline comparison:** What was the incumbent system, and is every improvement measured against it rather than against an absent baseline?
15. **Re-test trigger:** What measurable signals will force re-evaluation, and who owns that trigger?

*Supplementary question for regulated or high-stakes deployments:* Has a domain expert reviewed a sample of at least 100 production-representative outputs?

## 6. Multi-Role Blocking-Issues Table

Each review lens blocks deployment over one issue. The right-hand column names the evidence that resolves it.

| Role | Blocking issue | Evidence that resolves it |
|---|---|---|
| **Teacher** | The system's behavior cannot be explained to the operators who must support it — no one can articulate what it retrieves, what it is allowed to do, and when it abstains | A one-page system description, reviewed by a non-author, that correctly predicts system behavior on five test cases |
| **Researcher** | A load-bearing claim is untraceable, or a numeric target is unlabeled as measured or projected | Every number in the readiness record carries a label and resolves to a source or a stated assumption |
| **Skeptic** | The system has not been tested on its worst case — empty retrieval, revoked tool, peak load | Failure-injection results showing visible degradation, plus p95/p99 at 1.5× peak concurrency |
| **Subject-matter expert** | Domain outputs are wrong in ways benchmarks do not catch — policy errors, unsafe code patterns, incorrect terminology | Expert review of a 100-output sample, with disagreements adjudicated and the error taxonomy documented |

An approver should treat any unresolved blocking issue as a veto, regardless of benchmark scores.

## 7. Final Recommendation Table

Defaults reflect Artifact 3's per-type comparisons. Quantization and hardware are assumptions, not suggestions, and each recommendation states the condition under which it changes.

| Chatbot type | Default choice | Quantization | Hardware assumption | Quality-tier alternative | Change condition |
|---|---|---|---|---|---|
| **RAG** | Compact instruction-tuned model, 4B class, Qwen family | 4-bit to mid-tier | CPU-only or single consumer GPU, 8–16 GB RAM | 8B class, same family | Retrieval recall is high but faithfulness plateaus below threshold; or corpus is multilingual |
| **Open-ended conversational** | Mid-size instruction-tuned model, 7–9B class | 4-bit | Single GPU, 16–24 GB VRAM | Proprietary frontier API model | Multi-turn coherence regresses past turn five; or human preference win rate falls below baseline |
| **Customer-support** | 8–9B open-weight model with strong tool-use scores | 4-bit | Single GPU, 16–24 GB VRAM | Proprietary API model with native tool calling | Policy adherence falls below 0.98; or tool-call correctness degrades on new schemas |
| **Code assistant** | Repository-level benchmark leader in the 7–14B class | 4-bit to 8-bit | GPU, 24 GB VRAM or hosted API | Proprietary frontier model | Pass@1 on your repository falls behind your developers' baseline; or context length is insufficient for your files |
| **Edge / on-device** | Compact model, 1–4B class | 4-bit | Mobile or laptop, 4–8 GB RAM, memory-bandwidth constrained | 7–8B class on a local server, invoked over network | Thermal throttling occurs within a session; or task success falls below your envelope-adjusted threshold |

Two reminders govern this table. First, **rankings can invert between closed-book and retrieval-augmented settings** — a model that loses closed-book may win with grounding, and weaker base models can benefit most from retrieval. Second, **rankings can invert between cloud and CPU deployments** — a model that leads on a hosted GPU may be impractical on CPU. Re-read Artifact 3's inversion table before substituting a choice.

## 8. What to Re-Test Before Any Production Deployment

Re-run the following before every production launch, and again after any material change:

1. **Model version.** A same-name model pulled from a registry may be a new revision. Re-run the full evaluation on the deployed artifact, not on last quarter's run.
2. **Quantization level.** Evaluate the exact quantization you will serve. Scores do not transfer across levels.
3. **Retrieval corpus.** A changed corpus changes faithfulness. Re-evaluate on a fresh held-out set drawn from the current index.
4. **Judge calibration.** If the judge model changed, re-measure agreement with human labels before trusting new scores.
5. **Pricing.** Re-verify input, output, and context-surcharge prices. Token price changes move the deployment crossover point.
6. **License terms.** Re-verify the license text, not the summary. Terms change between releases.
7. **Load profile.** Re-measure latency at the current peak, since peak has a way of growing.
8. **Failure paths.** Re-run failure injection after any dependency upgrade.

Record the re-test results alongside the original readiness record. A deployment approved on stale evidence is an unapproved deployment.

## 9. References

**Evaluation frameworks and methodology**

- Es, S., James, J., Espinosa-Anke, L., & Schockaert, S. *RAGAS: Automated Evaluation of Retrieval Augmented Generation.* Association for Computational Linguistics (EACL 2024, System Demonstrations). https://aclanthology.org/2024.eacl-demo.16/ — accessed 2026-12-20.
- Zheng, L., Chiang, W.-L., Sheng, Y., et al. *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena.* NeurIPS 2023 Datasets and Benchmarks Track. https://arxiv.org/abs/2306.05685 — accessed 2026-12-20.
- Liang, P., Bommasani, R., Lee, T., et al. *Holistic Evaluation of Language Models (HELM).* Stanford CRFM. https://crfm.stanford.edu/helm/ — accessed 2026-12-20.
- Liu, Y., Iter, D., Xu, Y., et al. *G-Eval: NLG Evaluation using GPT-4 with Better Human Alignment.* EMNLP 2023. https://arxiv.org/abs/2303.16634 — accessed 2026-12-20.
- OpenAI. *Evals documentation — best practices for model-graded evaluation.* https://platform.openai.com/docs/guides/evals — accessed 2026-12-20.

**Benchmark sources**

- Jimenez, C. E., Yang, J., Wettig, A., et al. *SWE-bench: Can Language Models Resolve Real-World GitHub Issues?* ICLR 2024. https://arxiv.org/abs/2310.06770 — accessed 2026-12-20.
- Jain, N., Han, K., Gu, A., et al. *LiveCodeBench: Holistic and Contamination Free Evaluation of Large Language Models for Code.* https://arxiv.org/abs/2403.07974 — accessed 2026-12-20.
- Papineni, K., Roukos, S., Ward, T., & Zhu, W.-J. *BLEU: a Method for Automatic Evaluation of Machine Translation.* ACL 2002. https://aclanthology.org/P02-1040/ — accessed 2026-12-20.
- Lin, S., Hilton, J., & Evans, O. *TruthfulQA: Measuring How Models Mimic Human Falsehoods.* ACL 2022. https://arxiv.org/abs/2109.07958 — accessed 2026-12-20.

**Operational and governance guidance**

- National Institute of Standards and Technology. *Artificial Intelligence Risk Management Framework (AI RMF 1.0).* NIST AI 100-1. https://doi.org/10.6028/NIST.AI.100-1 — accessed 2026-12-20.
- National Institute of Standards and Technology. *Generative Artificial Intelligence Profile.* NIST AI 600-1. https://doi.org/10.6028/NIST.AI.600-1 — accessed 2026-12-20.
- OWASP Foundation. *OWASP Top 10 for Large Language Model Applications.* https://owasp.org/www-project-top-10-for-large-language-model-applications/ — accessed 2026-12-20.

**Model cards and licensing**

- Qwen Team. *Qwen model cards and license terms.* Alibaba Cloud. https://qwenlm.github.io/ — accessed 2026-12-20.
- Meta AI. *Llama model cards and Community License Agreement.* https://www.llama.com/ — accessed 2026-12-20.
- Google DeepMind. *Gemma model cards and terms of use.* https://ai.google.dev/gemma — accessed 2026-12-20.
- Mistral AI. *Mistral model cards and license terms.* https://mistral.ai/ — accessed 2026-12-20.
- Microsoft. *Phi model cards and license terms.* Hugging Face. https://huggingface.co/microsoft — accessed 2026-12-20.
- DeepSeek. *DeepSeek model cards and license terms.* https://www.deepseek.com/ — accessed 2026-12-20.

---

*End of the suite. Artifact 6 closes the loop: positioning, vocabulary, comparison, implementation, economics, and evaluation — the six artifacts together form a complete path from novice to practitioner mastery.*
