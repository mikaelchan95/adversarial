# Example Adversarial Review

## Verdict
ship with fixes

## Executive Summary
The direction is useful, but the install path and validation story are not strong enough for public release. The highest-risk issue is not the review rubric; it is packaging a command that users think is `/adversarial` while the installed skill resolves to a different name. Fix the package layout and validate the zip contents before publishing.

## Scope and Evidence
- Reviewed: Claude Skill repository layout and packaging behavior.
- Evidence used: SKILL.md, README, package script, validator, zip listing.
- Assumptions: Intended command is `/adversarial`; the repo should be usable in Claude Code.

## Severity-Ranked Findings

### P0 - Blocking
- None found.

### P1 - High
- The package layout does not guarantee the intended slash command. If the zip installs as `adversarial-reviewer`, the user gets `/adversarial-reviewer`, not `/adversarial`.
- The validator checks text presence but not runtime-relevant layout or zip contents.

### P2 - Medium
- A legacy command wrapper duplicates skill behavior and can hide whether the skill itself works.
- The README does not distinguish personal install, project install, and packaged zip install.

### P3 - Low / Polish
- Add intentionally bad examples so reviewers can calibrate P0/P1 severity.

## Self-Critique of This Review
- This review could be too harsh for a private-only prototype, but the user asked for a GitHub/MIT repo. Public reuse raises the bar for packaging and install clarity.

## What I Would Change
1. Make `.claude/skills/adversarial/SKILL.md` the canonical source.
2. Package `adversarial/SKILL.md`, not `adversarial-reviewer/SKILL.md`.
3. Add validation that inspects `dist/skill.zip`.

## Tests / Validation I Would Require
- Run local skill validation.
- Build the zip.
- Inspect the zip and confirm it contains exactly one top-level `adversarial/` skill folder.

## Final Call
Ship with fixes. The core skill is useful, but packaging and validation must be fixed before publishing.
