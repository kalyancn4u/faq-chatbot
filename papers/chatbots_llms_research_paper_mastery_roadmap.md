# Chatbots and LLMs: The Research Paper Mastery Roadmap

*A chronological and conceptual journey from early conversational systems to frontier research*


## How to use this guide

This is a companion learning article based on the attached research-paper roadmap. It reorganizes the paper list into an explanatory curriculum: the historical narrative, the technical concepts to master, the reading priorities, and the practical work that turns reading into competence.

**The core method:** read a paper to understand a problem; implement its central idea; evaluate it against a baseline; inspect limitations; then decide what to study next.

> The attachment is a curated research map. It should be used as a starting point for verifying primary sources, not as an immutable list of every paper or a definitive ranking of current SOTA.


## Purpose: learn the evolution, not just the paper titles

This roadmap turns the attached research-paper collection into a guided course of study. Its central idea is simple: modern large language models are the result of successive research generations. Each generation addressed limitations in representation, learning, context, scale, interaction, knowledge access, reasoning, efficiency, or reliability.

The objective is not to collect paper titles or memorize model names. It is to understand:
- what problem a paper set out to solve;
- why earlier approaches were insufficient;
- what conceptual or engineering change it introduced;
- what evidence supports the authors' claims;
- what limitations remain; and
- what you can implement or investigate next.

Use the chronology to understand the story, and the research pillars to organize your long-term expertise. Read selectively, but implement consistently.


## 1. The complete research landscape

The field can be organized into 17 connected research areas:

| # | Research area | Central question |
|---|---|---|
| 1 | Origins of conversational AI | How did machines first imitate dialogue? |
| 2 | Statistical NLP | How can language patterns be modelled probabilistically? |
| 3 | Neural language models | Can neural networks learn useful language representations? |
| 4 | Sequence-to-sequence learning | How can one sequence be transformed into another? |
| 5 | Attention mechanisms | How can a model focus on relevant context? |
| 6 | Transformers | Can attention replace recurrence as the core sequence mechanism? |
| 7 | Pretrained language models | Can general language knowledge transfer across tasks? |
| 8 | Scaling laws | How do data, parameters, and compute affect capability? |
| 9 | Instruction tuning | How can a model learn to follow diverse requests? |
| 10 | Alignment and RLHF | How can model behaviour better reflect human preferences and safety goals? |
| 11 | Retrieval-augmented generation | How can responses use external, inspectable knowledge? |
| 12 | Efficient LLMs | How can models be trained and served with less compute and memory? |
| 13 | Reasoning models | How can models solve multi-step problems more reliably? |
| 14 | Multimodal LLMs | How can models understand and generate across text, images, audio, and video? |
| 15 | Agents and tool use | How can models plan and act through external systems? |
| 16 | Advanced architectures | What alternatives or extensions can improve sequence modelling? |
| 17 | Evaluation and frontier research | How do we measure capability, reliability, safety, and progress? |

These areas overlap. For example, a reasoning agent may combine a pretrained Transformer, retrieval, tool calling, memory, preference tuning, and an evaluation harness. The research landscape is therefore better understood as a connected system than as 17 isolated subjects.


## 2. Origins of conversational AI (1950–1990)

**Guiding question:** What does it mean for a machine to converse, and how much apparent intelligence can be produced by rules?

Important landmarks:
- **Turing — Computing Machinery and Intelligence (1950):** introduces the imitation-game framing and a practical debate about machine intelligence.
- **Weizenbaum — ELIZA (1966):** demonstrates pattern matching and scripted conversational responses. It is historically important precisely because convincing dialogue can occur without deep semantic understanding.
- **Licklider — The Computer as a Communication Device (1968):** anticipates interactive human-computer communication and human-computer collaboration.
- **Colby — PARRY (1972):** uses rules and an internal representation of conversational assumptions to simulate a distinctive dialogue style.
- **Searle — Minds, Brains, and Programs (1980):** the Chinese Room argument challenges the assumption that symbol manipulation alone establishes understanding.
- **Rumelhart, Hinton, and Williams — Learning Representations by Back-Propagating Errors (1986):** establishes backpropagation as a key method for training neural networks.

**Learn:** symbolic AI, pattern matching, dialogue state, rule-based NLU/NLG, the distinction between linguistic behaviour and understanding, and the foundations of neural learning.

**Reflect:** ELIZA is not an early LLM. It is a useful baseline for understanding the difference between scripted response generation and learned language modelling.


## 3. Statistical NLP and early language modelling (1990–2012)

**Guiding question:** How can language systems learn patterns from data instead of depending entirely on handcrafted rules?

