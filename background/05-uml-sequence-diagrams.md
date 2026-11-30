# Background - UML Sequence Diagrams

[← UML Class Diagrams](04-uml-class-diagrams.md) · [↑ Background](README.md) · [UML State Diagrams →](06-uml-state-diagrams.md)

A **sequence diagram** shows **how parts interact over time** in one scenario: who sends which message to whom, and in
which order. Time flows **from top to bottom**; each participant has a vertical *lifeline*.

## 1. Participants and Messages

```mermaid
sequenceDiagram
    participant T as Temperature Sensor
    participant B as MQTT Broker
    participant M as Room Monitor

    T->>B: PUBLISH temperature (21.5 Cel)
    B->>M: deliver message
    M->>M: validate and store
```

| Syntax | Meaning |
|---|---|
| `participant X as Name` | A participant (component, process, object) with a short alias |
| `actor U as User` | A human participant |
| `A->>B: text` | A message from A to B (solid line): a call, a request, a published message |
| `B-->>A: text` | A reply (dashed line): a return value, a response |
| `A-)B: text` | An asynchronous message (A does not wait) |
| `A->>A: text` | A self-call (internal processing) |
| `Note over A,B: text` | A note spanning one or more participants |
| `autonumber` | Numbers the messages automatically |

## 2. Request and Response

A synchronous request waits for a response. Activation bars (`+` and `-`) show when a participant is busy:

```mermaid
sequenceDiagram
    actor U as Building manager
    participant C as Building Management Platform
    participant M as Room Monitor

    U->>C: open room 101
    C->>+M: GET /rooms/101/sensors
    M-->>-C: 200 OK [temp-01 21.5 Cel, hum-01 45 %RH]
    C-->>U: show values
```

## 3. Alternatives, Options and Loops

Fragments express conditions and repetitions. They are essential to show **failure flows**.

```mermaid
sequenceDiagram
    participant T as Temperature Sensor
    participant B as MQTT Broker
    participant M as Room Monitor

    loop every 10 s
        T->>B: PUBLISH temperature
        B->>M: measurement
        alt valid SenML
            M->>M: update latest value
            opt value outside the comfort policy
                M->>M: raise alert
            end
        else invalid payload
            M->>M: log warning, discard
        end
    end
```

| Fragment | Meaning |
|---|---|
| `alt condition ... else other ... end` | Alternatives: exactly one branch is executed |
| `opt condition ... end` | Optional: executed only if the condition holds |
| `loop description ... end` | Repetition |
| `par ... and ... end` | Parallel branches |
| `critical ... end` | An action that must be atomic (e.g., under a lock) |

## 4. Two Levels of Detail

| Level | Participants | Must agree with |
|---|---|---|
| System interaction | Processes, devices, broker, external systems | The [contracts](../documents/07-communication-contracts.md) (topics, endpoints, payloads) |
| Internal interaction | Objects of one component (`RoomMonitor`, `SensorRegistry`, ...) | The [class diagram](04-uml-class-diagrams.md) (method names and parameters) |

Internal example: the messages are **method calls** and the replies are **return values**.

```mermaid
sequenceDiagram
    participant R as RoomMonitor
    participant P as MeasurementMapper
    participant S as SensorRegistry

    R->>P: from_senml(payload, sensor_id)
    P-->>R: measurement
    R->>S: update(measurement)
```

## 5. Good Practices

- One diagram per scenario, with a title that cites the related requirements (e.g., *"FR-03 - Alert"*).
- State the initial conditions in a note when they matter.
- Show at least one failure flow (`alt` with an invalid input, a timeout, an unavailable device).
- Use the same names as the contracts (topics, endpoints) and the code (methods).

## References

- Mermaid, *Sequence Diagrams* - [https://mermaid.js.org/syntax/sequenceDiagram.html](https://mermaid.js.org/syntax/sequenceDiagram.html)
- OMG, *UML 2.5.1*, Interactions - [https://www.omg.org/spec/UML/2.5.1](https://www.omg.org/spec/UML/2.5.1)
- M. Fowler, *UML Distilled*, 3rd ed., Addison-Wesley, 2003 (chapter on sequence diagrams)

---

[← UML Class Diagrams](04-uml-class-diagrams.md) · [↑ Background](README.md) · [UML State Diagrams →](06-uml-state-diagrams.md)
