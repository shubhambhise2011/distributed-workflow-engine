# System Overview — Distributed Workflow Engine

**Document status:** Early product and system concept — for review  
**Version:** 0.2  
**Updated:** 14 December 2026  
**Purpose:** Explain the problem this system solves, how developers work before and after using it, and what belongs inside and outside its initial boundary.

## 1. What is the Distributed Workflow Engine?

The **Distributed Workflow Engine** is a reusable .NET workflow-orchestration capability. It helps application developers define, coordinate, and track multi-step processes without writing and maintaining the same sequencing, dependency, and execution-tracking logic inside every application.

A workflow is a set of tasks arranged according to relationships and dependencies. Each task represents an operation that the host application needs to perform. The application or its libraries provide the code that performs those operations; the engine coordinates when each operation should run and records how the workflow progresses.

For the initial release:

- Developers define workflows in **C# code**.
- Developers implement the task handlers that perform the actual business or technical operations.
- A .NET host application integrates the engine and starts a known workflow through code.
- The engine validates workflow definitions, coordinates task execution according to dependencies, and tracks workflow and task outcomes.
- Developers and operations users need a way to inspect execution outcomes and investigate failures. The precise inspection experience remains to be designed.

**Important naming clarification:** *Distributed Workflow Engine* is the project name and long-term direction. It does not mean that the first version will already run distributed workers or require a distributed deployment. The agreed starting point is a modular monolith. Distributed execution can be considered later if real requirements justify it.

The engine is not the desktop application, web application, or business product that an end user interacts with. It is a reusable capability that helps the developers of those applications coordinate multi-step work.

## 2. The problem: how developers commonly build multi-step processes today

Consider an application that must perform several operations in a particular order. Without a dedicated workflow engine, the application developer often writes the orchestration directly inside application services, event handlers, background jobs, or long methods.

A typical implementation may look like this:

1. The application receives an event or user action.
2. An application service calls the first operation.
3. It checks the result and decides which operation to call next.
4. It passes data manually from one method to another.
5. It handles exceptions and decides whether later operations should continue.
6. It updates application-specific status fields.
7. It writes logs at different points so that somebody can reconstruct what happened later.

The code that performs the business operations and the code that coordinates those operations can become tightly mixed.

### 2.1 Before using a workflow engine

```mermaid
flowchart TD
    A["Application event or user action"] --> B["Large application service / custom orchestration code"]
    B --> C["Call operation A"]
    C --> D{"Did A succeed?"}
    D -->|Yes| E["Call operation B"]
    D -->|No| X["Custom error handling"]
    E --> F{"Did B succeed?"}
    F -->|Yes| G["Call operation C"]
    F -->|No| Y["More custom error handling"]
    G --> H["Update application-specific status"]
    H --> I["Write application-specific logs"]
    X --> J["Application-specific failure outcome"]
    Y --> J
```

The example is intentionally simplified. In a real application, the sequence may be spread across multiple classes, event handlers, callbacks, or background processes.

### 2.2 Pain points in this approach

| Developer pain point | What it causes |
|---|---|
| Orchestration is mixed with business logic | Developers must understand both the operation and the sequencing code to make a change |
| Dependencies are hidden in method calls and conditions | It is difficult to see the complete process and verify that steps run in the right order |
| Every application implements its own coordination logic | Similar sequencing and status-handling code is repeated |
| Failure handling is implemented differently in different places | Execution behavior becomes inconsistent and harder to test |
| Execution state is spread across custom flags and logs | Developers spend time reconstructing which step ran and what happened |
| Reusing an operation also requires copying orchestration glue | Reuse is harder than simply sharing the business operation |

The problem is not that developers cannot write this code. The problem is that every application may have to repeatedly build, test, and maintain infrastructure around the actual business operations.

## 3. What changes when the Distributed Workflow Engine is used?

The engine separates two responsibilities:

- **The application owns the operations.** Its developers implement task handlers that perform the required work, such as reading a device, validating data, saving a record, or sending a notification.
- **The engine owns the orchestration.** It validates the workflow definition, understands task dependencies, coordinates the task lifecycle, and tracks execution outcomes.

The developer still writes code. The difference is that the developer expresses the process as a workflow definition instead of hand-writing all the sequencing and tracking machinery around it.

### 3.1 After using the workflow engine

```mermaid
flowchart TD
    A["Application event or user action"] --> B[".NET host application"]
    B --> C["Start a code-defined workflow"]
    C --> D["Distributed Workflow Engine"]
    D --> E["Validate workflow definition"]
    E --> F["Coordinate tasks using declared dependencies"]
    F --> G["Invoke application-provided task handlers"]
    G --> H["Track workflow and task outcomes"]
    H --> I["Expose execution information for inspection"]
    G --> J["Application business operations and external services"]
```

