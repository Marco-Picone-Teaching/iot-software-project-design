# Architecture Decision Records

[← Requirements](01-requirements.md) · [↑ Project documents](../04-project-documents.md) · [Architecture and Components →](03-architecture-and-components.md)

> Examples use the [Room running example](../03-running-example.md): a Temperature Sensor and a Humidity Sensor
> publishing SenML over MQTT, and a Room Monitor offering an HTTP API to the Building Management Platform.

**Directory:** `design/adr/` - **Answers:** *why is the system like this?*

An **ADR** (*Architecture Decision Record*) preserves a significant decision, the alternatives considered and the
consequences accepted. Diagrams and contracts show **what** the system is; ADRs explain **why** it is like that, so
that the decision is not discussed again and can be understood by who was not present.

## 1. When to Write an ADR

Write an ADR **while making a decision**, alongside diagrams and contracts, not after the implementation. A decision
deserves an ADR when there were **real alternatives** and choosing one has consequences on the design, the contracts or
the code. Examples: selecting a protocol for an interaction; a single service vs several services; how state is
persisted; how failures are detected; a confirmation or retry strategy.

Not everything is a decision:

| Statement | Is it an ADR? | Why |
|---|---|---|
| "The Room Monitor offers an HTTP API" | No: it is a **constraint** (CON-03) | Imposed by the project specification: the team had no choice |
| "A room is added with `POST`, its policy is replaced with `PUT`" | **Yes** (ADR-0002) | The specification does not say how; there were several plausible options |
| "The class is called `RoomRepository`" | No | A routine choice, easy to change, with no effect on other components |

## 2. Template

Use one short Markdown file per decision (`design/adr/ADR-0001-<short-title>.md`). If a decision changes, do not edit
the old ADR: create a new one, link the two records and mark the earlier one as *Superseded*.

```markdown
# ADR-0001 - Decision title

- Status: Proposed / Accepted / Superseded by ADR-xxxx
- Date: YYYY-MM-DD
- Related: FR-xx, C-xx

## Context
What problem are we addressing? Which requirements and constraints matter?

## Alternatives
Which plausible options did we consider?

## Decision
What did we choose, and why?

## Consequences
Which benefits, limitations and costs do we accept?
```

## 3. Examples

Five decisions of the Room Monitor, on different parts of the system.

> [!NOTE]
> This page comes early in the guide, but the decisions below are taken while designing the architecture, the data,
> the interactions and the contracts described in the **following pages**: they cite requirements, contracts (`C-xx`)
> and diagrams that you will meet later. Read them now to see what an ADR looks like, and read them again at the end.

