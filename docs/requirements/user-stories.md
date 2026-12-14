# User Stories — Distributed Workflow Engine

**Document status:** Draft for review  
**Version:** 0.1  
**Date:** 14 December 2026  
**Related document:** [Actors and User Profiles](actors.md)

## 1. Purpose

This document describes the capabilities that the initial users of the Distributed Workflow Engine need and the value each capability should provide.

The stories are organized by product epic. Each story includes a priority, release scope, rationale, and draft acceptance criteria. The acceptance criteria are intentionally written so that they can be expanded into detailed use cases, alternate flows, and failure scenarios in the next requirements activity.

## 2. Agreed Product Direction

The initial release is **code-first**:

- Developers define workflow structures in C# code.
- Developers implement and register task handlers.
- A .NET host application integrates with the engine and invokes workflows through code.
- The initial release does not provide a client-facing API for creating, adding, or modifying workflow definitions.
- A future API/plugin may allow client applications to manage workflow definitions. That is a separate product capability and is listed under future scope.

The exact C# authoring syntax, handler contract, hosting model, and runtime interfaces remain design decisions. These stories describe user outcomes rather than prescribing implementation details.

## 3. Prioritization

- **Must (Initial):** Required to demonstrate the first useful code-first workflow lifecycle.
- **Should (Initial):** Valuable for the first usable release, but may be sequenced after the essential lifecycle.
- **Future:** Explicitly outside the initial release or dependent on further product decisions.

Priorities are proposals for review, not final commitments.

## 4. Epic A — Define Workflows in Code

### US-001 — Define a workflow using C# code

**As a** Workflow Author,  
**I want** to define a workflow in C# code,  
**so that** the workflow's structure is maintained with the application and can be reviewed, tested, and version-controlled by developers.

**Priority:** Must (Initial)

**Acceptance criteria**
- A developer can create a workflow definition using the supported C# authoring model.
- The definition can identify the workflow and the tasks that belong to it.
- The workflow definition can be included in the host application's normal development and deployment process.
- A developer does not need a visual designer or client-facing API to author the initial workflow.
- The authoring model makes the relationship between tasks understandable from code.

### US-002 — Give a workflow a stable identity

**As a** Workflow Author,  
**I want** to assign a stable identifier and a human-readable name to a workflow,  
**so that** developers and operators can refer to the same workflow consistently.

**Priority:** Must (Initial)

**Acceptance criteria**
- Each workflow definition has an identifier.
- Each workflow definition has a human-readable name.
- The engine can distinguish two different workflow definitions.
- Duplicate or conflicting identifiers are detected and reported according to the registration/validation rules.
- The identifier is available in execution information and diagnostics.

### US-003 — Add identifiable tasks to a workflow

**As a** Workflow Author,  
**I want** to add multiple identifiable tasks to a workflow,  
**so that** I can represent a business process as a set of distinct steps.

**Priority:** Must (Initial)

**Acceptance criteria**
- A workflow can contain one or more tasks.
- Each task has an identity within its workflow.
- A task can be associated with an implemented task handler.
- A developer can distinguish tasks in code, validation messages, and execution results.
- Duplicate task identities within one workflow are rejected or reported as validation errors.

### US-004 — Configure an individual task

**As a** Workflow Author,  
**I want** to provide configuration or input values for an individual task,  
**so that** the same task-handler implementation can be used with different workflow-specific settings.

**Priority:** Must (Initial)

**Acceptance criteria**
- A task can receive the configuration required by its handler.
- The engine makes the task's configured input available when the handler is invoked.
- Invalid or missing required configuration is reported clearly.
- Configuration for one task does not unintentionally overwrite another task's configuration.

### US-005 — Express dependencies between tasks

**As a** Workflow Author,  
**I want** to declare dependencies between tasks,  
**so that** the engine knows which tasks must complete successfully before another task becomes eligible to execute.

**Priority:** Must (Initial)

**Acceptance criteria**
- A task can declare one or more prerequisite tasks.
- A task with no prerequisites can be identified as an initial task.
- The engine recognizes a task as eligible only when its prerequisites satisfy the workflow's dependency rule.
- A workflow definition with a circular dependency is rejected before execution.
- A reference to a task that does not exist is reported as a validation error.