Research landmarks:
- **Brown et al. — A Statistical Approach to Machine Translation (1990):** models translation using statistical evidence from bilingual corpora.
- **Bengio et al. — A Neural Probabilistic Language Model (2003):** learns distributed word representations and predicts words from context.
- **Collobert and Weston — A Unified Architecture for Natural Language Processing (2008):** explores shared neural representations across NLP tasks.
- **Hinton et al. — Deep Neural Networks for Acoustic Modeling in Speech Recognition (2011):** demonstrates the growing effectiveness of deep learning for speech.
- **Mikolov et al. — Word2Vec papers (2013):** learn useful word vectors from distributional context.
- **Pennington et al. — GloVe (2014):** combines global co-occurrence statistics with vector representations.
- **Cho et al. and Sutskever et al. — RNN Encoder–Decoder and Sequence to Sequence Learning (2014):** establish neural sequence transformation.
- **Bahdanau et al. — Neural Machine Translation by Jointly Learning to Align and Translate (2014):** introduces attention-based alignment.

**Learn:** n-gram language models, probability, smoothing, vector spaces, embeddings, RNNs, LSTMs, GRUs, encoder–decoder models, teacher forcing, sequence loss, and exposure bias.

**Conceptual transition:** statistical models estimate patterns in sequences; neural models learn distributed representations; sequence-to-sequence systems learn transformations; attention begins to address the information bottleneck of fixed-length encodings.


## 4. Attention and the Transformer revolution (2015–2018)

**Guiding question:** How can a model dynamically select useful context and process sequences efficiently?

Key reading:
- **Luong et al. — Effective Approaches to Attention-based Neural Machine Translation (2015):** compares practical global and local attention mechanisms.
- **Xu et al. — Show, Attend and Tell (2015):** applies visual attention to image caption generation.
- **Ba, Kiros, and Hinton — Layer Normalization (2016):** introduces a normalization method that helps stabilize neural network training.
- **Vaswani et al. — Attention Is All You Need (2017):** introduces the Transformer, built around self-attention rather than recurrent sequence processing.
- **Gehring et al. — Convolutional Sequence to Sequence Learning (2017):** explores convolutional alternatives to recurrence.
- **Liu et al. — Generating Wikipedia by Summarizing Long Sequences (2018):** investigates hierarchical approaches to long-document summarization.
- **Jay Alammar — The Illustrated Transformer (2018):** an accessible educational explanation, not a research paper.

**Learn:** queries, keys and values; scaled dot-product attention; self-attention and cross-attention; multi-head attention; positional encodings; encoder, decoder, and encoder–decoder stacks; residual connections; normalization; causal masking; and attention's computational costs.

**Implementation checkpoint:** implement scaled dot-product attention with tensor shapes written beside every operation. Then implement a causal mask and verify that future tokens cannot influence earlier predictions.


## 5. Pretrained language models and foundation models (2018–2020)

**Guiding question:** Can a model acquire broad language knowledge through pretraining and transfer it to many downstream tasks?

Important papers:
- **Radford et al. — Improving Language Understanding by Generative Pre-Training (2018):** early GPT work combining generative pretraining with task adaptation.
- **Devlin et al. — BERT (2018):** bidirectional Transformer pretraining using masked language modelling.
- **Howard and Ruder — ULMFiT (2018):** demonstrates effective transfer learning for text classification.
- **Radford et al. — GPT-2 (2019):** explores broad task behaviour emerging from generative language modelling.
- **Yang et al. — XLNet (2019):** proposes permutation-based autoregressive pretraining.
- **Liu et al. — RoBERTa (2019):** shows the importance of data, optimization, and training choices in BERT-style pretraining.
- **Raffel et al. — T5 (2019):** frames many NLP tasks as text-to-text problems.
- **Brown et al. — GPT-3 (2020):** demonstrates zero-shot and few-shot in-context learning at scale.
- **Guu et al. — REALM (2020):** integrates retrieval into language-model pretraining.
- **Lewis et al. — Retrieval-Augmented Generation (2020):** establishes a retriever-generator approach for knowledge-intensive tasks.
- **Kitaev et al. — Reformer (2020):** explores more efficient attention and reversible layers.
- **Beltagy et al. — Longformer (2020):** uses local and global attention patterns for long documents.
- **Kaplan et al. — Scaling Laws for Neural Language Models (2020):** studies empirical relationships between model size, data, compute, and loss.

**Learn:** pretraining versus fine-tuning; masked versus autoregressive objectives; encoder-only, decoder-only, and encoder–decoder models; transfer learning; zero-shot, one-shot, and few-shot learning; in-context learning; retrieval-augmented language modelling; and scaling laws.

**Important distinction:** a model's context window is not the same as a reliable external knowledge base. Retrieval and long-context processing solve related but different problems.


## 6. Scaling, instruction tuning, and alignment (2021–2022)

