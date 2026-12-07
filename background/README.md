# Background

Short, simplified introductions to the tools, notations and concepts used by the guidelines. Each guide explains only
what is needed to read and write the documents of a project, with small Mermaid examples that can be copied and
adapted. They are not complete references: each one ends with pointers to the official specifications and to books for
further study.

| Guide | You need it for | Guideline pages that use it |
|---|---|---|
| [Drawing Diagrams](01-drawing-diagrams.md) | Choosing a tool (draw.io, Mermaid, ...) and writing diagrams as text with Mermaid | All |
| [Architecture Diagrams](02-architecture-diagrams.md) | Drawing components, deployments and communication flows | [Architecture and Components](../documents/04-architecture-and-components.md) |
| [Entity-Relationship Diagrams](03-er-diagrams.md) | Entities, attributes, keys and relationships of the data | [Data Model](../documents/05-data-model.md) |
| [UML Class Diagrams](04-uml-class-diagrams.md) | Classes, attributes, methods and relationships, and how they map to Python | [UML Class Diagrams](../documents/06-uml-class-diagrams.md) |
| [UML Sequence Diagrams](05-uml-sequence-diagrams.md) | Interactions over time between components or objects | [Sequence (and State) Diagrams](../documents/07-sequence-and-state-diagrams.md) |
| [UML State Diagrams](06-uml-state-diagrams.md) | States, events and transitions of an entity; the relationship with Finite State Machines | [Sequence (and State) Diagrams](../documents/07-sequence-and-state-diagrams.md) |
| [Flowcharts](07-flowcharts.md) | Representing an algorithm: steps, decisions and loops (e.g., how a message is handled), and their mapping to code | [Sequence (and State) Diagrams](../documents/07-sequence-and-state-diagrams.md) |
| [Data Models and DTOs](08-data-models-and-dtos.md) | The difference between the data kept by a component and the DTOs of its messages, and the codecs between them | [Data Model](../documents/05-data-model.md), [Communication Contracts](../documents/08-communication-contracts.md) |
| [REST Resources](09-rest-resources.md) | Resources, URIs, methods and status codes of an HTTP API | [UML Class Diagrams](../documents/06-uml-class-diagrams.md), [Communication Contracts](../documents/08-communication-contracts.md) |

Suggested order: Drawing Diagrams first, then the guide of the diagram you are about to draw.

All the examples use the same scenario of the guidelines, described in the [project specification](../03-running-example.md):
a **Room** with a Temperature Sensor and a Humidity Sensor publishing measurements to a **Room Monitor** through an MQTT
broker, and a Building Management Platform that reads the state of the room through the HTTP API of the monitor.
