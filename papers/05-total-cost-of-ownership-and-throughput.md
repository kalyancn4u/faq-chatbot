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
