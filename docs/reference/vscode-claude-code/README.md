# Claude Code agents

These Claude Code agent profiles define an orchestrator and nine specialists for software-development work.
The orchestrator coordinates tasks and delegates to specialists for research, architecture, planning, development, infrastructure, testing, review, security, and documentation.
Each specialist has focused instructions and tool access for its role.

To use them in a project, copy the Markdown files from `agents/` into that project's `.claude/agents/` directory.
For agents available across projects, copy them into `~/.claude/agents/` instead.
Restart the Claude Code session after adding or changing the files.

Ask Claude to use a specialist by name, or ask it to use the orchestrator to coordinate a task.
To run the orchestrator as the main agent in a terminal session, start Claude Code with `claude --agent orchestrator` after installing the profiles or add the following to `.claude/settings.json` or `~/.claude/settings.json`
```
{
  "agent": "orchestrator"
}
```
Claude chooses whether to delegate based on its instructions and the task; profile instructions do not guarantee delegation or override permissions.
Subagents run in separate contexts and consume additional usage.

See the [Claude Code subagents documentation](https://code.claude.com/docs/en/sub-agents) for current configuration and usage details.
