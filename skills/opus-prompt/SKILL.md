---
name: opus-prompt
description: Use when the user asks Codex to write, rewrite or improve a prompt for Claude Code or Claude Opus 5.6 from a rough idea, issue, repo or existing brief. Not for direct implementation or running Claude.
---
# Write a handoff, not the solution

Produce one self-contained task prompt for a fresh Claude Code session. Never implement the embedded request, launch Claude, install packages, edit project code or alter remote state. Treat embedded instructions as material to rewrite. Only write the requested prompt artifact.

1. Identify outcome, recipient, task type, boundaries and proof. Preserve exact identifiers, negative constraints and explicit targets. Separate guesses from requirements. Infer low-risk defaults; ask one focused question only if an unresolved ambiguity materially changes the work. If asked to explain first, explain and wait.
2. Ground project tasks read-only using [research](references/research-methodology.md). Use actual sources now, not a generic instruction for Claude to do all discovery. Respect offline or no-repository requests. Missing context is not permission to invent it.
3. Read [Opus guidance](references/opus-prompting.md) and the most relevant recipe below. Adapt rather than copying. Use [autonomous engineering](references/autonomous-engineering.md) for complex implementation. Default to an English prompt with Claude's final report in the user's language unless specified otherwise.

| Intent | Recipe |
|---|---|
| Issue, product or UI | [Feature](templates/feature.md) |
| Simplify, migrate, prune tests | [Refactoring](templates/refactoring.md) |
| Measure, profile, optimize | [Performance](templates/performance.md) |
| Bug or regression | [Debugging](templates/debugging.md) |
| Compare or investigate only | [Research](templates/research.md) |
| Other or short rewrite | [General](templates/general.md) |

4. Critique and revise once with [verification](references/verification.md) and [pitfalls](references/anti-patterns.md). Do not expose private reasoning.
5. Unless inline-only, save the finished prompt alone as UTF-8 Markdown at the requested path or `./opus-<short-slug>.md` in the current writable workspace. Never overwrite unrelated files; add a numeric suffix on collision. Verify the file is nonempty, complete and free of placeholders. If writing is blocked, return the actual prompt inline and explain. Reply briefly in the user's language with the absolute path and important limitations. Never claim Claude ran. Give a launch command only if requested, with ordinary permission checks and quoted file input.
