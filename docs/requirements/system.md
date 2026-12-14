# System Overview — Distributed Workflow Engine

**Document status:** Early product and system concept — for review  
**Version:** 0.3  
**Updated:** 14 December 2026  
**Purpose:** Explain the problem this system solves, how developers work before and after using it, and what belongs inside and outside its initial boundary.

## Contents

- [1. What is the Distributed Workflow Engine?](#1-what-is-the-distributed-workflow-engine)
  - [What does the name mean?](#what-does-the-name-mean)
    - [Distributed](#distributed)
    - [Workflow](#workflow)
    - [Engine](#engine)
- [2. The problem: how developers commonly build multi-step processes today](#2-the-problem-how-developers-commonly-build-multi-step-processes-today)
  - [2.1 Before using a workflow engine](#21-before-using-a-workflow-engine)
  - [2.2 Pain points in this approach](#22-pain-points-in-this-approach)
- [3. What changes when the Distributed Workflow Engine is used?](#3-what-changes-when-the-distributed-workflow-engine-is-used)
  - [3.1 After using the workflow engine](#31-after-using-the-workflow-engine)
  - [3.2 Developer work: before and after](#32-developer-work-before-and-after)
- [4. Example: a Health Monitoring Desktop Tool](#4-example-a-health-monitoring-desktop-tool)
  - [4.1 What the developer needs to build](#41-what-the-developer-needs-to-build)
  - [4.2 Before the engine: custom orchestration inside the desktop application](#42-before-the-engine-custom-orchestration-inside-the-desktop-application)
  - [4.3 After the engine: the application supplies operations, the engine coordinates them](#43-after-the-engine-the-application-supplies-operations-the-engine-coordinates-them)
  - [4.4 The resulting workflow](#44-the-resulting-workflow)
  - [4.5 What work becomes easier for each developer?](#45-what-work-becomes-easier-for-each-developer)
  - [4.6 Example failure: measurement could not be stored](#46-example-failure-measurement-could-not-be-stored)
  - [4.7 What the engine does not take over in this example](#47-what-the-engine-does-not-take-over-in-this-example)
- [5. A simple analogy: the restaurant kitchen](#5-a-simple-analogy-the-restaurant-kitchen)
  - [How the analogy works](#how-the-analogy-works)
  - [One order versus the reusable recipe](#one-order-versus-the-reusable-recipe)
  - [What the analogy does and does not mean](#what-the-analogy-does-and-does-not-mean)
- [6. Reference products and related tools](#6-reference-products-and-related-tools)
  - [6.1 Elsa Workflows — closest .NET reference](#61-elsa-workflows-closest-net-reference)
  - [6.2 Temporal — code-first workflow and execution reference](#62-temporal-code-first-workflow-and-execution-reference)
  - [6.3 Hangfire — related .NET background-job reference](#63-hangfire-related-net-background-job-reference)
  - [6.4 Simulink — visual block-diagram analogy, not a direct competitor](#64-simulink-visual-block-diagram-analogy-not-a-direct-competitor)
  - [6.5 Comparison at a glance](#65-comparison-at-a-glance)
- [7. How our initial project is different](#7-how-our-initial-project-is-different)
  - [Feature comparison matrix](#feature-comparison-matrix)
- [8. System boundary](#8-system-boundary)
  - [5.1 Initial context and boundary sketch](#51-initial-context-and-boundary-sketch)
  - [5.2 Inside the engine boundary](#52-inside-the-engine-boundary)
  - [5.3 Outside the engine boundary](#53-outside-the-engine-boundary)
- [9. What the initial system does not do](#9-what-the-initial-system-does-not-do)
- [10. Expected benefits and how to tell whether the system helps](#10-expected-benefits-and-how-to-tell-whether-the-system-helps)
- [11. Assumptions and open questions](#11-assumptions-and-open-questions)
- [12. How this system description will evolve](#12-how-this-system-description-will-evolve)
- [13. Future scope — possibilities, not initial-release commitments](#13-future-scope-possibilities-not-initial-release-commitments)

## 1. What is the Distributed Workflow Engine?

### What does the name mean?

The name describes three parts of the product:

#### Distributed

"Distributed" describes the longer-term problem space the project is intended to grow into: coordinating tasks whose work may involve different application components, external services, or—if future requirements justify it—separate worker processes or machines.

It is important not to confuse the project name with the first implementation. **The initial version is not a distributed runtime.** It starts as a modular monolith, integrated with a .NET host application. It does not initially promise remote workers, multi-node execution, message brokers, or distributed recovery. The word "Distributed" expresses the intended direction, not a capability already delivered.

If the project remains a single-process workflow library in the long term, we should reconsider whether the name accurately describes the product.

#### Workflow

A "workflow" is the process definition: a set of tasks, the relationships and dependencies between them, the data they exchange, and the rules that determine what should happen next.

It is more than a list of method calls. A workflow describes how multiple operations form one larger process. For the initial release, developers express that definition in C# code.

#### Engine

An "engine" is the reusable runtime that takes a workflow definition and manages an actual execution of it. It validates the definition, determines which tasks are eligible, invokes the application's task handlers, receives their outcomes, and tracks the workflow and task states.

The engine is not one magic class or a collection of business methods. It is a reusable software capability that may be implemented using multiple classes and services behind a clear .NET integration interface.

**Putting the three words together:** The Distributed Workflow Engine is intended to be a reusable runtime for defining and coordinating multi-step workflows, with a longer-term direction toward coordinating work across distributed components or workers. The first milestone builds the core code-first workflow model and execution coordinator inside a modular monolith.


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


## 5. A simple analogy: the restaurant kitchen

A useful way to understand the Distributed Workflow Engine is to compare it with a restaurant kitchen.

Imagine a restaurant receives an order. Preparing it requires several activities: preparing ingredients, cooking, assembling, checking, and packaging. Some activities must happen before others. Someone must coordinate the work so that the right activity happens at the right time.

| Restaurant kitchen | Distributed Workflow Engine |
|---|---|
| Recipe or preparation plan | **Workflow definition** — describes tasks and their relationships |
| Kitchen station or cook performing one operation | **Task handler** — application code that performs one task |
| Kitchen manager coordinating preparation | **Workflow engine** — validates the plan, determines which task is eligible, invokes handlers, and tracks progress |
| One customer's order / order ticket | **Workflow execution** — one run of a workflow definition |
| Order preparation status | **Execution state** — workflow-level and task-level outcomes |
| Completed or failed preparation step | **Task outcome** — success or failure reported by a handler |

### How the analogy works

**Without a workflow engine:** Each application is like a restaurant where every chef has to coordinate the whole kitchen while also preparing the food. The preparation order, checks, exception handling, and order status are handled through custom code. As the process grows, coordination logic becomes difficult to maintain.

**With a workflow engine:** The developer defines the preparation plan once. The application supplies the operations that perform the work. The engine acts like the kitchen manager: it follows declared dependencies, calls the appropriate task handlers, receives their outcomes, and records the progress of that order.

A kitchen should not assemble a dish before its required cooking step has completed. Similarly, the engine should not start a dependent task until its prerequisite has succeeded.

### One order versus the reusable recipe

A recipe is not the same as an order being prepared:

- **Workflow definition = recipe:** the reusable plan.
- **Workflow execution = one order:** one particular run of that plan, with its own execution identity and outcomes.

The same workflow definition can be executed many times with different input. Each execution is tracked separately.

### What the analogy does and does not mean

The kitchen manager does not cook every dish. Likewise, the engine does not perform the application's business operations. Task handlers do that work; the engine coordinates them.

The engine also does not invent the business process. Developers define the process and its dependencies. The engine follows those rules and manages the execution.

This analogy explains orchestration; it does not prescribe a particular technical architecture.

## 6. Reference products and related tools

The project is informed by existing workflow and execution tools. They provide useful examples of established concepts and help clarify what this project is—and is not—trying to build.

These products are not all direct competitors. Some are close workflow-engine references, while others are adjacent tools that demonstrate only part of the idea.

### 6.1 Elsa Workflows — closest .NET reference

[Elsa Workflows](https://docs.elsaworkflows.io/) is an open-source set of .NET libraries that adds workflow capabilities to .NET applications. Its documentation describes defining workflows programmatically in .NET code, visually through Elsa Studio, or declaratively using JSON. It also supports extensibility through custom activities.

**What is relevant to our project**
- Workflows are made from reusable activities.
- Developers can define workflows in .NET code.
- The engine executes the workflow structure.
- Custom activities can represent application-specific operations.

**How it relates to our initial scope**

Elsa is a close reference for embedding workflow capabilities in .NET software. It is broader than the first milestone planned for this project, which is deliberately limited to a code-first engine and its core execution model. We are not attempting to reproduce Elsa's visual designer or its full feature set.

Official reference: [Elsa Workflows documentation](https://docs.elsaworkflows.io/).

### 6.2 Temporal — code-first workflow and execution reference

[Temporal](https://docs.temporal.io/) is a workflow orchestration and durable-execution platform. Its documentation distinguishes a **Workflow Definition** (the code describing the process) from a **Workflow Execution** (one particular run). Individual operations can be implemented as Activities and invoked as steps in a workflow.

Temporal also provides durable execution capabilities, including persisted execution history and recovery behavior that go beyond the initial scope of this project.

**What is relevant to our project**
- A workflow is defined in code.
- Individual operations are separated into activities.
- A workflow definition can be executed many times.
- Each execution has its own identity and lifecycle.
- The runtime coordinates steps and collects their results.

**How it relates to our initial scope**

Temporal is a strong conceptual reference for code-defined workflows, task/activity boundaries, and the difference between a reusable definition and an individual execution. However, Temporal is a mature durable-execution platform. The first version of our project does not promise Temporal's distributed workers, durable recovery, event history, or automatic retry guarantees.

Official references: [Temporal Workflows](https://docs.temporal.io/workflows), [Temporal Activities](https://docs.temporal.io/activities), and [Durable Execution](https://docs.temporal.io/durable-execution).

### 6.3 Hangfire — related .NET background-job reference

[Hangfire](https://docs.hangfire.io/en/latest/) is a .NET framework for running method calls as background jobs. Its documented job types include fire-and-forget, delayed, and recurring jobs, with processing and storage components.

**What is relevant to our project**
- A developer can submit method-based work for execution.
- Jobs have identifiable processing and lifecycle information.
- Background execution is separated from the original request path.

**How it differs from our initial focus**

Hangfire is primarily a background-job processing framework. Our project focuses on defining a multi-step workflow and coordinating tasks according to dependencies between them. Hangfire is therefore an adjacent reference, not a one-to-one comparison.

Official reference: [Hangfire documentation](https://docs.hangfire.io/en/latest/).

### 6.4 Simulink — visual block-diagram analogy, not a direct competitor

[MathWorks Simulink](https://www.mathworks.com/products/simulink.html) is a graphical modeling and simulation environment. Users build block diagrams by connecting blocks; the blocks and signal connections describe a model that the simulation engine evaluates.

**What is visually similar**
- A process or model is represented as connected blocks.
- Individual blocks represent operations or components.
- Connections express relationships between blocks.
- A runtime engine interprets or evaluates the resulting model.

**How it differs**

Simulink is designed for model-based design and simulation of dynamic systems. Its blocks represent model components and its connections carry signals. The Distributed Workflow Engine is intended to coordinate application task handlers and manage workflow executions. It is not a mathematical modeling or simulation tool.

Simulink is useful as a visual analogy for understanding blocks and connections, but it should not be described as a direct competitor to this project.

Official references: [Simulink models and block diagrams](https://www.mathworks.com/help/simulink/slref/simulink-concepts-models.html) and [Connecting blocks](https://www.mathworks.com/help/simulink/ug/connect-blocks.html).

### 6.5 Comparison at a glance

| Product / tool | Main purpose | Useful concept to learn | Relationship to this project |
|---|---|---|---|
| Elsa Workflows | Workflow capabilities for .NET applications | .NET workflow definitions, activities, extensibility, code and visual authoring | Closest .NET reference |
| Temporal | Workflow orchestration and durable execution | Workflow definitions, executions, activities, execution history and recovery | Closest broader orchestration reference |
| Hangfire | .NET background job processing | Method invocation as jobs, job lifecycle, delayed and recurring execution | Adjacent background-processing reference |
| Simulink | Visual modeling and simulation of dynamic systems | Blocks, connections, and an engine that evaluates a connected model | Visual analogy, not a direct competitor |

## 7. How our initial project is different

We should be precise here: Elsa and Temporal already provide mature workflow capabilities. This project is not claiming to be more capable or to replace them. The purpose is to build and understand a focused workflow engine, making its requirements, execution behavior, and architectural decisions explicit.

The initial project scope is:

- **Code-first:** developers define workflows in C#.
- **.NET-focused:** the initial engine is designed to be integrated with a .NET host application.
- **Modular monolith:** the first implementation does not require a distributed deployment.
- **Task-handler based:** application code implements individual operations; the engine coordinates their invocation.
- **Dependency-aware:** the workflow definition describes which tasks depend on which other tasks.
- **Execution-aware:** the engine tracks workflow-level and task-level outcomes so that a run can be understood.
- **Intentionally limited:** the first version focuses on the core definition, validation, coordination, invocation, and tracking lifecycle.

### Feature comparison matrix

The table compares the agreed initial scope of this project with four related products. It is a feature-orientation guide, not a claim that these products are identical or interchangeable.

**Legend**

- **✓** — The capability is documented as supported.
- **◐** — The capability is available in a limited form or has related but different semantics.
- **—** — Not a core capability, or not part of the product's relevant scope.
- ***** — For our project, this means an agreed initial-release target; it is **planned, not implemented yet**.

| Capability / parameter | Our Project (initial target) | Elsa Workflows | Temporal | Hangfire | Simulink |
|---|:---:|:---:|:---:|:---:|:---:|
| Define workflows programmatically in code | ✓* | ✓ | ✓ | — | — |
| Native C# / .NET development | ✓* | ✓ | ✓ | ✓ | — |
| Reusable developer-defined task / activity units | ✓* | ✓ | ✓ | ◐ | ◐ |
| Multi-step orchestration with task dependencies / control flow | ✓* | ✓ | ✓ | ◐ | — |
| Separate reusable workflow definition from an individual execution | ✓* | ✓ | ✓ | — | ◐ |
| Workflow / task execution status and inspection | ✓* | ✓ | ✓ | ✓ | ◐ |
| Durable workflow state, recovery, and replay after failure | — | ◐ | ✓ | — | — |
| Distributed execution across worker processes or nodes | — | ✓ | ✓ | ✓ | ◐ |
| Visual workflow / activity designer | — | ✓ | — | — | — |
| API to create or publish workflow definitions at runtime | — | ✓ | — | — | — |
| Scheduled or recurring workflow / job triggers | — | ✓ | ✓ | ✓ | — |
| Visual connected-block modeling | — | ✓ | — | — | ✓ |
| Mathematical / system simulation of a connected model | — | — | — | — | ✓ |

**How to interpret the comparison**

- **Our Project:** The check marks describe the initial product target agreed for this project. They do not mean the features have already been implemented. Visual authoring, runtime definition management APIs, distributed workers, scheduling, and durable recovery are outside the initial release.
- **Elsa Workflows:** A .NET workflow library/platform with code and visual authoring, workflow definitions and instances, runtime management, API-based definition management, and distributed-hosting options. Persistence and distributed runtime configuration affect the exact recovery and deployment behavior.
- **Temporal:** A code-first workflow platform with a .NET SDK, Activities, Workers, workflow execution history, durable execution, and distributed worker execution. Its client API starts and interacts with executions; workflow definitions are application code rather than visual definitions managed through a runtime workflow designer.
- **Hangfire:** A .NET background-job framework for invoking methods, tracking jobs, scheduling recurring work, and processing jobs across multiple server instances. It offers job continuations, but it is not a general first-class workflow-definition and dependency-graph model in the same sense as Elsa or Temporal.
- **Simulink:** A graphical block-diagram modeling and simulation environment. Its blocks and signal lines are visually similar to connected workflow nodes, but the connections describe signals and model relationships, not application-task prerequisite scheduling. It is included as a visual analogy, not as a direct workflow-engine competitor.

**Official product documentation**

- [Elsa Workflows — code and visual workflow authoring](https://docs.elsaworkflows.io/), [concepts](https://docs.elsaworkflows.io/getting-started/concepts), [API and client](https://docs.elsaworkflows.io/guides/api-client), and [distributed hosting](https://docs.elsaworkflows.io/hosting/distributed-hosting).
- [Temporal — .NET SDK](https://docs.temporal.io/develop/dotnet), [Workflows](https://docs.temporal.io/workflows), [Activities](https://docs.temporal.io/activities), and [Durable Execution](https://docs.temporal.io/durable-execution).
- [Hangfire documentation](https://docs.hangfire.io/en/latest/).
- [MathWorks Simulink — models and block diagrams](https://www.mathworks.com/help/simulink/slref/simulink-concepts-models.html).

The comparison is about scope, not a statement that the tools are interchangeable. Their detailed capabilities, deployment models, and guarantees differ.

## 8. System boundary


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

## 9. What the initial system does not do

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

## 10. Expected benefits and how to tell whether the system helps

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

## 11. Assumptions and open questions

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

## 12. How this system description will evolve

This document describes the product concept and the initial system boundary. It is not the final architecture.

- **After user-story review:** confirm the user roles, pain points, and value expected from the system.
- **After use-case work:** refine the interactions, normal flows, alternative paths, and failure behavior.
- **After functional requirements:** make the engine's responsibilities and external contracts more precise.
- **After non-functional requirements:** assess operational expectations such as reliability, performance, security, and recovery.
- **During architecture design:** refine the internal blocks into logical components, define deployment choices, and record important trade-offs in ADRs.

The diagrams are deliberately rough at this stage. They should be revised when validated user needs and requirements provide better information.


## 13. Future scope — possibilities, not initial-release commitments

The following ideas may be explored after the initial code-first engine is working and its requirements have been validated. They are not part of the current implementation commitment.

- **Visual workflow designer:** a Simulink-like canvas where developers can arrange task blocks and define dependencies. It should produce the same underlying workflow definition model as code-first authoring rather than require a separate execution engine.
- **Client-facing workflow management API/plugin:** allow authorized client applications to create, add, or modify workflow definitions. This requires separate decisions about authentication, authorization, validation, versioning, compatibility, and audit history.
- **Distributed execution:** execute tasks using separate worker processes or machines if real throughput, isolation, or availability requirements justify it.
- **Durable execution and recovery:** persist workflow progress and define restart/recovery semantics.
- **Retry, resume, cancellation, and compensation:** define explicit failure-recovery behavior for appropriate task types and business processes.
- **Parallel task execution:** allow independent tasks to execute concurrently when dependency rules permit and resource constraints are understood.
- **Scheduling and event triggers:** start workflows from schedules or supported events rather than only from application code.
- **Operational dashboard:** provide a dedicated user interface for inspecting and managing workflow executions if operational users demonstrate a need for it.

Future capabilities should be prioritized from user pain points and measurable requirements. They should not be added simply to match the feature lists of existing platforms.
