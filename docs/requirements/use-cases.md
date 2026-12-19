# Use Cases — Distributed Workflow Engine

**Document status:** Draft for review  
**Version:** 0.4  
**Scope:** Initial code-first, modular-monolith release  
**Purpose:** Describe how the four user roles interact with the engine, including successful flows, alternate paths, exception paths, and the outcomes the system must produce.

> **Important:** Use cases describe functional behavior: what an actor wants to accomplish and how the system responds. They help reveal non-functional requirements (NFRs), but do not replace them. Performance, reliability, security, maintainability, testability, and observability will be specified separately as measurable quality-attribute scenarios.

## Contents

- [1. Scope and modelling conventions](#1-scope-and-modelling-conventions)
- [2. Actors and system boundary](#2-actors-and-system-boundary)
- [3. Use-case overview](#3-use-case-overview)
- [4. Detailed use cases](#4-detailed-use-cases)
  - [UC-001 — Author a code-first workflow definition](#uc-001--author-a-code-first-workflow-definition)
  - [UC-002 — Declare task dependencies and data relationships](#uc-002--declare-task-dependencies-and-data-relationships)
  - [UC-003 — Implement and expose a reusable task handler](#uc-003--implement-and-expose-a-reusable-task-handler)
  - [UC-004 — Test a task handler independently](#uc-004--test-a-task-handler-independently)
  - [UC-005 — Configure and initialize the engine in a host application](#uc-005--configure-and-initialize-the-engine-in-a-host-application)
  - [UC-006 — Validate a workflow definition](#uc-006--validate-a-workflow-definition)
  - [UC-007 — Start a workflow execution](#uc-007--start-a-workflow-execution)
  - [UC-008 — Execute tasks according to dependencies](#uc-008--execute-tasks-according-to-dependencies)
  - [UC-009 — Pass task outputs to dependent tasks](#uc-009--pass-task-outputs-to-dependent-tasks)
  - [UC-010 — Record task outcomes and workflow progress](#uc-010--record-task-outcomes-and-workflow-progress)
  - [UC-011 — Handle a task execution failure](#uc-011--handle-a-task-execution-failure)
  - [UC-012 — Complete a workflow execution](#uc-012--complete-a-workflow-execution)
  - [UC-013 — Inspect an execution summary](#uc-013--inspect-an-execution-summary)
  - [UC-014 — Inspect individual task outcomes](#uc-014--inspect-individual-task-outcomes)
  - [UC-015 — Diagnose a failed execution and correlate diagnostics](#uc-015--diagnose-a-failed-execution-and-correlate-diagnostics)
- [5. Use cases outside the initial release](#5-use-cases-outside-the-initial-release)
- [6. User-story traceability](#6-user-story-traceability)
- [7. NFR discovery: quality attributes to derive from these use cases](#7-nfr-discovery-quality-attributes-to-derive-from-these-use-cases)
- [8. Open decisions and questions](#8-open-decisions-and-questions)
- [9. Review checklist](#9-review-checklist)

## 1. Scope and modelling conventions

This catalogue covers the agreed initial release only:

- Workflow definitions are authored in C# code.
- Task Handler Developers implement the operations invoked by tasks.
- A .NET host application integrates the engine and starts a known workflow.
- The engine validates definitions, coordinates tasks according to dependencies, and records execution/task outcomes.
- A Workflow Operations Engineer can inspect execution results and diagnose failures.
- The initial architecture is a modular monolith. Distributed workers, brokers, remote execution, and multi-node recovery are not part of this release.

“Comprehensive” here means broad coverage of the currently agreed product boundary and its known user stories. It does not mean every imaginable workflow-engine feature. New use cases must be justified by a real actor goal and approved scope.

### Use-case format

Each use case identifies its goal, primary actor, trigger, preconditions, main success flow, alternate/exception flows, and postconditions. The exact public API names, execution-state names, and error contracts are intentionally not prescribed here.

### Terms

- **Workflow Definition:** A reusable description of tasks, dependencies, and data relationships.
- **Workflow Execution:** One actual run of a workflow definition, with its own execution identity and lifecycle.
- **Task Handler:** Application-provided code that performs the business or technical operation represented by a task.
- **Engine:** The runtime that validates definitions, coordinates eligible tasks, invokes handlers, and tracks outcomes.

## 2. Actors and system boundary

| Actor | Responsibility in these use cases |
|---|---|
| Workflow Author | Defines the process in C# and specifies tasks, dependencies, and data relationships. |
| Task Handler Developer | Implements and tests the operation performed by a task, then makes the handler available to the host. |
| Host Application Integrator | Configures the engine in a .NET application and requests execution of a known workflow. |
| Workflow Operations Engineer | Inspects workflow/task outcomes and investigates failures. |

The host application, task handlers, database, logging provider, and other infrastructure are not human actors. They are external collaborators or implementation dependencies.

## 3. Use-case overview

| ID | Use case | Primary actor | Initial-release status |
|---|---|---|---|
| UC-001 | Author a code-first workflow definition | Workflow Author | In scope |
| UC-002 | Declare task dependencies and data relationships | Workflow Author | In scope |
| UC-003 | Implement and expose a reusable task handler | Task Handler Developer | In scope |
| UC-004 | Test a task handler independently | Task Handler Developer | In scope as a developer workflow enabled by the handler contract |
| UC-005 | Configure and initialize the engine in a host application | Host Application Integrator | In scope |
| UC-006 | Validate a workflow definition | Workflow Author / Host Application Integrator | In scope |
| UC-007 | Start a workflow execution | Host Application Integrator | In scope |
| UC-008 | Execute tasks according to dependencies | Workflow Author (beneficiary); engine performs the behavior | In scope |
| UC-009 | Pass task outputs to dependent tasks | Workflow Author | In scope; mapping rules need design |
| UC-010 | Record task outcomes and workflow progress | Workflow Operations Engineer (beneficiary) | In scope |
| UC-011 | Handle a task execution failure | Workflow Operations Engineer (beneficiary) | In scope; failure policy needs design |
| UC-012 | Complete a workflow execution | Host Application Integrator / Workflow Operations Engineer | In scope |
| UC-013 | Inspect an execution summary | Workflow Operations Engineer | In scope |
| UC-014 | Inspect individual task outcomes | Workflow Operations Engineer | In scope |
| UC-015 | Diagnose a failed execution and correlate diagnostics | Workflow Operations Engineer | In scope |

Some use cases describe internal engine behavior initiated by an actor's earlier request. The engine is the system under design; internal components are not actors.

## 4. Detailed use cases

### UC-001 — Author a code-first workflow definition

**Goal:** Describe a reusable multi-step process in C# without embedding all orchestration logic in a host application's business service.

**Primary actor:** Workflow Author  
**Supporting role:** Task Handler Developer  
**Trigger:** A developer needs to express a process that consists of multiple operations.

**Preconditions**
- The developer has access to the engine's agreed C# authoring contract.
- The tasks and their intended responsibilities are understood.
- Required task-handler implementations are known or are being developed.

**Main success flow**
1. The Workflow Author creates a named workflow definition in C#.
2. The author adds the tasks that make up the process.
3. The author assigns the workflow a stable identifier and gives each task a stable identifier that is unique within that workflow.
4. The author references the C# handler type that performs each task's operation.
5. The author supplies any task-level configuration required by the definition, with required, optional, and defaulted inputs represented explicitly in the C# contract.
6. The author declares dependencies and explicitly maps upstream outputs to compatible downstream inputs using the strongly typed C# authoring contract.
7. The author builds and tests the application or workflow-definition project.
8. The definition becomes available to the host application's integration/registration mechanism.

**Alternate flows**
- **A1 — Reuse an existing handler:** The author references a handler already implemented and exposed by the application or a shared library.
- **A2 — Update a definition:** The author changes the C# workflow-definition code and rebuilds/redeploys the host application. A definition that has been registered and validated cannot be modified in place; the new code takes effect after the host is redeployed/restarted. Explicit definition versioning and simultaneous support for multiple versions are outside the initial release.
- **A3 — Definition has no tasks:** The definition is submitted to validation and is rejected if an empty workflow is not allowed. The exact rule is to be confirmed.

**Exception flows**
- **E1 — C# compilation error:** The development toolchain reports a code error; the workflow cannot be made available until corrected.
- **E2 — Duplicate task identifier within a workflow:** Engine validation reports the duplicate identifiers and identifies the affected workflow/tasks. The same task identifier in a different workflow is permitted.
- **E3 — Referenced handler is unavailable:** Validation reports the unresolved handler rather than allowing an execution to fail later without explanation.

**Postconditions**
- A workflow definition has a stable workflow identifier; its task identifiers are unique within that workflow.
- The definition can be submitted to the engine's explicit registration and startup-validation path.
- Once registered and validated, the definition is immutable for the lifetime of that engine instance; executions use that registered definition.
- No workflow execution is created merely by defining or registering the workflow.

**Related stories:** US-001, US-002, US-004, US-006, US-008.

### UC-002 — Declare task dependencies and data relationships

**Goal:** Make the order and data flow between tasks explicit in the workflow definition.

**Primary actor:** Workflow Author  
**Trigger:** The author has identified the operations in a workflow and needs to express which operations depend on others.

**Preconditions**
- A workflow definition exists.
- The tasks and the inputs/outputs they require are known.

**Main success flow**
1. The author selects a task that has one or more prerequisites.
2. The author declares the prerequisite task or tasks.
3. The author identifies the strongly typed output from an earlier task that a later task needs.
4. In the C# workflow definition, the author explicitly maps that output to a compatible strongly typed input of the dependent task.
5. The author explicitly supplies any required input that is not provided by another task and declares optional inputs/default values in the input contract.
6. The author repeats this for the remaining relationships.
7. The author submits the definition for startup validation.

**Alternate flows**
- **A1 — Task has no prerequisites:** The task is modelled as an initial/independent task.
- **A2 — Task depends on multiple prerequisites:** All declared prerequisites are represented; the execution rule for when the task becomes eligible is that all required prerequisites must have succeeded.
- **A3 — Handler does not need upstream data:** A dependency may express ordering without transferring a value, if that relationship is supported by the final model.

**Exception flows**
- **E1 — Missing referenced task:** Validation reports a dependency pointing to a task that does not exist in the same definition.
- **E2 — Circular dependency:** Validation reports the cycle and enough context to identify the invalid relationship.
- **E3 — Invalid output/input mapping:** Startup validation reports a missing mapping or an incompatible source-output/destination-input type.
- **E4 — Required input is not supplied:** Startup validation reports a required input that has neither an explicit upstream mapping nor an explicit configured value. Optional inputs and defaults must be declared in the input contract.

**Postconditions**
- The workflow definition contains explicit task dependencies and any supported data mappings.
- The definition is ready for structural validation.

**Related stories:** US-003, US-004, US-005, US-006, US-015.

### UC-003 — Implement and expose a reusable task handler

**Goal:** Implement an operation independently of the workflow's sequencing logic and make it available to workflow definitions.

**Primary actor:** Task Handler Developer  
**Trigger:** A workflow requires an operation that does not yet have an implementation, or an existing operation must be adapted to the handler contract.

**Preconditions**
- The engine's task-handler contract is documented.
- The developer understands the operation's inputs, outputs, and expected failure behavior.

**Main success flow**
1. The developer creates a handler implementation using the supported contract.
2. The implementation receives the input/context defined for the task.
3. The handler performs its business or technical operation.
4. The handler returns the supported result or reports a failure.
5. The developer adds focused tests for the operation.
6. The host application registers the handler type with its dependency-injection (DI) container using the transient lifetime.
7. The Workflow Author references the handler type from one or more workflow definitions; the engine resolves the type through the host's DI container when executing a task.

**Alternate flows**
- **A1 — Reuse an existing implementation:** The developer adapts an existing service behind the handler contract instead of rewriting its business logic.
- **A2 — Reuse one handler type across definitions:** Multiple definitions may reference the same handler type. Because the handler is transient, each task invocation receives a new handler instance and its own task-specific input and execution context.

**Exception flows**
- **E1 — Contract mismatch:** The implementation fails to compile or cannot be registered until it satisfies the handler contract.
- **E2 — Handler or dependency cannot be resolved:** The host DI container cannot resolve the registered handler type or one of its required dependencies; startup validation/integration reports the problem before the engine accepts executions.
- **E3 — Operation failure:** During execution the handler reports an error or throws an exception; see UC-011.

**Postconditions**
- The handler type is registered in the host application's DI container with transient lifetime, so each task invocation receives a fresh handler instance.
- The DI container applies the configured lifetimes and scope rules to the handler's dependencies independently of the handler lifetime.
- The handler's business logic remains separate from the engine's orchestration algorithm.

**Related stories:** US-007, US-008, US-009.

### UC-004 — Test a task handler independently

**Goal:** Verify the operation performed by a task without executing an entire workflow.

**Primary actor:** Task Handler Developer  
**Trigger:** A handler is created or changed and its behavior needs verification.

**Preconditions**
- A handler implementation exists.
- Its inputs, expected outputs, and error behavior are understood.
- The handler contract permits focused testing without a full production host.

**Main success flow**
1. The developer creates a unit test for the handler.
2. The developer supplies representative valid input.
3. The developer substitutes or controls external dependencies as needed.
4. The test invokes the handler through its contract.
5. The test verifies the returned result and any relevant side effects.
6. The developer adds tests for invalid input and expected failure conditions.
7. The tests pass, providing evidence about the handler's behavior independently of workflow orchestration.

**Alternate flows**
- **A1 — External dependency behavior:** A test uses a fake, stub, or test double for a database, device, or remote service.
- **A2 — Failure-path test:** The developer simulates a dependency failure and verifies that the handler reports it through the agreed contract.

**Exception flows**
- **E1 — Test setup fails:** The developer corrects the test fixture or dependency configuration.
- **E2 — Handler behavior is incorrect:** The test fails and the implementation is corrected.

**Postconditions**
- Handler behavior has focused test coverage.
- The test does not require a complete workflow execution or production infrastructure.

**Related story:** US-010.

**Boundary note:** This is primarily a developer engineering workflow, not a runtime feature such as an engine-provided test dashboard. The engine's contracts should make the handler independently testable.

### UC-005 — Configure and initialize the engine in a host application

**Goal:** Make the workflow engine and the required definitions/handlers available within a .NET host application.

**Primary actor:** Host Application Integrator  
**Trigger:** The application is being configured or started and needs to use the engine.

**Preconditions**
- The host application references the engine through the agreed .NET integration mechanism.
- Workflow definitions and required handler implementations are available to the application.
- Required configuration values and dependencies are supplied.

**Main success flow**
1. The integrator adds the engine to the host application's composition/startup process.
2. The integrator supplies the required engine configuration.
3. The integrator explicitly registers the known C# workflow definitions with the engine during host configuration.
4. The integrator registers the handler types referenced by the definitions in the host's DI container, using transient lifetime for the handlers, and supplies their dependencies.
5. The host initializes the engine.
6. The engine validates every registered workflow definition during startup, including its identity, structure, dependencies, handler-type references, DI registrations/resolvability, and required task configuration.
7. If all registered definitions pass validation, initialization succeeds and the engine becomes ready to accept workflow execution requests.

**Alternate flows**
- **A1 — Configuration defaults:** The host omits optional configuration and the engine applies documented defaults.
- **A2 — Multiple workflow definitions:** The host makes more than one known definition available to the engine.
- **A3 — Existing host dependency injection:** The engine uses the host application's dependency-injection container to resolve the handler types referenced by registered workflow definitions.

**Exception flows**
- **E1 — Invalid configuration:** Initialization reports which configuration is invalid or missing.
- **E2 — Required handler missing:** The engine or registration mechanism identifies the unresolved handler.
- **E3 — One or more invalid workflow definitions:** Initialization fails, the engine does not become ready, and actionable validation errors identify the affected definitions.
- **E4 — Dependency construction fails:** The host receives an actionable initialization error.

**Postconditions**
- The engine becomes ready only when all registered definitions pass startup validation; otherwise initialization fails with actionable validation errors.
- The host has not started a workflow execution simply by initializing the engine.

**Related story:** US-011.

### UC-006 — Validate a workflow definition

**Goal:** Detect structural or configuration problems before an invalid definition is executed.

**Primary actor:** Workflow Author  
**Supporting actor:** Host Application Integrator  
**Trigger:** The host initializes the engine after explicitly registering workflow definitions; validation occurs during startup before the engine becomes ready.

**Preconditions**
- A workflow definition has been authored in C#.
- The host application has explicitly registered the definition with the engine.
- The engine can access the definition and the handlers referenced by it.

**Main success flow**
1. During startup, the engine obtains each explicitly registered workflow definition for validation.
2. The engine checks that the definition has a stable workflow identifier and permitted structure.
3. The engine checks that task identifiers are unique within that workflow definition; identifiers may be reused by other workflows.
4. The engine checks that referenced dependencies exist.
5. The engine checks that the dependency graph contains no cycles.
6. The engine checks that each task references a handler type that is registered and resolvable through the host's DI container.
7. The engine validates each explicitly declared C# output-to-input mapping for type compatibility.
8. The engine checks that every required input has an explicit source mapping or configured value; optional inputs and defaults must be declared in the input contract.
9. Dynamic key-value contracts, string/path-based property mappings, and implicit type conversions are not accepted by the initial-release mapping model.
10. The engine records a successful validation result for the definition. The engine becomes ready only after every registered definition passes validation.

**Alternate flows**
- **A1 — Definition was already validated at startup:** The engine uses the same immutable registered definition for executions during its lifetime; in-place changes are not supported.
- **A2 — Multiple errors found:** The engine returns more than one validation issue in a single response if practical and supported by the chosen validation contract.

**Exception flows**
- **E1 — Duplicate task identifiers within one workflow:** Validation fails and identifies the conflicting identifiers. The same task identifier in another workflow does not cause a conflict.
- **E2 — Missing dependency:** Validation fails and identifies the task with the unresolved prerequisite.
- **E3 — Cyclic graph:** Validation fails and provides a useful cycle/path description.
- **E4 — Handler type unavailable or unresolvable:** Validation fails and identifies the task and the handler type or required dependency that could not be resolved.
- **E5 — Invalid task configuration or data mapping:** Validation fails and identifies the relevant task/field, including incompatible mapped types.
- **E6 — Required input is missing:** Validation fails and identifies the task input with no explicit mapping or configured value; optional inputs/defaults are handled only when declared by the contract.

**Postconditions**
- A valid registered definition is eligible for use after engine initialization succeeds.
- If any registered definition is invalid, engine initialization fails and the engine does not become ready to accept workflow executions.
- Validation findings are available to the author or integrator in a structured, actionable form.

**Related stories:** US-006, US-008, US-011, US-012.

### UC-007 — Start a workflow execution

**Goal:** Allow the host application to request an execution of a known workflow and obtain an identifier for that run.

**Primary actor:** Host Application Integrator  
**Trigger:** A host-application event, request, or business operation requires a known workflow to run.

**Preconditions**
- The engine has initialized successfully.
- The requested workflow definition is available and valid.
- Required task handlers are available.
- The host has the required workflow input/context.

**Main success flow**
1. The host application calls the engine's workflow-start contract with the workflow identity and required input/context.
2. The engine checks that the requested workflow is known and available.
3. The engine checks the supplied input against the workflow's required input contract.
4. The engine creates a distinct workflow execution identity.
5. The engine establishes the initial execution state.
6. The engine accepts the request and returns the execution reference to the host.
7. The engine proceeds with the execution according to the runtime contract.

**Alternate flows**
- **A1 — Optional input omitted:** The engine applies documented defaults or accepts the omission where the workflow contract allows it.
- **A2 — Same definition started again:** The engine creates a separate execution identity for the new run; state from one execution must not be confused with another.
- **A3 — Execution completes before the host next inspects it:** The host still receives or can obtain the execution identity and final outcome according to the start contract.

**Exception flows**
- **E1 — Unknown workflow:** The engine rejects the request with an identifiable “workflow not found/unavailable” result.
- **E2 — Invalid input:** The engine rejects the request and identifies the invalid or missing required input.
- **E3 — Engine not initialized:** The request is rejected with a clear lifecycle/initialization error.
- **E4 — Definition no longer valid or handler unavailable:** The request is rejected before task execution begins.
- **E5 — Engine cannot accept the request:** The host receives a defined failure response; exact overload/capacity behavior is a future NFR/contract decision.

**Postconditions**
- On acceptance, a unique execution identity exists and the engine begins or schedules that execution according to the selected execution model.
- On rejection, no task handler has been invoked for that request.
- The host can correlate the returned execution reference with its originating business request.

**Related stories:** US-012, US-013, US-014.

### UC-008 — Execute tasks according to dependencies

**Goal:** Ensure that the engine invokes a task only when its declared prerequisites have succeeded.

**Primary actor:** Workflow Author (defines the expected behavior); engine performs the runtime interaction.  
**Trigger:** A workflow execution has been accepted and the engine begins processing its task graph.

**Preconditions**
- The workflow execution has been created.
- The workflow definition has passed validation.
- Required task handlers are available.
- The execution has not been cancelled; cancellation is outside the initial scope.

**Main success flow**
1. The engine evaluates the tasks in the workflow definition.
2. The engine identifies tasks that have no prerequisites and are eligible to run.
3. The engine selects an eligible task according to the initial execution policy.
4. The engine invokes the task's handler with the required execution context and task input.
5. The engine receives the task outcome.
6. The engine records the outcome.
7. The engine evaluates which dependent tasks have now satisfied all prerequisite-success conditions.
8. The engine continues until all required tasks have reached a terminal outcome or the workflow cannot proceed.
9. The engine establishes the overall workflow outcome.

**Alternate flows**
- **A1 — Task has multiple prerequisites:** The task is not eligible until every required prerequisite has succeeded.
- **A2 — Several tasks are eligible:** The initial release must apply one documented deterministic selection policy. Concurrent execution of independent tasks is a future capability and must not be assumed.
- **A3 — A task is not required by the selected workflow path:** Conditional/branching semantics are not yet specified; do not assume a conditional-task feature until a requirement is approved.

**Exception flows**
- **E1 — Prerequisite fails:** Dependent tasks do not start. The workflow's broader failure policy is described in UC-011 and remains an explicit design decision.
- **E2 — Handler is no longer resolvable at invocation time:** The engine records an actionable execution failure and does not silently skip the task.
- **E3 — Engine encounters an internal orchestration error:** The execution receives a diagnosable failure outcome to the extent supported by the error-handling contract.

**Postconditions**
- No task is invoked before its required prerequisites have succeeded.
- Each attempted task has an outcome associated with the correct execution.
- The engine does not claim successful completion while required tasks remain unfinished.

**Related story:** US-015.

### UC-009 — Pass task outputs to dependent tasks

**Goal:** Make the result of an upstream task available to a downstream task that requires it.

**Primary actor:** Workflow Author  
**Supporting role:** Task Handler Developer  
**Trigger:** The workflow contains a downstream operation that requires data produced by an earlier task.

**Preconditions**
- The upstream task has a strongly typed output contract.
- The downstream handler has a strongly typed input contract.
- The author has explicitly declared a type-compatible output-to-input mapping in the C# workflow definition.
- Startup validation has accepted the mapping and confirmed that required inputs are supplied.

**Main success flow**
1. The upstream task handler executes.
2. The handler returns an outcome containing its declared output.
3. The engine receives the result and associates it with the correct task execution.
4. The engine uses the explicitly declared and startup-validated typed mappings for dependent tasks.
5. When a dependent task becomes eligible, the engine transfers the upstream output values into the corresponding typed input fields and combines them with any explicitly configured input values.
6. The engine invokes the downstream handler with that input.
7. The downstream handler uses the supplied data to perform its operation.

**Alternate flows**
- **A1 — Multiple upstream outputs:** The engine makes each declared output available through the supported mapping contract.
- **A2 — Downstream task uses only part of an upstream result:** Only the explicitly mapped strongly typed values are supplied to the downstream input contract.
- **A3 — Dependency expresses order only:** The downstream task waits for the prerequisite but receives no output value.

**Exception flows**
- **E1 — Required output value is unavailable at execution:** The engine reports the task/input context and does not silently substitute a missing value.
- **E2 — Type mismatch in the definition:** Startup validation rejects an incompatible source-output/destination-input mapping before the engine becomes ready.
- **E3 — Upstream task failed:** The dependent task is not invoked; failure disposition follows UC-011.

**Postconditions**
- Downstream tasks receive only the input defined by their workflow mapping and configuration.
- Data is associated with the correct workflow execution and task instances.

**Related stories:** US-004, US-005, US-015.

### UC-010 — Record task outcomes and workflow progress

**Goal:** Maintain an inspectable record of task and workflow execution outcomes.

**Primary actor:** Workflow Operations Engineer (beneficiary); engine performs the recording.  
**Trigger:** A task starts, completes, or fails during workflow execution.

**Preconditions**
- A workflow execution exists.
- The engine has begun processing at least one task.

**Main success flow**
1. The engine identifies the workflow execution and task being processed.
2. The engine records the task's start event/state when the handler is invoked.
3. The engine receives the handler outcome.
4. The engine records the task's completion outcome and any relevant timing/context.
5. The engine updates the workflow-level progress/state based on the tasks' outcomes.
6. The recorded information remains associated with the same execution identity.
7. The information is made available through the agreed execution-inspection contract.

**Alternate flows**
- **A1 — Task never becomes eligible:** The engine distinguishes a task that did not execute from a task that succeeded or failed, using the final state model.
- **A2 — Workflow contains multiple tasks:** The execution summary reflects the state of each task as it progresses.

**Exception flows**
- **E1 — Outcome cannot be recorded:** The engine must not report a stronger success guarantee than it can support. The behavior and durability guarantees are open architecture/NFR decisions.
- **E2 — Task result is malformed:** The engine records a contract/handling failure if the result cannot be accepted.

**Postconditions**
- Each task outcome is associated with its workflow execution.
- Workflow-level status reflects the available task outcomes.
- Operators can distinguish successful, failed, pending, and non-executed tasks once the state vocabulary is finalized.

**Related stories:** US-015, US-016, US-017, US-019.

### UC-011 — Handle a task execution failure

**Goal:** Represent a failed task accurately, prevent invalid downstream work, and provide useful information for diagnosis.

**Primary actor:** Workflow Operations Engineer (beneficiary); Task Handler Developer may investigate the operation.  
**Trigger:** A task handler reports a failure or throws an exception while executing.

**Preconditions**
- A workflow execution is in progress.
- The engine has invoked a task handler.

**Main success flow**
1. The handler reports an unsuccessful outcome or an exception reaches the engine's execution boundary.
2. The engine associates the failure with the correct execution and task.
3. The engine records the task's failed outcome and relevant diagnostic information.
4. The engine does not invoke tasks whose required prerequisites have not succeeded.
5. The engine applies the initial release's documented workflow failure policy.
6. The engine establishes the overall workflow outcome when the execution can no longer proceed or all permitted work has reached an outcome.
7. The failure information becomes available for inspection.

**Alternate flows**
- **A1 — Handler returns a domain-level failure result:** The engine interprets it according to the handler contract rather than treating every unsuccessful business result as an unhandled exception.
- **A2 — Independent task remains eligible:** Whether independent work continues after another branch fails is an unresolved policy decision. It must be explicitly decided before implementation.
- **A3 — Several failures occur:** The engine records each failure against its own task/execution context if the execution policy permits further tasks to run.

**Exception flows**
- **E1 — Exception contains sensitive data:** Diagnostic output is filtered/redacted according to the security/privacy rules eventually established.
- **E2 — Failure details cannot be serialized or recorded:** The engine preserves the fact of failure and reports a safe diagnostic-recording error where possible; exact guarantees remain to be specified.
- **E3 — Retry would be useful:** Automatic retry is not part of the agreed initial release; no retry is implied by this use case.

**Postconditions**
- The failed task is distinguishable from successful and non-executed tasks.
- No dependent task starts unless its required prerequisites have succeeded.
- The workflow execution outcome reflects the chosen failure policy.
- Useful, appropriately protected failure context is available for diagnosis.

**Related stories:** US-015, US-017, US-018, US-019.

### UC-012 — Complete a workflow execution

**Goal:** Establish and expose the final outcome when a workflow has finished processing.

**Primary actor:** Host Application Integrator  
**Supporting actor:** Workflow Operations Engineer  
**Trigger:** The engine determines that no required task remains to be executed and the execution can be finalized.

**Preconditions**
- A workflow execution exists.
- Every required task has reached an outcome, or the workflow has reached a failure condition defined by its failure policy.

**Main success flow**
1. The engine evaluates all task outcomes for the execution.
2. The engine confirms that all required tasks succeeded.
3. The engine marks the workflow execution as successfully completed.
4. The engine records the completion outcome and relevant timing/context.
5. The host application or a later inspection request can obtain the final outcome through the execution reference.

**Alternate flows**
- **A1 — Workflow cannot proceed after a task failure:** The engine finalizes the execution using the failed outcome and the initial failure policy.
- **A2 — Some tasks were not executed:** The engine records their disposition according to the finalized state model; it must not present them as successful.

**Exception flows**
- **E1 — Final state cannot be established:** The engine reports an execution-state error rather than returning a false successful result.
- **E2 — Host does not wait for completion:** The host can use the execution reference to inspect the result later, if supported by the chosen execution API.

**Postconditions**
- The workflow execution has a clearly identifiable final outcome.
- The final outcome is correlated with the execution reference.
- Exact terminal-state names and whether completion is synchronous or asynchronous remain design decisions.

**Related stories:** US-012, US-013, US-016.

### UC-013 — Inspect an execution summary

**Goal:** Find the overall outcome and key information for one workflow execution.

**Primary actor:** Workflow Operations Engineer  
**Trigger:** The operator receives an execution reference from the host application, an incident, or a developer.

**Preconditions**
- An execution reference is available.
- The operator has access to the approved inspection mechanism. Authentication/authorization details are not yet specified.

**Main success flow**
1. The operator submits the execution reference to the inspection mechanism.
2. The engine locates the corresponding execution record/state.
3. The engine returns the workflow identity and overall execution status.
4. The engine returns the task-level summary and relevant execution timestamps/context supported by the model.
5. The operator identifies whether the execution is pending, running, completed, or failed using the finalized state vocabulary.

**Alternate flows**
- **A1 — Execution is still running:** The summary returns the current state rather than presenting it as completed.
- **A2 — Execution has completed:** The summary returns the final outcome.
- **A3 — Operator uses an application correlation reference:** Mapping from the host's business correlation value to the engine execution reference is only included if such a contract is approved; the initial minimum is lookup by execution reference.

**Exception flows**
- **E1 — Execution reference does not exist:** The engine returns a clear not-found result.
- **E2 — Execution information is unavailable:** The engine reports that the information cannot be retrieved; it must not fabricate a state.
- **E3 — Caller is not authorized:** If access control is implemented, the request is rejected without disclosing protected execution details.

**Postconditions**
- The operator receives an execution summary or a clear error.
- No execution state is modified by inspection.

**Related story:** US-016.

### UC-014 — Inspect individual task outcomes

**Goal:** Identify which task succeeded, failed, remains in progress, or did not execute within a workflow run.

**Primary actor:** Workflow Operations Engineer  
**Trigger:** The operator is investigating an execution or validating its progress.

**Preconditions**
- The operator has a valid execution reference.
- The execution summary or inspection mechanism is available.

**Main success flow**
1. The operator requests task-level details for an execution.
2. The engine returns the tasks associated with that execution.
3. The engine identifies each task by its workflow task identifier.
4. For each task, the engine returns its current/final state and supported outcome details.
5. The operator identifies the failed or unexpected task and the tasks that did not run.

**Alternate flows**
- **A1 — Execution has not started all tasks:** Tasks not yet started are distinguishable from completed tasks.
- **A2 — No task has failed:** The operator can review successful outcomes and current progress.
- **A3 — Task has a recorded failure:** The operator proceeds to UC-015 for deeper diagnosis.

**Exception flows**
- **E1 — Execution is unknown:** The engine returns a not-found result.
- **E2 — Task-level detail is unavailable:** The engine communicates the limitation rather than treating missing detail as success.

**Postconditions**
- The operator can determine the outcome of each task represented in the execution.
- Inspection does not alter task or workflow state.

**Related stories:** US-017, US-018.

### UC-015 — Diagnose a failed execution and correlate diagnostics

**Goal:** Understand why an execution failed and provide actionable context to the development team.

**Primary actor:** Workflow Operations Engineer  
**Supporting role:** Task Handler Developer  
**Trigger:** UC-013 or UC-014 reveals an unexpected or failed task outcome.

**Preconditions**
- The operator has an execution reference.
- The execution contains a recorded failure or unexpected outcome.
- Diagnostic information was captured by the engine/host integration.

**Main success flow**
1. The operator opens the execution summary.
2. The operator identifies the failed task.
3. The operator inspects the failure reason and supported error details.
4. The operator uses the execution reference and task identity to correlate related diagnostic events.
5. The operator distinguishes the engine's orchestration failure from an error reported by the application-provided handler where the available information permits.
6. The operator shares the execution reference, task identity, and relevant diagnostic evidence with the responsible development team.
7. The Task Handler Developer investigates the operation or integration using that evidence.

**Alternate flows**
- **A1 — Failure originates inside a handler:** The operator identifies the handler-reported failure and passes the relevant context to its developer.
- **A2 — Failure originates in orchestration:** The operator identifies an engine-level validation, dispatch, or state-handling issue.
- **A3 — Related host logs are needed:** The execution reference is used to locate corresponding host-side logs where the host integration propagates it.

**Exception flows**
- **E1 — Diagnostic data is incomplete:** The operator is told which information is unavailable; the system does not imply that an incomplete trace is a complete explanation.
- **E2 — Sensitive values are present:** The inspection mechanism must avoid indiscriminate disclosure of secrets or sensitive business payloads.
- **E3 — Correlation identifier is missing:** The operator records the gap and the issue is treated as an observability/design defect.

**Postconditions**
- The failure is associated with a specific workflow execution and task where possible.
- The operator has enough available evidence to hand over a useful diagnosis.
- Inspection remains read-only.

**Related stories:** US-018, US-019.

## 5. Use cases outside the initial release

The following are useful future scenarios but are deliberately excluded from the first implementation. They must not be treated as hidden requirements for the current milestone.

| Future ID | Potential use case | Related future story |
|---|---|---|
| FUT-UC-001 | Create, add, publish, or modify workflow definitions through a client-facing API/plugin | FUT-001 |
| FUT-UC-002 | Configure automatic retry policies for failed tasks | FUT-002 |
| FUT-UC-003 | Retry or resume a failed workflow execution | FUT-003 |
| FUT-UC-004 | Cancel a running workflow execution | FUT-004 |
| FUT-UC-005 | Recover workflow execution after host restart | FUT-005 |
| FUT-UC-006 | Execute independent tasks concurrently | FUT-006 |
| FUT-UC-007 | Start workflows from schedules or external events | FUT-007 |
| FUT-UC-008 | Author workflows using a visual designer | FUT-008 |
| FUT-UC-009 | Deploy workers on separate processes or machines | No initial user story; requires separate justification |
| FUT-UC-010 | Search/filter large execution histories through an operations dashboard | Not approved for initial release |

A capability should move into scope only when a user need, functional behavior, quality constraint, and architecture impact have been reviewed.

## 6. User-story traceability

| User story | Covered by |
|---|---|
| US-001 — Define a workflow in C# | UC-001 |
| US-002 — Organize a workflow into identifiable tasks | UC-001 |
| US-003 — Declare task dependencies | UC-002 |
| US-004 — Configure task inputs | UC-001, UC-002, UC-009 |
| US-005 — Connect task outputs to later tasks | UC-002, UC-009 |
| US-006 — Get feedback about an invalid definition | UC-001, UC-002, UC-006 |
| US-007 — Implement a handler through a clear contract | UC-003 |
| US-008 — Make a handler available to workflows | UC-001, UC-003, UC-005, UC-006 |
| US-009 — Reuse a handler across definitions | UC-003 |
| US-010 — Test task behavior independently | UC-004 |
| US-011 — Integrate the engine into a .NET application | UC-005 |
| US-012 — Start a known workflow from application code | UC-007 |
| US-013 — Receive a workflow execution reference | UC-007 |
| US-014 — Pass required context to a workflow | UC-007 |
| US-015 — Execute tasks according to dependencies | UC-002, UC-008, UC-009, UC-010, UC-011 |
| US-016 — Inspect the overall execution state | UC-010, UC-012, UC-013 |
| US-017 — Identify the state of each task | UC-010, UC-011, UC-014 |
| US-018 — Understand why an execution failed | UC-011, UC-014, UC-015 |
| US-019 — Correlate workflow diagnostics | UC-010, UC-015 |

Every initial user story is covered by at least one use case. If a story changes, its related use cases and acceptance criteria should be reviewed together.

## 7. NFR discovery: quality attributes to derive from these use cases

Use cases provide the operating context for NFRs. They do not set the quality targets by themselves. The following are candidate quality concerns surfaced by the flows above; thresholds and constraints must be agreed separately.

| Quality attribute | Use cases that expose it | Questions for measurable scenarios |
|---|---|---|
| Performance | UC-006, UC-007, UC-008, UC-013, UC-014 | How quickly must definition validation, execution acceptance, task dispatch, and execution inspection respond? Under what workflow sizes and load? |
| Reliability / correctness | UC-006, UC-008, UC-009, UC-010, UC-011, UC-012 | Can the engine guarantee that a dependent task never starts before its prerequisites succeed? How are partial failures represented? |
| Observability | UC-010, UC-011, UC-013, UC-014, UC-015 | Which events, timestamps, identifiers, and failure details must be available to diagnose a run? |
| Security and privacy | UC-003, UC-007, UC-013, UC-014, UC-015 | Who may start or inspect executions? Which input values, exception details, or handler outputs must be redacted? |
| Maintainability / extensibility | UC-001, UC-003, UC-005 | How can a new handler or workflow be added without modifying orchestration internals? What dependency boundaries must be preserved? |
| Testability | UC-004, UC-006, UC-008, UC-011 | Can definition rules and execution behavior be tested deterministically without external infrastructure? |
| Interoperability | UC-003, UC-005, UC-007 | Which .NET host models, dependency-injection conventions, and application lifecycles must be supported? |
| Resource efficiency | UC-008, UC-009 | What memory and CPU overhead is acceptable for a workflow with a defined number of tasks and payload sizes? |
| Availability / recovery | UC-005, UC-010, UC-012 | What should happen on graceful host shutdown or process failure? Durable recovery is not currently in the initial scope and must not be assumed. |

### Example quality-attribute scenario template

For each selected NFR, complete the following fields:

- **Source:** Who or what generates the stimulus?
- **Stimulus:** What event or condition occurs?
- **Environment:** Under what operating conditions?
- **Artifact:** Which system component is affected?
- **Response:** What should the system do?
- **Response measure:** How will success be measured?

Example (illustrative, no target invented):  
“When a host application submits a valid workflow containing **N tasks** under **defined load conditions**, the engine accepts the request and returns an execution reference within **T milliseconds at the agreed percentile**.”

The values for N, T, load, and percentile must be established through requirements and workload assumptions; they are not committed here.

## 8. Open decisions and questions

The following decisions have been agreed and are recorded here so that the use cases and subsequent requirements remain traceable. Questions Q-007 through Q-017 remain open and will be resolved before requirements are derived.

### Resolved decisions

#### D-001 — Explicit workflow registration and startup validation

**Decision**
- The host application explicitly registers the known C# workflow definitions with the engine during host configuration.
- During engine startup, the engine validates every registered workflow definition.
- The engine becomes ready to accept workflow execution requests only when all registered definitions pass validation.
- If any registered definition fails validation, engine initialization fails and the engine does not become ready. Actionable validation errors identify the affected definitions.

**Rationale:** This catches definition/configuration problems before execution, gives the host a predictable readiness boundary, and keeps runtime/dynamic workflow registration outside the initial code-first release.

**Affected use cases:** UC-005, UC-006.  
**Status:** Accepted on 16 December 2026.

#### D-002 — Immutable registered workflow definitions; versioning deferred

**Decision**
- A workflow definition becomes immutable once it has been registered and validated by the engine.
- Every execution during that engine instance's lifetime uses the same registered definition; in-place modification is not supported.
- To change a workflow, the developer updates the C# definition and rebuilds/redeploys or restarts the host so the updated definition can be registered and validated.
- Explicit workflow-version identifiers and simultaneous support for multiple versions are outside the initial release.

**Rationale:** Immutability keeps executions consistent and avoids changes to a workflow's tasks or dependencies while it is being used. Deferring explicit version management keeps the initial code-first lifecycle simple.

**Affected use cases:** UC-001, UC-005, UC-006, UC-007.  
**Status:** Accepted on 17 December 2026.

#### D-003 — Workflow-scoped task identifiers

**Decision**
- Each workflow definition has a stable workflow identifier.
- Each task has an identifier that is unique within its own workflow definition.
- The same task identifier may be reused in a different workflow.
- The engine identifies a task using the combination of workflow identifier and task identifier.
- The representation/format of identifiers (for example, strings or GUIDs) remains an implementation decision.

**Rationale:** Workflow-scoped uniqueness provides clear identity and diagnostics without requiring globally unique task names across unrelated workflows.

**Affected use cases:** UC-001, UC-002, UC-006, UC-008, UC-013, UC-014, UC-015.  
**Status:** Accepted on 17 December 2026.

#### D-004 — Type-based task-handler resolution through host DI

**Decision**
- A workflow definition references the C# type of the handler required by each task.
- The host application registers the required handler implementations in its dependency-injection (DI) container.
- The engine resolves handler types through the host's DI container when it invokes tasks.
- Startup validation checks that every referenced handler type is registered and resolvable.
- String-key/name-based handler registries are not part of the initial release.

**Rationale:** Type-based references provide compile-time clarity and fit the code-first .NET integration model, while avoiding a separate string-key registry.

**Affected use cases:** UC-001, UC-003, UC-005, UC-006, UC-008.  
**Status:** Accepted on 17 December 2026.

#### D-005 — Transient task-handler lifetime

**Decision**
- The host registers task-handler types with transient lifetime.
- The engine obtains a fresh handler instance for each task invocation; handler instances are not reused across task invocations or workflow executions.
- The lifetime of a handler's dependencies is governed separately by their registrations and the host DI container's scope rules; transient handler registration does not imply that every dependency is transient.
- Detailed DI scope boundaries and any additional thread-safety constraints will be specified during architecture design.

**Rationale:** A fresh handler instance per invocation reduces accidental state sharing between tasks and executions while preserving the host's control over dependency lifetimes.

**Affected use cases:** UC-003, UC-005, UC-006, UC-008, UC-011.  
**Status:** Accepted on 17 December 2026.

#### D-006 — Strongly typed task input/output contracts with explicit mappings

**Decision**
- Each task handler declares a strongly typed input contract and, where applicable, a strongly typed output contract using C# types.
- Workflow Authors explicitly declare output-to-input mappings in the code-first C# workflow definition.
- Startup validation checks that mapped source-output and destination-input types are compatible before the engine becomes ready.
- Every required input must have an explicit upstream mapping or an explicitly configured value.
- Optional inputs and default values must be declared explicitly in the input contract; the engine must not silently treat a missing required value as an optional/default value.
- The initial release does not support dynamic key-value input/output contracts, string/path-based runtime property mapping, or implicit type conversions.
- At execution time, the engine transfers the actual output values through the previously declared and validated mappings. This runtime data transfer does not make the mapping model dynamic.

**Rationale:** Strongly typed contracts provide compile-time clarity and make data relationships easier to understand and validate. Explicit mappings avoid string/path configuration and reduce runtime ambiguity while preserving normal execution-time data transfer.

**Affected use cases:** UC-001, UC-002, UC-006, UC-009.  
**Status:** Accepted on 19 December 2026.

### Remaining open questions

7. **Dependency semantics:** Must every prerequisite succeed before a dependent task starts? Are order-only dependencies distinct from data dependencies?
8. **Execution ordering:** When several tasks are eligible, what deterministic selection order is used? The initial release does not assume parallel execution.
9. **Failure policy:** Does one task failure stop the entire workflow immediately, or may independent tasks continue? How are dependent and untouched tasks represented?
10. **Execution API semantics:** Does the start call run work inline or return after accepting work? What does the host observe if execution fails immediately?
11. **Execution state model:** What exact workflow/task states and transitions are supported? Which states are terminal?
12. **Persistence and durability:** Is execution state in-memory for the first increment, or must it survive host restart? Durable recovery is not approved as an initial-release feature.
13. **Host lifecycle:** What happens during graceful shutdown while a task is running? This is not the same as crash recovery.
14. **Inspection contract:** Is lookup by execution reference sufficient initially? Which fields and task details must be exposed?
15. **Diagnostics and sensitive data:** Which exceptions, stack details, inputs, outputs, and correlation identifiers may be recorded or shown?
16. **Access control:** Is execution inspection restricted by the host application's authorization model, or does the engine need its own authorization contract?
17. **Workload assumptions:** What are the expected maximum tasks per definition, executions per host, payload sizes, and execution durations? These are needed before setting performance/resource targets.

## 9. Review checklist

Before approving this use-case catalogue:

- [ ] Confirm that the four actors and their responsibility boundaries are still correct.
- [ ] Confirm that every initial user story has appropriate use-case coverage.
- [ ] Confirm that the main success and important failure paths are represented.
- [ ] Resolve the open decisions that block functional requirements.
- [ ] Select the quality attributes that matter for the initial release.
- [ ] Write measurable NFR scenarios separately from this document.
- [ ] Keep all future use cases out of the initial implementation unless scope is explicitly revised.

**Next step:** Resolve questions Q-007 through Q-017, then baseline the use cases and derive functional requirements and measurable quality-attribute scenarios from the approved set.
