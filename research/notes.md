# Research notes: writing conventions in AI/ML papers

Method: for each paper I opened the arXiv abstract page and the arXiv HTML full text
(fetched 2026-11-28). The long HTML pages were cut at about 40k characters. Anything I took
from the auto-summary of the rest, not from the text itself, is marked **[partial]**. Venues
are listed only where the arXiv page says so. All observations are paraphrased.

## Papers read (12)

### 1. Direct Preference Optimization: Your Language Model is Secretly a Reward Model
- Rafailov, Sharma, Mitchell, et al. (2023). The arXiv page names no venue.
- https://arxiv.org/abs/2305.18290 · https://arxiv.org/html/2305.18290v3
- Structure: Intro → Related Work → Preliminaries → Method → Theoretical Analysis → Experiments → Discussion → Appendix (derivations, hyperparameters, setup, extra results).
- Abstract (7 sentences): goal, the standard approach (RLHF), why it is hard, the new parameterization, the algorithm's properties, then a qualitative result. No numbers in it.
- Contributions: one sentence in prose naming the method as the main contribution. No bullets.
- Results: reward-vs-KL frontier plots and GPT-4 win-rate plots, with SFT, PPO and Best-of-N as baselines **[partial]**.
- Ablations: no section of their own. A β sweep sits inside the experiments, and the rest is in the appendix **[partial]**.
- Limitations: a paragraph at the end of the Discussion **[partial]**.
- Voice: "we", active. Hedges with *suggest* and *may*. Citations: numeric.

### 2. QLoRA: Efficient Finetuning of Quantized LLMs
- Dettmers, Pagnoni, Holtzman, Zettlemoyer (2023). Comments field: "Extended NeurIPS submission".
- https://arxiv.org/abs/2305.14314 · https://arxiv.org/html/2305.14314
- Structure: Intro → Background → Method → comparison with standard finetuning → SOTA chatbot results → Qualitative Analysis → Related Work → **Limitations and Discussion** → **Broader Impacts** → Appendices.
- Abstract (10 sentences): full of numbers (model size, GPU memory, % of ChatGPT score, hours of training, number of models trained). Lists three named techniques and ends with a release statement.
- Contributions: three innovations numbered inline as (1)–(3).
- Results: tables of Elo with 95% confidence intervals, plus MMLU and perplexity. One figure plots per-seed points.
- Ablations: in the appendix (data size vs. quality, loss target) **[partial]**.
- Limitations: its own section **[partial]**. Voice: "we". Hedges with *suggests*, *may*, *appears*. Citations: numeric.

### 3. Mamba: Linear-Time Sequence Modeling with Selective State Spaces
- Gu, Dao (2023). The arXiv page names no venue.
- https://arxiv.org/abs/2312.00752 · https://arxiv.org/html/2312.00752
- Structure: Intro → Background (SSMs) → Method → Empirical Evaluation (ends in "Model Ablations") → Discussion → Conclusion → Appendices.
- Abstract (9 sentences): context, the weakness of earlier work, a diagnosis, two fixes, the architecture, then results across modalities with numbers (5× throughput, beating a model twice its size).
- Contributions: three run-in bold headings (selection mechanism, hardware-aware algorithm, architecture), then a bulleted list of empirical validations.
- Results: tables with the best result per model size in bold **[partial]**. Baselines are Transformer++, Pythia, RWKV, H3 and Hyena.
- Ablations: a named subsection that varies the architecture and the selective-SSM parameters **[partial]**.
- Limitations: no section of their own. Caveats appear as Discussion paragraphs (for example, scaling) **[partial]**.
- Voice: "we hypothesize", "we expect". Citations: author-year.

### 4. Tree of Thoughts: Deliberate Problem Solving with Large Language Models
- Yao, Yu, Zhao, et al. (2023). Comments field: NeurIPS 2023 camera-ready.
- https://arxiv.org/abs/2305.10601 · https://arxiv.org/html/2305.10601
- Structure: Intro → Background → Framework → Experiments (3 tasks) → Related Work → Discussion → Appendix (code, prompts, extra results).
- Abstract (7 sentences): limitation of left-to-right decoding, the framework, how it works, three new tasks, one headline number (4% → 74%), code link.
- Contributions: in prose with "we" statements.
- Results: success-rate tables against IO, CoT, CoT-SC and best-of-k. Averages over many games, and a standard deviation in the text.
- Ablations: an "oracle and ablation" paragraph with rows that remove pruning or backtracking.
- Limitations: a run-in paragraph in the Discussion **[partial]**. Citations: numeric.