**Guiding question:** How did pretrained text predictors become assistants that can follow instructions and better reflect human preferences?

Key reading:
- **Bommasani et al. — On the Opportunities and Risks of Foundation Models (2021):** frames foundation models as broadly adaptable systems and examines their risks.
- **Hoffmann et al. — Training Compute-Optimal Large Language Models (2022 publication):** develops compute-optimal scaling insights, including the importance of balancing model size and training tokens.
- **Wei et al. — Finetuned Language Models Are Zero-Shot Learners (2021):** demonstrates the value of instruction tuning through FLAN.
- **Hu et al. — LoRA (2021):** introduces low-rank adaptation for parameter-efficient fine-tuning.
- **Wei et al. — Chain-of-Thought Prompting (2022):** investigates prompting models to produce intermediate steps for multi-step tasks.
- **Ouyang et al. — Training Language Models to Follow Instructions with Human Feedback (2022):** presents the InstructGPT approach and a widely influential SFT, reward modelling, and RLHF pipeline.
- **Bai et al. — Constitutional AI (2022):** explores principle-guided AI feedback.
- **Wang et al. — Self-Instruct (2022):** uses model-generated instructions to expand instruction datasets.
- **Wei et al. — Emergent Abilities of Large Language Models (2022):** examines reported capability changes with scale; interpretation of emergence depends on measurement choices.
- **Bai et al. — Training a Helpful and Harmless Assistant with RLHF (2022):** studies preference-based training.
- **Lightman et al. — process- and outcome-based feedback for math (work published in 2023):** motivates evaluating intermediate steps as well as final answers.

**Learn:** instruction datasets, supervised fine-tuning, reward models, PPO, preference optimization, DPO, constitutional methods, LoRA/QLoRA, chain-of-thought prompting, and careful measurement of scaling-related capabilities.

**Critical perspective:** alignment methods shape behaviour relative to feedback and objectives. They do not guarantee truth, robust reasoning, or universally correct values.


## 7. Modern conversational LLMs (2022–2024)

**Guiding question:** What changed when language models became general-purpose conversational assistants and open-weight ecosystems matured?

Representative reports and papers:
- **Introducing ChatGPT (OpenAI, 2022):** describes the conversational assistant experience built on instruction following and human feedback.
- **GPT-4 Technical Report (2023):** documents capabilities, evaluation, and safety considerations.
- **LLaMA and Llama 2 (2023):** advance the open-weight foundation and chat-model ecosystem.
- **Mistral 7B (2023):** explores an efficient model using grouped-query and sliding-window attention.
- **Mixtral of Experts (2023):** demonstrates sparse Mixture-of-Experts.
- **Direct Preference Optimization (2023):** proposes an offline preference-optimization approach.
- **Tree of Thoughts (2023):** explores branching and search-based reasoning.
- **Lost in the Middle (2023):** demonstrates that models may not use all positions in long contexts equally well.
- **FlashAttention-2 (2023):** improves attention efficiency through better parallelism and work partitioning.
- **The Llama 3 Herd of Models (2024):** describes model training and evaluation.
- **Gemini Technical Report (2024):** presents a multimodal model family.
- **Claude 3 Model Card (2024):** documents model capabilities, evaluation, and limitations.
- **Qwen2 Technical Report (2024):** describes multilingual model development.
- **DeepSeek-V2 (2024):** introduces Multi-head Latent Attention and an efficient MoE design.

**Learn:** message roles, system prompts, chat templates, context windows, model cards, technical reports, open-weight versus hosted models, GQA, MoE, FlashAttention, inference, and safety evaluation.

**Practical lesson:** a model family name does not tell you enough. Inspect its model card, training context, tokenizer, chat template, license, evaluation methodology, and deployment requirements.


## 8. Retrieval-augmented generation and enterprise chatbots (2020–2025)

**Guiding question:** How can a chatbot answer from current, private, domain-specific, or auditable sources?

Research progression:
- **RAG (Lewis et al., 2020):** combines parametric language knowledge with retrieved passages.
- **DPR (Karpukhin et al., 2020):** dense passage retrieval for open-domain QA.
- **Fusion-in-Decoder (Izacard and Grave, 2021):** combines multiple retrieved passages during generation.
- **RETRO (Borgeaud et al., 2021):** retrieves from a large external corpus during language modelling.
- **Atlas (Izacard et al., 2022):** studies few-shot learning with retrieval-augmented models.
- **InstructOR (Ni et al., 2022):** instruction-tuned dense retrieval.
- **Self-RAG (Asai et al., 2023):** combines retrieval, generation, and self-critique.
- **Corrective RAG (2024):** evaluates retrieval quality and introduces corrective behaviour.
- **GraphRAG (Edge et al., 2024):** uses graph structure and community summaries for corpus-level questions.
- **RAPTOR (Sarthi et al., 2024):** organizes documents into hierarchical summaries.
- **RAGAS (2024):** provides automated RAG evaluation metrics.
- **ARES (2024):** evaluates RAG components using automated judges and statistical techniques.
- **RAG survey (Gao et al., 2024):** organizes the broader design space.
- **Adaptive-RAG (2024):** selects retrieval strategies based on question complexity.
- **Agentic RAG surveys and reasoning-driven RAG work (2024–2025):** explore planning, iterative retrieval, and evidence verification.

