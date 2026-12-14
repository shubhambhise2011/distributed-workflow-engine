# Project Motivation

> **Read this first:** This repository is an independent engineering-learning and portfolio project. It is not a claim that the workflow-engine concept is new, and it is not currently intended to compete with established workflow products.

## Why build another workflow engine?

Workflow orchestration is already a well-established software category. Products such as [Elsa Workflows](https://docs.elsaworkflows.io/), [Temporal](https://docs.temporal.io/), and [Hangfire](https://docs.hangfire.io/en/latest/) solve related problems. Elsa is particularly relevant because it is a .NET workflow platform and already provides many capabilities that overlap with, and extend beyond, this project's planned initial scope.

We are deliberately building a smaller engine ourselves because **using an existing framework and engineering one from first principles teach different things**.

Integrating Elsa into an application would be a valid way to deliver workflow functionality. Building a bounded implementation of our own gives us the opportunity to understand the domain model, runtime responsibilities, execution lifecycle, component boundaries, failure behavior, and architectural trade-offs behind that functionality.

The purpose is not to claim that we have invented workflow orchestration or built something better than Elsa. The purpose is to learn by designing, implementing, testing, reviewing, and explaining a working system.

## What we want to learn and demonstrate

This project is a practical exercise in applying software architecture and engineering principles, including:

- **Domain modeling:** distinguish workflow definitions, tasks, task handlers, workflow executions, and execution states.
- **Separation of responsibilities:** keep the orchestration engine separate from the business or technical operations performed by task handlers.
- **Dependency-aware execution:** represent task relationships, validate definitions, and coordinate tasks according to their dependencies.
- **Runtime design:** turn a reusable workflow definition into an individual execution and manage its lifecycle.
- **Extensibility and integration:** define clear contracts so a .NET host application can supply handlers and start a known workflow.
- **Quality attributes:** reason about reliability, maintainability, testability, and observability, then validate those qualities through tests and design decisions.
- **Architecture communication:** document boundaries, diagrams, trade-offs, and Architecture Decision Records (ADRs), rather than presenting code without explaining why it is structured that way.

The project is also a practical way to apply ideas from *Fundamentals of Software Architecture: An Engineering Approach* by Mark Richards and Neal Ford. The goal is to apply the concepts thoughtfully, not to reproduce the book or follow a predetermined architecture regardless of requirements.

## What we are building

The initial implementation is intentionally limited:

- A **C#/.NET, code-first** way for developers to describe workflow definitions.
- Developer-provided task handlers that perform the actual business or technical operations.
- Integration with a .NET host application, which starts a known workflow through code.
- A reusable runtime that validates definitions, coordinates task execution based on dependencies, and tracks workflow and task outcomes.
- A **modular monolith** in the first implementation, so the core domain and runtime can be understood and tested without introducing distributed infrastructure prematurely.

A workflow definition describes a reusable process. A workflow execution is one actual run of that definition. The engine coordinates the work; the task handlers perform it.

The detailed and evolving scope is maintained in the [System Overview](docs/requirements/system.md) and [User Stories](docs/requirements/user-stories.md). Those documents, together with later use cases, requirements, tests, and architecture decisions, define what is actually in scope. This motivation document explains *why* we are building it; it does not override those artifacts.

## What this project is not

To avoid misunderstanding, the current project is:

- **Not a new software category.** Workflow engines and orchestration frameworks already exist.
- **Not an attempt to replace Elsa or Temporal.** We are not pursuing feature parity or claiming superiority over mature platforms.
- **Not a production-ready alternative today.** This is an evolving learning and portfolio implementation; established solutions should be evaluated for real production needs.
- **Not a distributed runtime in its initial form.** The first version is a modular monolith. The word “Distributed” describes the longer-term problem space we may explore, not a capability already delivered.
- **Not a visual workflow designer or a workflow-management service.** Visual authoring and client-facing APIs for creating or modifying definitions are outside the initial scope.
- **Not a feature-count exercise.** We will not add retries, persistence, recovery, scheduling, parallel execution, distributed workers, or other advanced capabilities simply to make the project look bigger. Each future capability must be justified by requirements and architecture reasoning before it is taken on.

If the project remains a single-process workflow library permanently, we should reconsider whether the name “Distributed Workflow Engine” still describes it accurately.

## How we will judge success

Success is not measured by market share, customer adoption, or matching the feature list of an established product. It is measured by the quality of the engineering work and what the implementation demonstrates.

We should be able to show that:

1. The core domain concepts and their responsibilities are clear.
2. A workflow can be defined, validated, executed, and inspected within the agreed initial scope.
3. Task dependencies and execution-state transitions behave predictably and are covered by automated tests.
4. Failures are represented and diagnosed in a deliberate, testable way.
5. The architecture is understandable, modular, and appropriate to the requirements—not more complex than necessary.
6. Important design choices are documented with their context, alternatives, and trade-offs.
7. A reader can follow the reasoning from the problem and requirements through the architecture, implementation, and tests.

A small, well-reasoned, well-tested engine is a better outcome for this project than a large collection of partially implemented features.

## Suggested reading order

If you are exploring this repository, use this order:

1. **Project Motivation** — why this project exists and what it is intended to demonstrate.
2. [System Overview](docs/requirements/system.md) — the problem, system boundary, initial scope, examples, and reference products.
3. [User Stories](docs/requirements/user-stories.md) — the intended users and the outcomes the initial system should support.
4. **Use cases and requirements** — as they are added, these will detail system behavior and measurable quality expectations.
5. **Architecture documents and ADRs** — the proposed structure and the reasoning behind key decisions.
6. **Source code and tests** — the implementation of the agreed design and the evidence that its behavior works.

The guiding principle is simple: **build this to understand and demonstrate good software architecture—not to pretend that an existing problem has never been solved.**
