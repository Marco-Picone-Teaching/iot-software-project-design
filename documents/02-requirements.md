# Requirements

[← Open Questions and Answers](01-open-questions-and-answers.md) · [↑ Project documents](../04-project-documents.md) · [Architecture Decision Records →](03-architecture-decision-records.md)

> Examples use the [Room running example](../03-running-example.md): a Temperature Sensor and a Humidity Sensor
> publishing SenML over MQTT, and a Room Monitor offering an HTTP API to the Building Management Platform.

**Document:** `design/v1/02-requirements.md` (REQ) - **Answers:** *what must the system achieve and how will it be evaluated?*

## Types of Requirements

A **requirement** is a statement of something the system must do, or a property it must have, that the stakeholders
(teacher, project owner, users, the team itself) agree on and that can be checked on the delivered system. The requirements
document contains three types of requirements, two kinds of supporting statements and the open points left to
the design:

| Type | Question | Example |
|---|---|---|
| Functional requirement (FR) | What must the system do? | The Room Monitor raises an alert for a temperature outside the comfort policy |
| Quality requirement (QR), also called *non-functional* | How well must it operate, under which conditions? | An alert appears in the API at most 2 s after the measurement |
| Constraint (CON) | Which restrictions must the solution respect? | Sensors are emulated in Python and publish SenML over MQTT |
| Assumption (ASM) | What do we take as true about the environment? | The clocks of all the components are synchronized |
| Scope exclusion (OUT) | What will the system deliberately **not** do? | No actuators, no user authentication |
| Open point for the design | Which questions of **how** do the requirements leave open? | How is a sensor that stopped detected? |

**Functional requirements (FR)** describe a **behavior** of the system: given an input, an event or a condition, which
output or effect the system produces. They can usually be written as *"when X happens, the system does Y"*. Handling
errors is functional too: discarding an invalid message or reporting a silent sensor is something the system *does*.

**Quality requirements (QR)**, often called **non-functional requirements (NFR)**, describe **how well** the system
provides its functions: how fast, how reliably, how securely, with which resources. They do not add new behaviors, but
they constrain all of them, and they often drive the architecture (e.g., a strict latency requirement can exclude a
cloud round trip). A QR is useful only if it is **measurable** and states its **operating conditions**: "the system is
fast" is a wish, "the alert appears at most 2 s after the measurement, with 20 sensors publishing" is a requirement. The quality model
ISO/IEC 25010 provides a checklist of the characteristics to consider:

| Characteristic (ISO/IEC 25010) | What it covers | IoT example |
|---|---|---|
| Performance efficiency | Response time, throughput, use of CPU, memory, bandwidth, energy | An alert appears in the API at most 2 s after the measurement |
| Reliability | Availability, fault tolerance, recoverability | After a broker restart, the monitor reconnects by itself within 30 s |
| Security | Confidentiality, integrity, authentication, accountability | Only authenticated clients can publish on the sensor topics |
| Compatibility | Coexistence and interoperability with other systems | Any SenML consumer can read the measurements without adaptation |
| Interaction capability (usability) | Ease of learning and use, error protection | Every API error response states the cause in a readable message (e.g., which field is invalid) |
| Maintainability | Modularity, testability, ease of modification | A new sensor type is added by configuration, without changing the monitor code |
| Flexibility (portability) | Adaptability, scalability, installability | The monitor runs unchanged on a Raspberry Pi and on a laptop |
| Safety | Avoiding harm to people and the environment | A heater is switched off if no temperature is received for 60 s |

Not every project needs a QR for every characteristic: go through the list and write the ones that matter for the
system and that the team can actually measure.

**Constraints (CON)** are restrictions on the **solution** imposed from outside the team: a mandatory technology,
protocol or data format, the available hardware, a standard, a regulation, a deadline. They are not chosen: they are
given. A choice made by the team (e.g., "we use MQTT because ...") is an **open point** answered later by the design;
it becomes a constraint only when it is imposed (e.g., by the course).

**Assumptions (ASM)** are facts about the environment that the team takes as true but that the system does not
control or verify (synchronized clocks, a reachable broker, a reliable local network). They must be written down
because, if an assumption turns out to be false, some requirements may no longer hold.