| ADR | Decision | Related |
|---|---|---|
| [ADR-0001](#adr-0001---silent-sensors-detected-by-the-monitor-offline-sensors-by-the-last-will) | How failed sensors are detected (MQTT side) | FR-05, FR-06, QR-02, C-03 |
| [ADR-0002](#adr-0002---rooms-added-with-post-comfort-policy-replaced-with-put) | How rooms and policies are mapped to HTTP methods (HTTP side) | FR-07, FR-09, FR-10, C-04, C-10 |
| [ADR-0003](#adr-0003---comfort-policy-mandatory-when-a-room-is-added-no-default-policy) | Whether a room can exist without a policy (logic of the Room Monitor) | FR-03, FR-09, C-04 |
| [ADR-0004](#adr-0004---rooms-registered-through-the-api-and-saved-to-one-file-plus-one-file-per-room) | How rooms are registered and stored (persistence) | FR-08, FR-10, FR-11, CON-04, C-04, C-06 |
| [ADR-0005](#adr-0005---wildcard-subscriptions-for-all-the-rooms-messages-filtered-by-the-registry) | How the Room Monitor subscribes to the topics (MQTT side) | FR-04, FR-10, FR-11, C-01, C-02, C-03 |

### ADR-0001 - Silent Sensors Detected by the Monitor, Offline Sensors by the Last Will

- Status: Accepted
- Date: 2026-01-10
- Related: FR-05, FR-06, QR-02, C-03; sequence diagram 1.2, state diagram 2.1

#### Context

The Room Monitor must report sensors that stop sending data (FR-05) and show them among the active alerts (FR-06). A
sensor can stop in two different ways: its process crashes or loses the connection, or it stays connected while its
measurement loop is blocked. Sensors publish every 10 s (FR-01).

#### Alternatives

1. MQTT Last Will only.
2. A timeout on the measurements in the Room Monitor only.
3. Both: the Last Will for disconnections, the timeout for sensors that are connected but silent.

#### Decision

Option 3. The Last Will is published by the broker only when the connection is lost, and only after 1.5 × keep alive
(45 s with a keep alive of 30 s); it cannot detect a sensor that is connected but not measuring. A timeout of 30 s
(three missed measurements) covers that case. The sensor declares itself `online` at every connection (C-03), also after
a restart of the broker, when no Last Will is sent.

#### Consequences

- (+) Both failure modes are detected and distinguished: `offline` (disconnected) and `silent` (connected, no data).
- (+) The state of each sensor is described by one state diagram, with one event per cause.
- (-) One more topic (C-03), a retained message and a timeout to configure.

### ADR-0002 - Rooms Added with POST, Comfort Policy Replaced with PUT

- Status: Accepted
- Date: 2026-01-12
- Related: FR-07, FR-09, FR-10, C-04, C-09, C-10; sequence diagrams 1.3 and 1.5

#### Context

The platform must add rooms with their sensors (FR-10) and change the comfort policy of a room later (FR-07). The
project specification imposes an HTTP API (CON-03), but not how the operations are mapped to resources and HTTP
methods. Every room has exactly one policy (FR-09, ADR-0003).

#### Alternatives

1. `POST /rooms` for the room, and **separate** `POST` / `PUT` endpoints to create and change its policy.
2. `POST /rooms` with the policy **inside** the body; the policy is then a sub-resource that is only read (`GET`) and
   replaced (`PUT /rooms/{room_id}/comfort-policy`).
3. `PUT /rooms/{room_id}` as *upsert*: it creates the room if missing, replaces it (sensors and policy) otherwise.

#### Decision

Option 2. With option 1 a room would exist, for a while, without a policy, and creating a policy that always exists
together with its room has no meaning. With option 3 a typing error in `room_id` would silently create a new room, and
changing the limits would require sending the sensors again. With option 2 each method has one meaning: `POST` adds a
room once (`409` if it exists), `PUT` replaces the limits of an existing room (`404` if it does not).

#### Consequences

- (+) A room and its policy are created in one request: the room is never in an incomplete state.
- (+) Changing the limits does not touch the sensors, and vice versa.
- (-) The sensors of a room cannot be changed without removing and adding the room again (acceptable for the pilot).

### ADR-0003 - Comfort Policy Mandatory When a Room Is Added, No Default Policy

- Status: Accepted
- Date: 2026-01-14
- Related: FR-03, FR-09, C-04; flowchart 3.1

#### Context

The project specification gives typical limits (18-26 °C, 30-60 %RH), but each building manager may choose different
ones (OQ-07). A room without limits could not be evaluated, and a room at 35 °C would produce no alert (FR-03).

#### Alternatives

1. A **default policy** in the configuration, applied to every room that has no policy of its own.
2. A default policy **copied** into the room when it is added without limits.
3. The policy is **mandatory** in the request that adds the room: no default exists.

#### Decision

Option 3. Everything about a room is decided by the platform, through the API, in one place: there are no hidden values
in the configuration of the Room Monitor, and the limits of a room are always the ones the building manager chose.
Every room has exactly one policy from the first moment, so the evaluation of a measurement has no special cases.

#### Consequences

- (+) The policy of a room is always explicit and visible with `GET /rooms/{room_id}/comfort-policy`.
- (+) The algorithm that evaluates a measurement has no fallback step.
- (-) The platform must always send the limits when it adds a room, even when they are the typical ones.

### ADR-0004 - Rooms Registered through the API and Saved to One File plus One File per Room

- Status: Accepted
- Date: 2026-01-15
- Related: FR-04, FR-05, FR-08, FR-10, FR-11, CON-04, C-04, C-06; data model (data files), class `RoomRepository`

#### Context

The Room Monitor must know which rooms exist, to answer the API (`404` for an unknown room), and which sensors belong
to each room, to detect the ones that stop working (FR-05). The project specification says that rooms are added and
removed by the platform without restarting anything, and that rooms and limits must survive a restart (OQ-05, CON-04).

#### Alternatives

1. A **configuration file** that lists the rooms, edited by hand and read at start-up.
2. **Discovery from the topics**: a room or a sensor is created when its first message arrives.
3. **Registration through the API** (`POST`, `DELETE`), with the rooms saved to a single JSON file and the policy of
   each room saved to **its own file** (`policies/<room_id>.json`).
4. Registration through the API, with rooms and policies saved together in **one single file**.

#### Decision

Option 3. Option 1 requires a restart to add a room, which the specification excludes. With option 2 a sensor that never
starts would be invisible, and a typing error in a topic would create a new room. Between options 3 and 4, one file per
policy keeps each change small: replacing the policy of a room rewrites only its file, and removing a room deletes it.
All the reads and writes are in one class, `RoomRepository`, which keeps the data in memory and saves it at every
change.

#### Consequences

- (+) Rooms are added and removed at run time, and the state `unknown` is meaningful: a registered sensor that has not
  published yet.
- (+) Messages from sensors that are not registered are rejected (FR-04).
- (+) If the storage changes (e.g., a database), only `RoomRepository` changes.
- (-) Two kinds of files must be kept consistent: a room in `rooms.json` without its policy file is an error at start-up.

### ADR-0005 - Wildcard Subscriptions for All the Rooms, Messages Filtered by the Registry

- Status: Accepted
- Date: 2026-01-16
- Related: FR-04, FR-10, FR-11, QR-02, C-01, C-02, C-03, ADR-0004; architecture overview, communication matrix

#### Context

One Room Monitor serves all the rooms of the floor, and rooms are added and removed at run time through the API
(FR-10, FR-11, ADR-0004). The topics contain the room and the sensor (`home/room/<room_id>/sensor/<sensor_id>/...`),
so the Room Monitor can subscribe in several ways. Whatever the subscription, the messages of sensors that are not
registered must be discarded and logged (FR-04, FR-11).

#### Alternatives

1. **One subscription per registered room** (`home/room/<room_id>/sensor/+/telemetry` and `.../status`), added at
   every `POST /rooms` and removed at every `DELETE /rooms/{room_id}`.
2. **One subscription for everything**: `home/room/+/sensor/#`.
3. **Two wildcard subscriptions**, one per kind of message: `home/room/+/sensor/+/telemetry` (C-01, C-02) and
   `home/room/+/sensor/+/status` (C-03), made at every connection; the registry decides which messages are accepted.

#### Decision

Option 3. With option 1 the subscriptions would depend on the state of the rooms: the API handler would have to call
the MQTT client, every reconnection would have to subscribe again to the current list of rooms, and a missed
subscribe or unsubscribe would make the system lose or accept the wrong messages. The check of the registry is needed
anyway (a sensor that is not registered can publish in a registered room), so with option 3 there is **one rule in one
place**: a message is accepted only if its room and its sensor are registered. Option 2 would also deliver topics that
are not in any contract (e.g., `.../sensor/temp-01/config`): with one filter per contract, every message received has
a known format.

#### Consequences

- (+) The subscriptions are fixed and renewed in `on_connect` (QR-02): adding or removing a room does not touch MQTT.
- (+) Messages of unknown rooms, unknown sensors and removed rooms are discarded by the same check (FR-04, FR-11).
- (-) The Room Monitor receives and discards the traffic of the rooms that are not registered (acceptable with
  20 sensors on a local network; to revisit for a whole building).
- (-) The retained status (C-03) of a sensor is delivered when the Room Monitor connects: if its room is added later,
  that status has already been discarded. The sensor stays `Unknown` until its first measurement, at most 10 s later
  (state diagram 2.1).

---

[← Requirements](01-requirements.md) · [↑ Project documents](../04-project-documents.md) · [Architecture and Components →](03-architecture-and-components.md)
