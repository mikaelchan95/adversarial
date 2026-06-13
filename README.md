# adversarial

A [Claude Code](https://docs.claude.com/en/docs/claude-code) skill that reviews your work the way a senior engineer does when they're accountable for it — instead of agreeing with you.

[![License](https://img.shields.io/github/license/mikaelchan95/adversarial?style=flat-square&color=blue)](LICENSE)
[![Stars](https://img.shields.io/github/stars/mikaelchan95/adversarial?style=flat-square&color=555)](https://github.com/mikaelchan95/adversarial/stargazers)
[![for Claude Code](https://img.shields.io/badge/for-Claude%20Code-d97757?style=flat-square)](https://docs.claude.com/en/docs/claude-code)

## Why

LLMs are trained to be helpful and agreeable. Ask one whether your plan is any good and it will usually find a way to say yes. That's fine most of the time, and a real problem in the five minutes before you ship something.

`adversarial` changes the default. It tells Claude to take an independent position and defend it: a clear verdict, findings ranked by how much they actually matter, then a second pass where it tries to poke holes in its own critique so the review isn't just negative for the sake of looking thorough. It reviews in the voice of an exacting senior engineer who assumes the work is sloppy until the evidence says otherwise — caustic in tone, but never inflating severity to look rigorous. It stays read-only by default — it inspects and reports, and only touches your files in the opt-in `--harden` loop described below.

## Example

Input: `/adversarial review my plan to open-source this skill`

```markdown
## Verdict
ship with fixes

## Executive Summary
The direction is useful, but the install path isn't strong enough for a
public release. The highest-risk issue isn't the review rubric — it's
shipping a command users think is `/adversarial` while the installed skill
resolves to a different name. Fix the layout and validate before publishing.

## Severity-Ranked Findings

### P0 - Blocking
- None found.

### P1 - High
- The package layout does not guarantee the intended slash command.
  If it installs as `adversarial-reviewer`, users get `/adversarial-reviewer`.
- The validator checks text presence, not runtime-relevant layout.

### P2 - Medium
- The README does not distinguish personal vs. project vs. packaged install.

## Final Call
Ship with fixes. The core skill is useful — packaging must be fixed first.
```

That's real, unedited output: the skill reviewing its own repository.

## Install

One command, no build step, no dependencies:

```bash
git clone https://github.com/mikaelchan95/adversarial.git ~/.claude/skills/adversarial
```

Start a new Claude Code session and run `/adversarial`.

<details>
<summary>Other ways to install</summary>

For a single project instead of every project:

```bash
git clone https://github.com/mikaelchan95/adversarial.git .claude/skills/adversarial
```

To copy manually, put `SKILL.md`, `references/`, and `examples/` under `~/.claude/skills/adversarial/`. The folder name is the command — keep it `adversarial` and you get `/adversarial`.

To update later:

```bash
cd ~/.claude/skills/adversarial && git pull
```

</details>

## Usage

```
/adversarial [what to review]
```

| Command | What it does |
|---------|--------------|
| `/adversarial` | Reviews the latest plan, diff, or decision already in the conversation |
| `/adversarial my migration plan` | Red-teams the plan you just described |
| `/adversarial is this API overbuilt?` | Independent take on a design question |
| `/adversarial review the diff before I push` | Pre-merge check |
| `/adversarial --harden` | Reviews, then fixes findings and re-reviews on a scratch branch until no blockers remain (opt-in; makes edits) |

Point it at plans, pull requests and diffs, architecture, prompts, other Claude skills, or product and go/no-go decisions.

## What it does

- Gives a real verdict — `ship`, `ship with fixes`, `do not ship`, `reject`, or `needs more evidence`. No fence-sitting, and it won't invent problems to look rigorous: a clean `ship` is a valid answer.
- Ranks findings P0–P3, so blockers are separated from things that can wait.
- Argues from evidence — concrete failure modes, file and line references, and an explicit note on what it couldn't verify.
- Runs a self-critique pass to catch its own false positives.
- Stays read-only by default; it won't edit, commit, or deploy unless asked.
- Can run as an opt-in `--harden` loop: fix the top finding, re-review with an independent reviewer, repeat until no blockers remain — see below.
- Has separate modes for engineering and code, AI and agents and prompts, and product and strategy.

## How it works

1. Scope the review: what's being looked at, and what evidence exists.
2. Reviewer pass: the strongest objections across correctness, security, reliability, UX, and scope.
3. Self-critique pass: where is this review wrong, too harsh, or under-evidenced?
4. Verdict: the strictest call the evidence actually justifies.

## Harden loop (`--harden`)

By default the skill only reviews. Add `--harden` and it will also *fix* what it finds and re-check its own work, the way a maintainer drives a branch to green:

1. Review and score the artifact out of 5 — the score is pinned to the verdict and open severities, so it can't drift.
2. Apply the smallest surgical fix to the highest-severity finding.
3. Re-review with a fresh, independent reviewer that hasn't seen the fix — so the loop can't rubber-stamp its own work.
4. Keep the fix only if that specific finding is gone and nothing new broke; otherwise revert it.
5. Repeat until there are no blocking findings (`ship` / `ship with fixes`), or a small iteration cap stops it.

It's opt-in and bounded: it works on a scratch `adversarial/harden-<tag>` branch, commits each kept fix there, and never pushes, deploys, or merges — you review and merge the branch yourself. Pass `--harden=N` to change the iteration cap (default 3).

## Support

It's MIT-licensed and free. If it caught something before your users did, a [star](https://github.com/mikaelchan95/adversarial) helps other people find it. If you want to fund more work on it — more review modes, better calibration — you can [sponsor it](https://github.com/sponsors/mikaelchan95).

## Contributing

PRs welcome, especially new review modes, sharper severity calibration, and example reviews — including deliberately bad ones, which the skill uses to calibrate. Edit `SKILL.md`, `references/`, or `examples/` and describe what review behavior changed. If you hit a case where it was too harsh or too soft, [open an issue](https://github.com/mikaelchan95/adversarial/issues) with the input and the verdict you expected.

## License

[MIT](LICENSE) © 2026 [Mikael Chan](https://github.com/mikaelchan95).
