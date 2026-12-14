# Actors and User Profiles

**Document status:** Draft for review  
**Version:** 0.1  
**Date:** 14 December 2026  
**Product:** Distributed Workflow Engine

## 1. Purpose

This document identifies the people and external systems that interact with, support, or benefit from the Distributed Workflow Engine. It describes their backgrounds, responsibilities, goals, and boundaries so that user stories can be written from clear perspectives.

The actor model reflects the agreed initial product direction: **workflow definitions are authored by developers in C# code**. A client application or business user will not create, add, or modify workflow definitions through a client-facing API in the initial release.

## 2. Product Context and Release Boundary

The initial product is intended to be a .NET workflow orchestration capability used by a host application or service.

- A developer defines workflow structure in C# code.
- Developers implement the task handlers that perform business operations.
- A .NET host application integrates and invokes the engine through code.
- Operators and support engineers need to understand execution status and failures. The exact diagnostic interface is not yet selected.
- No visual workflow designer or client-facing workflow-definition API is part of the initial release.

The engine may expose in-process .NET contracts to the host application. This should not be confused with a public HTTP API that allows clients to create or modify workflow definitions.

## 3. Primary Human Actors

### ACT-01 — Workflow Author / .NET Application Developer

**Actor type:** Primary  
**Typical background:** A backend or application developer who works with C# and .NET and owns the business process that needs orchestration. This person understands the application domain and is comfortable expressing application behavior in code.

**Responsibilities**
- Translate an application process into a workflow.
- Define the workflow and its tasks in C# code.
- Specify task dependencies and task-specific configuration.
- Connect task inputs and outputs where the workflow requires data to flow between steps.
- Review workflow definitions and correct invalid structures.
- Maintain workflow definitions as business processes evolve.
- Work with task-handler developers when a new kind of task is required.

**Goals**
- Express a multi-step process clearly in code.
- Ensure tasks run in the required dependency order.
- Catch invalid workflow definitions before they cause runtime failures.
- Reuse existing task handlers rather than reimplementing the same operation.
- Understand how a workflow execution behaved when something goes wrong.

**Needs from the engine**
- A clear code-first authoring model.
- Explicit task and dependency concepts.
- Definition validation with actionable diagnostics.
- A predictable way to invoke a workflow from the host application.
- Identifiable executions and inspectable outcomes.

**Out of scope for this actor in the initial release**
- Creating or editing workflow definitions through a client-facing API.
- Using a visual drag-and-drop workflow designer.
- Managing workflow definitions as a non-developer business user.

### ACT-02 — Task Handler Developer

**Actor type:** Primary  
**Typical background:** A software developer who implements the individual operations that a workflow can execute. This may be the same person as the Workflow Author, or a developer working on a shared library of reusable task handlers.

**Responsibilities**
- Implement task handlers for specific business or technical operations.
- Define the inputs a handler needs and the result it produces.
- Handle expected business outcomes and unexpected technical errors.
- Make handler behavior suitable for invocation by the workflow engine.
- Register or make handlers available to the engine using the supported extension mechanism.
- Write tests for handler behavior and edge cases.
- Maintain handlers when dependent services or business rules change.

**Goals**
- Implement task behavior without needing to modify the engine's orchestration internals.
- Reuse a handler across multiple workflow definitions.
- Keep business-operation code separate from dependency scheduling and execution-state management.
- Diagnose handler failures using the execution context supplied by the engine.

**Needs from the engine**
- A documented task-handler contract.
- A clear mechanism for registering and resolving handlers.
- A defined way to supply task inputs and capture outputs.
- A predictable error-reporting boundary.
- Testability without requiring an entire workflow or production infrastructure.

**Out of scope for this actor in the initial release**
- Controlling the engine's internal scheduling algorithm.
- Directly changing another task's execution state.
- Building a distributed worker deployment.

### ACT-03 — Host Application Integrator / Platform Developer

**Actor type:** Primary  
**Typical background:** A .NET engineer responsible for integrating reusable infrastructure or libraries into an application or service. This role may overlap with the Workflow Author.

**Responsibilities**
- Add the workflow engine to the host application's composition and startup process.
- Configure the engine's required services and dependencies.
- Make workflow definitions and task handlers available to the runtime.
- Invoke workflow executions from appropriate application code.
- Pass the required input or context to a workflow.
- Handle the execution identifier and result returned by the engine.
- Coordinate engine configuration with application deployment and lifecycle.