### 3.2 Developer work: before and after

| Concern | Before the engine | With the engine |
|---|---|---|
| Describe the process | Hand-written method calls, conditions, and callbacks | A C# workflow definition |
| Define task order | Embedded in control flow | Explicit task dependencies |
| Perform business operations | Application methods mixed with coordination code | Application-provided task handlers |
| Pass work between steps | Manually wired through orchestration code | Expressed through the workflow's task relationships and data contracts |
| Validate process structure | Often discovered through tests or runtime failures | Workflow-definition validation is an engine responsibility |
| Track progress | Application-specific flags and custom logging | Consistent workflow and task execution state |
| Investigate a failure | Reconstruct the run from scattered code and logs | Inspect the execution and identify the affected task and recorded outcome |

The engine does not eliminate the need for good business logic, testing, or application integration. It aims to reduce repeated orchestration work so developers can focus more on the operations and business rules that make their application valuable.

## 4. Example: a Health Monitoring Desktop Tool

To make the purpose more concrete, imagine a developer building a **Health Monitoring Desktop Tool** in C#/.NET.

The desktop application connects to a supported health-measurement device, receives readings, displays information to the user, stores measurement history, and may notify the user or a care professional when a configured rule is met.

This is an illustrative software example, not a medical decision-making specification. The engine coordinates the software steps; it does not diagnose a person or decide what a medically appropriate threshold should be.

### 4.1 What the developer needs to build

When a new measurement arrives, the application may need to perform these operations:

1. **Read measurement:** receive a measurement from the device or device integration.
2. **Validate measurement:** check that the reading is present, structurally valid, and within the application's accepted data format.
3. **Normalize measurement:** convert units or normalize the data representation when required.
4. **Store measurement:** save the accepted measurement to the application's data store.
5. **Evaluate configured rules:** compare the measurement with application-configured alert rules.
6. **Create notification:** prepare a notification when a configured rule indicates that one should be raised.
7. **Update desktop view:** refresh the relevant part of the desktop application.

Some operations may be optional or may vary by product. The example focuses on how a developer can coordinate them.

### 4.2 Before the engine: custom orchestration inside the desktop application

Without a workflow engine, the developer may write a large method in the desktop application's service layer. That method reads the measurement, validates it, calls normalization, stores it, evaluates rules, prepares notifications, updates status, and handles errors at each step.

```mermaid
flowchart TD
    A["Device sends a new measurement"] --> B["Desktop app event handler"]
    B --> C["Custom service method"]
    C --> D["Read and validate measurement"]
    D --> E{"Valid?"}
    E -->|No| F["Write custom error / reject reading"]
    E -->|Yes| G["Normalize measurement"]
    G --> H["Save to database"]
    H --> I["Evaluate alert rules"]
    I --> J{"Notification required?"}
    J -->|Yes| K["Create and send notification"]
    J -->|No| L["Skip notification"]
    K --> M["Update desktop UI and status"]
    L --> M
    F --> N["Application-specific failure handling"]
```

As more features are added, the same application service may accumulate more conditions and responsibilities. For example, the developer may add device-specific validation, different storage behavior, multiple notification channels, audit records, or additional reporting steps.

The developer must maintain the control flow and execution-state behavior as well as the actual health-application operations.

### 4.3 After the engine: the application supplies operations, the engine coordinates them

With the Distributed Workflow Engine, the developer still implements the operations, but makes them available as task handlers. The developer then defines the workflow in C# and declares the dependency relationships.

**Illustrative workflow definition (conceptual, not a final API):**

```csharp
// Conceptual illustration only.
// Actual workflow and task-handler APIs will be designed later.

var healthMeasurementWorkflow = new WorkflowDefinition("HealthMeasurement")
    .AddTask("ReadMeasurement", readMeasurementHandler)
    .AddTask("ValidateMeasurement", validateMeasurementHandler)
    .AddTask("NormalizeMeasurement", normalizeMeasurementHandler)
    .AddTask("StoreMeasurement", storeMeasurementHandler)
    .AddTask("EvaluateRules", evaluateRulesHandler)
    .AddTask("CreateNotification", createNotificationHandler)
    .AddTask("UpdateDesktopView", updateDesktopViewHandler)
    .DependsOn("ValidateMeasurement", "ReadMeasurement")
    .DependsOn("NormalizeMeasurement", "ValidateMeasurement")
    .DependsOn("StoreMeasurement", "NormalizeMeasurement")
    .DependsOn("EvaluateRules", "StoreMeasurement")
    .DependsOn("CreateNotification", "EvaluateRules")
    .DependsOn("UpdateDesktopView", "StoreMeasurement");
```

