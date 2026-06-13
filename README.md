# adversarial

A [Claude Code](https://docs.claude.com/en/docs/claude-code) skill for senior-engineer-style **adversarial review**.

Use it when you want Claude to challenge an artifact instead of politely agreeing with it — a plan, code change, architecture, prompt, repository, product decision, or another Claude Skill.

## What it does

The skill makes Claude act like a senior engineer accountable for production outcomes:

- gives an independent **ship / ship-with-fixes / do-not-ship / reject** verdict (and `needs more evidence` when it can't judge);
- ranks findings by **P0–P3** severity and separates real blockers from taste and polish;
- prefers concrete failure modes and file/line evidence over generic criticism;
- runs a **self-critique pass** so the review isn't performatively negative;
- stays **read-only by default** — it inspects, it doesn't edit, deploy, or commit unless you ask.

It has dedicated modes for general/product/strategy, engineering/code/architecture, and AI/agent/skill reviews.

## Install

Clone into your Claude Code skills directory so the folder name becomes the `/adversarial` command:

```bash
git clone https://github.com/mikaelchan95/adversarial.git ~/.claude/skills/adversarial
```

Or copy the contents of this repo into `~/.claude/skills/adversarial/`.

## Usage

```
/adversarial [thing to review or extra instructions]
```

With no argument, it reviews the latest plan, diff, prompt, architecture, or decision in context.

## Layout

| Path | Purpose |
|------|---------|
| `SKILL.md` | The skill: contract, workflow, severity rubric, output format |
| `references/deep-review-checklist.md` | Deep checklist for high-stakes / production-bound reviews |
| `references/review-calibration.md` | Calibration guidance — when to escalate vs. ship |
| `examples/example-review.md` | A worked example of the output format |

## License

[MIT](LICENSE) © 2026 Mikael Chan
