# Distributed Workflow Engine

A .NET-based workflow orchestration engine for defining, executing, and monitoring multi-step workflows.

> **Start here:** Read [Project Motivation](MOTIVATION.md) before exploring requirements, architecture documents, or source code. This is an independent engineering-learning and portfolio project—not a claim that workflow orchestration is new or an attempt to replace established platforms.

> **Status:** Early design and implementation. The initial milestone focuses on a reliable, understandable foundation before introducing distributed infrastructure.

## Problem Statement

Modern applications often need to execute multi-step workflows involving dependent tasks, retries, failure handling, and execution tracking. When each application implements these capabilities independently, orchestration logic gets duplicated, failure-recovery behavior becomes inconsistent, and it is difficult to understand what happened during an execution.

The **Distributed Workflow Engine** aims to provide a reusable orchestration platform through which applications can define workflows, execute tasks in dependency order, handle failures, and observe execution progress through a well-defined API.

The project will be developed incrementally. It will begin with a modular monolith so that the core domain and execution semantics can be designed and tested without prematurely adding distributed-system complexity.

## Goals

- Define workflows composed of individual tasks.
- Express dependencies between tasks and respect those dependencies during execution.
- Execute eligible tasks in a predictable order.
- Track workflow and task execution states.
- Handle task failures explicitly.
- Introduce configurable retry behavior as the engine evolves.
- Expose workflow definition and execution capabilities through an API.
- Keep the core orchestration logic modular, testable, and maintainable.

## Initial Scope

The first implementation milestones will focus on the core workflow lifecycle:

1. Model workflows and tasks.
2. Represent task dependencies.
3. Validate workflow definitions.
4. Execute tasks according to their dependencies.
5. Track execution status and outcomes.
6. Establish basic failure-handling behavior.
7. Add retry support in a subsequent milestone.

The exact behavior and contracts will be documented as design decisions are made.

## Non-Goals for the Initial Milestone

The initial version will deliberately avoid:

- Microservices and independently deployable services.
- Kubernetes-based deployment or orchestration.
- Distributed worker clusters.
- Message brokers such as RabbitMQ or Kafka.
- External infrastructure such as Redis unless a concrete requirement justifies it.
- Advanced scheduling, prioritization, and time-based triggers.
- Complex AI-agent orchestration.

These may be considered later if requirements and architecture analysis justify them.

## Architectural Direction

The initial architecture is a **modular monolith** built with **C# and .NET**.

The codebase is intended to separate responsibilities across these conceptual areas:

- **API:** Entry point for clients to define and interact with workflows.
- **Application:** Coordinates use cases and workflow execution.
- **Domain:** Contains workflow, task, dependency, and execution concepts and business rules.
- **Infrastructure:** Implements persistence and other external integrations.

This is an initial direction, not a frozen design. Architecture characteristics, component boundaries, and key trade-offs will be documented as the project develops.

## Quality Attributes

The initial design will give particular attention to:

- **Reliability:** Workflow and task state transitions should be predictable, and failures should be handled explicitly.
- **Maintainability:** Responsibilities and dependencies should be clear, with modular boundaries.
- **Testability:** Domain rules and orchestration behavior should be testable without requiring external infrastructure.
- **Observability:** Execution state and failure outcomes should be understandable to users and developers.

These attributes will be refined into concrete scenarios and acceptance criteria during the design phase.

## Technology

| Area | Initial choice |
|---|---|
| Language | C# |
| Platform | .NET |
| Architecture | Modular monolith |
| API | To be selected during implementation |
| Persistence | To be selected after modeling workflow and execution requirements |
| Testing | Unit and integration tests |

Technology choices beyond C#/.NET will be made when the design requires them, rather than added speculatively.

## Repository Structure

The repository structure will be introduced after the initial problem statement and scope have been reviewed. The design will guide the structure rather than letting folders dictate the architecture.

## Development Approach

The project is being built incrementally, with each milestone producing reviewable engineering artifacts such as:

- Requirements and quality-attribute scenarios.
- Domain concepts and invariants.
- System-context and component diagrams.
- Architecture Decision Records (ADRs).
- Automated tests and implementation increments.

The goal is to demonstrate the reasoning behind the architecture as well as the working software.

## Current Milestone

**Milestone 1 — Architecture and domain foundations**

- [x] Create the GitHub repository.
- [x] Add the initial project problem statement and scope.
- [ ] Define measurable quality-attribute scenarios.
- [ ] Identify the core domain concepts and their responsibilities.
- [ ] Create the system-context diagram.
- [ ] Design the initial logical components.
- [ ] Record the modular-monolith architecture decision.

## Project Status

This project is under active development. APIs, persistence choices, execution guarantees, and deployment topology are intentionally left open until the relevant requirements and design work are complete.