The example is meant to communicate the idea of a code-defined workflow. It is not a committed method signature, library API, or final syntax.

### 4.4 The resulting workflow

```mermaid
flowchart TD
    A["Device sends a new measurement"] --> B["Health Monitoring Desktop App"]
    B --> C["Start HealthMeasurement workflow"]
    C --> D["Distributed Workflow Engine"]
    D --> E["ReadMeasurement task handler"]
    E --> F["ValidateMeasurement task handler"]
    F --> G["NormalizeMeasurement task handler"]
    G --> H["StoreMeasurement task handler"]
    H --> I["EvaluateRules task handler"]
    I --> J{"Notification required?"}
    J -->|Yes| K["CreateNotification task handler"]
    J -->|No| L["No notification task required"]
    K --> M["UpdateDesktopView task handler"]
    L --> M
    D -.-> N["Track workflow and task execution outcomes"]
    N -.-> O["Make execution details available for inspection"]
```

The exact branching semantics and whether optional tasks are represented as conditional tasks are still to be specified. This sketch communicates the intended separation of concerns, not final execution rules.

### 4.5 What work becomes easier for each developer?

| User | Without the engine | With the engine | Expected improvement |
|---|---|---|---|
| Workflow Author | Maintains a large method that mixes the measurement process with sequencing and failure checks | Defines the measurement process in C# and declares dependencies between tasks | Process structure is easier to read, review, and change |
| Task Handler Developer | Implements the operation and may also need to understand how it is sequenced with other operations | Implements a handler against the engine contract and tests its operation separately | Less coupling between business operations and orchestration |
| Host Application Integrator | Wires custom service calls and status handling into the desktop application's event flow | Initializes the engine and starts the named workflow when a measurement arrives | Less application-specific orchestration plumbing |
| Workflow Operations Engineer | Searches through application logs and custom status flags to reconstruct a failed measurement process | Uses the execution reference and task-level outcomes to locate the failed step and its diagnostic details | Faster, more consistent execution diagnosis |

### 4.6 Example failure: measurement could not be stored

Suppose the measurement is read and validated, but the storage operation fails.

**Without the engine:** The developer's custom service method must decide what to do next, update application-specific status, prevent inappropriate later calls, and log enough information for later investigation. This behavior may be different in another application.

**With the engine:** The storage task handler reports its outcome to the engine. The engine records the task outcome and applies the workflow's defined dependency rules so that dependent tasks do not run as though storage had succeeded. The workflow's final outcome and the affected task can be inspected.

The exact treatment of independent tasks, retries, compensation, and resuming execution is not promised in the initial release; those behaviors require separate requirements and design.

### 4.7 What the engine does not take over in this example

The Health Monitoring Desktop Tool remains responsible for:

- The desktop user interface and user experience.
- Device connectivity, drivers, and device-specific protocols.
- Health-domain rules and the meaning of measurements.
- Deciding which thresholds or alert policies are appropriate for the product.
- Implementing the actual operations in task handlers.
- Its business data model and user access rules.

The Distributed Workflow Engine is responsible for coordinating the defined sequence of task handlers, applying dependency rules, tracking execution outcomes, and making those outcomes inspectable.

## 5. System boundary

The engine is a reusable capability within a larger application environment. The boundary is drawn around the responsibilities that should be shared across applications, not around every piece of software involved in a workflow.

### 5.1 Initial context and boundary sketch

```mermaid
flowchart LR
    subgraph USERS["Product users"]
        WA["Workflow Author"]
        TH["Task Handler Developer"]
        HI["Host Application Integrator"]
        OP["Workflow Operations Engineer"]
    end

    subgraph HOST["Outside — host application"]
        APP[".NET desktop / service application"]
        DEF["C# workflow definitions"]
        HANDLERS["Application-owned task handlers"]
        UI["Application UI and business rules"]
    end

    subgraph ENGINE["Inside — Distributed Workflow Engine"]
        API[".NET integration contract"]
        VALIDATION["Definition validation"]
        ORCHESTRATION["Task dependency and execution coordination"]
        INVOCATION["Task invocation and outcome handling"]
        TRACKING["Workflow and task execution tracking"]
        INSPECTION["Execution inspection information"]
    end

    EXT["External devices, services, and data sources"]
    PERSIST["Persistence mechanism — to be decided"]

    WA --> DEF
    TH --> HANDLERS
    HI --> APP
    OP --> INSPECTION

    DEF --> APP
    HANDLERS --> APP
    UI --> APP
    APP <--> API
    API --> VALIDATION --> ORCHESTRATION --> INVOCATION --> TRACKING --> INSPECTION
    INVOCATION --> HANDLERS
    HANDLERS <--> EXT
    PERSIST -.-> TRACKING
```