**Scope exclusions (OUT)** list what the system deliberately does not do. They prevent misunderstandings ("I thought
it also stored the history") and are as useful as the requirements themselves.

**Open points for the design** close the document. The requirements fix **what** must happen; in several places they
can be met in more than one way. Each open point is a question of **how**, with the requirements it comes from: the
design answers it, with a decision when there are several reasonable ways. Writing them down keeps the requirements
free of technical choices, and gives the design its list of questions.

**When the type is not obvious**, ask what changes if the statement is removed:

| Statement | Type | Why |
|---|---|---|
| The monitor reports a sensor as silent after 30 s without measurements | FR | The 30 s defines **what** the behavior is: without it, the behavior is undefined |
| The alert appears at most 2 s after the measurement, with 20 sensors publishing | QR | It states **how well** an existing behavior must work, under a given load |
| The components communicate over MQTT (required by the course) | CON | Imposed from outside, not chosen by the team |
| The components communicate over MQTT (chosen by the team) | Open point | A choice left to the team, answered by the design |
| The broker runs on the local network and is always reachable | ASM | Taken as true, not guaranteed by the system |

Writing useful requirements:

- give each requirement a **stable identifier** (`FR-01`, `QR-01`, `CON-01`, `ASM-01`, `OUT-01`) that is never reused;
- describe **one** clear expectation per requirement;
- state relevant **triggers, operating modes and conditions**;
- define an **observable acceptance criterion**;
- record **assumptions** and explicit **scope exclusions**.

An acceptance criterion says **how** the requirement will be checked on the delivered system. Automated tests are only
one of the possible ways:

| Verification method | How the requirement is checked | Example |
|---|---|---|
| **Demonstration** | The system is run and the expected behavior is observed (e.g., during the demo) | The broker is restarted and the Room Monitor reconnects by itself |
| **Inspection** | The code, the configuration or the documents are examined | No address is written in the code |
| **Analysis** | The result is derived from data or calculations (e.g., timestamps in the log) | The delays read in the log are all below 2 s |
| **Test** | A procedure, often automated, compares inputs and expected outputs | Covered by the separate lecture *IoT Software Testing* |

## From the Project Specification to the Requirements

Requirements are rarely given: they are **derived** from the [project specification](../03-running-example.md),
which describes the need from the point of view of who asks for the system and is usually informal, partly vague and
incomplete. This section does not list the results: it shows the **reasoning** that turns each statement of the
specification into a requirement, an open question or a decision. The results are in the tables of the next section,
where each requirement cites its source.

### The Questions to Ask about Each Statement

Read the specification one statement at a time and ask:

```mermaid
flowchart TD
    S(["A statement of the specification"]) --> C{"Is it clear<br/>and verifiable?"}
    C -->|"no: vague, not measurable,<br/>or incomplete"| OQ["Open question (OQ)<br/>asked to the stakeholders"]
    OQ -->|"answer agreed"| C
    C -->|"yes"| W{"What does it<br/>describe?"}
    W -->|"something the<br/>system does"| FR["Functional<br/>requirement (FR)"]
    W -->|"how well the<br/>system does it"| QR["Quality<br/>requirement (QR)"]
    W -->|"a restriction<br/>imposed from outside"| CON["Constraint (CON)"]
    W -->|"a fact taken as true,<br/>not controlled"| ASM["Assumption (ASM)"]
    W -->|"something the system<br/>will not do"| OUT["Exclusion (OUT)"]
    FR -.->|"leaves the team a choice<br/>among technical alternatives?"| OP["Open point<br/>for the design"]
    QR -.-> OP
```

| Question | If the answer is yes |
|---|---|
| Does it describe something the system **does** (*"when X happens, the system does Y"*)? | **FR** |
| Does it describe **how well** the system must do it (time, load, reliability, ...)? | **QR** |
| Is it **imposed** from outside, so that the team has no choice? | **CON** |
| Is it a fact about the environment that we **take as true** but do not control? | **ASM** |
| Does it say what the system will **not** do? | **OUT** |
| Is it **vague, not measurable or incomplete**, and only who asked for the system can say what it means? | **OQ**, before writing the requirement |
| Does it leave the **team** a choice among several technical alternatives? | **Open point** for the design |

The last two questions are easy to confuse. An **open question** is about **what** the system must do, and the answer
belongs to the stakeholders: the team cannot decide alone after how long a sensor is "not working". An **open point**
is about **how** to do it, and the answer belongs to the team: how to detect a sensor that stopped is a technical
choice, made during the design once the expected behavior is clear.

| | Open question (OQ) | Open point for the design |
|---|---|---|
| It is about | **What** the system must do | **How** the system does it |
| Who answers | The stakeholders (who asked for the system) | The team |
| When | Before writing the requirements | While designing, once the requirements are clear |
| Example | *"After how long is a sensor considered not working?"* | *"Do we detect it with the Last Will, with a timeout, or both?"* |

### Reasoning on Some Statements

The following examples apply the questions to some statements of the specification. A single statement often leads
to more than one item.

> *"Sensors that stop working must be signaled, so that a technician can check them."* ([SPEC.3](../03-running-example.md#3-what-the-system-must-do))

- It describes something the system **does**: signaling a sensor → it will be an **FR**.
- But *"stop working"* cannot be observed as it is: after how long without data? Is a sensor that disconnects the same
  as one that stays connected but sends nothing? These are expectations that only the stakeholders can fix →
  **open question** ([OQ.2](01-open-questions-and-answers.md#2-sensors-that-stop-working)).
- Once the behavior is clear, *how* to detect a stopped sensor (the MQTT Last Will, a timeout, or both) is a choice
  among technical alternatives → **open point**.

> *"The information must be almost real time: a building manager must notice a problem quickly."* ([SPEC.5](../03-running-example.md#5-expectations))

- It does not add a behavior: it says **how well** an existing behavior must work → it will be a **QR**.
- *"Almost real time"* and *"quickly"* are not measurable: how many seconds, and under which load? → **open question**
  ([OQ.1](01-open-questions-and-answers.md#1-almost-real-time)).
- Thinking about how to verify it raises a question that the specification does not mention: to measure a delay, the
  times of different machines must be comparable. The team cannot guarantee it, but needs it → **assumption**.

> *"The Room Monitor has no user interface: it offers an HTTP API with JSON, called by the Building Management Platform
> to add and remove rooms, to read the state of the rooms and the active alerts, and to set the comfort limits."* ([SPEC.4](../03-running-example.md#4-interfaces-and-constraints))

- *"HTTP API with JSON"* is **imposed**: the platform already exists and the team cannot choose another protocol →
  **CON**.
- *"No user interface"* says what the system will not do → **OUT**.
- The listed operations (add and remove rooms, read the state, set the limits) are things the system **does** → each
  one will be an **FR**.
- The specification does not say which resources, paths and HTTP methods to use: there are several plausible ways →
  **open point**.

> *"The rooms of the floor, with their sensors, are added and removed by the Building Management Platform (...),
> without restarting anything."* ([SPEC.3](../03-running-example.md#3-what-the-system-must-do))

- Adding and removing a room are behaviors → **FR**.
- The statement is **incomplete**: how are the sensors of a room declared? What happens to the limits, the alerts and
  the messages of a room that is removed? → **open question** ([OQ.5](01-open-questions-and-answers.md#5-adding-and-removing-a-room)).
- *"Saved to files"* (also in Section 3) leaves open how the files are organized and which part of the code writes them: a
  technical choice → **open point**.

> *"Typical comfort limits in the offices are 18-26 °C and 30-60 %RH, but each building manager may choose different
> ones."* ([SPEC.4](../03-running-example.md#4-interfaces-and-constraints))

- It is **not a requirement** by itself: it is information about the domain, useful for examples and demonstrations.
- But it raises a question: since the limits are chosen by each building manager, can a room exist without limits, or
  should the typical ones be used when none are given? Only the stakeholders can decide → **open question** ([OQ.7](01-open-questions-and-answers.md#7-a-room-without-comfort-limits)).

> *"User authentication (the pilot runs on an isolated network)."* ([SPEC.6](../03-running-example.md#6-out-of-scope-for-the-pilot))

- It explicitly excludes a feature → **OUT**.
- The reason it gives is a fact about the environment that the system does not control → **ASM**. The two are linked:
  if the network stops being isolated, the exclusion is no longer valid and security becomes a requirement.

### Questions the Specification Does Not Raise

The open questions listed in a specification are rarely all of them. Some questions appear only while writing the
requirements or the first design, because they concern what the specification **does not say**: what happens if the
MQTT broker restarts? Where are the addresses of the broker and the port of the API configured? Are the clocks of the
machines synchronized? The team must raise them, ask the stakeholders when they concern the expected behavior, and
write the answers in the open questions, and then as requirements or assumptions like all the others.

## Structure and Example

Suggested sections: context and goals; users and external systems; scope and exclusions; functional requirements;
quality requirements; constraints and assumptions; exclusions; open points for the design. Each section is numbered,
so that it can be cited (`REQ.7.1` is the first open point of section 7).

**Example (excerpt):**

In the *Source* and *Imposed by* columns, **SPEC.3** is section 3 of the
[project specification](../03-running-example.md); **OQ.2** is the [open question](01-open-questions-and-answers.md)
whose answer the requirement writes; **Team** marks a requirement raised by the team, not by the specification. The
requirements cite only the documents written before them: how each requirement is realized is left to the design,
through the open points at the end.

### Functional Requirements

| ID    | Requirement | Source | Acceptance criterion |
|-------|-------------|--------|----------------------|
| FR-01 | Each sensor publishes its measurement every 10 s. | [SPEC.4](../03-running-example.md#4-interfaces-and-constraints) | Consecutive messages of a sensor are 10 s ± 1 s apart. |
| FR-02 | The Room Monitor provides, through its API, the latest valid value and the status of each sensor of a room. | [SPEC.3](../03-running-example.md#3-what-the-system-must-do) | After a new measurement, the API returns the new value of that sensor. |
| FR-03 | The Room Monitor raises an alert when a measurement is outside the comfort policy of its room, and clears it when the value returns inside. | [SPEC.3](../03-running-example.md#3-what-the-system-must-do) | With a policy of 18..26 °C, a temperature of 27 °C produces exactly one active alert; a following 25 °C clears it. |
| FR-04 | The Room Monitor discards and logs an invalid measurement: not readable, wrong unit, value out of the sensor range (-40..85 °C, 0..100 %RH), or sensor not registered. | [SPEC.3](../03-running-example.md#3-what-the-system-must-do), [OQ.3](01-open-questions-and-answers.md#3-wrong-measurements) | An invalid message produces a log entry and no change in the API responses. |
| FR-05 | The Room Monitor reports a sensor as silent when no measurement arrives for 30 s, and as offline when it disconnects. | [SPEC.3](../03-running-example.md#3-what-the-system-must-do), [OQ.2](01-open-questions-and-answers.md#2-sensors-that-stop-working) | Stopping the measurements of a sensor makes its status `silent` in the API within 30 s ± 2 s; stopping its process makes it `offline`. |
| FR-06 | The Room Monitor provides, through its API, the active alerts of a room: measurements out of the policy and sensors that are not working. | [SPEC.3](../03-running-example.md#3-what-the-system-must-do), [OQ.4](01-open-questions-and-answers.md#4-signaling-without-a-user-interface) | The API returns exactly the alerts raised and not yet cleared. |
| FR-07 | The Building Management Platform can read and replace the comfort policy of a room; the new policy applies to the following measurements. | [SPEC.3](../03-running-example.md#3-what-the-system-must-do), [SPEC.4](../03-running-example.md#4-interfaces-and-constraints), [OQ.6](01-open-questions-and-answers.md#6-comfort-limits-for-each-room) | After replacing the temperature limits of room 101 with 18..24 °C, a measurement of 25 °C produces an alert. A policy with a lower limit not below the upper one is refused with an error, and the previous policy is kept. |
| FR-08 | The Room Monitor saves the registered rooms and their policies at every change, before answering, and loads them at start-up. | [SPEC.3](../03-running-example.md#3-what-the-system-must-do) | After adding room 101, replacing its policy and restarting the Room Monitor, the API lists room 101 with the replaced policy. |
| FR-09 | A room is always added together with its comfort policy: there is no default policy. | [SPEC.4](../03-running-example.md#4-interfaces-and-constraints), [OQ.7](01-open-questions-and-answers.md#7-a-room-without-comfort-limits) | Adding a room without a valid comfort policy is refused with an error, and the room is not created. |
| FR-10 | The Building Management Platform can add a room with its sensors (identifier and kind of each one) and list the registered rooms; only registered rooms are available in the API, and only registered sensors are accepted. | [SPEC.3](../03-running-example.md#3-what-the-system-must-do), [SPEC.4](../03-running-example.md#4-interfaces-and-constraints), [OQ.5](01-open-questions-and-answers.md#5-adding-and-removing-a-room) | After adding room 101 with `temp-01` and `hum-01`, the API returns both sensors with status `unknown`; adding room 101 again is refused with an error; asking for room 999 gives an error; a message from `temp-99` is discarded and logged. |
| FR-11 | The Building Management Platform can remove a room: its sensors, its policy and its active alerts are removed, and the following messages of its sensors are discarded. | [SPEC.3](../03-running-example.md#3-what-the-system-must-do), [OQ.5](01-open-questions-and-answers.md#5-adding-and-removing-a-room) | After removing room 101, asking for it gives an error, also after a restart, and a message from `temp-01` is discarded and logged. |

### Quality Requirements

| ID    | Requirement | Source | Acceptance criterion |
|-------|-------------|--------|----------------------|
| QR-01 | (Performance) An alert is raised at most 2 s after the time of the measurement that causes it, while all the 20 sensors are publishing. | [SPEC.5](../03-running-example.md#5-expectations), [OQ.1](01-open-questions-and-answers.md#1-almost-real-time) | Analysis: each alert is logged with the time of the measurement and the time it was raised; in the log of the demo the difference is never above 2 s (relies on ASM-01). |
| QR-02 | (Reliability) If the MQTT broker restarts, the Room Monitor reconnects by itself, without being restarted. | Team (not in the specification) | Demonstration: the broker is stopped and started again; within 30 s the Room Monitor receives measurements again, with no manual action. |
| QR-03 | (Maintainability) Broker address, HTTP port and data directory are read from a configuration file. | Team (not in the specification) | Inspection: none of these values is written in the code; changing the broker address requires only editing the configuration file. |

### Constraints

| ID     | Constraint | Imposed by |
|--------|------------|------------|
| CON-01 | Sensors are emulated in Python 3.12 and publish over MQTT. | [SPEC.4](../03-running-example.md#4-interfaces-and-constraints) |
| CON-02 | Measurements are encoded in SenML+JSON (RFC 8428). | [SPEC.4](../03-running-example.md#4-interfaces-and-constraints): format of the sensors under evaluation |
| CON-03 | The Room Monitor offers an HTTP API with JSON payloads, called by the Building Management Platform. | [SPEC.4](../03-running-example.md#4-interfaces-and-constraints): the platform already exists |
| CON-04 | Rooms and comfort policies are saved to local files on the machine of the Room Monitor (no database). | [SPEC.3](../03-running-example.md#3-what-the-system-must-do) |

### Assumptions

| ID     | Assumption | Source | If it turns out to be false |
|--------|------------|--------|-----------------------------|
| ASM-01 | The clocks of all the components are synchronized (NTP). | Team (needed to verify QR-01) | The times in the log are not comparable and QR-01 cannot be verified |
| ASM-02 | The Room Monitor, the broker and the platform run on an isolated local network; the platform is the only API client. | [SPEC.5](../03-running-example.md#5-expectations), [SPEC.6](../03-running-example.md#6-out-of-scope-for-the-pilot) | Authentication and encryption become requirements (today OUT-02) |

### Exclusions

| ID     | Excluded from the pilot | Source | Note |
|--------|-------------------------|--------|------|
| OUT-01 | Actuators (e.g., a heater) | [SPEC.6](../03-running-example.md#6-out-of-scope-for-the-pilot) | - |
| OUT-02 | User authentication | [SPEC.6](../03-running-example.md#6-out-of-scope-for-the-pilot) | Valid only under ASM-02 |
| OUT-03 | Persistence of the measurement history | [SPEC.6](../03-running-example.md#6-out-of-scope-for-the-pilot) | Possibly in a second phase |
| OUT-04 | A user interface | [SPEC.4](../03-running-example.md#4-interfaces-and-constraints), [SPEC.6](../03-running-example.md#6-out-of-scope-for-the-pilot) | Provided by the Building Management Platform |

### Open Points for the Design

| # | How? | From |
|---|---|---|
| 7.1 | How is a sensor that stopped detected, and how is a disconnection told apart from a sensor that is connected but silent? | FR-01, FR-05, FR-06 ([OQ.2](01-open-questions-and-answers.md#2-sensors-that-stop-working): left to the team) |
| 7.2 | How are a room and its comfort policy added and changed through the API, given that a room always has its policy? | FR-07, FR-09, FR-10, CON-03 ([OQ.4](01-open-questions-and-answers.md#4-signaling-without-a-user-interface): left to the team) |
| 7.3 | How are the registered rooms and their policies saved, so that they survive a restart and each change stays small? | FR-07, FR-08, FR-11, CON-04 |
| 7.4 | How does the Room Monitor receive the messages of the rooms, which are added and removed while it runs? | FR-04, FR-10, FR-11 |
| 7.5 | How does the Room Monitor notice that the broker is back, and reconnect? | QR-02 |

---

[← Open Questions and Answers](01-open-questions-and-answers.md) · [↑ Project documents](../04-project-documents.md) · [Architecture Decision Records →](03-architecture-decision-records.md)
