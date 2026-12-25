# Architecture: Orchestrated and Self-Improving AI Engineering Skills

## 1. Architectural model

The system uses two connected automation loops:

- **Execution loop:** A central orchestrating skill coordinates specialized, task-restricted skills to execute engineering work.
- **Continuous-improvement loop:** A weekly feedback skill analyzes execution sessions, pull requests, reviewer comments, and changes to agent-generated code. It modifies repository-based skill instructions and submits improvement PRs.

The architecture separates workflow coordination, bounded skill execution, inter-skill communication, feedback analysis, skill evolution, and human-controlled integration.

## 2. Logical architecture

```mermaid
flowchart TD
    subgraph EXEC["Engineering Execution Loop"]
        A["Scheduled Trigger"] --> B["Azure DevOps Context"]
        B --> C["LLM Backlog Evaluation"]
        C --> D["Central Orchestrating Skill"]
        D --> E["Predefined Skill Sequence"]
        E --> F["Task-Specific Skill"]
        F --> G["Execute Bounded Actions"]
        G --> H["JSON Handoff Payload"]
        H --> I["Next Skill / Orchestrator"]
        I --> F
        G --> J["Artifacts and Results"]
        J --> K["Engineering Pull Request"]
        K --> L["Verification and Skill-Led Review"]
    end

    subgraph IMPROVE["Weekly Continuous-Improvement Loop"]
        M["Weekly Trigger"] --> N["Feedback Skill"]
        N --> O["Scan Sessions and Pull Requests"]
        O --> P["Analyze Review Comments and Code Changes"]
        P --> Q["Modify Skill Instructions"]
        Q --> R["Improvement Pull Request"]
        R --> S["Skill-Led PR Review"]
        S --> T["Human Approval"]
        T --> U["Merge and Git Version History"]
    end

    L --> O
    U --> V["Updated Repository Skill Definitions"]
    V --> F

    G -->|Error| W["Stop Current Workflow"]
```

## 3. Execution orchestration

The central orchestrating skill:

- Evaluates the current development stage.
- Determines the next applicable down-action skill.
- Follows predefined workflow sequences.
- Passes execution context between skills.
- Interprets skill outputs and coordinates subsequent actions.

Individual down-action skills execute only their designated task-specific actions. The orchestrator owns workflow progression.

## 4. Down-action skill responsibilities

Each down-action skill:

- Has a defined task-specific responsibility.
- Is restricted to its designated action set.
- Receives context from the preceding workflow stage.
- Produces outputs and execution results.
- Returns a structured JSON handoff payload.

Skills are the primary execution units. They could potentially be hosted within dedicated agents without changing the fundamental orchestration contract.

## 5. Inter-skill contract

The JSON handoff carries:

- Run and execution state.
- Timestamps.
- Results.
- Success or error information.
- Output artifact paths.

The payload provides an explicit interface between workflow stages and references artifacts through file paths.

## 6. State and artifacts

State is maintained across:

- Current execution context.
- Repository files and artifacts.
- Azure DevOps work-item state.

Repository-based skill definitions are version-controlled. Git history tracks changes to the instructions governing future execution.

## 7. Continuous-improvement architecture

The feedback skill operates independently on a weekly schedule.

It:

1. Scans relevant execution sessions and pull requests.
2. Analyzes reviewer comments and modifications to agent-generated code.
3. Identifies opportunities to improve skill behavior.
4. Directly modifies repository-based skill files.
5. Creates pull requests containing the proposed changes.
6. Uses skill-led PR review.
7. Requires human approval before integration.

This creates a feedback loop in which engineering outcomes influence the instructions used in subsequent executions.

## 8. Failure and approval boundaries

**Execution failure:** A reported down-action skill error terminates the current workflow. Subsequent skills are not invoked.

**Skill evolution:** The feedback skill can modify skill files and create improvement PRs, but human approval remains necessary before integration.

Retry, recovery, automated rollback, and restart behavior are not assumed to be implemented.

## 9. Design principle

The architecture favors controlled composition over unrestricted agent autonomy.

Specialized skills provide bounded capabilities, a central orchestrator controls execution progression, and a separate feedback skill evolves the system based on observed engineering outcomes.

Human approval protects the integration boundary while allowing the improvement process itself to operate autonomously.
