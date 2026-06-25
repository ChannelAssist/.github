# AGENTS.md — ChannelAssist agent operating rules

Tool-agnostic operating rules for AI coding agents (GitHub Copilot coding agent, Claude Code, and any other) working in ChannelAssist repositories. The authoritative, always-current source is the Keystone governance doc [`content/governance/best-practices/ai-agent-operational-rules.md`](https://github.com/ChannelAssist/Keystone/blob/dev/content/governance/best-practices/ai-agent-operational-rules.md); this file is the org-wide pointer to the rules that most often get missed.

## Opening pull requests — use the PR-opener agent, never a bare `gh pr create`

Route **every** PR through the PR-opener agent so it carries the full metadata set:

- **Claude Code:** the `ca-pr-opener` agent (`ca-claude-plugin`).
- **GitHub Copilot:** the PR-opener custom agent in `ca-copilot-plugin` (synced into participating repos' `.github/agents/`).

The agent verifies the branch name, lints commits, and applies — in one pass — labels (incl. `ai-assisted`), Type (Task/Bug/Feature), assignee, milestone, project-board attachment + Status / Priority / Track / Origin / AB# / Component, parent linkage, and AI attribution.

A hand-rolled `gh pr create` reliably under-fills, and missing metadata compounds at scale (broken filters, board views that miss work, ambiguous ownership, unreliable reporting). Where a repo enables it (via the Keystone **`require-pr-labels`** workflow), the CI gate is the backstop that red-flags the obvious gaps — it is not a substitute for opening the PR correctly in the first place.

See the full field table, verification commands, and anti-patterns in the Keystone governance doc linked above.
