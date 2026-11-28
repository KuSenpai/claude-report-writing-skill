# Example: abstract (paper type)

> **Note:** the method, numbers and benchmarks below are **fictional inputs** made up to
> demonstrate the skill. They are not real results.

## Prompt

> Write an abstract for my paper. Method name: GateKV. Idea: learn a tiny gate per attention
> head that decides which KV-cache entries to keep during long-context decoding. Results
> (Llama-style 7B and 13B, 3 seeds): KV memory −62% at 128k context, throughput 1.8× vs.
> full cache, LongBench average −0.4 points vs. full cache, beats H2O and StreamingLLM by
> 2.3 and 4.1 points at equal memory. Code will be released.

## Skill trace

1. Type → **Paper** ("abstract", "paper", baselines named).
2. Loaded `references/style-rules.md` and `references/scientific-paper.md`. The template
   was skipped because this is a single section.
3. Facts check: problem, gap, method, numbers, baselines, and release were all given, so
   no placeholders were needed.

## Output

**Abstract.** Long-context decoding is increasingly limited by the memory of the
key-value (KV) cache, which grows linearly with sequence length. Existing eviction policies
rely on fixed heuristics such as recency or accumulated attention, and lose accuracy when
the information needed is spread across the context. We propose GateKV, which attaches a
lightweight learned gate to each attention head and decides, token by token, which cache
entries to keep. The gates are trained with the base model frozen and add only [NUMBER: % extra]
parameters. On 7B and 13B models at 128k context, GateKV reduces KV-cache memory by 62% and
raises decoding throughput 1.8× relative to a full cache, while lowering the LongBench
average by only 0.4 points (mean over 3 seeds). At equal memory, it outperforms H2O and
StreamingLLM by 2.3 and 4.1 points, respectively. Code is available at [URL].

*(138 words, 7 sentences: context → gap → method → mechanism → evidence → comparison → release.)*

**Notes for the author:**
- Added placeholder `[URL]`.
- Added placeholder `[NUMBER: % extra]` for the gate parameter overhead ("tiny" was not quantified).
- I wrote "outperforms" without "significantly" because no statistical test was provided.
