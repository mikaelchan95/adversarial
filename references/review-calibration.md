# Review Calibration Notes

Use these notes only when they materially improve the review.

## Claude Skill / Claude Code package checks

- The slash command name comes from the skill directory under `.claude/skills/<name>/SKILL.md`; do not rely on the frontmatter `name` field to rescue the wrong directory name.
- Prefer `.claude/skills/<name>/SKILL.md` over a legacy `.claude/commands/<name>.md` file for new Claude Code skills because skills support supporting files, invocation controls, and automatic discovery.
- Avoid broad `allowed-tools` in review skills. A review skill should not grant itself write, shell, network, deploy, or publish privileges.
- Avoid dynamic shell injection unless the command is clearly read-only and worth the context cost. Hidden execution makes a review skill harder to audit.
- A skill package should be installable without the repository's `.git`, `dist`, caches, or generated artifacts.
- A repository can be MIT licensed locally without being published remotely; do not claim GitHub publication unless a remote repository exists.

## Common false positives in adversarial reviews

- Calling every missing test a blocker. Missing tests are usually P1/P2 unless correctness cannot be evaluated at all.
- Demanding enterprise-grade process for a personal/internal tool. Match severity to blast radius.
- Treating lack of automation as a blocker when manual install is explicit and documented.
- Overweighting style issues when runtime discovery or safety issues exist.

## Common false negatives

- Ignoring package layout because the instructions look good.
- Missing that a slash command wrapper is not the same as an installable skill.
- Accepting broad tool permissions because the workflow is "just review".
- Trusting generated repo claims without checking actual files, git status, package contents, and remote configuration.
