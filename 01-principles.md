# Guidelines - Principles

This document describes the principles behind the approach used in this guide: why it is worth structuring the work
before (and while) writing code, which workflow to follow and which habits keep a project understandable.
The [Project documents](04-project-documents.md) describe the documents that put these principles into practice.

> **Scope.** These guidelines are a practical and simplified starting point, not a complete treatment of Software
> Engineering. They are designed for small teams developing a project in a few weeks. Section
> [Beyond these Guidelines](#beyond-these-guidelines) lists the more advanced topics and approaches that refine or
> replace what is presented here, and the [References](#references) section points to the original sources.

## Contents

1. [Why Structure a Software Project](#1-why-structure-a-software-project)
   1. [Structured Projects, LLMs and Agents](#11-structured-projects-llms-and-agents)
2. [From an Idea to Working Software](#2-from-an-idea-to-working-software)
3. [Guiding Principles](#3-guiding-principles)
4. [Complementary Views of the Same System](#4-complementary-views-of-the-same-system)
5. [Traceability](#5-traceability)
6. [Living Documentation](#6-living-documentation)
7. [Working as a Team](#7-working-as-a-team)
8. [Common Pitfalls](#8-common-pitfalls)
9. [Beyond these Guidelines](#beyond-these-guidelines)
10. [References](#references)

## 1. Why Structure a Software Project

A small program can be written directly: the whole problem fits in the head of a single developer. As soon as a project
involves **several components**, **several developers** or **communication over a network**, the questions that were
implicit become explicit and must be answered by everybody in the same way:

- *What* exactly must the system do, and how do we know that it does it?
- *Which* parts compose the system, and who is responsible for what?
- *How* do the parts talk to each other (topics, endpoints, payloads, units)?
- *Why* did we choose a protocol, a data format or a structure instead of another one?
- *In which order* do we build the parts, and when do we integrate them?

Answering these questions late is expensive. A misunderstanding in a requirement or in a message format is cheap to fix
on paper, more expensive when the code exists, and very expensive when it is discovered during the final integration
of components developed independently.

```mermaid
flowchart LR
    R["Problem found while<br/>writing requirements"] -->|"fix a sentence"| C1(["low cost"])
    D["Problem found while<br/>designing / agreeing contracts"] -->|"update a diagram<br/>or a contract"| C2(["moderate cost"])
    I["Problem found during<br/>implementation"] -->|"rewrite code"| C3(["high cost"])
    F["Problem found during<br/>final integration"] -->|"rework several<br/>components"| C4(["very high cost"])
```

The goal of the approach is **not** to produce documents for their own sake, but to discover problems early, share a
common understanding inside the team and keep track of why the system is built the way it is.

### 1.1 Structured Projects, LLMs and Agents

**Large Language Models (LLMs)** and the **agents** built on them can draft a document, a diagram or a whole component
in seconds:

- an **LLM** answers a request: it reads the text it is given and produces text (a document, a diagram, some code);
- an **agent** uses an LLM to **act**: it reads and edits the files of the repository, runs commands and programs,
  looks at the results and repeats until the task is done (e.g., a coding agent that implements a feature and fixes the
  errors it finds).

It is tempting to conclude that structuring a project is no longer needed: if code is cheap, why not just ask for it
and fix it later? The opposite is true. LLMs and agents reduce the cost of **writing**, but not the cost of deciding
**what** to build and of **checking** that it is right: exactly the questions that a structured project answers. With
agents this is even more important, because they make larger changes, with less supervision, directly in the project.

LLMs and agents can be used in two ways, both useful:

| Use | What they produce | Main risk |
|---|---|---|
| **A partner on the specification and the documents** | Questions, drafts, alternatives, consistency checks | Taking their proposals as answers |
| **A developer of code** | Functions, classes, components, changes to the repository | Executing decisions that nobody took |

In both cases, the structure of the project is what makes the result reliable.

#### They Fill the Gaps with Plausible Guesses

An LLM knows only what is in its context: the request, the files it is given or reads, the conversation. Whatever is
not specified, it decides by itself, silently and in a convincing way. Asked to *"signal the sensors that stop
working"*, an agent will choose a timeout, a message format and an error behavior, and will write the code: perhaps
reasonable, but not agreed with anybody. The open questions of the project are then answered by the model, not by the
stakeholders, and nobody knows it.

#### Working on the Specification and the Documents

Before any code exists, LLMs and agents are useful partners for the team: they read a specification without the
assumptions that the team already has in mind, and they are fast at listing cases, alternatives and inconsistencies.
An agent can also read all the documents of the repository at once and compare them. They can help in every phase of
the work:

| Phase | What to ask | What remains to the team (and the stakeholders) |
|---|---|---|
| Reading the specification | Find vague, ambiguous or missing points; propose a list of open questions | Choose which questions matter and **ask the stakeholders**: the model cannot answer them |
| Writing requirements | Classify each statement (FR, QR, CON, ASM, OUT); check that each requirement has one expectation and an observable acceptance criterion; propose failure cases | Agree on the numbers and the expected behaviors |
| Design and ADRs | Propose alternatives for a decision, with advantages and disadvantages; point out consequences that were not considered | Choose the alternative and write why |
| Contracts | Draft examples, field tables and error cases from a DTO; check that topics, fields and units are the same in all the documents | Verify the drafts and approve the contract |
| Diagrams | Draft a Mermaid diagram from a description, or describe in words what a diagram shows | Check that the diagram matches the design and the code |
| Review | Compare a contract with the code, or a sequence diagram with the class diagram, and list the differences | Decide which side is right and update the other |

For example, a request such as *"Read this project specification and list the statements that cannot be verified as
they are written. For each one, propose the question to ask the stakeholders. Do not answer the questions."* produces
a first draft of the open questions in a few seconds. The last sentence matters: unless told otherwise, the model tends
to answer the questions itself, which is exactly what must not happen.

Two limits must always be kept in mind. The model does not know the stakeholders, the domain or the constraints that
are not written: its proposals are **drafts to discuss**, not answers. And it can be wrong in a convincing way, for
example citing a standard, a default value or a library behavior that does not exist: every fact it adds must be
checked.

#### Developing Code

Here the risks are larger, because the result is executed and, with an agent, the changes are made directly in the
project:

| Risk | What happens | Example in an IoT project |
|---|---|---|
| Hidden assumptions | The model takes decisions that nobody asked for and nobody reviews | A timeout of 60 s instead of the agreed 30 s; a `PUT /rooms/{room_id}` that silently creates rooms |
| Inconsistent interfaces | Components developed in separate requests do not agree | The producer sends `temp` in Celsius, the consumer expects `temperature` in Kelvin |
| Plausible but wrong code | The code runs and looks right, but does not meet the requirement | Alerts raised at every measurement instead of once per excursion |
| Unrequested features | The model adds what "usually" goes with the request | An authentication layer or a database that the project excludes |
| Unwanted actions | An agent runs commands with side effects | It overwrites `data/rooms.json`, deletes files, or publishes on the real broker instead of a test one |
| Lost reasons | The code exists, but nobody knows why it is like that | A design choice that the team cannot explain or defend |
| Documents and code drift apart | Code changes faster than the documents | The contract describes a payload that the code no longer produces |
| Data leaks | Sensitive data is sent to an external service | Passwords, keys or personal data in a request, or in a file that the agent reads |

**Costs.** Every request has a cost in time, money (tokens) and, above all, **review effort**. Unclear requests
multiply all three: the model produces a wrong version, the developer reads it, explains the problem, and a new version
is produced, often several times. An agent can also work for a long time and change many files in one task: the time
saved writing the code is spent reading it. The cost curve above still holds, and LLMs and agents make it faster to
climb: a misunderstanding in a requirement produces a lot of wrong code in a few minutes.

#### The Documents as Context

The documents of a structured project are the best context for LLMs and agents, both when they work on other documents
and when they develop code. Kept in the repository next to the code, they are read by an agent like any other file:

| Document | How it helps |
|---|---|
| Requirements with identifiers and acceptance criteria | The request is precise (*"implement FR-05"*) and the result can be checked against a criterion |
| Open questions | They are answered by the stakeholders **before** asking for code, so the model does not answer them in their place |
| Communication contracts and DTOs | They make the code of both sides use the same topics, fields, units and error codes |
| Class diagrams | Class and method names are fixed: the new code fits the rest of the design |
| ADRs | The agent does not "re-decide" what the team has already decided, with its alternatives and reasons |
| Implementation plan | Small increments become small tasks and small changes, which can actually be reviewed |

#### A Two-Way Loop

Working with LLMs and agents is not a one-way flow from documents to code. What they produce is also **feedback on the
documents**, and that feedback must go back into the software engineering work:

- when the agent, reviewing a document, finds a gap, an ambiguity or an inconsistency, the team turns it into an
  **open question** for the stakeholders, a corrected **requirement**, or a new **ADR**;
- when the code reveals that the agent had to **guess** (a timeout, a field name, an error behavior), the problem is
  not the request but a **gap in the documents**: it is fixed there first, and only then the code is developed again;
- when the code changes the design (a new class, a renamed field), the documents are updated in the same step.

```mermaid
flowchart LR
    DOC["Documents<br/>requirements, contracts, ADRs"] -->|"context"| AG["Agent"]
    AG -->|"questions, drafts"| REV["Team review<br/>(with the stakeholders)"]
    AG -->|"code"| REV
    REV -->|"answers, decisions,<br/>fixed gaps"| DOC
    REV -->|"accepted code"| SW["Working software"]
```

The loop always closes on the **documents**: they are the reference for the team and the context for the next task.
Only the code that passes the review becomes part of the working software.

#### Good Practices

- Use LLMs and agents to **question** the specification and to **draft and review** the documents; the answers to the
  open questions come from the stakeholders, and the decisions from the team.
- Write (or at least review and agree on) requirements, contracts and decisions **before** asking for the code: they
  are the part of the work that the team cannot delegate.
- Give an agent **one increment at a time**, citing the identifiers (`FR-xx`, `C-xx`, `ADR-xxxx`) and pointing to the
  relevant documents.
- Limit what an agent can do: work on a separate branch, let it run only the commands it needs, and never against real
  devices, real data or the production broker.
- Review every document or change as if it had been written by a new member of the team: the team, not the model, is
  responsible for the result.
- When the agent had to guess, fix the **documents** first (a new open question, a corrected requirement, a new ADR),
  then ask again: correcting only the request leaves the gap open for the next one.
- When the code changes, update the documents in the same step (see [Living Documentation](#6-living-documentation)).
- Never put passwords, keys or personal data in a request, or in files that an agent can read and send to an external
  service.

## 2. From an Idea to Working Software

The workflow starts once the project idea and its broad scope have been accepted: the idea describes the problem and the
intended outcome; detailed requirements are developed next.

```mermaid
flowchart LR
    S([Start: accepted idea]) --> A["Requirements definition"]
    A --> B["Design and planning"]
    B --> C["Development"]
    C --> E([End: working and documented software])

    B -->|"Clarify requirements"| A
    C -->|"Revise design or plans"| B
    C -->|"Fix and improve"| C
```

| Phase | Main question | Main outputs |
|---|---|---|
| Requirements definition | *What* must the system achieve and how will it be evaluated? | Requirements, assumptions, scope, acceptance criteria |
| Design and planning | *How* will the system be organized and built? | Architecture, components, data model, classes, sequences, contracts (protocol, DTOs, messages), ADRs, implementation plan |
| Development | Build the system as designed | Code, execution instructions, updated documents |

The workflow is **iterative**, not a strict sequence (a *waterfall*):

- establish an **initial** design before substantial implementation, but do not try to make it perfect;
- revise requirements and design when the implementation provides new evidence (e.g., a payload is ambiguous,
  a requirement cannot be measured, a library behaves differently than expected);
- if a change affects the agreed scope, discuss it with the instructor (or the customer) before proceeding.

```mermaid
flowchart TB
    subgraph I1["Iteration 1"]
        direction LR
        a1["Requirements v1"] --> b1["Design v1"] --> c1["Increment 1"]
    end
    subgraph I2["Iteration 2"]
        direction LR
        a2["Requirements v1.1"] --> b2["Design v1.1"] --> c2["Increment 2"]
    end
    subgraph I3["Iteration N"]
        direction LR
        a3["..."] --> b3["..."] --> c3["Increment N"]
    end
    I1 -->|"feedback"| I2 -->|"feedback"| I3
```

## 3. Guiding Principles

```mermaid
mindmap
  root((Software project))
    Problem first
      What before how
      Explicit scope and exclusions
    Verifiable expectations
      Stable identifiers
      Observable acceptance criteria
    Separation of responsibilities
      Architecture and components
      Classes
      Data model
    Explicit interfaces
      Protocol specifications
      Contracts and DTOs
    Recorded decisions
      ADRs written when deciding
    Incremental work
      Small increments
      Early integration
    Consistency
      Documents follow the code
      Just enough documentation
```

### P1 - Understand the problem before the solution

Start from *what* the system must achieve, not from the technology. "We will use MQTT" is a decision (or a constraint),
not a requirement; "the room monitor must provide the latest temperature of each room" is a requirement. State explicitly what is out of
scope: exclusions are as useful as inclusions.

### P2 - Make expectations verifiable

Every requirement must be checkable. Give it a **stable identifier** (`FR-01`, `QR-01`), describe one expectation,
the conditions under which it applies and an **observable acceptance criterion**. "The system must be fast" is not
verifiable; "with five devices publishing one message per second, the command is published within one second" is.
Distinguish **functional** requirements (*what* the system does), **quality** or *non-functional* requirements (*how
well* it does it), **constraints** imposed on the solution, **assumptions** and **scope exclusions**: the
[Requirements](documents/02-requirements.md#types-of-requirements) page defines each of them.

### P3 - Separate responsibilities

Split the system into parts with a clear and small responsibility: an **architecture** showing the components and how
they communicate at the system level, classes inside each component, and a **data model** that states which data exist,
with their types, units and owner. Keep the logic independent from the communication technology whenever possible: logic that does not depend on
the network can be reused with another protocol and run without the network. A *logical* component does not automatically require a separate process,
service or container.

### P4 - Make interfaces explicit

Wherever two parts developed by different people communicate, write down the **contract**: who produces and who
consumes, protocol, topic or endpoint, payload structure, field types, units, validation rules, errors.
Specify also the **protocol parameters** that affect the behavior (e.g., for MQTT: QoS, retained messages, client ids,
sessions) and the **data transfer objects** (DTOs), i.e., the content of each message whose structure the project defines.
A shared contract allows developers to work in parallel and to integrate without surprises.

### P5 - Record decisions when you make them

Significant choices (a protocol, a data format, centralized vs distributed logic, a failure strategy) are recorded in
short **Architecture Decision Records** while they are made, together with the alternatives and the accepted
consequences. Months (or weeks) later, the *why* is the first thing that is forgotten.

### P6 - Build incrementally and integrate early

Organize the work in **small increments**, each one delivering a complete and observable behavior that crosses all
the involved components (e.g., "a measurement published by a device is received and stored"). Avoid developing every
component separately and integrating everything at the end.

### P7 - Keep documents and code consistent, with just enough documentation

Documents are useful only if they describe the system as it is. Prefer few, short and up-to-date documents over many
detailed and obsolete ones. When the code changes an interface, a class or a decision, update the corresponding document
in the same change.

## 4. Complementary Views of the Same System

No single diagram describes a system. Each view answers different questions and is useful to different readers;
together they describe the same system from complementary perspectives (an idea formalized, for example, by the
"4+1" view model and by the C4 model, see [References](#references)).

```mermaid
flowchart TB
    SYS(("The system"))
    REQ["Requirements view<br/><i>what and how well</i><br/>FR, QR, constraints"]
    STR["Structural view<br/><i>which parts</i><br/>architecture, component and class diagrams"]
    DAT["Information view<br/><i>which data</i><br/>data model"]
    BEH["Behavioral view<br/><i>what happens over time</i><br/>sequence and state diagrams"]
    INT["Interface view<br/><i>how parts communicate</i><br/>protocol specifications, DTOs, contracts"]
    DEC["Decision view<br/><i>why it is like this</i><br/>ADRs"]
    PLAN["Process view<br/><i>how it is built</i><br/>implementation plan"]

    REQ --- SYS
    STR --- SYS
    DAT --- SYS
    BEH --- SYS
    INT --- SYS
    DEC --- SYS
    PLAN --- SYS
```

The views must agree with each other: an operation in a sequence diagram must exist in the class diagram, a message
exchanged between components must be defined in the contracts, and so on (see the consistency rules in
[Project documents](04-project-documents.md#consistency-rules)).

## 5. Traceability

**Traceability** is the ability to follow a requirement through the design and the implementation, and back. In a
small project it is obtained simply by **reusing the identifiers**: requirements (`FR-xx`, `QR-xx`) are cited by design
elements, contracts (`C-xx`), ADRs and increments.

```mermaid
flowchart LR
    FR["A requirement"] --> DES["Components / classes<br/>that realize it"]
    FR --> CON["The contracts<br/>involved"]
    DES --> INC["The increment<br/>where it is built"]
    CON --> INC
    ADR["A decision<br/>(ADR)"] -. "motivates" .-> DES
```

Traceability allows answering practical questions quickly:

- Is every requirement realized by at least one component and built in one increment? (*forgotten requirements*)
- Which components and increments are affected if this contract changes? (*impact analysis*)
- Why does this class exist? (*no orphan design elements*)

## 6. Living Documentation

Documents are started at different moments and evolve with the project. The numbering of the documents provides a
reading order, **not** a strict production order.

| Document | Started during | Refined during | Typical update trigger |
|---|---|---|---|
| Project specification (SPEC) | Before the project | Rarely: it is the starting point | The stakeholders change the need |
| Open questions and answers (OQ) | Reading the specification | Requirements, design | A new question, an answer that changes |
| Requirements (REQ) | Requirements definition | Design, development | Ambiguity found, scope change agreed, a new open point |
| ADR definition and ADRs (ADRD) | Design | Whenever a significant decision is taken | New decision, superseded decision |
| Architecture (ARCH) | Design | Development | New component, new flow |
| Data model (DM) | Design | Development | New entity, field or file |
| Contracts (CTR) | Design | Development | Any change of topic, endpoint, payload or DTO |
| Software design (SWD) | Design | Development | New class, renamed method, new interaction |
| Implementation plan (PLAN) | Design and planning | Each phase | Progress, new tasks, changed priorities |

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Draft: started
    Draft --> Agreed: reviewed by the team
    Agreed --> Updated: evidence from implementation
    Updated --> Agreed: reviewed again
    Agreed --> Final: project delivered
    Final --> [*]
```

Keep documents **in the repository**, next to the code (e.g., Markdown files and Mermaid diagrams): they are versioned
together with the code, they can be reviewed in the same way and they are always at hand.

## 7. Working as a Team

The documents are also coordination tools:

- the **requirements** define the shared objective and the acceptance criteria agreed by everybody;
- the **contracts** allow members to develop different components in parallel (e.g., one person develops the producer
  and another the consumer of the same topic) using the same examples;
- the **implementation plan** assigns increments and tasks, making dependencies visible;
- the **ADRs** avoid re-discussing the same decision and explain it to who was not present.

```mermaid
sequenceDiagram
    participant A as Developer A<br/>(producer)
    participant Doc as Contract
    participant B as Developer B<br/>(consumer)

    A->>Doc: propose topic and payload
    B->>Doc: review: units? required fields? errors?
    Doc-->>A: agreed version
    Doc-->>B: agreed version
    par parallel development
        A->>A: implement the producer<br/>using the contract examples
    and
        B->>B: implement the consumer<br/>using the contract examples
    end
    A->>B: early integration (increment N)
    Note over A,B: a mismatch is fixed in the contract first,<br/>then in the code
```

## 8. Common Pitfalls

| Pitfall | Why it is a problem | Better approach |
|---|---|---|
| Starting from the technology ("we use X") | The real requirements remain implicit | Start from the problem; record the technology choice as a constraint or an ADR |
| Vague requirements ("fast", "robust") | They cannot be checked | Measurable criteria and operating conditions |
| Diagrams drawn once and never updated | They describe a system that does not exist | Update diagrams with the code; names must match |
| Payload "defined by the code" | Every developer interprets it differently | Explicit contract with examples, units and validation rules |
| ADRs written at the end | The alternatives and the reasons are forgotten | Write the ADR while deciding |
| Integration at the end | Incompatibilities are discovered when there is no time left | Small increments, early integration |
| Only the "happy path" | Failures appear during the demo | At least one meaningful failure flow per interaction |
| "It works on my machine" | Results are not reproducible | README with execution instructions |
| "The agent will write it" | The model fills the gaps with unagreed assumptions; the code is not reviewed | Documents as context, one increment per task, review against requirements and contracts (Section 1.1) |

## Beyond these Guidelines

The approach of this guide simplifies or omits many aspects that are essential in larger or long-lived projects.
The following topics are the natural next steps (see [References](#references)):

- **Development processes**: agile methods (Scrum, Kanban), iterative and incremental development, user stories,
  backlog management and estimation.
- **Requirements engineering**: elicitation techniques, stakeholder analysis, use cases, formal quality attribute
  scenarios, requirements standards (ISO/IEC/IEEE 29148).
- **Software architecture**: architectural styles and patterns, quality attribute trade-offs, architecture documentation
  frameworks (arc42, C4 model, 4+1 views), architecture evaluation methods (e.g., ATAM).
- **Domain modeling**: Domain-Driven Design (bounded contexts, aggregates, ubiquitous language).
- **Design principles and patterns**: SOLID principles, design patterns, clean/hexagonal architecture.
- **API and interface design**: interface description languages and specifications (OpenAPI, AsyncAPI), versioning and
  compatibility.
- **Testing**: covered by the separate lecture *IoT Software Testing*.
- **Delivery and operations**: version control workflows, code review, continuous integration and delivery (CI/CD),
  containerization, monitoring and observability.
- **Quality management**: static analysis, code quality metrics, technical debt.

## References

**Process and lifecycle**

- Agile Manifesto - *Manifesto for Agile Software Development* (2001). <https://agilemanifesto.org/>
- Larman, C., Basili, V. R. - *Iterative and Incremental Development: A Brief History*. IEEE Computer, 36(6), 2003.
- Fowler, M. - *Continuous Integration*. <https://martinfowler.com/articles/continuousIntegration.html>
- Sommerville, I. - *Software Engineering*, 10th ed., Pearson, 2015 (lifecycle models).

**Requirements**

- ISO/IEC/IEEE 29148:2018 - *Systems and software engineering - Life cycle processes - Requirements engineering*.
- Wiegers, K., Beatty, J. - *Software Requirements*, 3rd ed., Microsoft Press, 2013.
- ISO/IEC 25010:2023 - *Product quality model* (quality characteristics for quality requirements).

**Architecture and design views**

- Kruchten, P. - *The 4+1 View Model of Architecture*. IEEE Software, 12(6), 1995.
- Brown, S. - *The C4 model for visualising software architecture*. <https://c4model.com/>
- arc42 - *Template for architecture communication and documentation*. <https://arc42.org/>
- Bass, L., Clements, P., Kazman, R. - *Software Architecture in Practice*, 4th ed., Addison-Wesley, 2021.

**UML and diagrams**

- Object Management Group - *Unified Modeling Language (UML) Specification 2.5.1*. <https://www.omg.org/spec/UML/>
- Fowler, M. - *UML Distilled*, 3rd ed., Addison-Wesley, 2003.
- Mermaid - *Diagramming and charting tool* (diagrams as text in Markdown). <https://mermaid.js.org/>

**Architecture Decision Records**

- Nygard, M. - *Documenting Architecture Decisions* (2011). <https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions>
- ADR GitHub organization - templates and tools. <https://adr.github.io/>

**Documentation**

- Write the Docs - *Docs as Code*. <https://www.writethedocs.org/guide/docs-as-code/>
