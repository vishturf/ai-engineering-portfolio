# Autonomous Agent Fleet: Orchestrated and Self-Improving Engineering Workflows

## 1. Overview

An agent-driven engineering automation system that discovers work in Azure DevOps, evaluates candidate work items, and coordinates specialized AI skills to execute engineering tasks and produce reviewable artifacts.

The system combines two connected loops:

1. **Engineering execution:** A central orchestrator coordinates task-specific skills through structured handoffs to complete engineering work.
2. **Continuous improvement:** A weekly feedback skill analyzes execution sessions and pull requests, learns from review feedback and code changes, and autonomously updates skill instructions through pull requests.

The result is a controlled, self-improving skill system. Human approval remains the final boundary before skill changes are integrated.

## 2. Problem

Engineering tasks often require multiple dependent activities, specialized capabilities, and verification steps.

A single general-purpose agent performing every action creates challenges around:

- Separation of responsibilities.
- Predictability of execution.
- Context transfer between activities.
- Traceability of generated artifacts.
- Verification of intermediate results.
- Failure containment.
- Incorporating engineering feedback into future executions.

The architecture addresses these concerns through centralized orchestration, specialized execution skills, explicit communication contracts, and a feedback-driven improvement mechanism.

## 3. Architecture

### Engineering execution loop

1. A scheduled execution initiates the workflow multiple times per day.
2. The system retrieves relevant work-item context from Azure DevOps.
3. An LLM evaluates the available backlog items.
4. The central orchestrating skill determines the applicable workflow and next action.
5. A task-specific down-action skill is invoked.
6. The skill executes its restricted set of actions and produces output artifacts.
7. A structured JSON payload is handed to the next skill.
8. The orchestrator continues through its predefined sequence.
9. Engineering artifacts and detailed verification results are reflected in the associated pull request.
10. Skill-led PR review takes place, with human approval required before integration.

### Weekly continuous-improvement loop

1. A separate feedback skill runs once per week.
2. It scans relevant execution sessions and pull requests.
3. It examines review comments and changes made to agent-generated code.
4. It analyzes these differences to identify opportunities to improve future skill behavior.
5. It autonomously modifies the relevant repository-based skill files.
6. It creates pull requests containing the proposed skill improvements.
7. PR review is also skill-led.
8. A human approves the changes before they are integrated.
9. Approved changes become part of the version-controlled skill repository and inform subsequent executions.

These loops are connected: the execution loop produces work and review evidence; the feedback loop uses that evidence to improve the skills used in future execution.

## 4. Azure DevOps integration

The system retrieves work-item context including:

- Title
- Description
- Acceptance criteria
- Discussion and history
- Priority
- Workflow state
- Related work items and links
- Repository context

The LLM evaluates this information to identify candidate work and inform workflow execution.

## 5. Orchestration and skill execution

The central orchestrating skill acts as the workflow controller.

It:

- Interprets the current work-item context.
- Considers the current development stage.
- Selects the next appropriate down-action skill.
- Follows the centrally defined execution sequence.
- Receives the completed skill's output.
- Coordinates the subsequent handoff.

Down-action skills have narrowly scoped responsibilities and execute only their assigned category of operations.

This separation distinguishes workflow-level decisions from task-level execution. The architecture is skill-based orchestration; it does not assume that every skill is independently hosted as a separate agent.

## 6. Inter-skill communication

### JSON handoff contract

Each skill produces a JSON payload containing execution and artifact information.

Confirmed payload information includes:

| Information | Purpose |
|---|---|
| Execution state | Represents the skill's run state |
| Run information | Identifies execution context |
| Timestamps | Provides execution timing |
| Results | Communicates the outcome |
| Success/error information | Reports execution status and failures |
| Output file paths | References generated or updated artifacts |

The payload acts as a handshake between skills.

The receiving skill uses the supplied information as context for its own execution. Artifact references are passed through file paths rather than assuming that entire artifacts are embedded in the payload.

## 7. State management

Workflow state is maintained across three layers:

1. **Execution context:** State available within the current run.
2. **Repository files:** Persisted execution information, skill definitions, and generated artifacts.
3. **Azure DevOps:** Work-item state and workflow visibility.

Repository-based skill files are version-controlled. Git history provides traceability of changes to the instructions that govern future executions.

Restart and resume behavior has not yet been established as a guaranteed capability.

## 8. Failure handling

The current execution failure policy is fail-fast.

When a down-action skill reports an error:

- The workflow stops.
- Subsequent skills are not invoked.
- Execution failure information is reported.

This prevents downstream operations from continuing on potentially incomplete or invalid intermediate results.

Automatic retries and recovery behavior are not claimed as implemented capabilities.

## 9. Pull requests and verification

The engineering workflow produces artifacts and updates the associated pull request.

The resulting PR includes:

- Detailed verification information.
- Execution results.
- References to generated or modified output artifacts.

PR review is skill-led, with human approval required before integration.

This creates a reviewable record of automated engineering work while preserving a human-controlled integration boundary.

## 10. Continuous improvement through feedback

The weekly feedback skill creates a second automation loop focused on improving the system itself.

Rather than producing only recommendations or a feedback report, it makes changes directly to the repository-based skill files.

Its input includes evidence from execution sessions and pull requests, particularly:

- Review comments.
- Changes made on top of agent-generated code.
- Differences between generated output and the resulting reviewed implementation.

It uses this evidence to modify the instructions that guide future skill executions.

The improvement workflow is itself delivered through pull requests. Skill-led review evaluates the proposed changes, while a human retains approval authority before integration.

This design provides:

- A recurring mechanism for learning from engineering feedback.
- Direct updates to the skills rather than a separate advisory report.
- Version history for skill changes through Git.
- Reviewable changes before they affect subsequent executions.
- A human-controlled integration boundary.

**Important distinction:** Version history establishes traceability, but does not by itself prove that a change improved execution quality. Regression evaluation and measurable improvement criteria are separate reliability concerns.

## 11. Engineering considerations

The architecture establishes several reliability boundaries.

Further engineering considerations include:

- Preventing duplicate execution during overlapping scheduled runs.
- Defining retry and recovery policies.
- Validating JSON payload contracts between skills.
- Handling missing or invalid artifact references.
- Ensuring verification results are tied to the correct source revision.
- Controlling permissions for individual skills.
- Establishing restart and resume semantics.
- Maintaining observability across the complete workflow.
- Evaluating whether feedback-driven skill changes improve subsequent execution.
- Preventing regressions introduced by automatically modified skill instructions.

These are design considerations and should not be interpreted as implemented capabilities without supporting evidence.

## 12. Technology and execution environment

- Azure DevOps
- GitHub repositories and pull requests
- GitHub Copilot App harness
- Specialized AI engineering skills
- LLM-based orchestration
- JSON-based inter-skill communication
- Repository-based skill and artifact management
- Git version history

## 13. Summary

The system demonstrates two connected forms of agentic engineering automation.

The execution loop uses centralized orchestration, task-restricted skills, explicit JSON handoffs, and reviewable engineering artifacts to carry out work.

The continuous-improvement loop analyzes execution sessions and PR feedback, modifies skill instructions, and submits those changes through skill-reviewed pull requests with human approval.

Together, these mechanisms form a controlled, feedback-driven skill system: it does not just automate engineering tasks; it uses evidence from its own engineering work to evolve the instructions governing future execution.