**Learn:** TF-IDF, BM25, dense retrieval, embeddings, chunking, metadata, vector indexes, hybrid search, reranking, cross-encoders, query rewriting, multi-query retrieval, context compression, knowledge graphs, GraphRAG, adaptive retrieval, and evaluation.

**Conceptual progression:** naive RAG → stronger parsing and retrieval → reranking and query transformation → corrective/adaptive retrieval → graph and hierarchical retrieval → agentic retrieval where justified.

**Build:** a document assistant with source citations, unanswerable questions, conflicting evidence, and separate retrieval and answer-quality evaluation.


## 9. Efficient LLMs, quantization, and optimization (2021–2025)

**Guiding question:** How can model capability be delivered within realistic memory, latency, energy, and cost constraints?

Study these families of ideas:
- **Parameter-efficient adaptation:** adapters, LoRA, and QLoRA reduce the number of trainable parameters.
- **Quantization:** FP32, FP16, BF16, INT8, and INT4 representations trade numerical precision against memory and compute requirements.
- **Weight-only versus weight-and-activation quantization:** understand which tensors are compressed and the resulting hardware implications.
- **Pruning and distillation:** reduce model size or transfer behaviour to smaller models.
- **KV caching:** avoids recomputing prior attention keys and values during autoregressive decoding.
- **FlashAttention:** reduces costly memory movement during attention.
- **Prefill and decoding:** distinguish processing the input prompt from generating output tokens.
- **GPU utilization and memory bandwidth:** understand bottlenecks beyond raw FLOPs.
- **MoE:** activates only selected experts per token, while introducing routing and communication complexity.
- **Distributed training and inference:** tensor, pipeline, data, and expert parallelism.

Representative research includes LoRA, QLoRA, GPTQ, AWQ, SmoothQuant, FlashAttention and FlashAttention-2, PagedAttention, and the DeepSeek technical reports.

**Measure:** task quality, peak memory, throughput, time-to-first-token, inter-token latency, concurrency, and cost per successful task. Never report speed without reporting quality.


## 10. Reasoning models and test-time compute (2022–2026)

**Guiding question:** How can models solve multi-step problems, check their work, and use additional computation effectively?

Research landmarks:
- **Chain-of-Thought Prompting (2022):** studies intermediate-step prompting.
- **Self-Consistency (2022):** samples multiple reasoning paths and aggregates answers.
- **Tree of Thoughts (2023):** explores branching, evaluation, and search.
- **Let's Verify Step by Step (2023):** studies process supervision and reward models for mathematical reasoning.
- **Reflexion (2023):** uses feedback and verbal reflection across attempts.
- **Large Language Models Cannot Self-Correct Reasoning Yet (2024):** highlights limitations of self-correction without external feedback.
- **AlphaGeometry (2024):** combines neural methods with symbolic deduction.
- **The AI Scientist (2024):** explores automated scientific workflows.
- **DeepSeek-R1 (2025):** studies reinforcement learning for reasoning.
- **s1: Simple Test-Time Scaling (2025):** explores allocating additional inference-time computation.
- **Kimi k1.5 (2025):** investigates reinforcement learning and long-context reasoning.
- **Reasoning surveys (2026):** consolidate reinforcement learning, test-time compute, distillation, and open problems.

**Learn:** chain-of-thought, self-consistency, tree search, program-aided reasoning, process reward models, outcome reward models, verifiable rewards, reinforcement learning, test-time compute, symbolic verification, and reasoning evaluation.

**Important caution:** fluent intermediate explanations are not automatically faithful accounts of internal computation. For high-confidence tasks, use external checks such as code execution, symbolic solvers, unit tests, or independently verifiable constraints.


## 11. Multimodal LLMs (2021–2026)

**Guiding question:** How can a model align and reason over more than text?

Core areas:
- Vision encoders, image embeddings, and Vision Transformers.
- CLIP-style contrastive vision-language alignment.
- Image captioning and visual question answering.
- LLaVA-style visual instruction tuning and BLIP-2-style bridging architectures.
- Document intelligence: OCR, layout, tables, charts, and spatial relations.
- Audio encoders, speech recognition, speech generation, diarization, and audio understanding.
- Video frame sampling, temporal alignment, event understanding, and summarization.
- Cross-modal representation, fusion, and grounding.
- Native multimodal architectures and multimodal reasoning benchmarks.

