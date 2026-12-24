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
