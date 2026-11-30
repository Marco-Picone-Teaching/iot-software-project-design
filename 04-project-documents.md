# Guidelines - Project Documents

This document gives the **high-level view** of the documents that put the [principles](01-principles.md) into practice:
how they are organized, when each one is started, how they relate to each other and how to keep them consistent.
Each type of document is then described in a **dedicated page**, with its purpose, its content and a minimal example.

The complete application of every document to a richer IoT system, with design and implementation, is available in the
separate project *IoT Software Design Playground*.

The tools, diagrams and concepts used in the pages (drawing tools and Mermaid, architecture diagrams, ER diagrams, UML class, sequence and state diagrams, flowcharts,
data models and DTOs) are introduced in simplified form in the [background guides](background).

## Running Example - Room

All the pages use the same small IoT system, described by the [project specification](03-running-example.md). Its
purpose is to show what each document looks like, not to design a real system:

> A room has a **Temperature Sensor** and a **Humidity Sensor**. Each sensor periodically publishes its measurement over
> MQTT in SenML format. The **Room Monitor** is a service without a user interface: it receives the measurements,
> validates them, detects values outside the comfort policy of the room and sensors that stop sending data, and offers
> an **HTTP API** that the existing **Building Management Platform** calls to read the state of the room and the active
> alerts, and to create and update the comfort policies.

```mermaid
flowchart LR
    T["Temperature Sensor"] -->|"temperature (SenML)"| B[("MQTT Broker")]
    H["Humidity Sensor"] -->|"humidity (SenML)"| B
    B --> M["Room Monitor"]
    P["Building Management Platform<br/><i>external</i>"] -->|"HTTP API (JSON)"| M
```

## Documentation Structure

All the documents are Markdown files stored in the repository of the project, next to the code. Diagrams are written
with [Mermaid](https://mermaid.js.org/), so they are versioned as text and rendered directly by GitHub, GitLab and most
IDEs.

```
my-project/
├── README.md                          # project, team, how to run, how to navigate the docs
├── design/
│   ├── 01-requirements.md
│   ├── 02-design.md                   # architecture, components, data model, classes, interactions
│   ├── 03-contracts.md                # protocol specifications, DTOs, messages or endpoints
│   ├── adr/
│   │   ├── ADR-0001-<short-title>.md
│   │   └── ADR-0002-<short-title>.md
│   └── 04-implementation-plan.md
└── implementation/
    └── <project-name>/                # code (src/)
```

| Project file | Started during | Purpose |
|---|---|---|
| `README.md` | Project setup | Explain the project, team, execution instructions and documentation navigation |
| `design/01-requirements.md` | Requirements definition | Define expected behavior, qualities, scope and constraints |
| `design/02-design.md` | Design | Describe the architecture, components, data model, UML classes and interactions |
| `design/03-contracts.md` | Design | Specify protocol parameters, DTOs, communication interfaces and message formats |
| `design/adr/` | Design decisions | Preserve significant choices, alternatives and consequences |
| `design/04-implementation-plan.md` | Design and planning | Organize increments, dependencies, ownership and completion criteria |

The numbering provides a reading order. It does not imply that each document must be finished before the next one is
started.

```mermaid
flowchart LR
    REQ["01 Requirements"] --> DES["02 Design"]
    DES <--> CON["03 Contracts"]
    DES <--> ADR["ADRs"]
    CON <--> ADR
    DES --> PLAN["04 Implementation<br/>plan"]
    CON --> PLAN
```

## Document Types

Each page describes one type of document (or one section of `02-design.md`), with the question it answers and an
example based on the Room. The **ADRs** come right after the requirements, although they are stored in their own
directory: they are not written at the end, but **during** the whole design, every time a significant decision is
taken, so it is worth knowing how to write them before the first decision appears.

| # | Document type | Answers | Project file | Guide |
|---|---|---|---|---|
| 1 | Requirements | *What must the system achieve and how will it be evaluated?* | `design/01-requirements.md` | [Requirements](documents/01-requirements.md) |
| 2 | Architecture decision records | *Why is the system like this?* | `design/adr/` | [Architecture Decision Records](documents/02-architecture-decision-records.md) |
| 3 | Architecture and components | *Which parts compose the system, how do they communicate, who is responsible for what?* | `design/02-design.md` | [Architecture and Components](documents/03-architecture-and-components.md) |
| 4 | Data model | *Which data does the system handle, and who owns them?* | `design/02-design.md` | [Data Model](documents/04-data-model.md) |
| 5 | UML class diagrams | *What is the static structure of the software?* | `design/02-design.md` | [UML Class Diagrams](documents/05-uml-class-diagrams.md) |
| 6 | Sequence and state diagrams | *How do the parts collaborate over time in a scenario?* | `design/02-design.md` | [Sequence (and State) Diagrams](documents/06-sequence-and-state-diagrams.md) |
| 7 | Communication contracts | *Exactly how do the components communicate?* | `design/03-contracts.md` | [Communication Contracts](documents/07-communication-contracts.md) |
| 8 | Implementation plan | *How will the team build and integrate the system?* | `design/04-implementation-plan.md` | [Implementation Plan](documents/08-implementation-plan.md) |

## Consistency Rules

- Requirements have stable identifiers referenced by the design, implementation increments and checks.
- Class and method names in the final UML diagrams match the code.
- The data model, the DTOs and the payload fields agree (same names, types and units).
- Every flow of the architecture diagram corresponds to a contract, and vice versa.
- Sequence diagrams agree with the class operations and communication contracts they represent.
- Interface changes include corresponding contract updates.
- Significant decisions are recorded when made and superseded explicitly when replaced.
- Implementation plans reflect actual progress and remaining work.
- The README explains how to install, configure and run the system.

## Checklist

Use this checklist before each review or delivery:

- [ ] Every requirement has an ID, a single expectation and an observable acceptance criterion.
- [ ] Scope exclusions and assumptions are written down.
- [ ] The architecture diagram shows all running parts, external systems and the direction and protocol of each flow.
- [ ] The data model has a data dictionary with types, units, constraints and owner (plus an ER diagram when there are
      relevant relationships between entities).
- [ ] Class diagrams use the same names as the code.
- [ ] Each important interaction has a sequence diagram with at least one failure flow overall.
- [ ] The protocol specifications state the delivery guarantees (e.g., QoS, retained) of each message, with the reason.
- [ ] Every topic/endpoint used in the code is described in the contracts, with an example and validation rules.
- [ ] Each message has a DTO shared by its producer and its consumers.
- [ ] At least two ADRs describe real choices, with alternatives and consequences.
- [ ] The implementation plan has small increments with completion criteria and owners.
- [ ] Every requirement is realized by at least one component and built in one increment.
- [ ] The README explains how to install, configure and run the project.

The final outcome is working software supported by a coherent explanation of what it must achieve, how it is
organized, why it was designed that way and how it was built.
