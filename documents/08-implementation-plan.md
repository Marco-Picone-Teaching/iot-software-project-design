# Implementation Plan

[← Communication Contracts](07-communication-contracts.md) · [↑ Project documents](../04-project-documents.md)

> Examples use the [Room running example](../03-running-example.md): a Temperature Sensor and a Humidity Sensor
> publishing SenML over MQTT, and a Room Monitor offering an HTTP API to the Building Management Platform.

**Document:** `design/04-implementation-plan.md` - **Answers:** *how will the team build and integrate the system?*

Prepare the plan after an initial design and before substantial development; keep it lightweight and update it.
Organize the work into **small increments that deliver complete, observable behaviors** across the components.
For each increment identify: related requirements, implementation and integration tasks, dependencies and
uncertainties to resolve early, responsible team members and completion criteria.

**Example:**

| Increment | Work | Requirements | Dependencies | Owner | Completion criterion |
|---|---|---|---|---|---|
| 1 - Rooms and telemetry | Configuration file; rooms added and listed through the API, kept in memory; temperature sensor publishes; monitor receives, validates and stores it | FR-01, FR-02, FR-04, FR-10 | Contracts C-01, C-04, C-05, C-07, ADR-0005 | Alice, Bob | After `POST /rooms` for room 101, a valid measurement is returned by `GET /rooms/101/sensors`; a message from an unregistered sensor is logged and discarded |
| 2 - Second sensor | Humidity sensor and its contract | FR-01, FR-02 | Increment 1, C-02 | Carol | Both values are returned for the room |
| 3 - Persistence and policies | `RoomRepository` saves `rooms.json` and `policies/<room_id>.json`; policy read and replaced through the API | FR-07, FR-08, FR-09 | Increment 1, C-09, C-10, ADR-0002, ADR-0003, ADR-0004 | Carol | `POST /rooms` without a policy returns `400`; `PUT` with min ≥ max returns `400`; after a restart the rooms and their policies are still there |
| 4 - Alerts | Evaluation against the policy of the room, active alerts in the API | FR-03, FR-06 | Increments 2-3, C-08 | Bob | With 18..26 °C, 27 °C produces exactly one alert in `GET /rooms/101/alerts`; 25 °C clears it |
| 5 - Room removal | `DELETE /rooms/{room_id}`: files, sensors and alerts removed | FR-11 | Increments 3-4, C-06 | Alice | After `DELETE /rooms/101`, the room returns `404`, its policy file no longer exists, and its sensors are discarded |
| 6 - Failures | Status, Last Will, silent sensors, reconnection to the broker | FR-05, QR-02 | Increments 1-2, C-03 | All | Stopping or killing a sensor makes its status `silent` or `offline` in the API |

```mermaid
flowchart LR
    I1["Increment 1<br/>Rooms and telemetry"] --> I2["Increment 2<br/>Second sensor"]
    I1 --> I3["Increment 3<br/>Persistence and policies"]
    I2 --> I4["Increment 4<br/>Alerts"]
    I3 --> I4
    I3 --> I5["Increment 5<br/>Room removal"]
    I4 --> I5
    I1 --> I6["Increment 6<br/>Failures"]
    I2 --> I6
```

Use the plan to **integrate early**: each increment ends with the components running together. Since the Room Monitor
has no user interface, every completion criterion is checked through the API (e.g., with `curl` or an HTTP client),
exactly as the Building Management Platform will use it.

---

[← Communication Contracts](07-communication-contracts.md) · [↑ Project documents](../04-project-documents.md)