Representative reading in the attached roadmap includes CLIP, BLIP-2, LLaVA, Qwen2-VL, Gemini technical reports, multimodal reasoning surveys, unified multimodal LLM surveys, and multimodal evaluation work.

**Learn:** distinguish perception, alignment, fusion, generation, and reasoning. A model that can describe an image is not necessarily reliable at counting objects, reading tiny text, or inferring temporal events.

**Build:** start with image question answering grounded in visible evidence; then extend to document understanding, audio, or video.


## 12. Agents, tool use, and multi-agent systems (2022–2026)

**Guiding question:** How does an assistant move from generating a response to taking actions that change or inspect the outside world?

Research landmarks:
- **WebGPT (2021/2022):** browser-assisted research and citation-supported answers.
- **Toolformer (2023):** explores learning when and how to call tools.
- **ReAct (2022/2023):** combines reasoning and actions in an iterative loop.
- **Voyager (2023):** studies open-ended skill acquisition in an environment.
- **Generative Agents (2023):** explores memory, reflection, and planning.
- **AutoGen (2023):** supports multi-agent conversation and task execution.
- **Agent surveys (2024):** organize planning, memory, tool use, collaboration, and limitations.
- **AgentBench (2024):** evaluates agent capabilities.
- **SWE-bench (2024):** tests software agents against real GitHub issues.
- **τ-bench (2024):** evaluates tool-agent-user interaction under domain policies.
- **Research-agent surveys and agentic multimodal surveys (2025–2026):** examine autonomous research and scientific workflows.

**Learn:** ReAct, plan-and-execute, function calling, tool selection, argument validation, task decomposition, memory, reflection, multi-agent coordination, protocols such as MCP, human approvals, sandboxing, and agent evaluation.

**Engineering rule:** the model may propose an action, but deterministic application code must enforce identity, authorization, validation, limits, and approvals. Treat tool outputs and retrieved content as untrusted data.

**Build:** a bounded research assistant that searches permitted sources, records citations, summarizes evidence, and asks for approval before consequential actions.


## 13. Alternative architectures and advanced model research (2023–2026)

**Guiding question:** Are standard dense Transformers the only useful way to model long sequences and build capable foundation models?

Research landmarks:
- **Mamba (2023):** selective state-space modelling with linear-time sequence processing.
- **Jamba (2024):** hybrid Transformer–Mamba architecture with MoE components.
- **Transformers are SSMs / structured state-space duality (2024):** explores theoretical connections between attention and state-space models.
- **Titans (2024–2025):** investigates test-time neural memory and long-context processing.
- **DeepSeek-V2 and DeepSeek-V3 technical reports (2024–2025):** discuss MoE, latent attention, training efficiency, and large-scale systems.
- **DeepSeek-R1 (2025):** explores reinforcement learning for reasoning.
- **2026 architecture and distributed-training surveys:** review model internals, numerical precision, parallelism, memory, and adaptation.

**Learn:** state-space models, Mamba, hybrid architectures, MoE routing, multi-token prediction, test-time memory, long-context modelling, advanced attention, and distributed training.

**Compare fairly:** use matched datasets, training budgets, sequence lengths, hardware, and evaluation procedures. A theoretical complexity improvement does not automatically imply a faster or better real-world model.


## 14. Evaluation, benchmarking, and reliability (2021–2026)

**Guiding question:** What does it mean for an LLM to be good, and how can that claim be tested?

Representative benchmarks and studies:
- **TruthfulQA (2021):** tests whether models repeat common misconceptions.
- **BIG-bench (2022):** broad collection of capability tasks.
- **HELM (2022):** holistic evaluation across multiple dimensions.
- **MMLU (2021/2022):** broad academic knowledge benchmark.
- **GSM8K (2021):** mathematical word-problem benchmark.
- **MT-Bench and LLM-as-a-Judge studies (2023):** evaluate multi-turn responses and model-based judging.
- **SWE-bench (2023/2024):** evaluates practical software engineering.
- **Chatbot Arena (2024):** crowdsourced pairwise preference evaluation.
- **Hallucination surveys (2024):** categorize causes, detection, and mitigation.
- **Judge-bias studies (2024):** investigate position bias and evaluation consistency.
- **Reasoning and multimodal evaluation work (2025–2026):** studies reasoning limits and constraint-following in generated multimodal outputs.

**Learn:** accuracy, precision, recall, F1, BLEU, ROUGE, BERTScore, perplexity, human preference, LLM-as-a-judge, faithfulness, calibration, uncertainty, robustness, benchmark contamination, and multi-turn/agent evaluation.

