# Scientific paper (AI/ML)

Conventions distilled from 12 recent papers (see `research/notes.md`). The ML paper is a
variant of IMRaD (Introduction, Methods, Results, and Discussion): "Methods" splits into
background and method, and "Results" splits into main results and ablations.

## 1. Section order

Default skeleton (the order found in nearly all surveyed papers):

1. **Title**
2. **Abstract**
3. **Introduction** (ends with the contributions)
4. **Related Work**: here, *or* just before the Conclusion. Put it early when readers need
   it to understand the gap, and late when the method is easy to grasp without it.
5. **Background / Preliminaries**: notation and the prior technique you build on
6. **Method**: named after your method, not just "Method"
7. **Experiments**: setup → main results → ablations → analysis
8. **Discussion**: what the results mean, plus limitations
9. **Limitations**: a separate section if the venue asks (many do), otherwise in Discussion
10. **Conclusion**: short, with no new claims
11. **Broader Impact / Ethics**: if the venue requires it
12. **References**
13. **Appendix**: proofs, hyperparameters, prompts, extra results, dataset details

Systems papers may merge Background and Method. Analysis papers (testing a claim) may
replace Method with one section per test.

## 2. Title

- Name the method, the key idea, or the question. Common patterns:
  - `MethodName: What It Does` (e.g. a name, then a colon, then the mechanism)
  - A claim or question about a phenomenon
- Keep it to about 12 words or fewer. No "Towards", "A Novel", or "An Approach for" unless
  needed.

## 3. Abstract (6–10 sentences, ≤ ~250 words)

Write these moves in this order. One or two sentences each:

| Move | Purpose | Example shape (our wording) |
|------|---------|----------------------------|
| Context | Why the area matters | "X is central to Y." |
| Gap | What current approaches fail at, and why | "Existing methods require Z, which is costly/unstable." |
| Method | What you do, in one sentence, with its name | "We propose M, which …" |
| Mechanism | The key idea that makes it work | "M replaces A with B, enabling …" |
| Evidence | Headline result with number, baseline, benchmark | "On B, M reaches 74% vs. 4% for CoT." |
| Breadth (opt.) | Other settings where it holds | "Gains hold across three tasks and two model sizes." |
| Release (opt.) | Code, data, weights | "Code and data are available at …" |

Rules:
- Use at least one concrete number for empirical papers (7 of 12 surveyed papers do).
  Analysis or theory papers may stay qualitative.
- No citations, undefined acronyms, or forward references to figures.
- Do not start with "In this paper, we …". Start with the context or the gap.

## 4. Introduction

Typical 4–6 paragraph arc:
1. The problem and why it matters.
2. What exists, and the specific gap or failure (be concrete; an example helps).
3. Your insight: the one idea that fills the gap.
4. Your method in brief, with a pointer to a teaser figure if there is one.
5. Headline results (1–2 numbers).
6. **Contributions** list, then (optionally) a sentence on what you release.

Contribution list:
- 2–4 items. Each starts with *we* + a strong verb: *propose, show, introduce, release,
  prove, analyze*.
- Each item can be checked: point to a section, table, or figure.
- Use bullets or (1)–(3) inline. Both are common, so follow the venue's style.
- The last item is often the release (code, dataset, benchmark).

## 5. Related Work

- Group by approach, not by paper. Give each group a run-in bold heading.
- End each group by saying how your work differs. Do not just list papers.
- Be fair. Describe prior work the way its authors would accept.

## 6. Method

- Start with an overview sentence and a figure.
- Introduce notation once, close to where it is first used. Keep it consistent with
  Background.
- Explain *why* each design choice is made, not only *what* it is.
- Put full derivations and proofs in the appendix and point to them.

## 7. Experiments

### 7.1 Setup
State datasets/benchmarks, metrics (with direction ↑/↓), baselines and why they were
chosen, model sizes, compute, number of seeds. Put hyperparameters in the appendix.

### 7.2 Main results
- One main table: rows are methods, columns are benchmarks or metrics.
- Group baselines by type (e.g. proprietary / open / ours).
- **Bold** the best result, and say in the caption what bold means (best overall, best
  open model, top-2, statistically significant).
- Report mean ± std over ≥3 seeds or a confidence interval when runs vary. If you ran only
  once, say so.
- The caption states the takeaway in one sentence. The reader should not have to dig.
- Text discusses the table. Do not repeat every number in prose.

### 7.3 Ablations
- Name the subsection "Ablation study" or "Model ablations".
- Each row removes or swaps **one** component (`– gating`, `– backtracking`, `fixed Δ`).
- Start from the full model and show the drop. Explain what each drop tells us.
- When a full ablation is too expensive, a cheaper proxy setting (synthetic labels, smaller
  model) is acceptable. Say that it is a proxy.

### 7.4 Analysis (optional)
Scaling behavior, qualitative examples, failure cases, error analysis, efficiency.

## 8. Limitations

Most surveyed papers state limitations, as their own section, a combined
"Conclusion and Limitations" section, or a Discussion paragraph. A good one:
- Names concrete limits: scale tested, languages, domains, compute, evaluation method
  (e.g. using an LLM as judge), data contamination risk.
- Says what the paper does **not** claim. This prevents over-reading.
- Avoids empty lines like "more experiments are needed". Say which experiments and why.

## 9. Conclusion

3–5 sentences: restate the contribution, the main evidence, and one direction for future work.
No new results and no new claims.

## 10. Figures and tables

- Every figure and table is referenced in the text, in order.
- Captions stand alone: what is shown, the setting, and the takeaway.
- Axes have labels and units. Legends use the same method names as the text.
- Use colorblind-safe palettes. Do not rely on color alone.

## 11. Pre-submission checklist

- [ ] Abstract follows context → gap → method → evidence, has a number, ≤ ~250 words.
- [ ] Contributions: 2–4 items, each linked to evidence in the paper.
- [ ] Every "outperforms / improves" names a baseline, metric, setting.
- [ ] Main table: bold rule in caption; seeds/CIs reported or single-run stated.
- [ ] Ablations isolate one change per row.
- [ ] Limitations are concrete and say what is not claimed.
- [ ] No superlatives (first, novel, SOTA, significant) without support.
- [ ] Terms and method name are consistent; acronyms are defined once.
- [ ] Citation style is consistent; no placeholder `[CITE]` is left.
- [ ] Reproducibility: hyperparameters, compute, data, and code availability are stated.
- [ ] Venue requirements: page limit, anonymization, checklist, ethics or impact statement.
