# Architecture Decision Records

[← Requirements](02-requirements.md) · [↑ Project documents](../04-project-documents.md) · [Architecture and Components →](04-architecture-and-components.md)

> Examples use the [Room running example](../03-running-example.md): a Temperature Sensor and a Humidity Sensor
> publishing SenML over MQTT, and a Room Monitor offering an HTTP API to the Building Management Platform.

**Documents:** `design/v1/03-adr-definition.md` (ADRD) and `design/v1/adr/` - **Answers:** *which open points need a
decision, and why is the system like this?*

An **ADR** (*Architecture Decision Record*) preserves a significant decision, the alternatives considered and the
consequences accepted. Diagrams and contracts show **what** the system is; ADRs explain **why** it is like that, so
that the decision is not discussed again and can be understood by who was not present.

The ADRs start from the **open points** that close the [requirements](02-requirements.md#open-points-for-the-design):
the questions of **how** that the requirements leave to the team. The **ADR definition** (ADRD) takes each open point
and says whether it needs an ADR; each ADR is then a file of its own, in the folder `adr/`.

## 1. When an Open Point Needs an ADR

An open point needs an ADR when there are **several reasonable ways** to answer it, and the choice is **expensive to
change later**: it affects more than one part of the system, an interface used by others, or the data already saved.
When there is only one reasonable way, or the choice can be changed in one place, a short note in the design is
enough.

Not everything is a decision of the team:

| Statement | Is it an ADR? | Why |
|---|---|---|
| "The Room Monitor offers an HTTP API" | No: it is a **constraint** (CON-03) | Imposed by the project specification: the team had no choice |
| "A room is always added with its comfort policy, without defaults" | No: it is a **requirement** (FR-09) | Decided by the stakeholders, in the answer to OQ.7 |
| "The Room Monitor reconnects by itself when the broker is back" | No: a **note** in the design (REQ.7.5) | The MQTT library reconnects by itself: there is one reasonable way |
| "A room is added with its policy inside, and the policy is then only replaced" | **Yes** (ADR-0002) | The requirements do not say how; there were several plausible options, and the API is used by the platform |
| "The class is called `RoomRepository`" | No | A routine choice, easy to change, with no effect on other components |

## 2. ADR Definition

The document `03-adr-definition.md` starts with a summary table, then has one numbered section for each open point:
the question, the requirements it comes from, **why it needs a decision** (or why it does not), and the ADR that
answers it.

**Example (excerpt):**

| Open point | Question | ADR |
|---|---|---|
| [REQ.7.1](02-requirements.md#open-points-for-the-design) | How is a sensor that stopped detected? | [ADR-0001](#adr-0001---stopped-sensors-detected-with-a-timeout-and-the-last-will) |
| [REQ.7.2](02-requirements.md#open-points-for-the-design) | How are a room and its policy added and changed through the API? | [ADR-0002](#adr-0002---the-policy-is-added-with-its-room-and-then-only-replaced) |
| [REQ.7.3](02-requirements.md#open-points-for-the-design) | How are the rooms and their policies saved? | [ADR-0003](#adr-0003---one-file-for-the-rooms-one-file-for-each-policy) |
| [REQ.7.4](02-requirements.md#open-points-for-the-design) | How does the Room Monitor receive the messages of the rooms? | [ADR-0004](#adr-0004---one-subscription-for-each-kind-of-message-filtered-by-the-registry) |
| [REQ.7.5](02-requirements.md#open-points-for-the-design) | How does the Room Monitor reconnect to the broker? | No ADR |

One section of the document, the one of REQ.7.1:

> **3. Stopped Sensors**
>
> **Open point:** REQ.7.1 · **From:** FR-01, FR-05, FR-06, OQ.2
>
> *How is a sensor that stopped detected, and how is a disconnection told apart from a sensor that is connected but
> silent?*
>
> **Why it needs a decision.** A sensor can stop in more than one way, and MQTT offers more than one tool to notice
> it. The choice decides which messages a sensor publishes, and how the state of a sensor is shown to the platform.
>
> **Answered by:** ADR-0001

## 3. Template

Use one short Markdown file for each decision (`design/v1/adr/ADR-0001.md`). An ADR refers only to the documents
written before it: the specification, the open questions, the requirements, the ADR definition, and the ADRs with a
lower number. If a decision changes, do not edit the old ADR: write a new one, and mark the old one as *Superseded*.

```markdown
# ADR-0001 - Decision title

**Status:** Accepted · **Answers:** ADRD.3 · **Requirements:** FR-05, FR-06 (REQ.2)

## 1. Context
The open point, the requirements involved, and the facts that make the choice difficult.

## 2. Alternatives

### 2.1 First alternative
What it is, in a few lines.
- \+ an advantage
- \- a disadvantage

### 2.2 Second alternative
...

## 3. Decision
**Alternative 2.x.** Why it is better than the others **for this system**.

## 4. Consequences
- \+ what the decision makes easier
- \- what it makes harder: the price accepted
```

The status is *Proposed* while the decision is discussed, *Accepted* when it is in force, *Superseded by ADR-xxxx*
when a later decision replaces it.

## 4. Examples

The four ADRs of the Room Monitor, on different parts of the system.

### ADR-0001 - Stopped Sensors Detected with a Timeout and the Last Will

**Status:** Accepted · **Answers:** ADRD.3 · **Requirements:** FR-01, FR-05, FR-06

#### 1. Context

The Room Monitor must report a sensor that sends no measurement for 30 s (FR-05) and, when possible, tell a
disconnection apart (OQ.2); both are shown among the active alerts (FR-06). A sensor can stop in two ways: its process
crashes or loses the connection, or it stays connected while its measurements stop. Sensors publish every 10 s
(FR-01). MQTT offers the **Last Will**: a message that a client leaves to the broker when it connects, and that the
broker publishes if the connection is lost without notice.

#### 2. Alternatives

##### 2.1 Last Will Only

- \+ No timer in the Room Monitor, and a disconnection is recognized as such.
- \- A sensor that is connected but does not measure is never detected.
- \- The broker publishes the Last Will only after 1.5 × keep alive (45 s with 30 s).

##### 2.2 Timeout Only

The Room Monitor marks a sensor as silent after 30 s without measurements.

- \+ One mechanism, which covers every way of stopping.
- \- A disconnection cannot be told apart from a silent sensor, as OQ.2 asks.

##### 2.3 Both

The timeout for sensors that send nothing, the Last Will for sensors that disconnect.

- \+ Both ways of stopping are detected and told apart.
- \- Two mechanisms, and one more kind of message for each sensor.

#### 3. Decision

**Alternative 2.3.** The timeout of 30 s (three missed measurements) is required by FR-05 anyway; the Last Will adds the
distinction that OQ.2 asks for. A sensor declares itself online at every connection, also after a restart of the
broker, when no Last Will is published.

#### 4. Consequences

- \+ A sensor is either `silent` (connected, no data) or `offline` (disconnected).
- \- One more message for each sensor, kept by the broker, and a timer to configure.

### ADR-0002 - The Policy Is Added with Its Room, and Then Only Replaced

**Status:** Accepted · **Answers:** ADRD.4 · **Requirements:** FR-07, FR-09, FR-10, CON-03

#### 1. Context

The platform adds rooms with their sensors (FR-10), and a room has its comfort policy from the first moment (FR-09);
later the policy is read and replaced (FR-07). The project specification imposes an HTTP API (CON-03), but not how
the operations are mapped onto resources and HTTP methods.

#### 2. Alternatives

##### 2.1 Room and Policy Created Separately

The room is added with one request, its policy with a second one.

- \+ Each request is simple.
- \- Between the two requests a room exists without a policy, against FR-09.

##### 2.2 Policy Inside the Request That Adds the Room

The policy is sent together with the room; then it is a part of the room that is only read and replaced.

- \+ A room is never incomplete.
- \+ Changing the limits does not touch the sensors.
- \- The sensors of a room cannot be changed without removing and adding the room again.

##### 2.3 One "Create or Replace" Request for the Room

The same request creates the room if it is missing, and replaces it, sensors and policy, otherwise.

- \+ One request for everything.
- \- Adding a room that exists is no longer refused (FR-10): a typing error in the identifier creates a new room.
- \- Changing the limits requires sending the sensors again.

#### 3. Decision

**Alternative 2.2.** Each operation has one meaning: a room is added once, and refused if it exists; the policy of an
existing room is replaced, and refused if the room does not exist.

#### 4. Consequences

- \+ A room and its policy are created in one request.
- \- The sensors of a room are fixed until the room is removed (acceptable for the pilot).

### ADR-0003 - One File for the Rooms, One File for Each Policy

**Status:** Accepted · **Answers:** ADRD.5 · **Requirements:** FR-07, FR-08, FR-11, CON-04

#### 1. Context

The rooms and their policies are saved at every change and loaded at start-up (FR-08), in local files without a
database (CON-04). The policy of a room is replaced on its own (FR-07), and a room can be removed (FR-11). The files
are JSON, the same format as the API (CON-03).

#### 2. Alternatives

##### 2.1 One File for Everything

- \+ One file, always consistent with itself.
- \- Replacing the policy of one room rewrites the data of all the rooms; a crash while writing damages them all.

##### 2.2 One File for the Rooms, One File for Each Policy

- \+ Replacing a policy rewrites only its file; removing a room deletes it.
- \- Two kinds of files must stay consistent.

##### 2.3 One File for Each Room, with Its Sensors and Its Policy

- \+ Each change touches one file.
- \- Listing the rooms means reading every file.

#### 3. Decision

**Alternative 2.2.** The list of the rooms changes rarely, the policies more often: each change rewrites only the
file it concerns, and the list of the rooms is read at once.

#### 4. Consequences

- \+ Each change is small, and a failure while writing damages at most one file.
- \+ If the storage changes (e.g., a database), only the part of the code that reads and writes the files changes.
- \- A room listed without its policy file is an error at start-up.

### ADR-0004 - One Subscription for Each Kind of Message, Filtered by the Registry

**Status:** Accepted · **Answers:** ADRD.6 · **Requirements:** FR-04, FR-10, FR-11, QR-02

#### 1. Context

One Room Monitor serves all the rooms of the floor, and rooms are added and removed while it runs (FR-10, FR-11). The
messages of sensors that are not registered are discarded and logged (FR-04). Each sensor publishes on its own topics,
which name its room and itself, so the Room Monitor can subscribe in several ways. After a reconnection to the broker
the subscriptions must be made again (QR-02).

#### 2. Alternatives

##### 2.1 One Subscription for Each Registered Room

Added when a room is added, removed when the room is removed.

- \+ Only the messages of the registered rooms arrive.
- \- Adding a room must also change the subscriptions, and every reconnection must subscribe again to the current
  list of rooms: a missed subscription loses messages.
- \- The check of the registry is needed anyway: a sensor that is not registered can publish in a registered room.

##### 2.2 One Subscription for Everything the Sensors Publish

- \+ One subscription.
- \- It also delivers topics that the sensors may use for other purposes, with an unknown format.

##### 2.3 One Subscription for Each Kind of Message

One for the measurements and one for the status of all the rooms, made at every connection; the registry decides
which messages are accepted.

- \+ The subscriptions never change.
- \- The messages of the rooms that are not registered arrive, and are discarded.

#### 3. Decision

**Alternative 2.3.** There is **one rule in one place**: a message is accepted only if its room and its sensor are
registered. Every message received has a known format.

#### 4. Consequences

- \+ Adding or removing a room does not touch MQTT, and the subscriptions are renewed at every connection.
- \+ Messages of unknown rooms, unknown sensors and removed rooms are discarded by the same check.
- \- The traffic of the rooms that are not registered arrives and is discarded (acceptable with 20 sensors on a local
  network; to reconsider for a whole building).
- \- The status that the broker keeps for each sensor is delivered when the Room Monitor subscribes: if the room of
  the sensor is added later, that status has already been discarded. The sensor stays `unknown` until its first
  measurement, at most 10 s later.

---

[← Requirements](02-requirements.md) · [↑ Project documents](../04-project-documents.md) · [Architecture and Components →](04-architecture-and-components.md)