**Evaluation discipline:**
1. Define the intended capability and target users.
2. Build representative test cases, including difficult and unanswerable cases.
3. Separate model, retrieval, tool, and application errors.
4. Use appropriate metrics and human review.
5. Check judge bias and repeatability.
6. Report latency, cost, safety, and task success alongside quality.
7. Preserve test-set integrity and disclose limitations.

No benchmark score is a universal measure of intelligence.


## 15. Interpretability, safety, and responsible AI (2021–2026)

**Guiding question:** What internal computations and failure modes shape model behaviour, and how can systems be made safer?

Representative work:
- **A Mathematical Framework for Transformer Circuits (2021):** develops tools for mechanistic analysis.
- **Toy Models of Superposition (2022):** studies how networks represent more features than dimensions.
- **Model-written behavioural evaluations (2022):** explores generated tests of model behaviour.
- **Towards Monosemanticity (2023):** uses dictionary-learning approaches to study activation features.
- **Representation Engineering (2023):** explores monitoring and steering behaviour through internal representations.
- **Scaling and Evaluating Sparse Autoencoders (2024):** investigates feature extraction at scale.
- **Sleeper Agents (2024):** studies backdoor behaviours and their persistence.
- **Many-Shot Jailbreaking (2024):** investigates long-context safety vulnerabilities.
- **Reasoning-trace monitoring surveys (2025):** examine the possibilities and limitations of monitoring generated reasoning traces.

**Learn:** mechanistic interpretability, activation analysis, sparse autoencoders, feature superposition, representation engineering, prompt injection, jailbreaks, data poisoning, privacy leakage, memorization, alignment, and explainability limits.

**Safety is a system property:** model training matters, but so do retrieval boundaries, tool permissions, data governance, monitoring, incident response, and human oversight.


## 16. Surveys: consolidate the discipline

Read surveys after acquiring enough foundational knowledge to recognize the concepts they organize. Surveys are maps of a field, not substitutes for landmark papers or careful experiments.

Useful survey themes represented in the attachment:
- Foundation models: capabilities, risks, and societal implications.
- General LLM surveys: architecture, pretraining, adaptation, use, and evaluation.
- RAG surveys: retrieval, generation, system design, and evaluation.
- Agent surveys: planning, memory, tools, collaboration, and reliability.
- Hallucination surveys: taxonomy, causes, detection, and mitigation.
- Multimodal reasoning and unified multimodal model surveys.
- Reasoning and test-time scaling surveys.
- Architecture, distributed training, and adaptation surveys.
- Agentic multimodal systems for scientific discovery.

When reading a survey, inspect its taxonomy, inclusion criteria, cited primary papers, unresolved debates, and publication date. Follow the citations to the original work before adopting a claim.


## 17. The three-tier paper reading strategy

Do not attempt to read every paper with equal depth. Use a tiered strategy.

### Tier 1 — Foundational must-read spine
The attachment identifies these 20 papers as a core route:
1. Computing Machinery and Intelligence.
2. ELIZA — A Computer Program for the Study of Natural Language Communication Between Man and Machine.
3. A Neural Probabilistic Language Model.
4. Efficient Estimation of Word Representations in Vector Space.
5. Sequence to Sequence Learning with Neural Networks.
6. Neural Machine Translation by Jointly Learning to Align and Translate.
7. Attention Is All You Need.
8. Improving Language Understanding by Generative Pre-Training.
9. BERT: Pre-training of Deep Bidirectional Transformers.
10. Language Models are Unsupervised Multitask Learners.
11. Language Models are Few-Shot Learners.
12. Scaling Laws for Neural Language Models.
13. Training Compute-Optimal Large Language Models.
14. Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks.
15. Training Language Models to Follow Instructions with Human Feedback.
16. Chain-of-Thought Prompting Elicits Reasoning in Large Language Models.
17. Direct Preference Optimization.
18. LoRA: Low-Rank Adaptation of Large Language Models.
19. DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning.
20. ReAct: Synergizing Reasoning and Acting in Language Models.

### Tier 2 — Specialization
Select papers according to the system you intend to build:
- **RAG:** QLoRA is not a RAG paper; prioritize Self-RAG, Corrective RAG, GraphRAG, RAPTOR, RAGAS, ARES, and Adaptive-RAG.
- **Efficiency:** FlashAttention-2, Mamba, DeepSeek-V2, and DeepSeek-V3.
- **Multimodal:** Qwen2-VL, LLaVA, BLIP-2, Gemini technical reports, and related work.
- **Alignment and reasoning:** Constitutional AI, Self-Consistency, Tree of Thoughts, and process-supervision work.
- **Agents:** Toolformer, Voyager, Generative Agents, AutoGen, AgentBench, and SWE-bench.
- **Evaluation and safety:** HELM, TruthfulQA, and mechanistic interpretability research.