### US-006 — Pass data between dependent tasks

**As a** Workflow Author,  
**I want** to connect the output of one task to the input of a dependent task,  
**so that** later steps can use information produced by earlier steps without embedding orchestration logic inside task handlers.

**Priority:** Should (Initial — subject to design)

**Acceptance criteria**
- The workflow model can represent a data relationship between a prerequisite task's result and a dependent task's input.
- The dependent task receives the relevant value only after the prerequisite task has completed successfully.
- Missing, incompatible, or unavailable values are reported clearly.
- The data-passing model does not require one task handler to directly invoke another task handler.

**Open point:** The type system and mapping syntax for task inputs and outputs must be designed before this story becomes a final requirement.

## 5. Epic B — Implement and Reuse Task Handlers

### US-007 — Implement a custom task handler

**As a** Task Handler Developer,  
**I want** to implement a task handler through a documented engine contract,  
**so that** I can add application-specific operations without changing the engine's orchestration internals.

**Priority:** Must (Initial)

**Acceptance criteria**
- A developer can implement a new task handler using the supported extension contract.
- The handler can receive the input required to perform its operation.
- The handler can return a result or report a failure.
- The handler does not need to manage the workflow's dependency graph.
- The handler contract is documented and can be covered by automated tests.

### US-008 — Register task handlers with the engine

**As a** Host Application Integrator,  
**I want** to make the required task handlers available to the engine,  
**so that** workflow definitions can resolve and execute their referenced handlers.

**Priority:** Must (Initial)

**Acceptance criteria**
- The host application can register or otherwise provide the handlers required by its workflow definitions.
- The engine can identify when a required handler is unavailable.
- An unavailable handler is reported before execution where the definition/registration model permits validation.
- Handler registration does not require the host application to modify the engine's internal scheduling logic.

### US-009 — Reuse task handlers across workflows

**As a** Task Handler Developer,  
**I want** a task-handler implementation to be reusable across multiple workflow definitions,  
**so that** common operations do not need to be duplicated.

**Priority:** Should (Initial)

**Acceptance criteria**
- A handler can be referenced by more than one workflow definition.
- Each workflow can supply its own task configuration.
- One workflow's task configuration or execution result does not leak into another workflow's execution.
- The lifecycle and state-isolation rules for handler instances are documented.

## 6. Epic C — Validate Workflow Definitions

### US-010 — Validate a workflow before it executes

**As a** Workflow Author,  
**I want** workflow definitions to be validated before execution,  
**so that** structural problems are detected before they cause partial or confusing runtime behavior.

**Priority:** Must (Initial)

**Acceptance criteria**
- The engine validates the workflow structure at the defined validation point.
- Validation checks include duplicate task identities, missing task references, circular dependencies, and unavailable handlers where resolvable.
- A workflow that fails validation is not started.
- A valid workflow can proceed to the execution lifecycle.

**Open point:** Whether validation happens at application startup, registration time, execution request time, or more than one of these points remains to be decided.

### US-011 — Receive actionable validation feedback

**As a** Workflow Author,  
**I want** validation failures to identify the affected workflow or task and explain the problem,  
**so that** I can correct a definition without debugging the engine internals.

**Priority:** Must (Initial)

**Acceptance criteria**
- A validation result identifies the workflow being validated.
- Where applicable, the result identifies the affected task or dependency.
- The result explains why the definition is invalid.
- Multiple independent validation problems can be reported together where practical.
- Validation feedback does not expose sensitive runtime data.

## 7. Epic D — Integrate and Start Workflows

### US-012 — Integrate the engine into a .NET host application

**As a** Host Application Integrator,  
**I want** to configure and initialize the engine from my .NET application,  
**so that** the application can use workflow orchestration as a managed capability.

**Priority:** Must (Initial)

**Acceptance criteria**
- The engine can be initialized as part of a .NET host application's setup.
- Required workflow definitions and task handlers can be made available to the engine.
- Configuration errors are reported clearly.
- The integration contract documents which lifecycle responsibilities belong to the host and which belong to the engine.

**Open point:** The exact hosting and dependency-injection mechanism is a design decision, not fixed by this story.

### US-013 — Start a workflow from application code

