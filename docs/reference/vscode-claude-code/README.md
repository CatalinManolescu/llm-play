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

Test prompt

```markdown
Create a small task-list web app to demonstrate delegation between Claude Code agents.

Requirements:
- Use HTML, CSS, and JavaScript without external dependencies.
- Let users add, complete, and delete tasks.
- Persist tasks in browser localStorage.
- Include focused tests and a short README explaining how to run the app.
- Put the project in examples/task-list-demo/.

Delegate using actual native Agent tool calls:
1. Ask architect to propose a minimal design.
2. Ask developer to implement it.
3. Ask tester to add and run focused tests.
4. Ask reviewer to review the implementation and report findings.
5. Ask documenter to write the README.

Use the structured task contract required by your instructions. Respect dependencies between tasks and avoid concurrent edits to the same files. Address confirmed review findings and run relevant validation.

In your final response, list each agent actually invoked, its assigned task, and its outcome. Distinguish tool calls that occurred from planned or failed delegation. If an agent is unavailable, report the blocker rather than claiming it ran.
```