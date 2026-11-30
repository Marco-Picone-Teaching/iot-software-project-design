# Architecture and Components

[← Architecture Decision Records](02-architecture-decision-records.md) · [↑ Project documents](../04-project-documents.md) · [Data Model →](04-data-model.md)

> Examples use the [Room running example](../03-running-example.md): a Temperature Sensor and a Humidity Sensor
> publishing SenML over MQTT, and a Room Monitor offering an HTTP API to the Building Management Platform.

> **New to the notation?** Read the background guide on [Architecture Diagrams](../background/02-architecture-diagrams.md) first.

**Document:** architecture and component sections of `design/02-design.md` - **Answers:** *which parts compose the
system, how do they communicate and who is responsible for what?*

The **architecture overview** is the first diagram a reader looks for: it shows the running parts (processes, devices,
services, with their number of instances), the external systems (broker, databases, tools) and every communication flow
with its direction, protocol and purpose. A **communication matrix** complements it by listing who publishes and who
subscribes to each topic (or who calls each endpoint). The component view can then open each part and show its internal
modules.

Distinguish **modules** inside a program from **services** that execute independently: a logical component does not
automatically require a separate process, service or container.

**Example (architecture overview):**

```mermaid
flowchart LR
    subgraph R["Room (emulated devices, Python)"]
        T["Temperature Sensor<br/><i>measures and publishes</i>"]
        H["Humidity Sensor<br/><i>measures and publishes</i>"]
    end
    B[("MQTT Broker<br/><i>external system</i>")]
    M["Room Monitor<br/><i>validates, keeps the latest values,<br/>raises alerts, detects silent sensors,<br/>offers the HTTP API</i>"]
    P["Building Management Platform<br/><i>external system, HTTP client</i>"]

    T -->|"C-01 temperature<br/>SenML, QoS 0"| B
    H -->|"C-02 humidity<br/>SenML, QoS 0"| B
    T -.->|"C-03 status<br/>QoS 1, retained, LWT"| B
    H -.->|"C-03 status<br/>QoS 1, retained, LWT"| B
    B -->|"subscriptions (ADR-0005)<br/>home/room/+/sensor/+/telemetry<br/>home/room/+/sensor/+/status"| M
    P -->|"C-04 ... C-06 add, list, remove rooms<br/>C-07, C-08 read state and alerts<br/>C-09, C-10 read / replace policy<br/>HTTP, JSON"| M
    M -->|"rooms.json<br/>policies/{room_id}.json"| D[("Data files<br/><i>local JSON</i>")]
```

The two sides of the Room Monitor use different interaction styles: the sensors **push** their measurements through the
broker (publish/subscribe), while the platform **pulls** the state when it needs it (request/response). The Room Monitor
has no user interface: the platform is its only client and presents the data to its users.

| Component | Type | Responsibility |
|---|---|---|
| Temperature Sensor | Developed, process | Measure the temperature and publish it every 10 s |
| Humidity Sensor | Developed, process | Measure the relative humidity and publish it every 10 s |
| Room Monitor | Developed, process | Keep the registered rooms and their comfort policies (saved to files), validate measurements, keep the latest values, raise alerts, detect silent sensors, offer the HTTP API |
| MQTT Broker | External | Route messages; keep the last status of each sensor (retained) |
| Building Management Platform | External (API client) | Add and remove rooms with their sensors; read the state and the alerts of the rooms; read and replace their comfort policies; show everything to its users |
| Data files | Local files, written only by the Room Monitor | `rooms.json` (the registered rooms) and `policies/<room_id>.json` (one comfort policy per room) |

**Example (communication matrix):** **P** = publishes, **S** = subscribes.

| Topic | Contract | Temperature Sensor | Humidity Sensor | Room Monitor |
|---|---|---|---|---|
| `home/room/<room_id>/sensor/<sensor_id>/telemetry` (temperature sensors) | C-01 | P | - | S |
| `home/room/<room_id>/sensor/<sensor_id>/telemetry` (humidity sensors) | C-02 | - | P | S |
| `home/room/<room_id>/sensor/<sensor_id>/status` | C-03 | P | P | S |

The Room Monitor subscribes to **all** the rooms with two wildcard filters, `home/room/+/sensor/+/telemetry` and
`home/room/+/sensor/+/status`, and discards the messages of rooms and sensors that are not registered (FR-04,
[ADR-0005](02-architecture-decision-records.md#adr-0005---wildcard-subscriptions-for-all-the-rooms-messages-filtered-by-the-registry)).

For request/response interfaces the matrix lists **who calls** and **who serves** each endpoint:

| Endpoint | Contract | Caller | Server |
|---|---|---|---|
| `POST /rooms` | C-04 | Building Management Platform | Room Monitor |
| `GET /rooms` | C-05 | Building Management Platform | Room Monitor |
| `DELETE /rooms/{room_id}` | C-06 | Building Management Platform | Room Monitor |
| `GET /rooms/{room_id}/sensors` | C-07 | Building Management Platform | Room Monitor |
| `GET /rooms/{room_id}/alerts` | C-08 | Building Management Platform | Room Monitor |
| `GET /rooms/{room_id}/comfort-policy` | C-09 | Building Management Platform | Room Monitor |
| `PUT /rooms/{room_id}/comfort-policy` | C-10 | Building Management Platform | Room Monitor |

---

[← Architecture Decision Records](02-architecture-decision-records.md) · [↑ Project documents](../04-project-documents.md) · [Data Model →](04-data-model.md)
