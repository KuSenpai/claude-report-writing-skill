---
name: report-writing
description: Writes and revises reports in two registers. (1) AI/ML scientific papers, or any part of one (abstract, introduction, contribution list, method, results, ablation, limitations, related work, rebuttal-style revisions), following conventions observed in recent arXiv/NeurIPS/ICML/ICLR/ACL papers. (2) Weekly work reports and status updates (summary, done, metrics, blockers, next week). Use when the user asks to write, draft, outline, polish, shorten, or review a paper, paper section, abstract, technical report, weekly report, status update, or progress report, in English or Vietnamese ("viết báo cáo", "báo cáo tuần", "viết paper", "viết abstract"). Do not use for blog posts, marketing copy, or casual email.
---

# Report Writing

This skill covers two kinds of document with very different goals:

| Type | Reader | Goal | Reference to load |
|------|--------|------|-------------------|
| Scientific paper (AI/ML) | Reviewers and researchers | Convince with evidence that can be checked | `references/scientific-paper.md` |
| Weekly report | Manager and team | Show progress and surface blockers fast | `references/weekly-report.md` |

Both share `references/style-rules.md` (hedging, voice, claim strength, terminology).

## Step 1: Pick the report type first

Before writing anything, decide which type the request is. Do not load both references.

- **Paper** signals: abstract, introduction, contributions, related work, ablation, baseline,
  benchmark, method section, submission, camera-ready, reviewer, arXiv, conference names,
  "viết paper", "bài báo khoa học".
- **Weekly report** signals: this week / last week, sprint, status, progress, blockers,
  standup, "báo cáo tuần", "báo cáo công việc", "tuần này", "kế hoạch tuần tới".
- **Ambiguous** (e.g. "write a report on my experiment"): ask one short question.
  Paper-style write-up for outside readers, or a progress update for the team?
  If the user will not say, default to the weekly report when the content covers a time
  period, and to the paper when it covers a single method or result.

## Step 2: Load only what you need

1. Read `references/style-rules.md` (short, always applies).
2. Read the reference for the type you picked:
   - Paper → `references/scientific-paper.md`
   - Weekly → `references/weekly-report.md`
3. For a full document, start from the matching template:
   - Paper → `templates/paper-template.md`
   - Weekly → `templates/weekly-report-template.md`
   For a single section (e.g. only an abstract), skip the template and follow the
   section rules in the reference.

## Step 3: Collect the facts before drafting

Never invent results, numbers, citations, dataset names, or dates. Ask for what is missing, or
leave a visible placeholder like `[NUMBER: accuracy on X]` or `[CITE: prior work on Y]`.

Paper: you need the problem, the gap in prior work, the method in one sentence, the main
result with its number and baseline, and what will be released (if anything).

Weekly report: you need the period, what was finished (with evidence such as a PR, doc,
or metric), what moved, what is blocked and who can unblock it, and next week's plan.

If the user gives raw notes, sort them into the structure yourself. Ask only about gaps
that change the meaning.

## Step 4: Draft using the structure from the reference

Follow the section order and the per-section rules in the loaded reference. Core
principles for each type:

### Paper (summary; details in the reference)
- Abstract: 6–10 sentences in the order context → gap → method → evidence → release.
  Include at least one concrete number when the paper is empirical.
- Introduction ends with 2–4 contributions, each a "we + verb" statement a reviewer
  can check against a section, table, or figure.
- Every claim of improvement names the baseline, the metric, and the setting.
- Results tables: best value in bold, the bolding rule stated in the caption, and
  mean ± std or a CI when there are several runs.
- Ablations change one component at a time and explain what each row tests.
- Limitations are stated plainly, including what the paper does *not* claim.

### Weekly report (summary; details in the reference)
- Lead with a 2–3 sentence summary a manager can read in 15 seconds: overall status,
  the single most important result, the single most important blocker.
- "Done" items are outcomes with evidence, not activities ("merged X", not "worked on X").
- Numbers come with a comparison (vs. last week, vs. target).
- Every blocker names an owner or the help needed, and a date.
- Next week's plan has 3–5 items, each small enough to be marked done or not done.

## Step 5: Self-check before returning

Run the checklist at the end of the loaded reference. At minimum:

- [ ] Type-appropriate structure and order.
- [ ] No invented facts. Every placeholder is clearly marked.
- [ ] Claims match the evidence (see claim-strength scale in `references/style-rules.md`).
- [ ] Terms are defined on first use and used the same way throughout.
- [ ] No "AI tells": no stock phrases, no needless bullets or bold, no chatbot
      leftovers (see section 8 of `references/style-rules.md`).
- [ ] Length fits the request (abstract ≤ ~250 words; weekly report fits on one screen).

## Language

- Write in the language the user writes in, unless they ask otherwise.
- Vietnamese papers and reports: keep standard English ML terms where the field uses
  them (fine-tuning, baseline, ablation, benchmark), and on first use give a Vietnamese
  gloss in parentheses if the reader may not know the term. Use the same term every time.
- Vietnamese weekly reports: use short, direct sentences and avoid ceremonial phrasing.
  Use "Đã hoàn thành", not long polite openings.

## Output format

- Return the document in Markdown unless the user asks for LaTeX or another format.
- For LaTeX requests, keep the same structure and use `\section{}` and `booktabs`-style
  tables.
- After the document, list briefly (max 3 bullets) any placeholders the user must fill
  or any claim you softened because the evidence was missing.

## Examples of requests and the type to choose

| Request | Type |
|---------|------|
| "Write an abstract for my paper on sparse attention, results attached" | Paper |
| "Polish the limitations section" | Paper |
| "Viết báo cáo tuần cho team từ mấy ghi chú này" | Weekly |
| "Status update for my manager: sprint 14" | Weekly |
| "Write up my experiment results" | Ambiguous: ask |
