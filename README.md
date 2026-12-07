# IoT Software Project Design - From an Idea to Working Software

This repository is a **practical guide** to approaching a software project: how to move from an accepted idea to
working and documented software, through requirements, design, data model, communication contracts, architectural
decisions and an implementation plan.

The approach is described through general **guidelines**, with a deliberately small running example that shows what
each document looks like: a [project specification](03-running-example.md) asks for a **Room Monitor** that collects the
measurements of two sensors over MQTT and offers an **HTTP API** to an existing platform. A complete application of the guidelines to an IoT system, with
its design and its implementation, is available in the separate project *IoT Software Project Design Playground*.

> **What this guide is (and is not)**
>
> This is **not** a detailed Software Engineering course. It provides a **structured and lightweight starting point**:
> a small set of principles, documents and habits that are enough to organize a project developed by a small team.
> Many topics (development processes, requirements engineering, architecture frameworks, CI/CD, ...) are deliberately
> simplified. They are mentioned in the guidelines, with references, as the natural next steps. Testing is covered by
> the separate lecture *IoT Software Testing*.

## Learning Objectives

By the end of this guide, you should be able to:

- Translate a project idea into clear and verifiable requirements.
- Design the architecture, the data model, the classes and the interactions using complementary views.
- Define communication contracts (protocol specifications, DTOs, messages or endpoints) between components.
- Explain significant architectural decisions using ADRs.
- Plan incremental implementation and early integration.
- Keep documentation consistent with code.

## How to Read this Repository

```mermaid
flowchart LR
    P["1. Principles<br/>why and how"] --> B["2. Background<br/>diagrams, notations, DTOs"]
    B --> E["3. Running example<br/>project specification"]
    E --> D["4. Project documents<br/>one page per document type<br/>(Room example)"]
    B -. "back to it when needed" .-> D
```

| Step | Content | Where |
|---|---|---|
| 1 | **Principles**: why and how to structure the work, the iterative workflow, traceability | [`01-principles.md`](01-principles.md) |
| 2 | **Background**: simplified introductions to drawing tools (draw.io, Mermaid), architecture, ER and UML diagrams, flowcharts, data models and DTOs, REST resources. Read *Drawing Diagrams* first, skim the others, and come back to them from the *"New to the notation?"* boxes of the project documents | [`background/`](background/README.md) |
| 3 | **Running example**: the project specification of the Room Monitor, used by all the examples | [`03-running-example.md`](03-running-example.md) |
| 4 | **Project documents**: structure, document types, consistency rules; one page per document type (from the open questions to the implementation plan) with a minimal Room example | [`04-project-documents.md`](04-project-documents.md), [`documents/`](documents) |


## Repository Structure

```
iot-software-project-design/
├── README.md                     # this file
├── 01-principles.md              # 1. principles
├── background/                   # 2. tools, notations and concepts needed to read the guidelines
├── 03-running-example.md         # 3. project specification of the running example
├── 04-project-documents.md       # 4. high-level view, links to one page per document type
└── documents/                    #    requirements, ADRs, architecture, data model, ..., implementation plan
```
