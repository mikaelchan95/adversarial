<div align="center">

# 🥊 adversarial

### The Claude Code skill that tells you the truth.

**Stop shipping the things Claude was too polite to question.**

`/adversarial` turns Claude into a senior engineer who reviews your plan, code, prompt, or architecture like they're on the hook for it in production — an independent verdict, severity-ranked findings, and zero flattery.

<br>

[![Stars](https://img.shields.io/github/stars/mikaelchan95/adversarial?style=for-the-badge&logo=github&color=f5c518)](https://github.com/mikaelchan95/adversarial/stargazers)
[![License: MIT](https://img.shields.io/github/license/mikaelchan95/adversarial?style=for-the-badge&color=blue)](LICENSE)
[![Built for Claude Code](https://img.shields.io/badge/Built%20for-Claude%20Code-d97757?style=for-the-badge)](https://docs.claude.com/en/docs/claude-code)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=for-the-badge)](#-contributing)
[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-db61a2?style=for-the-badge)](https://github.com/sponsors/mikaelchan95)

<br>

[**⚡ Install**](#-quick-start-30-seconds) · [**🎬 Demo**](#-see-it-in-action) · [**🚀 Usage**](#-usage) · [**❤️ Sponsor**](#️-support-this-project)

<sub>If this saves you from one bad ship, it's worth a ⭐. Stars are how other people find it.</sub>

</div>

---

## 😬 The problem

You ask Claude *"is this a good idea?"* and it says yes. You ask *"any issues with my code?"* and it finds two nits and calls it solid.

LLMs are trained to be agreeable. Great for vibes — terrible for the moment right before you ship.

**`adversarial` flips the default.** It makes Claude push back: skeptical, specific, and accountable — *before* the thing breaks in front of real users.

## 🎬 See it in action

> **You:** `/adversarial review my plan to open-source this skill`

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

<sub>☝️ Real, unedited output — the skill reviewing its own repository. It does not pull punches, even on its author.</sub>

## ⚡ Quick start (30 seconds)

One command. No build step, no dependencies, no config.

```bash
git clone https://github.com/mikaelchan95/adversarial.git ~/.claude/skills/adversarial
```

Start a new Claude Code session and type:

```
/adversarial
```

That's it. 🎉

<details>
<summary><b>Other ways to install</b></summary>

<br>

**Just this one project** (instead of every project):

```bash
git clone https://github.com/mikaelchan95/adversarial.git .claude/skills/adversarial
```

**Prefer to copy manually?** Drop the `SKILL.md`, `references/`, and `examples/` files into `~/.claude/skills/adversarial/`. The folder name *is* the command — keep it `adversarial` and you get `/adversarial`.

**Updating later:**

```bash
cd ~/.claude/skills/adversarial && git pull
```

</details>

## 🚀 Usage

```
/adversarial [what to review]
```

| Try this | What happens |
|----------|--------------|
| `/adversarial` | Reviews the latest plan, diff, or decision already in your conversation |
| `/adversarial my migration plan` | Red-teams the plan you just described |
| `/adversarial is this API overbuilt?` | Independent take on a design question |
| `/adversarial review the diff before I push` | Pre-merge gut check |

**Point it at anything:** plans · pull requests & diffs · architecture · prompts · other Claude skills · product decisions · go/no-go calls.

## ✨ What you get

- 🎯 **A real verdict** — `ship` / `ship with fixes` / `do not ship` / `reject` / `needs more evidence`. No fence-sitting.
- 🔴 **P0–P3 severity** — blockers separated from nice-to-haves, so you know what actually stops the ship.
- 🔬 **Evidence, not vibes** — concrete failure modes, file/line references, and an honest "here's what I couldn't verify."
- 🪞 **A self-critique pass** — it challenges its own findings so the review isn't just performatively negative.
- 🔒 **Read-only by default** — it inspects; it won't edit, commit, or deploy unless you explicitly ask.
- 🧠 **Built-in modes** — tuned reviews for engineering/code, AI/agent/prompt, and product/strategy.

## 🧭 How it works

1. **Scope** — figures out exactly what's being reviewed and what evidence exists.
2. **Reviewer pass** — hunts the strongest objections across correctness, security, reliability, UX, and scope.
3. **Self-critique pass** — looks for its own false positives and overreactions.
4. **Verdict** — assigns the strictest *justified* call. (A clean `ship` is a valid answer — it won't manufacture drama to look rigorous.)

## ❤️ Support this project

`adversarial` is free and MIT-licensed. If it caught a problem before your users did:

- ⭐ **[Star the repo](https://github.com/mikaelchan95/adversarial)** — 5 seconds, and it's the #1 thing that helps others discover it.
- 🐦 **Share it** — post the verdict it gave you. Honest reviews make great screenshots.
- 💖 **[Sponsor the work](https://github.com/sponsors/mikaelchan95)** — fund new review modes, better calibration, and more examples.

## 🤝 Contributing

PRs welcome — especially **new review modes**, sharper **severity calibration**, and **example reviews** (good *and* deliberately bad ones, so the skill can calibrate).

1. Fork & clone
2. Edit `SKILL.md`, `references/`, or `examples/`
3. Open a PR describing what review behavior changed

Found a case where it was too harsh or too soft? [Open an issue](https://github.com/mikaelchan95/adversarial/issues) with the input and the verdict you expected.

## 📄 License

[MIT](LICENSE) © 2026 [Mikael Chan](https://github.com/mikaelchan95) — use it, fork it, ship it.

<div align="center">
<br>
<sub>Built for <a href="https://docs.claude.com/en/docs/claude-code">Claude Code</a>. If Claude keeps agreeing with you, get a second opinion that won't.</sub>
<br><br>
⭐ <b><a href="https://github.com/mikaelchan95/adversarial">Star this repo</a></b> if it saved you a bad ship.
</div>
