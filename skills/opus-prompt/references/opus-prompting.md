# Write for Claude Code
Start with a verb, a specific deliverable and why it matters. Say whether to implement or only investigate. Give the shortest sufficient context for a fresh session. Separate verified facts, examples and acceptance criteria. Use Markdown headings or XML only to disambiguate complex sections. Explain constraints where a tempting shortcut would break behavior. One concrete edge case beats a long generic checklist.

Give freedom over implementation unless a method is required. Set research boundaries: identify the decision, seek relevant evidence, stop when evidence supports a testable choice. Don't prescribe hidden reasoning, model internals, API settings, or a fixed subagent count. Claude Code manages its own agent loop. Calibrate effort separately if requested; do not assume maximum effort is always best. For rewrites preserve useful working language and fix specific gaps.

Official references (recheck when model-specific advice matters):
- https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6 — API-specific guidance, not a system prompt to paste into Claude Code.
- https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices — examples, constraints and clarity.
- https://code.claude.com/docs/en/best-practices — context and verification.