**As a** Host Application Integrator,  
**I want** to start a defined workflow programmatically from the host application,  
**so that** application behavior can trigger the required process without a client managing the workflow definition.

**Priority:** Must (Initial)

**Acceptance criteria**
- The host application can request execution of a workflow that is available to the engine.
- The request identifies the workflow to execute.
- The request can provide the workflow-level input/context required by the definition.
- An unknown or unavailable workflow is reported clearly.
- Starting an execution does not require a client-facing workflow-definition API.

### US-014 — Receive an execution identifier

**As a** Host Application Integrator,  
**I want** the engine to return an execution identifier when a workflow is accepted for execution,  
**so that** I can refer to and inspect that particular run.

**Priority:** Must (Initial)

**Acceptance criteria**
- Each accepted workflow execution receives a unique execution identifier.
- The identifier is returned to the caller through the execution contract.
- The identifier can be used to retrieve information about that execution.
- Different executions of the same workflow can be distinguished.

## 8. Epic E — Execute Tasks and Manage Execution State

### US-015 — Execute tasks in dependency order

**As a** Workflow Author,  
**I want** the engine to execute tasks in an order that respects their dependencies,  
**so that** a task does not run before its prerequisites have succeeded.

**Priority:** Must (Initial)

**Acceptance criteria**
- A task does not begin until all required prerequisite tasks have succeeded.
- Tasks are executed according to a dependency-valid order.
- The initial implementation follows the agreed sequential-execution baseline.
- The engine does not require a distributed worker cluster to execute the initial workflow.
- The behavior for tasks that are independent of a failed task is defined explicitly before implementation.

**Open point:** The precise ordering rule for multiple simultaneously eligible tasks must be documented. The initial story does not promise parallel execution.

### US-016 — Track workflow-level execution status

**As a** Workflow Operator,  
**I want** to see the overall state of a workflow execution,  
**so that** I can determine whether it is waiting, running, completed, or failed.

**Priority:** Must (Initial)

**Acceptance criteria**
- An execution has a workflow-level status.
- The status changes as the execution moves through its lifecycle.
- A successfully finished workflow is distinguishable from a failed workflow.
- The status can be retrieved using the execution identifier.
- The allowed status values and transitions are documented.

**Candidate states for review:** Pending, Running, Completed, Failed. These names and transitions are proposals, not yet finalized.

### US-017 — Track task-level execution status

**As a** Workflow Operator,  
**I want** to inspect the state of each task in an execution,  
**so that** I can understand how far the workflow progressed and which step needs attention.

**Priority:** Must (Initial)

**Acceptance criteria**
- Each task execution has an identifiable status.
- The operator can distinguish tasks that have not started from tasks that are running or finished.
- A failed task can be identified.
- A task that did not execute because of dependency or workflow failure is distinguishable from a task that succeeded.
- Task-level status is associated with the workflow execution identifier.

### US-018 — Record task results and execution details

**As a** Workflow Operator,  
**I want** completed task results and relevant execution details to be recorded,  
**so that** I can understand what each step produced and investigate the overall outcome.

**Priority:** Should (Initial)

**Acceptance criteria**
- The engine captures the outcome of each completed task to the extent required by the workflow contract.
- Task results are associated with the correct task execution and workflow execution.
- The operator can retrieve the information through the supported inspection mechanism.
- Result retention, size limits, and sensitive-data handling are defined before production use.

## 9. Epic F — Handle and Diagnose Failures

### US-019 — Record task failures

**As a** Workflow Operator,  
**I want** the engine to record when a task fails and provide useful failure information,  
**so that** I can identify the cause without reproducing every execution.

**Priority:** Must (Initial)

**Acceptance criteria**
- A handler failure is associated with the task and workflow execution that produced it.
- The engine records an error category or failure outcome and useful diagnostic detail.
- The failure is reflected in the task's execution status.
- Sensitive information is not exposed indiscriminately in diagnostic output.
- An unexpected handler exception does not leave the execution appearing successfully completed.

### US-020 — Prevent dependent tasks from running after a prerequisite failure

**As a** Workflow Author,  
**I want** the engine to respect dependency rules when a prerequisite task fails,  
**so that** later tasks do not run with missing or invalid prerequisite results.

**Priority:** Must (Initial)