### 5.2 Inside the engine boundary

| Responsibility | What it means |
|---|---|
| .NET integration contract | Gives a host application a supported way to configure the engine, provide definitions/handlers, and request execution |
| Workflow definition validation | Checks that a workflow is structurally valid before it is run |
| Dependency coordination | Determines which tasks are eligible based on declared relationships and execution outcomes |
| Task invocation | Invokes the application-provided handler for an eligible task |
| Outcome handling | Receives task success or failure outcomes and applies workflow execution rules |
| Execution tracking | Maintains workflow-level and task-level execution information |
| Execution inspection information | Makes execution outcomes and relevant diagnostic context available to the host and operations user |

These are high-level responsibilities, not finalized classes, projects, services, or deployment units.

### 5.3 Outside the engine boundary

| Outside responsibility | What owns it |
|---|---|
| Desktop/web UI | The host application |
| Device connectivity and drivers | The host application or its device-integration libraries |
| Business operations performed by tasks | Application-provided task handlers |
| Business rules and domain decisions | The application/product domain |
| External APIs, databases, and devices | The relevant external system and its integration code |
| User authentication and application permissions | The host application unless a future requirement explicitly changes the scope |
| Deployment environment | The application/platform team; topology remains undecided |

The engine may use persistence, but the storage technology and guarantees are still open. The system boundary will be refined when requirements clarify which execution data must survive and how it is accessed.

## 6. What the initial system does not do

The initial release does not:

- Provide a visual drag-and-drop workflow designer.
- Allow external clients or business users to create, add, or modify workflow definitions through a public API.
- Replace the host application's business logic or implement every task's business operation.
- Replace desktop UI frameworks, device drivers, or external services.
- Promise automatic retry, resume, cancellation, compensation, or restart recovery.
- Promise parallel execution of independent tasks.
- Require microservices, distributed worker clusters, Kubernetes, or a message broker.
- Provide advanced scheduling or event-trigger configuration.
- Provide AI-agent orchestration.

These capabilities may be considered later if user needs and requirements justify them.

## 7. Expected benefits and how to tell whether the system helps

The product should be judged by whether it reduces real developer and operator effort, not simply by whether it has a workflow abstraction.

| Intended benefit | What should improve | Evidence to collect later |
|---|---|---|
| Less orchestration code | Less custom sequencing, dependency, and status-handling code in each host application | Compare a representative process implemented with and without the engine |
| Easier process changes | Developers can understand and change task relationships in a workflow definition | Review/change exercise on a sample workflow |
| Better reuse | The same handler can be referenced by more than one workflow | Demonstrate reuse without duplicating handler logic |
| Easier testing | Task handlers and workflow rules can be tested separately | Test setup and execution effort |
| Better execution visibility | Developers can identify which task succeeded or failed | Time needed to locate the cause of a deliberately introduced failure |
| More consistent behavior | Similar dependency and failure rules are applied by the shared engine | Tests demonstrating the same rules across different workflows |

These are intended benefits and candidate measures. Baselines and measurable targets will be defined after we understand the detailed user workflows and requirements.

## 8. Assumptions and open questions

1. Are workflow definitions registered at host startup, loaded on demand, or supported in both ways?
2. Can the host construct an in-memory workflow definition before execution, or must a definition be registered first?
3. How are task inputs and outputs represented and passed?
4. What happens to independent branches when one task fails?
5. Is the first execution model strictly sequential, including when multiple tasks are eligible?
6. What execution information must be available to the Workflow Operations Engineer?
7. Which execution state must be persisted, and for how long?
8. Must running executions survive a host process restart in the first release?
9. How are handler instances created, scoped, and disposed?
10. What happens when a task performs an external side effect but then reports failure?

These questions will be addressed through user stories, use cases, and functional and non-functional requirements before they become architecture decisions.

## 9. How this system description will evolve

This document describes the product concept and the initial system boundary. It is not the final architecture.

- **After user-story review:** confirm the user roles, pain points, and value expected from the system.
- **After use-case work:** refine the interactions, normal flows, alternative paths, and failure behavior.
- **After functional requirements:** make the engine's responsibilities and external contracts more precise.
- **After non-functional requirements:** assess operational expectations such as reliability, performance, security, and recovery.
- **During architecture design:** refine the internal blocks into logical components, define deployment choices, and record important trade-offs in ADRs.

The diagrams are deliberately rough at this stage. They should be revised when validated user needs and requirements provide better information.