### Tier 3 — Research frontier
Explore active research questions:
- test-time compute scaling and advanced reasoning;
- process reward models and verifiable feedback;
- unified multimodal and native audio/video models;
- agentic RAG and multi-agent orchestration;
- long-term memory architectures;
- state-space and hybrid sequence models;
- interpretability and monitoring;
- evaluation validity and reliability;
- distributed training and inference optimization.

**Selection rule:** choose a specialization based on a concrete project or research question, not because a topic is currently fashionable.


## 18. Primary research sources and repositories

Use primary sources to locate original papers, revised versions, citations, code, and evaluation details.

- **arXiv:** preprints and current research submissions.
- **ACL Anthology:** computational linguistics, NLP, and language-model research.
- **Papers with Code:** papers, code, datasets, and benchmark connections.
- **Hugging Face:** model cards, datasets, open-weight models, and implementations.
- **Semantic Scholar:** citation networks, related work, and author discovery.
- **OpenReview:** submissions, reviews, and conference research.

For implementation, add official framework documentation and repository READMEs. Check licenses, supported hardware, model cards, dataset provenance, and version compatibility. A paper's code repository is useful evidence, but it does not by itself establish that the paper's claims reproduce.


## 19. A rigorous method for reading every research paper

Use the same analytical template for every paper. This creates a cumulative research notebook rather than a collection of disconnected summaries.

| Step | Investigate | Questions |
|---|---|---|
| 1 | Problem statement | What precise problem is being solved? |
| 2 | Previous limitations | Why were existing methods insufficient? |
| 3 | Hypothesis | What change is expected to help, and why? |
| 4 | Architecture | What components and data flows implement the idea? |
| 5 | Mathematics | What equations, objectives, and algorithms matter? |
| 6 | Dataset | What data is used, and how representative is it? |
| 7 | Experiments | What baselines, controls, and compute are used? |
| 8 | Results | Which claims are actually supported? |
| 9 | Ablations | Which components cause the observed gains? |
| 10 | Limitations | What does the method fail to solve? |
| 11 | Reproducibility | Can the result or a simplified version be reproduced? |
| 12 | Research opportunity | What experiment could test a useful extension? |

### A practical paper-reading workflow
1. Read the title, abstract, figures, and conclusion first.
2. Write the problem and claimed contribution in your own words.
3. Read the introduction to understand the research gap.
4. Inspect the architecture and method before diving into every equation.
5. Re-derive the key equation or algorithm.
6. Inspect datasets, baselines, compute, and evaluation protocol.
7. Read ablations and limitations carefully.
8. Compare the paper with at least one predecessor and one follow-up.
9. Reproduce a small central result or implement a minimal version.
10. Write a one-page critique: claim, evidence, assumptions, limitations, and next experiment.

Do not mistake a paper summary for understanding. Understanding is demonstrated when you can explain the method, identify its assumptions, and predict when it may fail.


## 20. The seven-stage progression: beginner to research-capable

| Stage | Focus | Demonstrable outcome |
|---|---|---|
| 1. Foundations | NLP, probability, linear algebra, neural networks, embeddings, language modelling | Explain how language is represented and predicted |
| 2. Modern architectures | RNNs, LSTMs, attention, Transformers, BERT, GPT, scaling | Implement and explain a small Transformer |
| 3. LLM training | Pretraining, SFT, RLHF, DPO, LoRA, quantization, distributed training | Fine-tune and evaluate a small model |
| 4. Intelligent chatbots | Prompting, embeddings, vector databases, RAG, evaluation, guardrails | Build a grounded chatbot with citations |
| 5. AI applications | Multimodal models, tools, agents, multi-agent systems | Build a bounded tool-using application |
| 6. Advanced research | Reasoning, test-time scaling, interpretability, alternative architectures, optimization | Reproduce and compare selected research ideas |
| 7. Research capability | Critical review, hypotheses, experiments, ablations, reproducibility | Produce a defensible technical report or research contribution |

The stages need not be completed in a rigid one-way sequence. A project may reveal a prerequisite gap, in which case return to the relevant foundation.


## 21. Five research pillars to prioritize for practical AI engineering

For a learner progressing from DSML toward AI engineering, the attachment's research landscape can be prioritized into five pillars:

1. **Transformer architecture and language modelling.** Understand tokenization, embeddings, attention, model objectives, context, and decoding. This is the foundation for reasoning about every model family.
2. **Pretraining, fine-tuning, and alignment.** Understand how models acquire capabilities, adapt to tasks, and are optimized for instruction following and preferences.
3. **RAG and information retrieval.** Learn how to build knowledge-grounded applications with traceable evidence, freshness, and domain-specific data.
4. **Reasoning and AI agents.** Understand multi-step problem solving, external tools, planning, memory, verification, and safe action execution.
5. **Evaluation, optimization, and deployment.** Learn how to measure quality, reliability, latency, cost, security, and production readiness.

