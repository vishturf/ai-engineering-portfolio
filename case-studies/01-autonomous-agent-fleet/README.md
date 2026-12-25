# Autonomous Agent Fleet: Orchestrated Engineering Workflows

## 1. Overview

An agent-driven engineering automation system that discovers work in Azure DevOps, evaluates candidate work items, and coordinates specialized AI skills to execute engineering tasks and produce reviewable artifacts.

The system uses a central orchestrating skill to control workflow progression. Specialized down-action skills perform bounded, task-specific operations and exchange structured JSON payloads.

The design combines LLM-based decision-making with centrally controlled execution sequences and explicit skill boundaries.

## 2. Problem

Engineering tasks often require multiple dependent activities, specialized capabilities, and verification steps.

A single general-purpose agent performing every action creates challenges around:
- Separation of responsibilities.
- Predictability of execution.
- Context transfer between activities.
- Traceability of generated artifacts.
- Verification of intermediate results.
- Failure containment.

The architecture addresses these concerns through centralized orchestration and specialized execution skills.

## 3. Architecture

### High-level workflow

1. A scheduled execution initiates the workflow multiple times per day.
2. The system retrieves relevant work-item context from Azure DevOps.
3. An LLM evaluates the available backlog items.
4. The central orchestrating skill determines the applicable workflow and next action.
5. A task-specific down-action skill is invoked.
6. The skill executes its restricted set of actions and produces output artifacts.
7. A structured JSON payload is handed to the next skill.
8. The orchestrator continues through its predefined sequence.
9. The workflow updates the pull request with detailed verification results and execution outcomes.

### Architecture principles

**Centralized orchestration**

The main orchestrator owns the predefined skill sequences and determines which down-action skill should execute next, considering the available context and development stage.

**Bounded skill execution**

Each down-action skill is restricted to a defined set of task-specific actions. Skills do not independently take ownership of the entire engineering workflow.

**Explicit contracts**

Skills exchange information through JSON payloads rather than relying exclusively on implicit conversational context.

**Artifact-oriented execution**

Skills produce engineering artifacts that can be referenced by subsequent skills and reviewed through pull requests.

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

This separation distinguishes workflow-level decisions from task-level execution.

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

The receiving skill uses the supplied information as context for its own execution.

This creates explicit handoff boundaries and improves traceability across a multi-stage workflow.

## 7. State management

Workflow state is maintained across three layers:

1. **Execution context:** State available within the current run.
2. **Repository files:** Persisted execution information and generated artifacts.
3. **Azure DevOps:** Work-item state and workflow visibility.

These layers provide multiple sources of execution context and traceability.

Restart and resume behavior has not yet been established as a guaranteed capability.

## 8. Failure handling

The current failure policy is fail-fast.

When a down-action skill reports an error:
- The workflow stops.
- Subsequent skills are not invoked.
- Execution failure information is reported.

This prevents downstream operations from continuing on potentially incomplete or invalid intermediate results.

Automatic retries and recovery behavior are not claimed as implemented capabilities.

## 9. Pull requests and verification

The workflow produces engineering artifacts and updates the associated pull request.

The resulting PR includes:
- Detailed verification information.
- Execution results.
- References to generated or modified output artifacts.

The PR provides a reviewable record of the automated engineering work.

## 10. Engineering considerations

The architecture establishes several important reliability boundaries.

Further engineering considerations include:

- Preventing duplicate execution during overlapping scheduled runs.
- Defining retry and recovery policies.
- Validating JSON payload contracts between skills.
- Handling missing or invalid artifact references.
- Ensuring verification results are tied to the correct source revision.
- Controlling permissions for individual skills.
- Establishing restart and resume semantics.
- Maintaining observability across the complete workflow.

These are design considerations and should not be interpreted as implemented capabilities without supporting evidence.

## 11. Technology and execution environment

- Azure DevOps
- GitHub repositories and pull requests
- GitHub Copilot App harness
- Specialized AI engineering skills
- LLM-based orchestration
- JSON-based inter-skill communication
- Repository-based artifact management

## 12. Summary

The system demonstrates a structured approach to agentic engineering automation.

Rather than relying on an unrestricted general-purpose agent, it combines centralized workflow control, task-restricted skills, explicit JSON handoffs, persisted execution context, and reviewable engineering artifacts.

The result is a multi-stage agent workflow designed around separation of responsibilities, traceability, and failure containment.