### 5. Toolformer: Language Models Can Teach Themselves to Use Tools
- Schick, Dwivedi-Yu, Dessì, et al. (2023). The arXiv page names no venue.
- https://arxiv.org/abs/2302.04761 · https://arxiv.org/html/2302.04761
- Structure: Intro → Approach → Tools → Experiments (setup, downstream tasks, LM, scaling) → Analysis → Related Work → **Limitations** → Conclusion → Appendix.
- Abstract (7 sentences): a capability paradox (strong at hard tasks, weak at arithmetic and lookup), then the method, the supervision signal, the tools, and zero-shot results. No numbers.
- Contributions: two bulleted design goals, then "we propose" in prose.
- Results: one table per task family, compared against much larger models. A "tool disabled" variant of the model serves as an inline ablation.
- Limitations: its own section placed before the Conclusion, hedged with *likely due to* and *we believe*. Citations: author-year.

### 6. Visual Instruction Tuning
- Liu, Li, Wu, Lee (2023). Comments field: NeurIPS 2023 Oral.
- https://arxiv.org/abs/2304.08485 · https://arxiv.org/html/2304.08485
- Structure: Intro → Related Work → Data Generation → Method (architecture, two-stage training) → Experiments → Conclusion → Appendices (Broader Impact, more results, training details, data, prompts).
- Abstract (7 sentences): the gap, a "first attempt" claim, the model, two benchmarks, two numbers (85.1% relative score, 92.53% on ScienceQA), release.
- Contributions: four bullets that open with a bold label (data, model, benchmark, open source).
- Results: one table reports mean ± std over three runs. Another ablates the training-data mix.
- Limitations: a run-in paragraph that walks through a failure case. Citations: numeric.

### 7. DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning
- DeepSeek-AI, Guo, Yang, et al. (2025). Journal reference on the arXiv page: Nature 645 (2025).
- https://arxiv.org/abs/2501.12948 · https://arxiv.org/html/2501.12948
- Structure: Intro → R1-Zero → R1 → Experiment → **Ethics and Safety Statement** → **Conclusion, Limitation, and Future Work** → Appendices A–J (including an ablation of a reward term).
- Abstract (7 sentences): challenge, prior progress, the gap (reliance on human demonstrations), pure RL, emergent behaviours, results, distillation. No numbers.
- Contributions: in prose ("we introduce", "we release"), with a link.
- Results: training-curve figure with numbers in the text (pass@1 rising across training). Bold in tables marks statistical significance **[partial]**.
- Limitations: labelled paragraphs inside a combined final section. Citations: author-year.

### 8. Let's Verify Step by Step
- Lightman, Kosaraju, Burda, et al. (2023). The arXiv page names no venue.
- https://arxiv.org/abs/2305.20050 · https://arxiv.org/html/2305.20050
- Structure: Intro → Methods → Large-scale study → Small-scale synthetic study → OOD Generalization → Discussion → Related Work → Conclusion → Appendices.
- Abstract (9 sentences): poses two options (outcome vs. process supervision), says why the comparison matters, reports a headline number (78% on a MATH subset), active learning, dataset release.
- Contributions: a numbered list of four items, mostly "We show that…", the last one about the release.
- Results: one table with the best value in bold. Figures show mean and std over three seeds.
- Ablations: a whole section that uses cheap synthetic supervision to isolate one variable at a time.
- Limitations: no section of their own, but an explicit sentence that how far the results generalize is unknown. Citations: author-year.

### 9. Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection
- Asai, Wu, Wang, et al. (2023). The arXiv page names no venue.
- https://arxiv.org/abs/2310.11511 · https://arxiv.org/html/2310.11511
- Structure: Intro → Related Work → Method → Experiments → **Results and Analysis** (main results, then analysis with ablations) → Conclusion → Appendices.
- Abstract (8 sentences): factual errors, the limits of standard RAG, the method, controllability at inference time, results against ChatGPT. Code link in a footnote.
- Results: one main table over six tasks, with baselines grouped by type and the best non-proprietary result in bold **[partial]**.
- Ablations: a table of training and inference variants **[partial]**.
- Limitations: brief, in an ethics section **[partial]**. Citations: author-year.

