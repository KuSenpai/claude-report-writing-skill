# claude-report-writing-skill

A [Claude Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)
that writes reports in two registers:

1. **AI/ML scientific papers**: abstracts, introductions, contribution lists, results and
   ablation sections, limitations, full drafts.
2. **Weekly work reports**: summary, done, metrics, blockers, next week.

The paper rules are distilled from 12 recent AI/ML papers (DPO, QLoRA, Mamba,
Tree of Thoughts, Toolformer, LLaVA, DeepSeek-R1, Let's Verify Step by Step, Self-RAG,
FlashAttention-2, the "emergent abilities mirage" paper, and MT-Bench/Chatbot Arena).
The notes, with links, are in [`research/notes.md`](research/notes.md).

The instructions are in English, with Vietnamese examples. The skill writes in whichever
language you use.

## How it works

Claude first decides whether the request is a **paper** or a **weekly report**, then loads
only the matching reference:

```
report-writing/
├── SKILL.md                     # entry point: pick the type, then load the reference
├── references/
│   ├── scientific-paper.md      # ML-paper structure, section rules, pre-submission checklist
│   ├── weekly-report.md         # weekly report structure, tone, checklist
│   └── style-rules.md           # hedging, voice, claim strength, terminology
└── templates/
    ├── paper-template.md
    └── weekly-report-template.md
```

Sample outputs are in [`examples/`](examples/).

## Install

### Claude Code (local)

Copy the `report-writing` folder into your personal skills directory:

```bash
git clone https://github.com/KuSenpai/claude-report-writing-skill.git
mkdir -p ~/.claude/skills
cp -r claude-report-writing-skill/report-writing ~/.claude/skills/
```

On Windows (PowerShell):

```powershell
git clone https://github.com/KuSenpai/claude-report-writing-skill.git
Copy-Item -Recurse claude-report-writing-skill\report-writing "$HOME\.claude\skills\"
```

To make it available only in one project, copy it to `.claude/skills/` inside that project
instead. Restart Claude Code; the skill loads automatically when a request matches.

### claude.ai

1. Zip the `report-writing` folder so that `SKILL.md` sits at the top level of the folder
   inside the zip.
2. In claude.ai, open **Settings → Capabilities → Skills**, click **Upload skill**, and
   choose the zip.
3. Turn the skill on. It triggers on matching requests in any chat.

## Example prompts

- "Write an abstract for my paper. Method: sparse routing for MoE. Result: 2.1× faster
  inference, −0.3 perplexity vs. dense baseline on C4."
- "Review my limitations section and tell me which claims are too strong."
- "Turn these experiment notes into a results section with a main table and an ablation table."
- "Viết báo cáo tuần cho mình từ các ghi chú sau: …"
- "Status update for my manager, sprint 14, here are my commits and the dashboard numbers."

## License

[MIT](LICENSE)
