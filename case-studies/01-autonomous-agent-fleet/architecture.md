# Architecture: Orchestrated, Evaluated and Self-Improving AI Skills

## 1. Architectural model

The system combines three complementary capabilities:

1. **Engineering execution:** A central orchestrating skill coordinates specialized, task-restricted skills to execute engineering work.
2. **Continuous improvement:** A weekly feedback skill analyzes execution sessions, pull requests, reviewer comments, and changes to agent-generated code. It modifies existing skill instructions.
3. **Skill lifecycle engineering:** A dedicated skill creates new skills and supports major skill updates through an evaluated and version-controlled process.

The architecture combines bounded execution, centralized orchestration, structured communication, feedback-driven improvement, skill evaluation, and human-controlled integration.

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
        P --> Q["Modify Existing Skill Instructions"]
        Q --> R["Improvement Pull Request"]
        R --> S["Skill-Led PR Review"]
    end

    subgraph LIFECYCLE["Skill Creation and Major Update Lifecycle"]
        T["Skill Creation / Major Update Skill"]
        T --> U["Create or Update Skill Definition"]
        U --> V["Run Skill Evaluations"]
        V --> W["Evaluated, Version-Controlled Skill"]
        W --> X["Pull Request Review"]
    end

    L --> O
    S --> X
    X --> Y["Human Approval"]
    Y --> Z["Merge and Git Version History"]
    Z --> AA["Approved Skill Definitions"]
    AA --> F

    G -->|Error| AB["Stop Current Workflow"]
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
4. Directly modifies existing repository-based skill files.
5. Creates pull requests containing the proposed changes.
6. Uses skill-led PR review.
7. Requires human approval before integration.

This creates a recurring feedback loop in which actual engineering outcomes influence the instructions used in subsequent executions.

## 8. Skill creation and evaluation lifecycle

A dedicated skill is used to create new skills and support major skill updates in a controlled, evaluated, version-managed manner.

For new skills and major skill updates:

1. The skill creation process produces or updates the skill definition.
2. Evaluations are run to verify that the skill works as intended.
3. The evaluated skill definition is maintained under repository version control.
4. The proposed changes proceed through the pull-request workflow.
5. Skill-led review takes place.
6. Human approval is required before integration.

Evaluation is therefore a gate before human PR approval, rather than an assumption that a skill is ready simply because its instructions were generated.

The feedback skill and skill creation/evaluation skill have complementary responsibilities: one learns from operational evidence and improves existing skills; the other supports controlled creation and major revision with evaluation.

## 9. Failure and approval boundaries

**Execution failure:** A reported down-action skill error terminates the current workflow. Subsequent skills are not invoked.

**Skill evolution:** The feedback skill can modify existing skill files and create improvement PRs.

**Skill quality:** New skills and major skill updates undergo evaluations before human PR approval.

**Integration:** Human approval remains the final boundary before proposed skill changes are integrated.

Retry, recovery, automated rollback, and restart behavior are not assumed to be implemented.

## 10. Design principle

The architecture favors controlled composition over unrestricted agent autonomy.

Specialized skills provide bounded capabilities, a central orchestrator controls execution progression, a feedback skill learns from engineering outcomes, and a dedicated skill creation/evaluation process supports controlled skill evolution.

Together, these capabilities establish an agentic engineering system with automated execution, feedback-driven improvement, evaluated skill development, and human-controlled integration.
