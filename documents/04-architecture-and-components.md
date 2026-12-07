# Architecture and Components

[← Architecture Decision Records](03-architecture-decision-records.md) · [↑ Project documents](../04-project-documents.md) · [Data Model →](05-data-model.md)

> Examples use the [Room running example](../03-running-example.md): a Temperature Sensor and a Humidity Sensor
> publishing SenML over MQTT, and a Room Monitor offering an HTTP API to the Building Management Platform.

> **New to the notation?** Read the background guide on [Architecture Diagrams](../background/02-architecture-diagrams.md) first.

**Document:** `design/v1/04-architecture.md` (ARCH) - **Answers:** *which parts compose the
system, what do they exchange and who is responsible for what?*

The **architecture overview** is the first diagram a reader looks for: it shows the running parts (processes, devices,
services, with their number of instances), the external systems (broker, databases, tools) and every communication flow
with its direction and purpose. The arrows say **what** passes between the parts, not in which format: topics,
messages, delivery guarantees and endpoints are not decided yet. The component view can then open each part and show
its internal modules.

Distinguish **modules** inside a program from **services** that execute independently: a logical component does not
automatically require a separate process, service or container.

**Example (architecture overview):**

```mermaid
flowchart LR
    subgraph R["Room (emulated devices)"]
        T["Temperature Sensor<br/><i>measures and publishes</i>"]
        H["Humidity Sensor<br/><i>measures and publishes</i>"]
    end
    B[("MQTT Broker<br/><i>external system</i>")]
    M["Room Monitor<br/><i>validates, keeps the latest values,<br/>raises alerts, detects stopped sensors,<br/>offers the HTTP API</i>"]
    P["Building Management Platform<br/><i>external system, HTTP client</i>"]

    T -->|"temperature, status"| B
    H -->|"humidity, status"| B
    B -->|"measurements and status<br/>of all the sensors"| M
    P -->|"add, list, remove rooms<br/>read state and alerts<br/>read, replace policy"| M
    M -->|"rooms and policies"| D[("Data files")]
```

The two sides of the Room Monitor use different interaction styles: the sensors **push** their measurements through the
broker (publish/subscribe), while the platform **pulls** the state when it needs it (request/response). The Room Monitor
has no user interface: the platform is its only client and presents the data to its users.

For each component, the table gives its responsibility, the requirements it realizes and the decisions that shape it:

| Component | Type | Responsibility | Requirements | Decisions |
|---|---|---|---|---|
| Temperature Sensor (one per room) | Developed, process | Measure the temperature, publish it every 10 s, declare its status | FR-01, CON-01, CON-02 | [ADR-0001](03-architecture-decision-records.md#adr-0001---stopped-sensors-detected-with-a-timeout-and-the-last-will) |
| Humidity Sensor (one per room) | Developed, process | Measure the relative humidity, publish it every 10 s, declare its status | FR-01, CON-01, CON-02 | [ADR-0001](03-architecture-decision-records.md#adr-0001---stopped-sensors-detected-with-a-timeout-and-the-last-will) |
| Room Monitor (1) | Developed, process | Keep the registered rooms and their policies; validate the measurements, keep the latest values, raise alerts, detect stopped sensors; offer the HTTP API | FR-02, FR-03, FR-04, FR-05, FR-06, FR-07, FR-08, FR-09, FR-10, FR-11, QR-01, QR-02 | [ADR-0001](03-architecture-decision-records.md#adr-0001---stopped-sensors-detected-with-a-timeout-and-the-last-will), [ADR-0002](03-architecture-decision-records.md#adr-0002---the-policy-is-added-with-its-room-and-then-only-replaced), [ADR-0003](03-architecture-decision-records.md#adr-0003---one-file-for-the-rooms-one-file-for-each-policy), [ADR-0004](03-architecture-decision-records.md#adr-0004---one-subscription-for-each-kind-of-message-filtered-by-the-registry) |
| Data files | Local files, written only by the Room Monitor | Keep the registered rooms and their policies across the restarts | FR-08, CON-04 | [ADR-0003](03-architecture-decision-records.md#adr-0003---one-file-for-the-rooms-one-file-for-each-policy) |
| Configuration file | Local file | Keep the broker address, the HTTP port and the data directory | QR-03 | - |
| MQTT Broker | External | Route the messages; keep the last status of each sensor | CON-01, ASM-02 | [ADR-0001](03-architecture-decision-records.md#adr-0001---stopped-sensors-detected-with-a-timeout-and-the-last-will), [ADR-0004](03-architecture-decision-records.md#adr-0004---one-subscription-for-each-kind-of-message-filtered-by-the-registry) |
| Building Management Platform | External (API client) | Add and remove rooms; read their state and alerts; read and replace their policies; show everything to its users | CON-03, ASM-02 | [ADR-0002](03-architecture-decision-records.md#adr-0002---the-policy-is-added-with-its-room-and-then-only-replaced) |

---

[← Architecture Decision Records](03-architecture-decision-records.md) · [↑ Project documents](../04-project-documents.md) · [Data Model →](05-data-model.md)
