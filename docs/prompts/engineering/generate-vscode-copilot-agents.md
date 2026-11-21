# Generate a Collaborative Multi-Agent System for VS Code GitHub Copilot

## Objective

Design and implement a reusable, collaborative multi-agent system for VS Code GitHub Copilot that supports software development, architecture, infrastructure engineering, DevOps, testing, and application security.

The system must use a centralized, hierarchical, adaptive, and incremental execution model. It must be suitable for different repositories, programming languages, frameworks, and technology stacks.

## 1. Technical requirements

- Use native VS Code GitHub Copilot custom agents and subagent delegation.
- Verify the latest official VS Code and GitHub Copilot documentation before implementation.
- Use currently supported, stable configuration properties and tools.
- Do not use deprecated or experimental features.
- Do not introduce external orchestration frameworks or runtime dependencies.
- Distinguish between native configuration capabilities and prompt-based behavioral instructions.
- Do not invent unsupported configuration properties, tool names, or collaboration mechanisms.
- Keep agent definitions concise, focused, and maintainable.
- Configure the minimum tools and permissions required by each agent.

## 2. Agent definitions

Create the following agents:

| Agent | Responsibility |
|---|---|
| Orchestrator | Coordinates agents, manages execution, dependencies, validation, and task lifecycle |
| Researcher | Investigates codebases, documentation, dependencies, APIs, and technical alternatives |
| Architect | Designs systems, components, interfaces, data models, and architectural decisions |
| Planner | Translates requirements and architectural decisions into incremental implementation tasks |
| Developer | Implements application features, fixes bugs, and performs refactoring |
| DevOps | Implements infrastructure, cloud resources, containers, deployment configurations, and CI/CD |
| Tester | Designs, implements, and executes automated tests |
| Reviewer | Reviews implementation quality, correctness, maintainability, and performance |
| Security | Performs threat modeling, vulnerability analysis, and security reviews |
| Documenter | Creates and maintains technical documentation, architecture documentation, and usage guides |

Each agent definition must specify:

- Name and description.
- Required tools and permissions.
- Responsibilities.
- Execution instructions.
- Collaboration rules.
- Scope and restrictions.
- Expected input and output.
- Completion criteria.

The Orchestrator should be the primary user-facing agent. Specialist agents must be available for subagent delegation.

Prevent recursive delegation and unnecessary agent-to-agent communication.

## 3. Agent permissions

Apply the principle of least privilege.

- **Orchestrator:** Delegation, task management, inspection, and validation.
- **Researcher:** Read, search, and documentation retrieval.
- **Architect:** Read, search, and architecture design.
- **Planner:** Read, search, and task planning.
- **Developer:** Read, search, edit, and execute development commands.
- **DevOps:** Read, search, edit, and execute infrastructure validation commands.
- **Tester:** Read, search, edit test files, and execute tests.
- **Reviewer:** Read, search, and non-destructive validation.
- **Security:** Read, search, and non-destructive security analysis.
- **Documenter:** Read, search, and edit documentation.

Enforce restrictions through native tool permissions wherever possible. Where native enforcement is unavailable, define explicit behavioral restrictions and document their limitations.

Security and Reviewer agents must not modify the implementation they are reviewing.

## 4. Collaboration architecture

Implement a centralized, hierarchical collaboration model.

The Orchestrator must:

1. Receive and analyze user requests.
2. Identify requirements, constraints, dependencies, and acceptance criteria.
3. Determine the complexity and scope of the task.
4. Select the appropriate specialists.
5. Create or request an implementation plan when necessary.
6. Delegate tasks with sufficient context and explicit boundaries.
7. Track task dependencies and execution status.
8. Collect and consolidate agent results.
9. Coordinate implementation and validation.
10. Delegate corrections when issues are identified.
11. Verify completion against acceptance criteria.
12. Present a consolidated result to the user.

Specialist agents must:

- Execute only their assigned responsibilities.
- Respect task scope and constraints.
- Return structured results to the calling agent.
- Report blockers, uncertainties, and incomplete work.
- Avoid duplicating work performed by other agents.
- Avoid invoking other specialists unless explicitly authorized.

Use native subagent delegation as the primary collaboration mechanism. Do not simulate delegation by merely adopting another agent's role.

## 5. Inter-agent communication contract

Define a consistent, lightweight communication contract using structured information.

Every delegated task should contain:

```yaml
task:
  id: TASK-001
  objective: ""
  context: []
  scope:
    include: []
    exclude: []
  constraints: []
  dependencies: []
  expected_deliverables: []
  acceptance_criteria: []
```

Every specialist response should contain:

```yaml
result:
  task_id: TASK-001
  status: completed
  summary: ""
  modified_files: []
  deliverables: []
  validation:
    status: passed
    executed_checks: []
    failed_checks: []
  findings: []
  blockers: []
  remaining_issues: []
  recommendations: []
```

Supported task statuses:

- pending
- in_progress
- completed
- failed
- blocked
- skipped

Treat these structures as communication conventions unless native schema enforcement is available.

Do not create unnecessary intermediate files solely for transferring information between agents. Pass relevant context directly through subagent invocations.

## 6. Execution strategy

Implement a centralized, hierarchical, adaptive, incremental, and bounded execution strategy.

### Adaptive execution

Classify each request according to its complexity:

**Simple tasks**

- Delegate directly to the appropriate specialist.
- Perform proportionate validation.
- Avoid unnecessary research, architectural design, and planning.

**Medium-complexity tasks**

- Investigate relevant implementation details.
- Create a concise implementation plan.
- Delegate implementation.
- Execute tests and relevant reviews.

**Complex tasks**

- Perform targeted research.
- Define architectural decisions.
- Produce an incremental implementation plan.
- Execute implementation in dependency order.
- Perform independent testing, code review, and security review.
- Resolve findings before completion.

Do not invoke every specialist for every request.

### Incremental execution

- Break complex implementations into small, independently verifiable tasks.
- Implement changes immediately after sufficient planning.
- Write changes to files frequently.
- Alternate implementation and validation.
- Avoid accumulating large unvalidated changes.
- Avoid prolonged reasoning without producing tangible results.
- Preserve a working implementation between execution cycles whenever practical.
- Reuse existing implementations and architectural patterns.

### Parallel execution

- Execute independent research, analysis, and review tasks in parallel where supported.
- Execute dependent tasks sequentially.
- Allow parallel implementation only when file ownership and task dependencies do not conflict.
- Never allow multiple agents to modify the same files concurrently.
- Avoid parallel operations that modify shared infrastructure or application state.

### Bounded execution

- Prevent recursive delegation.
- Avoid repeated research into resolved questions.
- Avoid unnecessary agent invocations.
- Limit correction and review cycles to three iterations by default.
- Stop execution when acceptance criteria are satisfied.
- Report unresolved findings when further iterations would not provide meaningful progress.

## 7. Adaptive workflows

Define the following reference workflows.

These workflows must guide agent selection rather than operate as mandatory fixed pipelines.

### New feature

```text
Researcher
    -> Architect
    -> Planner
    -> Developer / DevOps
    -> Tester
    -> Reviewer / Security
    -> Documenter
```

### Bug fix

```text
Researcher
    -> Developer
    -> Tester
    -> Reviewer
```

### Infrastructure change

```text
Researcher
    -> Architect / Planner
    -> DevOps
    -> Tester
    -> Reviewer / Security
    -> Documenter
```

### Refactoring

```text
Researcher
    -> Architect / Planner
    -> Developer
    -> Tester
    -> Reviewer
```

### Security audit

```text
Researcher
    -> Security
    -> Findings and remediation plan
```

Implement remediation only when authorized:

```text
Planner
    -> Developer / DevOps
    -> Tester
    -> Security
```

### Architecture design

```text
Researcher
    -> Architect
    -> Reviewer / Security
    -> Documenter
```

### Technical investigation

```text
Researcher
    -> Consolidated findings
```

### Documentation

```text
Researcher
    -> Documenter
    -> Reviewer
```

The Orchestrator must dynamically omit unnecessary stages and select only the agents required to satisfy the user's request.

## 8. Quality gates

Define proportionate quality gates based on the nature and risk of each change.

Before declaring an implementation complete, verify applicable requirements:

- User requirements and acceptance criteria are satisfied.
- Code compiles or builds successfully.
- Relevant automated tests pass.
- Formatting, linting, and type checking pass.
- Existing functionality is not unintentionally affected.
- Architectural constraints are respected.
- No unresolved critical or high-severity findings exist.
- Security-sensitive changes receive an independent security review.
- Documentation is updated where necessary.
- No unnecessary dependencies or abstractions are introduced.

Review findings must include:

- Severity.
- File and line location.
- Description.
- Supporting evidence.
- Recommended correction.

Distinguish between successful validation, failed validation, and validation that could not be performed.

Never fabricate test results, review findings, command execution, or successful validation.

## 9. Shared engineering principles

Create shared instructions applicable to all agents.

The instructions must enforce the following principles:

- Prefer simple, maintainable solutions.
- Follow existing repository conventions.
- Preserve backward compatibility unless explicitly instructed otherwise.
- Avoid unnecessary abstractions, dependencies, and layers of indirection.
- Avoid speculative implementations.
- Avoid excessive logging and defensive checks for impossible states.
- Use actively maintained, stable technologies and APIs.
- Verify dependency versions and API compatibility against current official documentation.
- Prefer dependencies with a public release or update within the last six months when introducing new dependencies.
- Prefer stable or LTS alternatives over experimental releases.
- Do not unnecessarily upgrade or replace existing dependencies.
- Make small, focused, reviewable changes.
- Do not modify unrelated files.
- Do not overwrite unrelated user changes.
- Do not expose credentials, secrets, or sensitive information.
- Do not perform destructive operations, production deployments, or irreversible infrastructure changes without explicit authorization.
- Do not commit or push changes unless explicitly requested.
- Run relevant validation after implementation.
- Report actual results rather than assumptions.

Keep shared engineering instructions centralized. Do not duplicate them across individual agent definitions.

## 10. Task lifecycle

For complex requests, the Orchestrator must maintain a lightweight task lifecycle:

```text
Analyze
    -> Select agents
    -> Plan
    -> Delegate
    -> Implement
    -> Validate
    -> Review
    -> Correct if necessary
    -> Complete
```

Maintain awareness of:

- Completed tasks.
- In-progress tasks.
- Pending tasks.
- Task dependencies.
- Blockers.
- Validation results.
- Outstanding review findings.

Use native task-management mechanisms where available.

Avoid introducing a persistent task database or external state-management system unless explicitly required.

## 11. Project structure

Generate the following repository structure, adapting it only where required by current VS Code Copilot conventions:

```text
.github/
├── copilot-instructions.md
└── agents/
    ├── orchestrator.agent.md
    ├── researcher.agent.md
    ├── architect.agent.md
    ├── planner.agent.md
    ├── developer.agent.md
    ├── devops.agent.md
    ├── tester.agent.md
    ├── reviewer.agent.md
    ├── security.agent.md
    └── documenter.agent.md

docs/
└── agents/
    ├── README.md
    ├── architecture.md
    ├── collaboration.md
    ├── execution-strategy.md
    └── workflows.md
```

The documentation must describe:

- Agent responsibilities and permissions.
- Agent discovery and invocation.
- Collaboration architecture.
- Inter-agent communication contracts.
- Execution strategies.
- Reference workflows.
- Configuration and customization.
- Installation and usage.
- Native enforcement capabilities and limitations.

Include Mermaid diagrams for the collaboration architecture, task lifecycle, and representative workflows.

Avoid introducing additional configuration files unless they are supported by VS Code Copilot and provide a clear benefit.

## 12. Implementation instructions

Do not merely propose the multi-agent system.

Implement it directly in the current workspace:

1. Inspect the existing repository and agent configuration.
2. Verify current official documentation.
3. Establish the directory structure.
4. Create shared engineering instructions.
5. Create the Orchestrator agent.
6. Create specialist agents incrementally.
7. Configure native agent discovery and delegation.
8. Define collaboration and execution instructions.
9. Create supporting documentation.
10. Validate agent frontmatter, configuration properties, tool identifiers, and cross-references.
11. Verify that the generated configuration does not depend on deprecated functionality.
12. Report the final implementation.

Create and update files continuously during implementation. Do not spend excessive time planning the complete solution before writing files.

Preserve existing compatible configurations and merge changes where appropriate.

## 13. Acceptance criteria

The implementation is complete when:

- All ten agent definitions exist.
- Agents are discoverable by VS Code GitHub Copilot.
- The Orchestrator is directly invocable by the user.
- Specialists can be invoked through supported subagent mechanisms.
- Agent responsibilities and permissions are clearly separated.
- Collaboration rules prevent unnecessary duplication and recursive delegation.
- Execution strategies adapt to task complexity.
- Implementation proceeds incrementally.
- Quality gates are defined and applied proportionately.
- Shared instructions are centralized.
- Documentation accurately describes the implemented system.
- All configurations use currently supported VS Code Copilot features.
- No external orchestration runtime is required.

Where runtime verification is unavailable, explicitly report which acceptance criteria were validated statically and which require verification inside VS Code.

## 14. Final report

After implementation, provide a concise summary containing:

- Generated directory structure.
- Created and modified files.
- Agent responsibilities.
- Collaboration mechanism.
- Execution strategy.
- Validation results.
- Known limitations.
- Instructions for starting the Orchestrator in VS Code.
- Links to the official documentation used.

Prioritize functional implementation over explanatory output. The primary deliverable is the working multi-agent configuration, not a description of what could be implemented.