**Goals**
- Integrate the engine without coupling the host application to its internal implementation.
- Start and track executions through a clear .NET contract.
- Configure the engine consistently across development, test, and production environments.
- Understand which responsibilities belong to the host and which belong to the engine.

**Needs from the engine**
- A clear integration and configuration model.
- Well-defined invocation and result contracts.
- Predictable lifecycle behavior.
- Clear documentation of host responsibilities and engine responsibilities.

**Open design point**
The exact hosting, dependency-injection, and lifecycle contracts will be decided during design. This actor profile does not prescribe a particular .NET hosting package or dependency-injection implementation.

### ACT-04 — Workflow Operator / Support Engineer

**Actor type:** Secondary operational actor  
**Typical background:** An engineer responsible for supporting the application or service that hosts the workflow engine. This person may be an on-call engineer, application support engineer, or production operations engineer. They may not have authored the workflow or its task handlers.

**Responsibilities**
- Check whether a workflow execution is running, completed, or failed.
- Identify which task failed or did not execute.
- Inspect available error details and execution history.
- Correlate an execution with application logs and related incidents.
- Provide useful diagnostic information to the development team.
- Follow the application's operational procedures when a workflow fails.

**Goals**
- Determine what happened during an execution without reading the engine's source code.
- Identify the failed task and the reason for failure.
- Distinguish a task failure from tasks that were not eligible to run.
- Reduce the time required to diagnose workflow-related incidents.

**Needs from the engine**
- Workflow and execution identifiers.
- Workflow-level and task-level status information.
- Timestamps and error details.
- Correlated diagnostic information.
- A documented way to inspect execution state.

**Open design point**
The initial diagnostic experience may be logs, programmatic inspection, or another mechanism. This actor profile establishes the operational need without deciding that a web dashboard or monitoring UI must be built.

## 4. Supporting System Actors

These are external systems or system roles that participate in the workflow lifecycle. They are not human personas.

### SYS-01 — Host Application

The .NET application or service that embeds or initializes the engine and invokes workflow executions. It supplies workflow input and consumes execution identifiers and outcomes through the engine's supported .NET interface.

### SYS-02 — External Service or System

A system that a task handler may call to perform a business or technical operation. Examples could include an internal service, a database-backed application, or a third-party API. The engine does not need to know the details of every external system; task handlers own those integrations.

### SYS-03 — Persistence Provider

A storage implementation may be required to retain workflow definitions or execution state. The persistence technology, durability guarantees, and exact boundary are not decided in this actor document. The provider is a supporting system dependency, not a workflow author.

## 5. Future Actor — Client Application Developer

**Actor type:** Future / excluded from initial release  
**Typical background:** A developer of an application that wants to create, add, or modify workflow definitions without compiling those definitions into the host application's code.

**Future goal**
- Define or modify workflows programmatically through a client-facing API.
- Manage workflow definitions independently from the deployment of the host application, subject to authorization and versioning rules.

**Release boundary**
This actor becomes relevant only when a separately scoped API/plugin capability is introduced. That capability must define authentication, authorization, validation, versioning, compatibility, and change-control rules. None of those are assumed to exist in the initial code-first release.

## 6. Beneficiaries Who Are Not Direct Actors

### Business User / End Customer

A person whose business process is executed by an application that uses the workflow engine. They benefit from reliable and consistent process execution, but they do not directly author, configure, or operate the engine in the initial release.

## 7. Actor Relationships and Notes

- One developer may perform the Workflow Author, Task Handler Developer, and Host Application Integrator roles.
- The Workflow Operator is usually a different operational perspective, even if the same engineering team performs the work.
- External services are called by task handlers; they do not define workflow structure.
- The engine runtime is the system being designed, not an actor.
- Actor roles describe goals and responsibilities, not mandatory job titles or organizational boundaries.

## 8. Questions to Resolve During Use-Case and Requirements Work

1. Is a workflow definition registered at application startup, loaded on demand, or both?
2. Can a host application invoke only pre-defined workflows, or can it construct an in-memory workflow definition in code before execution?
3. What information must be supplied when an execution starts?
4. What execution information must an operator be able to inspect in the first release?
5. Which parts of execution state must survive a host application restart?
6. What level of access control is needed for operational inspection?
7. Which responsibilities belong to the engine and which belong to the host application?
