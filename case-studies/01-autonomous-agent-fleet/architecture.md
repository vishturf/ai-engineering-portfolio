# Architecture: Skill-Based Agent Orchestration

## 1. Architectural model

The system uses a centrally controlled, skill-based execution architecture.

A central orchestrating skill coordinates a predefined sequence of specialized down-action skills. Each skill owns a restricted set of task-specific actions and communicates its execution outcome through a structured JSON payload.

The architecture separates:
- Workflow coordination
- Task-specific instructions and execution
- Inter-skill communication
- State and artifact management
- Pull request and verification workflows

Skills are the primary execution units. They can potentially be hosted within dedicated agents, with skill instructions supplied as agent input, without changing the fundamental orchestration contract.

## 2. Logical architecture

```mermaid
flowchart TD
    A[Scheduled trigger] --> B[Azure DevOps integration]
    B --> C[Retrieve work item and repository context]
    C --> D[LLM-based backlog evaluation]
    D --> E[Central orchestrating skill]

    E --> F[Preset execution sequence]
    F --> G[Specialized down-action skill]
    G --> H[Task-specific execution]
    H --> I[JSON output payload]

    I --> J[Run state and execution context]
    I --> K[Repository artifacts]
    I --> L[Next skill input]

    L --> E
    K --> M[Pull request updates]
    M --> N[Verification results and final outcome]

    G -->|Error| O[Stop workflow]
```

## 3. Orchestration responsibilities

The central orchestrating skill:
- Evaluates the current development stage.
- Determines the next applicable down-action skill.
- Follows predefined workflow sequences.
- Passes execution context between skills.
- Interprets skill outputs and coordinates subsequent actions.

The orchestrator owns workflow progression. Individual skills do not independently control the complete workflow.

## 4. Down-action skill responsibilities

Each down-action skill:
- Has a defined task-specific responsibility.
- Is restricted to its designated action set.
- Receives context from the preceding workflow stage.
- Produces outputs and execution results.
- Returns a structured JSON handoff payload.

The same skill instructions can potentially be supplied to an agent-hosting environment when a dedicated agent execution boundary is needed.

## 5. Inter-skill contract

The JSON handoff carries:
- Run and execution state.
- Timestamps.
- Results.
- Success or error information.
- Output artifact paths.

The payload provides an explicit interface between workflow stages.

## 6. State and artifacts

State is maintained across:
- Current execution context.
- Repository files and artifacts.
- Azure DevOps work-item state.

Generated artifacts are referenced through output paths and incorporated into pull request workflows.

## 7. Failure boundary

A reported skill error terminates the current workflow. Subsequent skills are not invoked.

Retry, recovery, and restart behavior are not assumed to be implemented.

## 8. Design principle

The architecture favors controlled composition over unrestricted agent autonomy.

Specialized skills provide bounded capabilities, while the central orchestrator retains responsibility for sequencing, context transfer, and workflow progression.
