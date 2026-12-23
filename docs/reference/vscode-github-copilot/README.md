# GitHub Copilot agents

These GitHub Copilot agent profiles define an orchestrator and nine specialists for software-development work.
The orchestrator coordinates tasks and delegates to specialists for research, architecture, planning, development, infrastructure, testing, review, security, and documentation.
Each specialist has focused instructions and tool access for its role.

To use them in a project, copy the `.agent.md` files from `agents/` into that project's `.github/agents/` directory.
The optional `copilot-instructions.md` file provides shared engineering guidance and can be copied to `.github/copilot-instructions.md` if the project does not already have one.
If the project already has instructions, review and merge any relevant guidance rather than overwriting them.

In VS Code, select the Copilot harness and choose **Orchestrator** from the chat agent dropdown.
The specialist profiles are available as subagents rather than directly in the dropdown.
For workspace tasks, the orchestrator is instructed to delegate to a specialist and report a blocker if delegation is unavailable.
Subagents run in separate contexts and may consume additional usage.

See the [VS Code custom agents documentation](https://code.visualstudio.com/docs/agent-customization/custom-agents) for current configuration and usage details.
