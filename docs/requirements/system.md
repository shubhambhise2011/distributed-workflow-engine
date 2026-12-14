# System Overview — Distributed Workflow Engine

**Document status:** Early system sketch for review  
**Version:** 0.1  
**Date:** 14 December 2026  
**Purpose:** Establish the system's purpose, users, responsibilities, and initial boundary before detailed use cases and architecture design.

## 1. What is the system?

The **Distributed Workflow Engine** is a developer-focused .NET capability that helps an application define and execute multi-step workflows without requiring each application to build its own orchestration machinery.

In the initial release, developers define workflows in C# code. A workflow consists of identifiable tasks and the dependency relationships between them. The engine validates the definition, coordinates task execution according to those dependencies, and makes execution outcomes available for inspection.

A host .NET application integrates the engine and starts a known workflow through code. The business operation performed by each task is implemented by a task handler supplied by the application or its reusable libraries.

The initial product is code-first. It is not a business-user workflow designer and does not allow external clients to create, add, or modify workflow definitions through a public API.

## 2. The problem the system addresses

Applications often implement multi-step processes by combining application services, direct method calls, conditional logic, retry loops, and custom status handling. As workflows grow, this can make process behavior difficult to understand and change. Different applications may solve the same orchestration problems in different ways.

The engine aims to reduce that duplicated effort by providing a reusable place for workflow definition validation, dependency coordination, task invocation, execution-state tracking, and diagnostics.

## 3. What the system does

At this early stage, the system is expected to provide these broad capabilities:

1. **Accept code-defined workflow definitions:** make C# workflow definitions available to the engine through its .NET integration contract.
2. **Validate workflow structure:** identify invalid task references, duplicate identities, circular dependencies, and other definition problems.
3. **Coordinate execution:** determine when tasks are eligible to run based on their declared dependencies.
4. **Invoke task handlers:** call the application-provided operation for an eligible task and capture its outcome.
5. **Track execution state:** maintain workflow-level and task-level outcomes for a particular execution.
6. **Expose execution diagnostics:** provide enough information for the host application and operations user to understand the result and investigate failures.

These are conceptual responsibilities. This document does not yet prescribe classes, packages, databases, queues, deployment topology, or final component boundaries.

## 4. Rough system context and boundary

The following sketch is a first-pass view of the system. It is intentionally high level and will change as user stories, use cases, functional requirements, non-functional requirements, and architecture decisions mature.

```mermaid
flowchart LR
    subgraph PEOPLE["Human users"]
        WA["Workflow Author"]
        THD["Task Handler Developer"]
        HAI["Host Application Integrator"]
        WOE["Workflow Operations Engineer"]
    end

    subgraph HOST["Outside the engine boundary — host application"]
        WF["C# workflow definitions"]
        HANDLERS["Application-owned task handler implementations"]
        APP[".NET host application"]
    end

    subgraph ENGINE["Distributed Workflow Engine — initial system boundary"]
        CONTRACT[".NET integration and registration contract"]
        VALIDATE["Workflow definition validation"]
        COORD["Workflow execution and dependency coordination"]
        INVOKE["Task handler invocation and result handling"]
        STATE["Workflow and task execution state"]
        DIAG["Execution inspection and diagnostics"]
    end

    EXT["External business services and data sources"]
    STORE["Execution persistence provider — decision pending"]

    WA -->|"Authors and maintains"| WF
    THD -->|"Implements and tests"| HANDLERS
    HAI -->|"Integrates and configures"| APP
    WF --> APP
    HANDLERS --> APP

    APP <-->|".NET integration: register definitions, configure, start execution"| CONTRACT
    CONTRACT --> VALIDATE
    VALIDATE --> COORD
    COORD --> INVOKE
    INVOKE --> STATE
    STATE --> DIAG

    INVOKE -->|"Calls application-provided handler"| HANDLERS
    HANDLERS -->|"May call"| EXT
    APP -->|"Hosts / invokes"| CONTRACT
    WOE <-->|"Inspects execution outcome (mechanism TBD)"| DIAG

    STORE -.->|"Optional persistence integration to be decided"| STATE
```

**How to read this diagram**

- The large engine boundary contains the responsibilities the reusable workflow engine is intended to provide.
- The host application and its C# workflow definitions are outside the engine boundary. The host makes the definitions available through the .NET integration contract.
- Task handler implementations are application-owned code. The engine invokes them, but they perform the business operation.
- External services and data sources are called by task handlers when needed; they are not automatically part of the engine.
- The operations user inspects execution information. The exact mechanism for doing so remains an open design decision.
- A persistence provider is shown as a dotted, undecided dependency. This sketch does not yet promise a particular database or durability guarantee.

