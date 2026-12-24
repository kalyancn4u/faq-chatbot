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
