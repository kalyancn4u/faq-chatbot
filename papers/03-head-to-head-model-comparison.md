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
