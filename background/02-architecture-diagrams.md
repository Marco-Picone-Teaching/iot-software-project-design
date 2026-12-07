# Background - Architecture Diagrams

[← Drawing Diagrams](01-drawing-diagrams.md) · [↑ Background](README.md) · [Entity-Relationship Diagrams →](03-er-diagrams.md)

An architecture diagram answers: *which parts compose the system and how do they communicate?* There is no single
mandatory notation: what matters is that boxes and arrows have a **clear and consistent meaning**, explained by labels
and, if needed, by a legend. With Mermaid they are drawn with the `flowchart` syntax (the same used for [flowcharts](07-flowcharts.md) of procedures,
with a different meaning of boxes and arrows).

## 1. Nodes

A node has an **id** (used in the arrows) and a **label** (shown in the diagram). The shape of the node can suggest its
nature:

```mermaid
flowchart LR
    P["Process or component<br/>A[...]"]
    D[("Database or broker<br/>A[(...)]")]
    E(["External system or actor<br/>A([...])"])
    F[/"File or configuration<br/>A[/.../]"/]
```

| Syntax | Shape | Typical meaning in the guidelines |
|---|---|---|
| `A["text"]` | Rectangle | A developed component, process or class |
| `A[("text")]` | Cylinder | A storage or a broker (something that keeps data) |
| `A(["text"])` | Stadium | An external system, a user or a tool |
| `A[/"text"/]` | Parallelogram | A file, e.g., a configuration or a data file |

Choose a convention and keep it in all the diagrams of the project.

## 2. Arrows

Arrows show **who communicates with whom** and in which direction. The label says **what** flows (and, once decided,
**how**: protocol, topic, QoS).

```mermaid
flowchart LR
    T["Temperature Sensor"] -->|"PUBLISH temperature<br/>SenML, QoS 0"| B[("MQTT Broker")]
    B -->|"subscription"| M["Room Monitor"]
    T -.->|"Last Will (status)"| B
    P["Building Management Platform"] -->|"HTTP GET /rooms/{id}/sensors"| M
```

| Syntax | Meaning |
|---|---|
| `A --> B` | A sends data to B (or calls B) |
| `A -->|"label"| B` | Same, with a label |
| `A -.-> B` | A secondary, optional or failure-related flow |
| `A --- B` | A link without a direction (e.g., "uses", "is associated with") |
| `A <--> B` | Communication in both directions (prefer two labeled arrows if the contents differ) |

**Direction matters.** With publish/subscribe, data flow from the publisher to the broker and from the broker to the
subscriber: draw `Sensor --> Broker --> Monitor`, not `Monitor --> Sensor`.

## 3. Grouping with Subgraphs

A `subgraph` groups nodes that belong together: the processes of a machine, the devices of a room, the internal parts of
a component.

```mermaid
flowchart LR
    subgraph ROOM["Room 101 (one process per sensor)"]
        T["Temperature Sensor<br/>temp-01"]
        H["Humidity Sensor<br/>hum-01"]
    end
    B[("MQTT Broker<br/><i>external</i>")]
    subgraph MON["Room Monitor (process)"]
        direction TB
        G["MQTT glue"] --> L["Monitoring logic"]
    end
    T -->|"temperature"| B
    H -->|"humidity"| B
    B -->|"temperature, humidity"| G
```

The diagram above is an **architecture overview** (the running parts and the flows) combined with a **component view**
(the internal parts of the Room Monitor). In a real project they are often two separate diagrams.

## 4. Levels of Detail

| View | Question | Content |
|---|---|---|
| Context | What is around the system? | The system as one box, its users and the external systems |
| Architecture (containers/processes) | Which parts run and how do they communicate? | Processes, services, brokers, databases, protocols |
| Components | What is inside one part? | Modules or packages of one process and their dependencies |
| Deployment | Where does each part run? | Machines, containers, networks |

The C4 model (see References) gives names and rules to these levels; the guidelines use the first three informally.

## 5. Checklist

- [ ] Every developed part and every external system is shown.
- [ ] Every arrow has a direction and a label (what flows, possibly protocol and contract id).
- [ ] The number of instances is clear (e.g., "one process per sensor").
- [ ] Names are the same as in the requirements, contracts and code.

## References

- Mermaid, *Flowcharts* - [https://mermaid.js.org/syntax/flowchart.html](https://mermaid.js.org/syntax/flowchart.html)
- S. Brown, *The C4 model for visualising software architecture* - [https://c4model.com](https://c4model.com)

---

[← Drawing Diagrams](01-drawing-diagrams.md) · [↑ Background](README.md) · [Entity-Relationship Diagrams →](03-er-diagrams.md)