**Acceptance criteria**
- A dependent task does not start unless its required prerequisites have succeeded.
- The engine records why the dependent task did not execute.
- The overall workflow outcome cannot be reported as successfully completed when a required task has failed.
- The policy for unrelated branches after a task failure is explicit and testable.

**Open point:** Fail-fast behavior versus continuing independent branches is a product decision to settle through use cases and requirements.

### US-021 — Correlate execution diagnostics

**As a** Workflow Operator,  
**I want** logs and diagnostic information to include workflow, execution, and task context,  
**so that** I can trace an issue across the steps of one execution.

**Priority:** Should (Initial)

**Acceptance criteria**
- Diagnostic events can be associated with a workflow execution.
- Where an event relates to a task, the task identity is included.
- The execution identifier is consistent across relevant events.
- Diagnostics provide enough context to investigate failures without requiring verbose logging of sensitive inputs or outputs.

## 10. Future Stories — Explicitly Outside the Initial Release

These stories capture plausible future capabilities. They are not commitments for the first implementation and must be refined after the initial execution model is understood.

### FUT-001 — Configure automatic retries

**As a** Workflow Author,  
**I want** to configure retry rules for eligible task failures,  
**so that** transient errors can be recovered from without manual intervention.

### FUT-002 — Retry or resume a failed execution

**As a** Workflow Operator,  
**I want** to retry or resume an execution from an explicitly supported point,  
**so that** I can recover from a failure without unnecessarily repeating completed work.

### FUT-003 — Cancel a running execution

**As a** Workflow Operator,  
**I want** to request cancellation of a running workflow,  
**so that** unwanted or obsolete work can be stopped safely.

### FUT-004 — Recover execution state after a process restart

**As a** Workflow Operator,  
**I want** execution state to be recoverable after an application or engine restart,  
**so that** work is not silently lost when the host process stops unexpectedly.

### FUT-005 — Execute independent tasks concurrently

**As a** Workflow Author,  
**I want** independent tasks to be eligible for concurrent execution,  
**so that** workflows can complete more quickly when their dependency graph allows it.

### FUT-006 — Manage workflow definitions through a client-facing API

**As a** Client Application Developer,  
**I want** to create, add, or modify workflow definitions through an API/plugin,  
**so that** client applications can manage workflows without requiring a developer to change and redeploy C# code.

**Release boundary:** This story requires a separately designed API/plugin capability, including authorization, validation, definition versioning, compatibility, and audit behavior.

### FUT-007 — Trigger workflows through schedules or external events

**As a** Host Application Integrator,  
**I want** a workflow to start from a configured schedule or supported external event,  
**so that** workflows can run without a direct application-code invocation at that moment.

## 11. Cross-Story Decisions to Resolve

The following questions affect multiple stories and should be answered through use cases and requirements before architecture decisions are finalized.

1. **Workflow registration:** Are definitions registered during host startup, loaded on demand, or supported in both ways?
2. **Authoring model:** What is the simplest C# authoring experience that remains readable and testable?
3. **Task identity:** Are task identifiers unique only within a workflow or across the whole host application?
4. **Data flow:** How are task outputs mapped to dependent task inputs, and how is type compatibility validated?
5. **Execution semantics:** What is the exact order when multiple tasks are eligible?
6. **Failure policy:** Does one task failure stop the entire workflow, or can independent branches continue?
7. **Execution state:** Which statuses exist, and which transitions are valid?
8. **Inspection:** What is the minimum execution information available to the host and operator?
9. **State retention:** Which definitions, results, and execution details must be retained, and for how long?
10. **Host lifecycle:** What should happen to running executions during a graceful host shutdown?
11. **Security and data exposure:** Which task inputs, outputs, and error details may appear in logs or inspection results?

## 12. Traceability to Next Activities

- These stories identify user goals and candidate product capabilities.
- The next activity will expand important stories into use cases with main flows, alternate flows, exception paths, preconditions, and postconditions.
- Functional requirements will be derived from the agreed stories and use cases.
- Non-functional requirements will be captured as cross-cutting constraints and measurable scenarios. Use cases can reference those constraints, but use cases are not a substitute for non-functional requirements.
- Architecture characteristics will be selected only after the relevant requirements and operational constraints are understood.
