# AI Engineering Portfolio

**Vishal Singh**  
Senior Data & AI Platform Engineer | Agentic Systems | Evaluation & Reliability

I build enterprise data and AI platforms, focusing on agent workflows, evaluation systems, operational reliability, and large-scale telemetry engineering.

This portfolio presents selected professional engineering work alongside independent, public demonstrations. Professional case studies are sanitized and contain no proprietary source code, customer data, or confidential implementation details.

## Engineering Focus

- **Agentic systems:** Agent orchestration, tool integration, workflow automation, state management, and human approval boundaries.
- **AI evaluation:** Evaluation datasets, precision, recall, F1, groundedness, regression testing, and production-readiness assessment.
- **Production reliability:** Failure handling, observability, feedback loops, guardrails, and operational controls.
- **Enterprise data platforms:** Distributed processing, telemetry analytics, data quality, governance, and performance optimization.
- **Human-in-the-loop systems:** Expert authoring, validation, review, and controlled engineering workflows.

## Selected Professional Work

### 1. Autonomous Agent Fleet

Built an agent-driven engineering workflow using the Copilot App harness and repository automation.

The system identifies candidate backlog actions, selects and sequences existing engineering skills, and moves workflows from manual invocation toward automated execution.

**Engineering focus**
- Agent orchestration and task sequencing
- Skill selection and tool integration
- Workflow state and execution boundaries
- Failure handling and observability
- Approval and escalation design

*Approval and escalation controls are ongoing design considerations, not claims of completed functionality.*

### 2. Agent Evaluation & Production Readiness

Built an evaluation approach spanning **200+ test cases** across Azure AI Foundry and Copilot Studio.

Evaluation covered task-appropriate measures including precision, recall, F1, and groundedness, supported by golden-dataset reviews and feedback workflows.

**Engineering focus**
- Test-case and evaluation-dataset design
- Quality measurement and failure analysis
- Regression and readiness assessment
- Groundedness and responsible AI considerations

### 3. Human-in-the-Loop AI Engineering Platform

Built a centralized web platform that enables subject-matter experts to author, preview, validate, and submit AI-assisted engineering artifacts through review workflows.

The platform exposes engineering capabilities through APIs, separating the user experience from the underlying execution environment.

**Engineering focus**
- API and backend integration
- Authoring and live preview
- Validation and review workflows
- Expert feedback and controlled submission

### 4. Enterprise Telemetry Insights Platform

Built and evolved Microsoft Dynamics 365 Telemetry Insights into a generally available product supporting **660K+ customer environments** and approximately **32M recommendations per day**.

Selected outcomes:
- **3x query-admission capacity** on the same infrastructure and SKU
- Approximately **$1M annual Azure compute savings**
- Automated data-quality monitoring
- Modular, configuration-driven orchestration across Azure Data Explorer clusters

**Engineering focus**
- Distributed telemetry processing
- Azure Data Explorer workload management
- Cross-cluster query optimization
- Scalable orchestration and data quality

## Independent Demonstration

### Construction Estimation Agent

**Status: Planned**

An independent project exploring document understanding and agent-assisted pre-construction estimation.

The proposed architecture separates probabilistic interpretation from deterministic computation:

1. Extract candidate geometry, labels, and measurements from sample plans.
2. Convert extracted information into a typed, reviewable representation.
3. Calculate quantities using deterministic code and explicit assumptions.
4. Flag uncertain or inconsistent inputs for human review.
5. Produce an auditable estimate with traceable calculations.

The language model will not be treated as the source of truth for dimensions or arithmetic.

This project will be developed and evaluated independently. No production capability or accuracy claim is implied.

## Technology

**AI and agent engineering:** Azure AI Foundry, Azure OpenAI, Copilot Studio, GitHub Copilot, agent workflows, evaluation, and human-in-the-loop controls.

**Data and platform engineering:** Azure Data Explorer (Kusto), Azure Data Factory, Microsoft Fabric, Synapse, Azure SQL, ADLS, OneLake, Spark/PySpark, Delta Lake, and Power BI.

## Repository Structure

| Directory | Purpose |
|---|---|
| `case-studies/` | Sanitized professional engineering case studies |
| `engineering/` | Architecture, evaluation, reliability, and security design notes |
| `demos/` | Independent, runnable portfolio implementations |
| `assets/` | Architecture diagrams and supporting visuals |

## Evidence & Confidentiality

Professional case studies describe engineering work performed in prior roles and are intentionally sanitized.

Their reported outcomes are professional results, not benchmarks of independent demonstrations in this repository. Public demonstrations will include setup instructions, tests, limitations, and evaluation evidence.

## Contact

- GitHub: [@vishturf](https://github.com/vishturf)
