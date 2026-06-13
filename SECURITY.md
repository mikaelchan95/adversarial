# Security Policy

`adversarial` is a [Claude Code](https://docs.claude.com/en/docs/claude-code) skill — a set of Markdown instruction files (`SKILL.md`, `references/`, `examples/`). It ships **no executable code, no dependencies, and makes no network calls of its own.** It runs *inside* Claude Code and is **read-only by default**: it inspects an artifact and returns a review. The one exception is the opt-in `--harden` loop, which you invoke explicitly — there it edits the artifact and commits each kept fix on a scratch `adversarial/harden-<tag>` branch, but it still never pushes, deploys, merges, or runs destructive commands, and you review and merge the branch yourself. Outside `--harden`, it does not edit, commit, or deploy.

That shapes what "a vulnerability" means here — the risks live in the *instructions*, not in a binary.

## What counts as a security issue

**In scope** — please report:

- **Prompt injection** — a way for content the skill reviews (a diff, file, doc, or pasted text) to override the skill's instructions and make Claude take actions it shouldn't (edit, exfiltrate, or run commands).
- **Read-only contract bypass** — wording in `SKILL.md` that could be coerced into ignoring the read-only default, escaping the `--harden` loop's write boundaries (pushing, deploying, merging, or writing outside the scratch branch), or ignoring your own system/user instructions.
- **Unsafe guidance** — places where the skill could lead Claude toward destructive, data-leaking, or privilege-escalating actions.
- **Overbroad triggers** — the skill activating on inputs it shouldn't, in a way that creates risk.
- **Supply-chain integrity** — since users `git clone` this into `~/.claude/skills/`, anything that could let a tampered copy masquerade as this one.

**Out of scope:**

- Bugs in Claude Code or the Claude models themselves — report those to [Anthropic](https://docs.claude.com/en/docs/claude-code).
- A review's *content* being wrong, too harsh, or too soft — that's a quality issue, not a vulnerability. Please [open a normal issue](https://github.com/mikaelchan95/adversarial/issues) instead.

## Supported versions

This project hasn't cut a tagged release yet, so there is one supported version: the latest commit on `main`.

| Version | Supported |
| ------- | --------- |
| `main` (latest) | Yes |
| Older commits / forks | No |

Fixes ship to `main` — there are no backports. Pull the latest to stay current:

```bash
cd ~/.claude/skills/adversarial && git pull
```

## Reporting a vulnerability

**Please do not open a public issue for a security report.**

Use GitHub's private vulnerability reporting:

1. Go to the [**Security** tab](https://github.com/mikaelchan95/adversarial/security).
2. Click **Report a vulnerability**.
3. Include the **input that triggers it** (the exact text/diff fed to the skill), the **behavior you observed**, and the **impact**. A minimal reproduction helps enormously.

### What to expect

This is a personal, MIT-licensed project maintained on a best-effort basis — no paid SLA, but reports are taken seriously:

- **Acknowledgement:** within ~72 hours.
- **Assessment:** an initial accept-or-decline call within ~7 days, with reasoning.
- **Fix:** accepted issues are patched on `main` and described in a published GitHub Security Advisory once a fix is available.
- **Credit:** you'll be credited in the advisory unless you'd prefer to remain anonymous.

If you haven't heard back within a week, a gentle re-ping on the advisory is welcome.
