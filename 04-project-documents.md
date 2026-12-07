# Guidelines - Project Documents

This document gives the **high-level view** of the documents that put the [principles](01-principles.md) into practice:
how they are organized, when each one is started, how they relate to each other and how to keep them consistent.
Each type of document is then described in a **dedicated page**, with its purpose, its content and a minimal example.

The complete application of every document to a richer IoT system, with design and implementation, is available in the
separate project *IoT Software Project Design Playground*.

The tools, diagrams and concepts used in the pages (drawing tools and Mermaid, architecture diagrams, ER diagrams, UML class, sequence and state diagrams, flowcharts,
data models and DTOs, REST resources) are introduced in simplified form in the [background guides](background).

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
├── README.md                                # project, team, how to run, how to navigate the docs
├── pyproject.toml
├── config.json
├── design/
│   └── v1/                                  # first version of the design
│       ├── 00-project-specification.md      # SPEC
│       ├── 01-open-questions-and-answers.md # OQ
│       ├── 02-requirements.md               # REQ
│       ├── 03-adr-definition.md             # ADRD
│       ├── adr/
│       │   ├── ADR-0001.md
│       │   └── ADR-0002.md
│       ├── 04-architecture.md               # ARCH
│       ├── 05-data-model.md                 # DM
│       ├── 06-contracts.md                  # CTR
│       ├── 07-software-design.md            # SWD
│       └── 08-implementation-plan.md        # PLAN
└── src/
    └── <package>/                           # code
```

The numbering gives the reading order: each document refers only to the documents **before** it. It does not imply
that each document must be finished before the next one is started: a document written later often shows that an
earlier one must be corrected.

Every section of a document is **numbered**, and a reference is the acronym of the document followed by the number of
the section: `REQ.7.3` is section 7.3 of the requirements, `SPEC.3` is section 3 of the project specification.
Requirements, contracts and decisions also have their own identifiers (`FR-04`, `C-07`, `ADR-0002`), which stay the
same when the sections are reorganized.

```mermaid
flowchart LR
    SPEC["00 SPEC"] --> OQ["01 OQ"] --> REQ["02 REQ"] --> ADRD["03 ADRD<br/>and ADRs"]
    ADRD --> ARCH["04 ARCH"] --> DM["05 DM"] --> CTR["06 CTR"] --> SWD["07 SWD"] --> PLAN["08 PLAN"]
```

## Document Types

Each page of the guide describes one type of document, with the question it answers and an example based on the Room.
The pages follow the order in which the notations are introduced, so the pages on class and sequence diagrams (both
in the software design) come before the page on the contracts. The **ADRs** come right after the requirements: they
are not written at the end, but **during** the whole design, every time a significant decision is taken, so it is
worth knowing how to write them before the first decision appears.

| # | Document | Acronym | Answers | Project file | Guide |
|---|---|---|---|---|---|
| 0 | Project specification | SPEC | *What does who asks for the system need?* | `00-project-specification.md` | [Running Example](03-running-example.md) |
| 1 | Open questions and answers | OQ | *What was unclear, and what did the stakeholders answer?* | `01-open-questions-and-answers.md` | [Open Questions and Answers](documents/01-open-questions-and-answers.md) |
| 2 | Requirements | REQ | *What must the system achieve and how will it be evaluated? What is left open for the design?* | `02-requirements.md` | [Requirements](documents/02-requirements.md) |
| 3 | ADR definition and ADRs | ADRD | *Which open points need a decision, and why is the system like this?* | `03-adr-definition.md`, `adr/` | [Architecture Decision Records](documents/03-architecture-decision-records.md) |
| 4 | Architecture | ARCH | *Which parts compose the system, how do they communicate, who is responsible for what?* | `04-architecture.md` | [Architecture and Components](documents/04-architecture-and-components.md) |
| 5 | Data model | DM | *Which data does the system handle, and who owns them?* | `05-data-model.md` | [Data Model](documents/05-data-model.md) |
| 6 | Software design: classes | SWD | *What is the static structure of the software?* | `07-software-design.md` | [UML Class Diagrams](documents/06-uml-class-diagrams.md) |
| 7 | Software design: interactions | SWD | *How do the parts collaborate over time in a scenario?* | `07-software-design.md` | [Sequence (and State) Diagrams](documents/07-sequence-and-state-diagrams.md) |
| 8 | Contracts | CTR | *Exactly how do the components communicate?* | `06-contracts.md` | [Communication Contracts](documents/08-communication-contracts.md) |
| 9 | Implementation plan | PLAN | *How will the team build and integrate the system?* | `08-implementation-plan.md` | [Implementation Plan](documents/09-implementation-plan.md) |

The project files are in `design/v1/`.

## Consistency Rules

- Each document refers only to the documents **before** it; a need of a later document is written as an open point.
- Requirements have stable identifiers, cited by the ADRs, the design, the phases of the plan and the checks.
- Diagrams contain no identifiers (`FR-xx`, `C-xx`, `ADR-xxxx`): the references are in the text around them.
- Every component of the architecture corresponds to requirements, and every flow to a contract.
- The data model, the DTOs and the payload fields agree (same names, types and units), through the codecs.
- Class and method names in the final UML diagrams match the code.
- Sequence diagrams agree with the class operations and communication contracts they represent.
- Interface changes include corresponding contract updates.
- Significant decisions are recorded when made and superseded explicitly when replaced.
- Implementation plans reflect actual progress and remaining work.
- The README explains how to install, configure and run the system.

## Checklist

Use this checklist before each review or delivery:

- [ ] Every open question has the answer of the stakeholders, and the requirements cite it.
- [ ] Every requirement has an ID, a single expectation and an observable acceptance criterion.
- [ ] Scope exclusions and assumptions are written down.
- [ ] The requirements end with the open points for the design, and each one is answered by an ADR or by a note.
- [ ] At least two ADRs describe real choices, with alternatives and consequences.
- [ ] The architecture diagram shows all running parts, external systems and the direction and content of each flow.
- [ ] The data model has a data dictionary with types, units, constraints and owner (plus an ER diagram when there are
      relevant relationships between entities).
- [ ] The protocol specifications state the delivery guarantees (e.g., QoS, retained) of each message, with the reason.
- [ ] Every topic/endpoint used in the code is described in the contracts, with an example and validation rules.
- [ ] Each message has a DTO shared by its producer and its consumers, or a standard format (e.g., SenML) with the
      codec that translates it.
- [ ] The HTTP API is modeled as resources: nouns in the URIs, the meaning in the method.
- [ ] Class diagrams use the same names as the code: values as attributes, objects as associations named by the
      attribute.
- [ ] Each important interaction has a sequence diagram with at least one failure flow overall.
- [ ] The implementation plan has phases with owners and a *Done when* check.
- [ ] Every requirement is realized by at least one component and built in one phase.
- [ ] Every document refers only to the documents before it, and no diagram contains identifiers.
- [ ] The README explains how to install, configure and run the project.

The final outcome is working software supported by a coherent explanation of what it must achieve, how it is
organized, why it was designed that way and how it was built.
