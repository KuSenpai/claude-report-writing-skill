# Style rules (shared by both report types)

These rules come from patterns seen across the papers in `research/notes.md` and from
general technical-writing practice. All wording here is our own.

## 1. Claim strength: match the verb to the evidence

Pick the weakest verb that is still true. Move up the scale only when the evidence
supports it.

| Evidence you have | Verb / phrasing |
|-------------------|-----------------|
| Formal proof | "we prove", "X guarantees" |
| Consistent gains across several settings, with seeds or CIs | "X outperforms", "X improves … by N" |
| Gain in one setting, or a single run | "on [benchmark], X achieves …" (scope the claim) |
| Pattern you observed but did not test causally | "we observe", "results suggest" |
| An explanation you have not verified | "we hypothesize", "one possible reason is" |
| Something you did not test | Do not claim it. Put it in limitations or future work. |

Avoid unsupported superlatives: *first*, *novel*, *state-of-the-art*, *significant*,
*dramatically*. Use "first" only after a real literature check. Use "significant" only
with a statistical test. Use "state-of-the-art" only with a named benchmark and date.

## 2. Hedging: where it goes and where it does not

- **Hedge interpretations**: "this suggests the model relies on …", "a likely cause is …".
- **Do not hedge measurements**: write "accuracy is 81.2%", not "accuracy seems to be
  around 81%". If you doubt the number, fix the experiment, not the sentence.
- Use one hedge per claim. "It may possibly suggest" stacks three. Write "it suggests".
- Vietnamese equivalents: *cho thấy* (shows/suggests), *có thể* (may),
  *chúng tôi giả thuyết rằng* (we hypothesize). Avoid *chắc chắn*, *hoàn toàn*,
  *vượt trội* unless the evidence is strong.

## 3. Active vs. passive voice

- Default to **active with "we"** for decisions and contributions: "We train …",
  "We remove the gate and find …". All 12 surveyed papers do this.
- Use **passive** when the actor does not matter or is obvious: "Models are trained for
  3 epochs", "Results are averaged over 3 seeds".
- Never use passive to hide responsibility for a choice ("it was decided to exclude …").
  Say who decided and why.
- Weekly reports: use active and first person. "I/We merged …", "Team shipped …".
  In Vietnamese, subjects can be dropped where natural: "Đã merge PR #12".

## 4. Precision

- Every comparison names its baseline, its metric, and its setting:
  "+3.1 accuracy over LoRA on GSM8K (7B, 3 seeds)", not "much better than baselines".
- Report absolute numbers with relative ones: "from 4% to 74%", not only "18× better".
- Give units and directions: ms/token, GB, ↑ higher is better.
- Round consistently within a table (same decimals per column).

## 5. Terminology

- Define each acronym and term on first use, then use exactly that term. Do not swap
  "fine-tuning", "finetuning" and "training" for the same thing.
- Name the method once and reuse the name. Do not alternate "our method", "the proposed
  approach" and "the framework".
- Vietnamese text: keep the English term when it is standard in the field and add a gloss
  once: "tinh chỉnh (fine-tuning)". After that, choose either the Vietnamese or the English
  term and use only that one.

## 6. Sentences and paragraphs

- One idea per sentence. One claim per paragraph, with the claim in the first sentence.
- Prefer concrete subjects ("The router …") to vague ones ("It is important to note that …").
- Cut filler: *in order to* → *to*, *a number of* → *several*, *it should be noted that* → delete.
- Vietnamese: avoid stacked nominal phrases ("việc thực hiện công tác triển khai").
  Use the verb: "triển khai".

## 7. Citations and attribution

- Use one citation style per document: numeric `[12]` or author-year `(Smith et al., 2024)`.
  Both are common (7 vs. 5 in our sample). Follow the venue template.
- Cite when you state a fact that is not yours, name a method you did not invent, or use
  a dataset or benchmark.
- Never invent a citation. Use `[CITE: …]` as a placeholder.
- Do not copy wording from sources. Paraphrase, and quote only short phrases, in quotation
  marks with a citation.

## 8. Avoid "AI tells"

Readers on forums and social media (Hacker News, the OpenAI community forum, VnReview) and
Wikipedia's AI Cleanup guide name recurring patterns that make text feel machine-written.
Most of these patterns are also just weak writing, so remove them. The goal is clearer
writing, not hiding AI use: if the venue or employer requires AI-use disclosure, remind the user.

**Words and sentences**
- Inflated significance: *stands as a testament*, *plays a pivotal role*, *sets the stage
  for*. State the concrete fact instead.
- Stock vocabulary: *delve, leverage, seamless, showcase, foster, tapestry, crucial*. The
  same goes for chains of *Additionally / Moreover / Furthermore*. Use plain words and
  ordinary links ("also", "but", "so").
- "Not X, but Y" and "not just X, but also Y" contrasts. Use them only when someone
  actually believed X.
- Reflexive triplets (three adjectives, three examples) in every paragraph. Give as many
  items as there really are.
- Em dashes everywhere. Use commas, colons, or a new sentence most of the time.
- Vietnamese: overuse of *không chỉ… mà còn*, *trong bối cảnh*, *góp phần*, *đóng vai trò
  quan trọng*, and heavy Sino-Vietnamese wording where a plain word works.

**Formatting**
- Bullets and subheadings only where the content is truly a list or a separate topic.
  Write reasoning as prose.
- Do not start every bullet with a **Bold label:**. Bold only a few key terms.
- No emoji in headings or as bullets. The status dots in the weekly template are the one
  exception.
- Vary paragraph and sentence length. Do not write every paragraph as one opener, three
  even sentences, and a wrap-up line.
- No closing "challenges and future prospects" boilerplate and no vague upbeat summary.
- When the output goes into Word or email, make sure no raw Markdown (`**`, `#`, `---`)
  is left behind.

**Content**
- Prefer specifics: names, numbers, dates, PR or ticket IDs, what exactly failed. Vague
  text is the strongest tell and the biggest quality problem.
- Take a position when the evidence supports one (see §1). Do not balance every claim
  with "however, some argue…".
- Keep one consistent voice across sections. Match the user's own notes and register.

**Leftovers (always remove)**
- Chatbot phrases: "I hope this helps", "Certainly!", "Would you like me to…",
  "based on the information available".
- Unfilled template brackets that are not intentional placeholders.
- Invented citations or facts. This is the most damaging tell of all.

Caveat: no single sign proves AI authorship, and detectors misfire, especially on clear
writers and non-native speakers. Use this list to improve the text, never to accuse someone.
