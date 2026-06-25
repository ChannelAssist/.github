# GitHub Copilot — ChannelAssist instructions

Custom instructions for GitHub Copilot (Copilot Chat and the Copilot coding agent) in ChannelAssist repositories. See also the tool-agnostic [`AGENTS.md`](../AGENTS.md) and the canonical Keystone governance doc [`ai-agent-operational-rules.md`](https://github.com/ChannelAssist/Keystone/blob/dev/content/governance/best-practices/ai-agent-operational-rules.md).

## Pull requests: never hand-roll `gh pr create`

When opening or updating a pull request, use the ChannelAssist **PR-opener custom agent** (`ca-copilot-plugin` / this repo's `.github/agents/`) rather than composing `gh pr create` yourself. The agent applies the full required metadata set in one pass:

- Labels — exactly one Category-A type label, plus `ai-assisted` whenever any AI tool wrote any of the code, plus topic labels
- Type (Task / Bug / Feature), assignee, and milestone
- Project-board attachment + the project fields: Status, Priority, Track, Origin, AB#, Component
- Parent / linked-issue references (`Closes #N`) and the AI-attribution footer

A bare `gh pr create` under-fills and will trip the `require-pr-labels` CI gate (which enforces type label, assignee, milestone, Type, and project-board attachment). Fill every field at creation time — not "later".
