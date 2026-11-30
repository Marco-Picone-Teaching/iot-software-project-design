# Sequence (and State) Diagrams

[← UML Class Diagrams](05-uml-class-diagrams.md) · [↑ Project documents](../04-project-documents.md) · [Communication Contracts →](07-communication-contracts.md)

> Examples use the [Room running example](../03-running-example.md): a Temperature Sensor and a Humidity Sensor
> publishing SenML over MQTT, and a Room Monitor offering an HTTP API to the Building Management Platform.

> **New to the notation?** Read the background guides on [UML Sequence Diagrams](../background/05-uml-sequence-diagrams.md), [UML State Diagrams](../background/06-uml-state-diagrams.md) and [Flowcharts](../background/07-flowcharts.md) first.

**Document:** interaction section of `design/02-design.md` - **Answers:** *how do the parts collaborate over time in a
scenario?*

The behavior of the system is described with three complementary kinds of diagrams. Each one answers a different
question: draw only the ones that make the behavior clearer.

| Diagram | Question it answers | Section |
|---|---|---|
| **Sequence diagram** | Which messages do the parts exchange, and in which order, in one scenario? | [1](#1-sequence-diagrams) |
| **State diagram** | In which states can an entity be, and which events change them? | [2](#2-state-diagrams) |
| **Flowchart** | Which steps and decisions does one part execute (an algorithm)? | [3](#3-flowcharts) |

## 1. Sequence Diagrams

A sequence diagram describes **one scenario**: who sends which message to whom, and in which order. Use two
complementary levels of detail:

| View | Purpose |
|---|---|
| System interaction | Messages exchanged between devices, services and external systems (must agree with the contracts) |
| Internal object interaction | Collaboration of the designed classes inside a component (must agree with the class diagrams) |

For each sequence, identify the related requirements, the initial conditions, the triggering event, the messages and the
final observable outcome. Include **at least one meaningful failure flow** (invalid input, unavailable device), in a
separate diagram or in an `alt` branch.

Each system interaction below refers to the [communication contracts](07-communication-contracts.md) it uses: the
topics, the endpoints, the status codes and the error codes in the diagrams are the same as in the contracts.

| Section | Scenario | Contracts |
|---|---|---|
| 1.1 | A measurement arrives | C-01, C-02 |
| 1.2 | A sensor disconnects and reconnects | C-03 |
| 1.3 | The platform adds a room | C-04 |
| 1.4 | The platform reads the rooms, the sensors and the alerts | C-05, C-07, C-08 |
| 1.5 | The platform replaces the comfort policy of a room | C-09, C-10 |
| 1.6 | The platform removes a room | C-06 |
| 1.7 | Internal interaction: the Room Monitor handles a measurement | - (class diagram) |

### 1.1 System Interaction: a Measurement Arrives

The most frequent scenario: a sensor publishes a measurement (C-01; C-02 is identical for humidity) and the Room
Monitor processes it. The diagram shows the three possible outcomes: the value is stored, the value is stored and
raises an alert, the message is discarded.

- **Requirements:** FR-02, FR-03, FR-04
- **Initial condition:** room 101 is registered (Section 1.3); its temperature limits are 18..26 °C
- **Trigger:** the Temperature Sensor publishes 27.0 °C

```mermaid
sequenceDiagram
    participant T as Temperature Sensor
    participant B as MQTT Broker
    participant M as Room Monitor

    Note over M: temperature policy of room 101: 18..26 °C
    T->>B: PUBLISH home/room/101/sensor/temp-01/telemetry<br/>C-01, QoS 0, SenML 27.0 Cel
    B->>M: same message
    alt valid measurement
        Note over M: latest value updated (FR-02)
        opt value outside the policy and no active alert
            Note over M: alert "out_of_range" raised (FR-03)
        end
    else invalid measurement (see C-01, invalid input)
        Note over M: warning logged, message discarded (FR-04)
    end
```

### 1.2 System Interaction: a Sensor Disconnects and Reconnects

The failure flow of the MQTT side (C-03): the sensor crashes, the broker publishes its Last Will, and when the sensor
comes back it declares itself `online` again. The state of the sensor follows the
[state diagram](#21-example-a-sensor-as-seen-by-the-room-monitor).

- **Requirements:** FR-05, QR-02
- **Initial condition:** `temp-01` is connected and `online`
- **Trigger:** the sensor process is killed, then restarted

```mermaid
sequenceDiagram
    participant T as Temperature Sensor
    participant B as MQTT Broker
    participant M as Room Monitor

    T->>B: CONNECT (Last Will: status "offline", QoS 1, retained)
    T->>B: PUBLISH .../sensor/temp-01/status {"status": "online"}<br/>C-03, QoS 1, retained
    B->>M: status "online"
    Note over M: temp-01: Online

    Note over T: the process is killed
    Note over B: no PINGREQ for 1.5 × keep alive (45 s)
    B->>M: Last Will: .../sensor/temp-01/status {"status": "offline"}
    Note over M: temp-01: Offline

    Note over T: the process is restarted
    T->>B: CONNECT (Last Will registered again)
    T->>B: PUBLISH .../sensor/temp-01/status {"status": "online"}
    B->>M: status "online"
    Note over M: temp-01: Online
```

If the sensor stays connected but stops publishing (e.g., its measurement loop is blocked), no Last Will is published:
the Room Monitor detects it with the 30 s timeout and the sensor becomes `silent` (FR-05, ADR-0001).

### 1.3 System Interaction: the Platform Adds a Room

The platform registers a new room, with its sensors and its comfort policy (C-04). Before answering, the Room Monitor
saves the room and its policy to the data files (FR-08). From now on, the messages of the sensors of the room are
accepted.

- **Requirements:** FR-08, FR-09, FR-10
- **Initial condition:** room 101 is not registered
- **Trigger:** the platform adds room 101 with `temp-01`, `hum-01` and the limits 18..26 °C, 30..60 %RH

```mermaid
sequenceDiagram
    participant P as Building Management Platform
    participant M as Room Monitor
    participant F as Data files

    P->>+M: POST /rooms (C-04)<br/>{101, sensors temp-01 hum-01, comfort_policy}
    alt valid room, not registered, sensors not in use
        M->>F: write rooms.json and policies/101.json
        alt files written
            Note over M: temp-01, hum-01: Unknown
            M-->>P: 201 Created, Location: /rooms/101
        else files not writable
            M-->>P: 500 {"error": "storage_error"}, nothing added
        end
    else body not valid JSON
        M-->>P: 400 {"error": "invalid_json"}
    else missing or wrong field (e.g., no comfort_policy)
        M-->>P: 400 {"error": "invalid_field"}
    else min_value >= max_value
        M-->>P: 400 {"error": "invalid_range"}
    else room 101 already registered
        M-->>P: 409 {"error": "room_exists"}
    else a sensor belongs to another room
        M-->>-P: 409 {"error": "sensor_in_use"}
    end
```

### 1.4 System Interaction: the Platform Reads the Rooms, the Sensors and the Alerts

The platform reads the registered rooms (C-05), the state of the sensors of a room (C-07) and its active alerts (C-08).
These requests only read data: they never change the state of the Room Monitor.

- **Requirements:** FR-02, FR-05, FR-06, FR-10
- **Initial condition:** `temp-01` measured 27.0 °C (Section 1.1); `hum-01` has been silent for more than 30 s
- **Trigger:** a building manager opens room 101 in the platform

```mermaid
sequenceDiagram
    participant P as Building Management Platform
    participant M as Room Monitor

    P->>+M: GET /rooms (C-05)
    M-->>-P: 200 OK [room 101 with its sensors and policy]

    P->>+M: GET /rooms/101/sensors (C-07)
    M-->>-P: 200 OK [temp-01 online 27.0 Cel, hum-01 silent 45.0 %RH]

    P->>+M: GET /rooms/101/alerts (C-08)
    M-->>-P: 200 OK [temp-01 out_of_range, hum-01 silent]

    P->>+M: GET /rooms/999/sensors
    M-->>-P: 404 Not Found {"error": "unknown_room"}
```

### 1.5 System Interaction: the Platform Replaces the Comfort Policy of a Room

The platform reads the current policy (C-09) and replaces it as a whole (C-10). In every failure flow the previous
policy is kept.

- **Requirements:** FR-07, FR-08
- **Initial condition:** room 101 has the policy set in Section 1.3
- **Trigger:** the building manager lowers the upper temperature limit to 24 °C

```mermaid
sequenceDiagram
    participant P as Building Management Platform
    participant M as Room Monitor
    participant F as Data files

    P->>+M: GET /rooms/101/comfort-policy (C-09)
    M-->>-P: 200 OK {temperature 18..26 Cel, humidity 30..60 %RH}

    P->>+M: PUT /rooms/101/comfort-policy (C-10)<br/>{temperature 18..24 Cel, humidity 30..60 %RH}
    alt valid policy, room registered
        M->>F: write policies/101.json
        alt file written
            M-->>P: 200 OK (new policy)
        else file not writable
            M-->>P: 500 {"error": "storage_error"}, previous policy kept
        end
    else body not valid JSON, or missing or wrong field
        M-->>P: 400 {"error": "invalid_json" or "invalid_field"}
    else min_value >= max_value
        M-->>P: 400 {"error": "invalid_range"}
    else unknown room
        M-->>-P: 404 {"error": "unknown_room"}
    end
```

### 1.6 System Interaction: the Platform Removes a Room

The platform removes a room (C-06). The Room Monitor updates the data files and then forgets everything about the
room; a later message from one of its sensors is discarded.

- **Requirements:** FR-08, FR-11
- **Initial condition:** room 101 is registered, `temp-01` is online
- **Trigger:** room 101 is no longer part of the pilot

```mermaid
sequenceDiagram
    participant P as Building Management Platform
    participant M as Room Monitor
    participant F as Data files
    participant T as Temperature Sensor

    P->>+M: DELETE /rooms/101 (C-06)
    alt room registered
        M->>F: rewrite rooms.json, delete policies/101.json
        alt files written
            Note over M: sensors, latest values and alerts of room 101 removed
            M-->>P: 204 No Content
        else files not writable
            M-->>P: 500 {"error": "storage_error"}, nothing removed
        end
    else unknown room
        M-->>-P: 404 {"error": "unknown_room"}
    end

    T->>M: PUBLISH .../sensor/temp-01/telemetry (via the broker)
    Note over M: sensor not registered: warning logged, message discarded (FR-04)
```

### 1.7 Internal Interaction: the Room Monitor Handles a Measurement

The same scenario of Section 1.1, seen **inside** the Room Monitor: the participants are the classes of the
[class diagram](05-uml-class-diagrams.md) and the messages are their method calls, with the same names and parameters.

```mermaid
sequenceDiagram
    participant R as RoomMonitor
    participant P as MeasurementMapper
    participant S as SensorRegistry
    participant C as ComfortEvaluator
    participant A as AlertRegistry

    R->>P: from_senml(payload, sensor_id)
    P-->>R: measurement (or ValueError)
    R->>S: update(measurement)
    R->>C: evaluate(room_id, measurement)
    C-->>R: alert (or None)
    alt alert
        R->>A: raise_alert(alert)
        A-->>R: False if already active
    else None
        R->>A: clear(sensor_id, "out_of_range")
    end
```

## 2. State Diagrams

When an entity has distinct **states** and its behavior depends on the current one, a state diagram complements the
sequences: a sequence shows one scenario, a state diagram shows **all** the possible evolutions of one entity.

### 2.1 Example: a Sensor as Seen by the Room Monitor

The availability of a sensor, as tracked by the Room Monitor (FR-05). A sensor starts in `Unknown` when its room is
added (C-04, FR-10): it is registered, but nothing has been heard from it yet. The events are the messages of
C-01 ... C-03 and the 30 s timeout. When the room is removed (C-06, FR-11), the sensor is removed in whatever state it
is: this is not drawn, to keep the diagram readable, and is written in the transition table.

```mermaid
stateDiagram-v2
    [*] --> Unknown
    Unknown --> Online: status "online" or first measurement
    Online --> Silent: no measurement for 30 s
    Silent --> Online: new measurement
    Online --> Offline: status "offline" (LWT)
    Silent --> Offline: status "offline" (LWT)
    Offline --> Online: status "online"
```

### 2.2 What to Write for Each State Diagram

A state diagram is a **finite state machine** (see [State Diagrams and Finite State Machines](../background/06-uml-state-diagrams.md#4-state-diagrams-and-finite-state-machines)):
a finite set of states, an initial state and a transition for each *(state, event)* pair. For each state diagram in
the design document:

- list the **events** the entity reacts to and link each transition to the requirement it implements;
- decide what happens for **every** *(state, event)* pair, also when the answer is "nothing". A **transition table**
  next to the diagram makes the missing cases visible;
- keep the **variables** used by the guards (timestamps, thresholds, counters) as attributes of the class, not as
  additional states, and make sure they appear in the class diagram.

### 2.3 Example: the Transition Table

The diagram of Section 2.1 written as a table, with one row per state and one column per event (`-` = the event is
ignored and the state does not change):

| State \ Event | status "online" | measurement | no measurement for 30 s | status "offline" (LWT) | room removed (C-06) |
|---|---|---|---|---|---|
| **Unknown** | Online | Online | - | - | removed |
| **Online** | - | - | Silent | Offline | removed |
| **Silent** | - | Online | - | Offline | removed |
| **Offline** | Online | - | - | - | removed |

The table documents a decision that the diagram alone leaves implicit: a measurement from an *Offline* sensor does
**not** bring it back *Online*: the sensor must first publish `status "online"` on its status topic, which it does at
every connection (C-03). The last column shows another advantage of the table: an event that is valid in every state
(the removal of the room) is one column, instead of four arrows. If the team decides otherwise, the table, the diagram
and the code change together.

## 3. Flowcharts

When the logic **inside** a component has several steps and decisions (validation, rules, error handling), that logic
is an **algorithm**, and a flowchart describes it better than text (see [Representing an Algorithm](../background/07-flowcharts.md#2-representing-an-algorithm-the-three-control-structures)).
Draw it before writing the code: each decision becomes a condition, and each path from start to end is a possible
execution to check.

### 3.1 Example: How the Room Monitor Handles a Measurement

The algorithm executed at each received message (FR-02, FR-03, FR-04). It is the step-by-step view of what Sections 1.1
and 1.7 show as messages: here the decisions and the order of the steps are explicit.

```mermaid
flowchart TB
    START(["Message received"]) --> PARSE["Decode the SenML payload"]
    PARSE --> VALID{"Valid payload from<br/>a registered sensor?"}
    VALID -->|"no"| WARN[/"Log a warning"/] --> DONE(["End"])
    VALID -->|"yes"| STORE["Update the latest value"]
    STORE --> RANGE{"Inside the limits of<br/>the room policy?"}
    RANGE -->|"yes"| CLEAR["Clear the out-of-range alert, if active"] --> DONE
    RANGE -->|"no"| ALERT["Raise an out-of-range alert, if not active"] --> DONE
```

---

[← UML Class Diagrams](05-uml-class-diagrams.md) · [↑ Project documents](../04-project-documents.md) · [Communication Contracts →](07-communication-contracts.md)
