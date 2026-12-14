# Actors and User Stories — Distributed Workflow Engine

**Document status:** Draft for product review  
**Version:** 0.3  
**Updated:** 14 December 2026  
**Product direction:** Code-first workflow authoring in C# for the initial release

## Contents

- [1. Purpose](#1-purpose)
- [2. Product and release context](#2-product-and-release-context)
- [3. Actor overview](#3-actor-overview)
- [4. ACT-01 — Workflow Author](#4-act-01-workflow-author)
- [5. ACT-02 — Task Handler Developer](#5-act-02-task-handler-developer)
- [6. ACT-03 — Host Application Integrator](#6-act-03-host-application-integrator)
- [7. ACT-04 — Workflow Operations Engineer](#7-act-04-workflow-operations-engineer)
- [8. User stories](#8-user-stories)
  - [Epic A — Author and maintain workflow definitions](#epic-a-author-and-maintain-workflow-definitions)
    - [US-001 — Define a workflow in C# code](#us-001-define-a-workflow-in-c-code)
    - [US-002 — Organize a workflow into identifiable tasks](#us-002-organize-a-workflow-into-identifiable-tasks)
    - [US-003 — Declare task dependencies](#us-003-declare-task-dependencies)
    - [US-004 — Configure task inputs](#us-004-configure-task-inputs)
    - [US-005 — Connect task outputs to later tasks](#us-005-connect-task-outputs-to-later-tasks)
    - [US-006 — Get useful feedback about an invalid definition](#us-006-get-useful-feedback-about-an-invalid-definition)
  - [Epic B — Implement reusable task behavior](#epic-b-implement-reusable-task-behavior)
    - [US-007 — Implement a task handler through a clear contract](#us-007-implement-a-task-handler-through-a-clear-contract)
    - [US-008 — Make a task handler available to workflows](#us-008-make-a-task-handler-available-to-workflows)
    - [US-009 — Reuse a handler across workflow definitions](#us-009-reuse-a-handler-across-workflow-definitions)
    - [US-010 — Test task behavior independently](#us-010-test-task-behavior-independently)
  - [Epic C — Integrate and invoke the engine](#epic-c-integrate-and-invoke-the-engine)
    - [US-011 — Integrate the engine into a .NET application](#us-011-integrate-the-engine-into-a-net-application)
    - [US-012 — Start a known workflow from application code](#us-012-start-a-known-workflow-from-application-code)
    - [US-013 — Receive a reference to a workflow execution](#us-013-receive-a-reference-to-a-workflow-execution)
    - [US-014 — Pass the required context to a workflow](#us-014-pass-the-required-context-to-a-workflow)
  - [Epic D — Execute and understand workflow outcomes](#epic-d-execute-and-understand-workflow-outcomes)
    - [US-015 — Execute tasks according to their dependencies](#us-015-execute-tasks-according-to-their-dependencies)
    - [US-016 — Inspect the overall execution state](#us-016-inspect-the-overall-execution-state)
    - [US-017 — Identify the state of each task](#us-017-identify-the-state-of-each-task)
    - [US-018 — Understand why an execution failed](#us-018-understand-why-an-execution-failed)
    - [US-019 — Correlate workflow diagnostics](#us-019-correlate-workflow-diagnostics)
- [9. Future user capabilities — not part of the initial release](#9-future-user-capabilities-not-part-of-the-initial-release)
  - [FUT-001 — Client Application Developer: manage workflow definitions through an API/plugin](#fut-001-client-application-developer-manage-workflow-definitions-through-an-apiplugin)
  - [FUT-002 — Workflow Author: configure retry behavior](#fut-002-workflow-author-configure-retry-behavior)
  - [FUT-003 — Workflow Operations Engineer: retry or resume an execution](#fut-003-workflow-operations-engineer-retry-or-resume-an-execution)
  - [FUT-004 — Workflow Operations Engineer: cancel an execution](#fut-004-workflow-operations-engineer-cancel-an-execution)
  - [FUT-005 — Workflow Operations Engineer: recover after a host restart](#fut-005-workflow-operations-engineer-recover-after-a-host-restart)
  - [FUT-006 — Workflow Author: run independent tasks concurrently](#fut-006-workflow-author-run-independent-tasks-concurrently)
  - [FUT-007 — Workflow Author: trigger workflows on schedules or events](#fut-007-workflow-author-trigger-workflows-on-schedules-or-events)
  - [FUT-008 — Workflow Author: use a visual workflow designer](#fut-008-workflow-author-use-a-visual-workflow-designer)
- [10. Actor-to-story coverage](#10-actor-to-story-coverage)
- [11. Questions to resolve in use-case and requirements work](#11-questions-to-resolve-in-use-case-and-requirements-work)
- [12. How this document will be used](#12-how-this-document-will-be-used)
- [13. Image credits and usage note](#13-image-credits-and-usage-note)

## 1. Purpose

This document identifies the people who use the initial version of the Distributed Workflow Engine and describes the outcomes they want from it. It then translates their distinct responsibilities and pain points into user stories.

The actors below are **users of the product**, not systems, technical components, databases, or infrastructure dependencies. Each actor has a distinct responsibility. One person may perform more than one role in a small team, but the responsibilities remain separate in the product model.

The initial product must reduce duplicated orchestration work, make workflow behavior easier to understand and maintain, simplify integration, and reduce the effort required to diagnose execution problems.

## 2. Product and release context

The initial release is developer-focused and code-first:

- Developers author workflow definitions in C#.
- Developers implement task handlers that perform the individual operations.
- A .NET application integrates and invokes the engine through code.
- An operational user needs a clear way to inspect workflow and task execution outcomes; the exact inspection surface remains to be designed.
- There is no client-facing API or visual designer for creating, adding, or modifying workflow definitions in the initial release.

**Important distinction:** The initial .NET integration contract is for a host application to use the engine. It is not an API that allows external clients or business users to manage workflow definitions.

## 3. Actor overview

| Actor | Unique responsibility | Main pain point | Benefit expected from the engine |
|---|---|---|---|
| Workflow Author | Models a business process as a C# workflow definition and declares task relationships | Orchestration logic is scattered, repetitive, and difficult to change safely | Defines and understands a process in one structured place |
| Task Handler Developer | Implements the reusable operation performed by an individual task | Business logic becomes coupled to workflow sequencing and is duplicated across processes | Implements an operation once and makes it reusable through a clear contract |
| Host Application Integrator | Connects the engine to a .NET application and starts defined workflows | Every application builds and maintains its own orchestration plumbing | Integrates a consistent orchestration capability with less custom infrastructure |
| Workflow Operations Engineer | Inspects executions and diagnoses failed or unexpected workflow behavior | Must correlate scattered logs and manually reconstruct what happened | Finds the affected task and useful failure context more quickly |

These roles are intentionally not split by job title, seniority, or team structure. They are separated by the different jobs they need the product to help them complete.

---

## 4. ACT-01 — Workflow Author

![Illustrative Workflow Author persona — software engineer working at a computer](https://images.unsplash.com/photo-1580894894513-541e068a3e2b?auto=format&fit=crop&fm=jpg&ixid=NHwxMjA3fDA%3D&ixlib=rb-4.1.0&q=60&w=1200)

<sub>Illustrative stock photo, not a depiction of a real customer. Photo by <a href="https://unsplash.com/@thisisengineering?utm_source=distributed_workflow_engine&utm_medium=referral">ThisisEngineering</a> on <a href="https://unsplash.com/photos/person-using-macbook-pro-on-white-table-uyfohHiTxho">Unsplash</a>. Used under the <a href="https://unsplash.com/license">Unsplash License</a>.</sub>

**Profile and background**

A software developer, usually working with C# and .NET, who understands the business process that needs to be automated. The Workflow Author is responsible for deciding which steps make up a process, how those steps depend on one another, and what information must flow between them.

**What this actor does**
- Understands a process that currently requires several coordinated operations.
- Breaks the process into distinct tasks.
- Defines a workflow in C# and identifies the task handlers it needs.
- Declares task dependencies and relevant task configuration.
- Reviews and updates the workflow as process rules change.
- Resolves definition and validation issues.

**Current pain points**
- Orchestration logic is often written directly into application services or long methods.
- Task ordering and dependency rules can be implicit and difficult to review.
- Small process changes can require edits across multiple parts of an application.
- Developers may repeatedly write glue code for sequencing, status handling, and failure propagation.

**What success looks like**
- The process is represented in one understandable workflow definition.
- Dependencies are explicit rather than hidden in nested calls or conditionals.
- Invalid definitions are caught with useful feedback.
- The author spends more time expressing the process and less time writing orchestration plumbing.

**Work journey — intended product experience**

```mermaid
flowchart TD
    A[Understand the business process] --> B[Break process into tasks]
    B --> C[Author workflow in C#]
    C --> D[Declare dependencies and task configuration]
    D --> E[Engine validates definition]
    E -->|Valid| F[Commit and deploy workflow code]
    E -->|Invalid| G[Review validation feedback]
    G --> C
    F --> H[Workflow is available to the host application]
```

**Responsibility boundary**

The Workflow Author owns the process structure and its orchestration rules. They do not implement every business operation inside the workflow definition or manage the engine's internal execution algorithm.

## 5. ACT-02 — Task Handler Developer

![Illustrative Task Handler Developer persona — developer focused on code](https://images.unsplash.com/photo-1737574994780-e31827afaed7?auto=format&fit=crop&fm=jpg&ixid=NHwxMjA3fDA%3D&ixlib=rb-4.1.0&q=60&w=1200)

<sub>Illustrative stock photo, not a depiction of a real customer. Photo by <a href="https://unsplash.com/@litoondev?utm_source=distributed_workflow_engine&utm_medium=referral">litoon dev</a> on <a href="https://unsplash.com/photos/a-man-sitting-in-front-of-a-laptop-computer-GEEiLxzPdGE">Unsplash</a>. Used under the <a href="https://unsplash.com/license">Unsplash License</a>.</sub>

**Profile and background**

A software developer who specializes in implementing an individual operation that a workflow needs to perform. This person understands the operation's inputs, outputs, business rules, and interaction with external services. They may work on reusable task-handler libraries.

**What this actor does**
- Implements the code that performs one task's business or technical operation.
- Defines the inputs the operation requires and the result it returns.
- Handles expected outcomes and reports unexpected failures.
- Makes the implementation available to workflow definitions through the engine's task-handler contract.
- Tests the operation independently and maintains it when its dependencies or rules change.

**Current pain points**
- Business-operation code can become tightly coupled to orchestration and sequencing logic.
- Similar operations may be reimplemented in multiple workflows or applications.
- Error handling and result conventions can vary between teams.
- Testing an operation may require setting up an entire application workflow.

**What success looks like**
- The developer implements the operation without knowing or controlling the engine's scheduling internals.
- The same handler can be reused by multiple workflow definitions where appropriate.
- Inputs, results, and failures follow a clear contract.
- The operation can be tested without executing an entire production workflow.

**Work journey — intended product experience**

```mermaid
flowchart TD
    A[Understand the operation to perform] --> B[Implement handler against engine contract]
    B --> C[Define inputs, result, and failure behavior]
    C --> D[Write focused tests]
    D --> E[Register or expose handler to host application]
    E --> F[Workflow Author references handler]
    F --> G[Engine invokes handler during execution]
```

**Responsibility boundary**

The Task Handler Developer owns the operation performed by a task. They do not own the overall business-process sequence, dependency graph, or workflow-level execution lifecycle.

## 6. ACT-03 — Host Application Integrator

![Illustrative Host Application Integrator persona — developer working in a modern office](https://images.unsplash.com/photo-1742119971773-57e0131095b0?auto=format&fit=crop&fm=jpg&ixid=NHwxMjA3fDA%3D&ixlib=rb-4.1.0&q=60&w=1200)

<sub>Illustrative stock photo, not a depiction of a real customer. Photo by <a href="https://unsplash.com/">Sabbir Ahmed</a> on <a href="https://unsplash.com/photos/a-man-works-on-a-laptop-in-an-office-eJGDiWcssEk">Unsplash</a>. Used under the <a href="https://unsplash.com/license">Unsplash License</a>.</sub>

**Profile and background**

A .NET application or platform developer responsible for connecting the workflow engine to an existing application. This person focuses on application composition, startup, configuration, lifecycle, and invocation rather than defining the business sequence or implementing each task operation.

**What this actor does**
- Adds the engine to the .NET application's dependencies.
- Configures and initializes the engine as part of the application lifecycle.
- Makes workflow definitions and required task handlers available to the engine.
- Invokes a known workflow when the application's business logic requires it.
- Passes required workflow input and handles the returned execution reference or result.
- Coordinates configuration across development, test, and production environments.

**Current pain points**
- Teams build custom orchestration plumbing for each application.
- Integrating workflow code can create tight coupling between application code and execution internals.
- Startup, configuration, and handler registration can be inconsistent.
- The application needs a predictable way to start work and identify the resulting execution.

**What success looks like**
- The engine can be integrated through a clear .NET contract.
- The application can start a known workflow without implementing dependency management itself.
- The application receives a usable execution reference and understands how to handle the outcome.
- Integration requires less custom infrastructure and less duplicated glue code.

**Work journey — intended product experience**

```mermaid
flowchart TD
    A[Add engine dependency to .NET application] --> B[Configure engine and lifecycle]
    B --> C[Make definitions and handlers available]
    C --> D[Application requests a workflow execution]
    D --> E[Engine accepts or rejects the request]
    E -->|Accepted| F[Integrator receives execution reference]
    E -->|Rejected| G[Integrator receives actionable error]
    F --> H[Application correlates execution with its business request]
```

**Responsibility boundary**

The Host Application Integrator owns the connection between the host application and the engine. They do not author the workflow's business sequence or implement the business operation performed by each task.

## 7. ACT-04 — Workflow Operations Engineer

![Illustrative Workflow Operations Engineer persona — IT professional at a computer](https://images.unsplash.com/photo-1631624222568-6619ce21a683?auto=format&fit=crop&fm=jpg&ixid=NHwxMjA3fDA%3D&ixlib=rb-4.1.0&q=60&w=1200)

<sub>Illustrative stock photo, not a depiction of a real customer. Photo by <a href="https://unsplash.com/@proggga?utm_source=distributed_workflow_engine&utm_medium=referral">Mikhail Fesenko</a> on <a href="https://unsplash.com/photos/a-man-sitting-at-a-computer-with-headphones-on-aVEaY6hWlCo">Unsplash</a>. Used under the <a href="https://unsplash.com/license">Unsplash License</a>.</sub>

**Profile and background**

An application support, reliability, or operations engineer responsible for understanding the behavior of workflows running in an application environment. This person may not have authored the workflow or written the task handlers. Their job is to diagnose execution outcomes and provide actionable information to the team responsible for the application.

**What this actor does**
- Uses an execution reference or application context to locate a workflow run.
- Checks the overall execution state and task-level outcomes.
- Identifies which task failed, was skipped, or did not start.
- Reviews timestamps and relevant failure details.
- Correlates the workflow execution with application logs and an incident.
- Shares a clear diagnosis with the responsible development team.

**Current pain points**
- Execution information can be spread across logs from several components.
- It can be difficult to determine which step failed and which steps depended on it.
- Operators may need to ask developers to reconstruct an execution from source code and log fragments.
- Lack of consistent execution identifiers increases investigation time.

**What success looks like**
- The operator can locate an execution and understand its progress.
- The failed task and its failure context are identifiable.
- Tasks that did not run are distinguishable from tasks that succeeded.
- The operator can provide a useful diagnosis without manually reconstructing the entire workflow.

**Work journey — intended product experience**

```mermaid
flowchart TD
    A[Receive execution reference or incident context] --> B[Locate workflow execution]
    B --> C[Review workflow and task states]
    C --> D{Did a task fail or behave unexpectedly?}
    D -->|No| E[Confirm execution outcome]
    D -->|Yes| F[Inspect affected task and failure details]
    F --> G[Correlate relevant diagnostics]
    G --> H[Share diagnosis with development team]
```

**Responsibility boundary**

The Workflow Operations Engineer owns execution diagnosis and operational understanding. They do not change workflow definitions or modify task-handler business logic as part of the normal monitoring responsibility.

**Product implication to validate:** The engine must provide an inspectable execution outcome and useful diagnostic context. The exact mechanism—programmatic inspection, structured logs, or a later operations interface—has not yet been selected.

---

## 8. User stories

The stories use the standard format:

**As a [user], I want [capability], so that [benefit].**

Acceptance criteria are deliberately brief at this stage. Detailed main flows, alternate flows, exception flows, and test scenarios will be written during use-case and requirements work.

### Epic A — Author and maintain workflow definitions

#### US-001 — Define a workflow in C# code

As a Workflow Author, I want to define a workflow in C# code, so that I can maintain the process alongside my application code instead of writing custom orchestration logic for every process.

**Acceptance:** A developer can express a named workflow and its tasks in the supported C# authoring model.

#### US-002 — Organize a workflow into identifiable tasks

As a Workflow Author, I want to divide a workflow into uniquely identifiable tasks, so that each process step is clear, understandable, and independently configurable.

**Acceptance:** A workflow can contain multiple tasks, and validation identifies duplicate task identifiers.

#### US-003 — Declare task dependencies

As a Workflow Author, I want to declare which tasks depend on other tasks, so that execution order is explicit and I do not have to manually coordinate task sequencing.

**Acceptance:** A task can reference prerequisite tasks, and invalid or circular dependencies are reported.

#### US-004 — Configure task inputs

As a Workflow Author, I want to configure the inputs required by each task, so that I can use the same task handler in different workflows or with different values.

**Acceptance:** Task configuration is associated with the intended task and is available when that task is invoked.

#### US-005 — Connect task outputs to later tasks

As a Workflow Author, I want to make a task's output available to its dependent tasks, so that information can move through a workflow without manually wiring every step together in application code.

**Acceptance:** The workflow definition can express an output-to-input relationship; type and mapping rules will be specified during detailed requirements.

#### US-006 — Get useful feedback about an invalid definition

As a Workflow Author, I want the engine to identify problems in a workflow definition, so that I can correct the process before an invalid workflow is executed.

**Acceptance:** Validation feedback identifies the affected workflow or task and explains the structural problem.

### Epic B — Implement reusable task behavior

#### US-007 — Implement a task handler through a clear contract

As a Task Handler Developer, I want to implement a task handler through a documented contract, so that I can add business operations without having to understand or modify the engine's orchestration internals.

**Acceptance:** A handler can receive task input and return a result or report a failure through the supported contract.

#### US-008 — Make a task handler available to workflows

As a Task Handler Developer, I want to register or expose my task handler to the engine, so that workflow definitions can use the operation without custom invocation code.

**Acceptance:** The engine can resolve a handler referenced by a workflow and reports when a required handler is unavailable.

#### US-009 — Reuse a handler across workflow definitions

As a Task Handler Developer, I want to reuse the same handler in multiple workflows, so that I do not have to duplicate and maintain equivalent business-operation code.

**Acceptance:** A handler can be referenced by multiple workflows without unintended sharing of task-specific input, result, or execution state.

#### US-010 — Test task behavior independently

As a Task Handler Developer, I want to test my handler independently of the entire workflow, so that I can verify its business behavior quickly and isolate defects from orchestration problems.

**Acceptance:** The handler contract supports focused tests without requiring a full host application execution.

### Epic C — Integrate and invoke the engine

#### US-011 — Integrate the engine into a .NET application

As a Host Application Integrator, I want to configure and initialize the workflow engine in my .NET application, so that I can use a consistent orchestration capability instead of building and maintaining custom execution infrastructure.

**Acceptance:** A host application can initialize the engine and make the required workflow definitions and handlers available through a documented .NET integration model.

#### US-012 — Start a known workflow from application code

As a Host Application Integrator, I want to start a registered workflow from my application code, so that the application can trigger a business process without implementing task sequencing itself.

**Acceptance:** The host can request execution of a known workflow and receive a clear response when the workflow is unknown or unavailable.

#### US-013 — Receive a reference to a workflow execution

As a Host Application Integrator, I want to receive a unique execution reference when a workflow is accepted, so that I can correlate the workflow run with the application request that started it.

**Acceptance:** Each accepted execution has a unique reference that can be used to inspect its outcome.

#### US-014 — Pass the required context to a workflow

As a Host Application Integrator, I want to pass the input or business context required by a workflow, so that the engine can execute the defined process for the correct application request.

**Acceptance:** The execution request can carry the defined workflow input, and invalid required input is reported clearly.

### Epic D — Execute and understand workflow outcomes

#### US-015 — Execute tasks according to their dependencies

As a Workflow Author, I want the engine to invoke tasks only when their prerequisites have succeeded, so that the process follows the dependency rules I defined instead of relying on manual sequencing.

**Acceptance:** No task starts before its required prerequisites succeed; the initial execution model will be explicitly defined before implementation.

#### US-016 — Inspect the overall execution state

As a Workflow Operations Engineer, I want to inspect the overall state of a workflow execution, so that I can quickly determine whether the process is pending, running, completed, or failed.

**Acceptance:** The execution outcome can be retrieved using its execution reference, with the final status distinguishable from an in-progress status.

#### US-017 — Identify the state of each task

As a Workflow Operations Engineer, I want to inspect the state of each task in an execution, so that I can identify the step that failed or did not run without reconstructing the process manually.

**Acceptance:** Task outcomes are associated with the correct workflow execution and distinguish success, failure, and non-execution.

#### US-018 — Understand why an execution failed

As a Workflow Operations Engineer, I want to inspect useful failure details and execution context, so that I can identify the likely cause and provide actionable information to the development team.

**Acceptance:** Failure information identifies the affected workflow and task and includes relevant diagnostic detail without indiscriminately exposing sensitive data.

#### US-019 — Correlate workflow diagnostics

As a Workflow Operations Engineer, I want workflow and task diagnostics to share a consistent execution reference, so that I can trace related events without manually matching unrelated log entries.

**Acceptance:** Relevant diagnostic events can be correlated by execution reference and, where applicable, task identity.

---

## 9. Future user capabilities — not part of the initial release

These are potential future users or capabilities. They must not be treated as commitments for the initial code-first release.

### FUT-001 — Client Application Developer: manage workflow definitions through an API/plugin

As a Client Application Developer, I want to create, add, or modify workflow definitions through an authorized API/plugin, so that client applications can manage workflows without changing and redeploying C# code.

### FUT-002 — Workflow Author: configure retry behavior

As a Workflow Author, I want to define retry rules for eligible task failures, so that transient failures can be handled without manually restarting the whole process.

### FUT-003 — Workflow Operations Engineer: retry or resume an execution

As a Workflow Operations Engineer, I want to retry or resume a failed execution from a supported point, so that recoverable failures require less manual intervention.

### FUT-004 — Workflow Operations Engineer: cancel an execution

As a Workflow Operations Engineer, I want to request cancellation of a running workflow, so that obsolete or unwanted work can be stopped through a controlled process.

### FUT-005 — Workflow Operations Engineer: recover after a host restart

As a Workflow Operations Engineer, I want execution state to be recoverable after an application restart, so that interrupted work is not silently lost.

### FUT-006 — Workflow Author: run independent tasks concurrently

As a Workflow Author, I want independent tasks to be eligible for concurrent execution, so that workflows can complete faster when their dependencies allow it.

### FUT-007 — Workflow Author: trigger workflows on schedules or events

As a Workflow Author, I want a workflow to be triggered by a configured schedule or supported external event, so that recurring or event-driven work does not require a direct application-code trigger each time.

### FUT-008 — Workflow Author: use a visual workflow designer

As a Workflow Author, I want to construct and review workflow definitions through a visual designer, so that I can understand complex process relationships more easily without manually reading every definition.

---

## 10. Actor-to-story coverage

| Actor | Stories covered | Distinct product responsibility |
|---|---|---|
| Workflow Author | US-001 to US-006, US-015 | Defines the process structure and dependency rules |
| Task Handler Developer | US-007 to US-010 | Implements and reuses the operation performed by a task |
| Host Application Integrator | US-011 to US-014 | Integrates the engine and initiates executions |
| Workflow Operations Engineer | US-016 to US-019 | Inspects execution outcomes and diagnoses problems |

Every initial-release story is assigned to one of these user roles. Host applications, databases, external services, and internal engine components are dependencies or parts of the system model—not actors in this user-story catalogue.

## 11. Questions to resolve in use-case and requirements work

1. When and how are code-defined workflows registered and validated?
2. Can a workflow be built in memory by application code, or must it be registered before execution?
3. How are task inputs and outputs typed and mapped?
4. What happens to independent branches when one task fails?
5. What are the exact workflow and task execution states and transitions?
6. What is the minimum execution information an operations engineer can inspect in the first release?
7. Does execution state need to survive a host process restart in the initial release?
8. What is the required lifecycle behavior during graceful host shutdown?

## 12. How this document will be used

- Use cases will expand the important stories into main flows, alternate flows, exception paths, preconditions, and postconditions.
- Functional requirements will be derived from the agreed stories and use cases.
- Non-functional requirements will be captured as explicit constraints and measurable quality scenarios; they are not replaced by user stories or use cases.
- Architecture characteristics and architecture decisions will be derived only after the user needs and requirements are sufficiently clear.

## 13. Image credits and usage note

The persona images are illustrative stock photographs from Unsplash. They do not represent actual interviewed users or validated customer research. Each image credit links to the photographer and original photo page. The images are used under the [Unsplash License](https://unsplash.com/license), which permits free use subject to its terms.
