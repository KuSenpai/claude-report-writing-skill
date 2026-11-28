# [MethodName]: [What It Does in a Few Words]

**Abstract.**
[Context: why this area matters.] [Gap: what current methods fail at and why.]
[Method: "We propose MethodName, which …".] [Mechanism: the key idea.]
[Evidence: "On BENCHMARK, MethodName reaches X vs. Y for BASELINE."]
[Breadth: other settings where the gain holds.] [Release: "Code is available at URL."]

## 1 Introduction

[Paragraph 1: the problem and why it matters.]

[Paragraph 2: what exists and the specific gap. Give a concrete failure example.]

[Paragraph 3: the insight that fills the gap.]

[Paragraph 4: the method in brief. See Figure 1.]

[Paragraph 5: headline results with 1–2 numbers.]

Our contributions are:
- We propose [MethodName], [one-line description] (Section 3).
- We show that [claim] on [benchmarks], improving [metric] by [N] over [baseline] (Section 4.2).
- We analyze [what] and find [what] (Section 4.3).
- We release [code / data / models] at [URL].

## 2 Related Work

**[Approach group A].** [Summary of the group.] [How our work differs.]

**[Approach group B].** [Summary of the group.] [How our work differs.]

## 3 [MethodName]

### 3.1 Preliminaries
[Notation and the prior technique we build on.]

### 3.2 [Core component]
[What it is, then why this design.]

### 3.3 [Training / Inference]
[Procedure. Point to Appendix A for full details.]

## 4 Experiments

### 4.1 Setup
- **Datasets / benchmarks:** [list]
- **Metrics:** [metric ↑ / ↓]
- **Baselines:** [list and why chosen]
- **Models and compute:** [sizes, GPUs, hours]
- **Runs:** [N seeds; we report mean ± std]

### 4.2 Main Results

| Method | [Bench 1] ↑ | [Bench 2] ↑ | [Cost] ↓ |
|--------|-------------|-------------|----------|
| [Baseline A] | | | |
| [Baseline B] | | | |
| **[MethodName] (ours)** | | | |

*Table 1: [What is shown, setting.] Bold marks [the rule]. [One-sentence takeaway.]*

[Discussion of the table: the pattern, not every number.]

### 4.3 Ablation Study

| Variant | [Metric] ↑ |
|---------|-----------|
| Full [MethodName] | |
| – [component 1] | |
| – [component 2] | |
| [component 3] → [alternative] | |

*Table 2: Each row changes one component. [Takeaway.]*

### 4.4 Analysis
[Scaling, qualitative examples, failure cases, efficiency.]

## 5 Limitations

- [Scale / domain / language actually tested.]
- [Evaluation caveat, e.g. LLM-as-judge or contamination risk.]
- [What this paper does not claim.]

## 6 Conclusion

[Restate contribution.] [Main evidence.] [One concrete direction for future work.]

## References

[Use one style throughout: numeric or author-year.]

## Appendix

- A. Derivations / proofs
- B. Hyperparameters and compute
- C. Prompts / data details
- D. Additional results
