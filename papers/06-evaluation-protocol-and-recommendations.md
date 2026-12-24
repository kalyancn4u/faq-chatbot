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