### 10. FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning
- Dao (2023). The arXiv page names no venue.
- https://arxiv.org/abs/2307.08691 · https://arxiv.org/html/2307.08691
- Structure: Intro → Background (hardware, standard attention, v1) → Algorithm/Parallelism/Partitioning → Empirical Validation → Discussion and Future Directions.
- Abstract (9 sentences): why long context matters, the remaining inefficiency, a diagnosis, a three-part fix, numbers (≈2× speedup, 50–73% of peak FLOPs/s).
- Contributions: a numbered list of three changes.
- Results: throughput figures against prior implementations. Ablations: none (design choices argued in prose).
- Limitations: only as future work. Citations: numeric.

### 11. Are Emergent Abilities of Large Language Models a Mirage?
- Schaeffer, Miranda, Koyejo (2023). The arXiv page names no venue.
- https://arxiv.org/abs/2304.15004 · https://arxiv.org/html/2304.15004
- Structure: Intro → Alternative Explanation → three test sections (prediction check, meta-analysis, inducing the effect in vision) → Related Work → Discussion → Appendices.
- Abstract (6 sentences): restates the existing claim, why it matters, the alternative hypothesis, the mechanism, a three-part test, hedged conclusion. No numerals.
- Contributions: "we test this in three ways" followed by a numbered list.
- Results: mostly figures whose captions state the conclusion. Swapping the metric serves as the ablation.
- Limitations: the Discussion explicitly limits the claim and says what it does *not* argue. Hedges with *may* and *seemingly*. Citations: numeric.

### 12. Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena
- Zheng, Chiang, Sheng, et al. (2023). Comments field: NeurIPS 2023 Datasets and Benchmarks Track.
- https://arxiv.org/abs/2306.05685 · https://arxiv.org/html/2306.05685
- Structure: Intro → Benchmarks → LLM as a Judge (types, advantages, **limitations**, mitigations) → Agreement Evaluation → Benchmark comparison → Discussion → Conclusion → Appendices.
- Abstract (8 sentences): problem, approach, the biases studied, two benchmarks, headline (>80% agreement), implication, release counts.
- Contributions: "two contributions" in prose, as (1) and (2).
- Results: many numbered tables. Agreement is reported against chance baselines (33%, 50%), and the caption says the top two are bold.
- Ablations: prompt variants inside sections. Limitations: a subsection of the method, plus a paragraph in the Discussion.
- Citations: numeric.

## Cross-paper conventions (what the skill encodes)

1. **Section skeleton.** Every paper has Intro → (Background/Related Work) → Method → Experiments → Discussion/Conclusion → Appendix. Related Work sits right after the Intro (DPO, LLaVA, Self-RAG), near the end (QLoRA, ToT, Toolformer, Let's Verify, Mirage), or in the appendix (DeepSeek-R1). The others fold prior work into Background.
2. **Abstract = 6–10 sentences** in a fixed order: context → gap → method → evidence → (release). In 7 of 12, the abstract carries a concrete result number. Systems and empirical papers lead with numbers; conceptual papers avoid them.
3. **Contributions** close the Intro. The form varies: numbered inline items (5), bullets (2), or prose (5). When they are listed, there are 2–4 items, each a verb-led "we" statement that can be checked.
4. **Results**: a table against named baselines, with the best value in bold and the criterion given in the caption. Better papers report mean ± std over 3 seeds or confidence intervals (QLoRA, LLaVA, Let's Verify). Captions state the takeaway.
5. **Ablations** appear as a named subsection (Mamba, Self-RAG), an appendix section, or "–component" rows in the main table. Each ablation changes one thing.
6. **Limitations** appear in some form in 11 of 12 papers (FlashAttention-2 has only future work). They take one of three forms: their own section (QLoRA, Toolformer), a combined Conclusion/Limitations section (DeepSeek-R1), or a Discussion paragraph. The strongest versions name what the paper does *not* claim (Mirage, Let's Verify).
7. **Voice**: all 12 use "we" and active voice for decisions. Hedges (*suggest*, *may*, *we hypothesize*, *likely*) go on interpretation, never on measured numbers.
8. **Citations**: numeric brackets in 7, author-year in 5. Pick one style and use it throughout.
9. **Release statements** (code, data, weights) appear in 7 of 12, either at the end of the abstract or at the end of the contributions list.