## 5. What is inside the system boundary?

| Inside the engine | Why it belongs inside |
|---|---|
| .NET integration and registration contract | Provides the supported way for a host to make definitions and handlers available and request execution |
| Workflow definition validation | Ensures the engine does not execute structurally invalid workflows |
| Workflow execution coordination | Applies task dependency rules and coordinates the workflow lifecycle |
| Task handler invocation | Invokes the application-provided operation at the correct point in execution |
| Execution-state tracking | Associates workflow and task outcomes with a specific execution |
| Execution inspection and diagnostics | Makes execution outcomes understandable to users and the host application |

These are responsibility areas, not final project names or guaranteed one-to-one software components.

## 6. What is outside the system boundary?

| Outside the engine | Responsibility |
|---|---|
| .NET host application | Owns application startup, business entry points, and when a workflow is requested |
| C# workflow definition source | Authored and maintained by the Workflow Author; provided to the engine through the integration contract |
| Task handler implementations | Authored and maintained by the Task Handler Developer; perform application-specific operations |
| External services and data sources | Provide business capabilities or data that task handlers may need |
| Deployment and runtime infrastructure | Hosts the application and engine; exact topology is not decided here |
| Business-user process design | The engine executes a process modelled by developers; it does not define business policy itself |

A database or persistence service may be used by the engine, but the specific provider and its boundary are not decided yet. It should not be treated as a confirmed implementation choice at this stage.

## 7. What the initial system does not do

The following are explicitly outside the initial release:

- Provide a visual drag-and-drop workflow designer.
- Allow clients or business users to create, add, or modify workflow definitions through a public API.
- Replace the host application's business logic or own the business operation of every task.
- Require microservices or independently deployed engine services.
- Require a distributed worker cluster or Kubernetes.
- Require a message broker such as RabbitMQ or Kafka.
- Promise parallel execution of independent tasks.
- Promise automatic retries, resume, cancellation, or recovery after a process restart.
- Provide advanced scheduling or event-triggering facilities.
- Provide AI-agent orchestration.

These are not necessarily permanent exclusions. They may be considered later if user needs and measurable requirements justify them.

## 8. Main interactions at a glance

| User | Interaction with the system | Desired outcome |
|---|---|---|
| Workflow Author | Supplies a C# workflow definition with tasks and dependencies | A clear, validated process definition |
| Task Handler Developer | Supplies implementations through the supported task-handler contract | Reusable task behavior separated from orchestration |
| Host Application Integrator | Configures the engine and starts a known workflow from .NET code | Less custom orchestration infrastructure |
| Workflow Operations Engineer | Inspects workflow and task execution outcomes | Faster diagnosis and less manual log correlation |

## 9. Assumptions and open questions

This sketch intentionally leaves several decisions open:

1. **Workflow registration:** Are definitions registered during host startup, loaded on demand, or both?
2. **Definition lifetime:** Are definitions immutable after registration for the lifetime of the host, or can code replace them safely?
3. **Execution model:** Is the initial execution strictly sequential, including when multiple tasks are simultaneously eligible?
4. **Failure policy:** Does one failed task stop the entire workflow, or may independent branches continue?
5. **State retention:** Which execution details must be kept, for how long, and where?
6. **Restart behavior:** Must active executions survive a host process restart in the first release?
7. **Operations access:** Will execution inspection be a .NET API, structured logs, a host-provided interface, or a later operations tool?
8. **Task-handler lifecycle:** How are handler instances created, scoped, and disposed?
9. **External side effects:** What guarantees can the engine make when a task changes an external system and then fails?

These questions should be explored through use cases and functional/non-functional requirements before making architecture decisions.

## 10. How this system sketch will evolve

This is an intentionally rough system-level model, not the final architecture diagram.

- During use-case work, we will refine user-to-system interactions and exception paths.
- After functional requirements are derived, we will refine the engine's responsibilities and external interfaces.
- After non-functional requirements are understood, we will assess operational needs such as reliability, performance, security, and recovery.
- During architecture design, we will refine the internal blocks, logical components, deployment choices, and integration boundaries.
- Architecture Decision Records will explain important choices and their trade-offs.

The diagrams and boundaries should be updated when evidence from requirements changes them, rather than treated as fixed prematurely.