These priorities offer a strong engineering sequence. They do not replace deeper specialization in multimodal learning, interpretability, distributed training, or original model research.


## 22. Hands-on research portfolio

Build a portfolio that mirrors the research progression. Each project should have a problem statement, baseline, architecture, reproducible setup, tests, evaluation data, results, and limitations.

| # | Project | What it proves |
|---|---|---|
| 1 | Rule-based chatbot and dialogue-state simulator | Understand early dialogue systems and their limits |
| 2 | N-gram and neural language-model comparison | Understand probabilistic and neural language modelling |
| 3 | Word-embedding explorer | Understand vector representations and similarity |
| 4 | Seq2seq translation or summarization toy model | Understand encoder–decoder learning |
| 5 | Transformer from scratch | Understand attention, masking, and autoregressive generation |
| 6 | Pretrained-model comparison | Compare encoder, decoder, and text-to-text paradigms |
| 7 | Fine-tuning laboratory | Compare prompting, SFT, LoRA, and preference adaptation |
| 8 | Grounded RAG chatbot | Build retrieval, citations, and abstention |
| 9 | Advanced RAG benchmark | Evaluate hybrid retrieval, reranking, and adaptive methods |
| 10 | Efficient inference benchmark | Measure quantization, caching, batching, and serving |
| 11 | Reasoning and verification laboratory | Compare generation with tools, search, and external verifiers |
| 12 | Tool-using research agent | Demonstrate bounded planning, retrieval, and tool execution |
| 13 | Multimodal assistant | Evaluate grounding in images, documents, audio, or video |
| 14 | LLM evaluation and red-team harness | Test quality, robustness, safety, and regressions |
| 15 | Original research reproduction | Reproduce a paper result and explain discrepancies |

A strong portfolio is not fifteen superficial demos. Three to five carefully engineered projects with credible evaluations are more persuasive than a large number of untested wrappers.


## 23. What mastery looks like

### Foundational mastery
You can explain the historical progression, probability and representation concepts, sequence modelling, attention, and the Transformer without relying on memorized analogies.

### Application-engineering mastery
You can build a chatbot that uses the right model, retrieval strategy, conversation state, tools, and tests for a defined task. You can explain when RAG, fine-tuning, or prompting is appropriate.

### Advanced systems mastery
You can compare architecture and inference trade-offs, design reliable retrieval and agent workflows, evaluate multimodal systems, and deploy with security and observability.

### Research mastery
You can identify a meaningful gap, critically read the literature, formulate a falsifiable hypothesis, implement a baseline, design controlled experiments, run ablations, quantify uncertainty, and publish reproducible results.

**One important distinction:** mastering LLM application development is not the same as mastering LLM research. Application engineering emphasizes software design, integration, evaluation, and operations. Research additionally requires mathematical depth, experimental design, critical analysis, and reproducibility.


## 24. Research hygiene: verify dates, versions, and SOTA claims

The attached reading list is a curated map, not an exhaustive bibliography or a guarantee that every date, title, author attribution, or status label is definitive. Research records can have preprint dates, conference publication dates, revised versions, and later technical reports. Some entries are surveys, system cards, educational articles, or technical reports rather than peer-reviewed research papers.

Before citing or implementing a paper:
- verify the exact title, author list, and publication venue;
- distinguish first preprint date from final publication date;
- check whether a newer revision supersedes an earlier version;
- inspect the official paper and project repository;
- confirm that the implementation matches the paper's method;
- check licenses and data provenance;
- inspect benchmark definitions and evaluation conditions;
- avoid calling a model or method “SOTA” without a dated, task-specific comparison.

A model can lead one benchmark and perform poorly on another. “State of the art” is always relative to a task, dataset, metric, evaluation protocol, and date.


## 25. Final learning philosophy

The most effective way to study this field is to connect reading, implementation, and criticism.

**Read** to understand the research question.
**Reconstruct** the method in your own words and mathematics.
**Implement** a minimal version.
**Reproduce** a result or establish a credible baseline.
**Measure** with controlled experiments.
**Ablate** to identify what actually matters.
**Critique** assumptions, limitations, and failure cases.
**Extend** only when you have evidence for a useful direction.
**Communicate** the result so others can verify it.

The journey is:

**Understand language and learning → Understand Transformers and foundation models → Build grounded LLM applications → Engineer agents and multimodal systems → Evaluate and optimize → Reproduce research → Contribute new knowledge.**

The goal is not to memorize every paper. It is to develop the judgment to know which paper matters, what it actually demonstrates, how to test its claims, and how to build something better when the evidence justifies it.
