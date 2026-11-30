# Background - Flowcharts

[← UML State Diagrams](06-uml-state-diagrams.md) · [↑ Background](README.md) · [Data Models and DTOs →](08-data-models-and-dtos.md)

A **flowchart** is a graphical representation of an **algorithm**: the **steps** to execute, the **decisions** that
select which steps are executed and the **order** in which they happen. It answers the question *"what does this part
do, step by step?"*, independently of the programming language: the same flowchart can be implemented in Python, C or
Java. In a project it is used for the algorithms inside a component: the handling of a message, a validation, a control
rule, a start-up procedure. UML has an equivalent and richer notation, the **activity diagram**; for the needs of a
small project a flowchart is usually enough.

A flowchart sits between the idea and the code: it is more precise than a sentence in natural language, but it does not
depend on variable names, libraries or syntax. This makes it the right tool to **design** an algorithm, discuss it with
the team and check it before writing code (Section 6 shows how to map it to code).

Mermaid uses the same `flowchart` syntax for flowcharts and for [architecture diagrams](02-architecture-diagrams.md):
what changes is the **meaning** of nodes and arrows. In an architecture diagram a box is a component and an arrow is a
communication; in a flowchart a box is a **step** and an arrow is the **order of execution**.

## 1. Basic Symbols

```mermaid
flowchart TB
    S(["Start / End<br/>A([...])"]) --> P["Step (an action)<br/>A[...]"]
    P --> D{"Decision?<br/>A{...}"}
    D -->|"yes"| IO[/"Input / Output<br/>A[/.../]"/]
    D -->|"no"| SUB[["Sub-procedure<br/>A[[...]]"]]
```

| Symbol | Mermaid | Meaning |
|---|---|---|
| Rounded box (stadium) | `A(["text"])` | Start or end of the procedure |
| Rectangle | `A["text"]` | A step: an action, a computation, a call |
| Diamond (rhombus) | `A{"text"}` | A decision: a question whose answers label the outgoing arrows |
| Parallelogram | `A[/"text"/]` | Input or output (a received message, a log line, a published message) |
| Box with double borders | `A[["text"]]` | A sub-procedure described in another flowchart |
| Arrow | `A --> B` / `A -->\|"label"\| B` | Next step; after a decision, the arrow is labeled with the answer |

## 2. Representing an Algorithm: the Three Control Structures

An **algorithm** is a finite sequence of unambiguous steps that solves a problem. The *structured programming theorem*
(Böhm and Jacopini, 1966) states that **every algorithm can be expressed by combining only three control structures**.
Each of them has a standard shape in a flowchart and a direct equivalent in code:

| Structure | Meaning | Flowchart | Python |
|---|---|---|---|
| **Sequence** | Steps executed one after the other | Boxes connected by arrows | Statements one after the other |
| **Selection** | A decision chooses between alternative paths | A diamond with one labeled arrow per answer, the paths join again | `if` / `elif` / `else`, `match` |
| **Iteration** | Some steps are repeated while a condition holds | An arrow that goes **back** to a previous step | `while`, `for` |

```mermaid
flowchart LR
    subgraph SEQ["Sequence"]
        direction TB
        S1["Step A"] --> S2["Step B"] --> S3["Step C"]
    end
    subgraph SEL["Selection"]
        direction TB
        C{"Condition?"} -->|"yes"| A1["Step A"]
        C -->|"no"| A2["Step B"]
        A1 --> J(["continue"])
        A2 --> J
    end
    subgraph ITE["Iteration"]
        direction TB
        W{"Condition?"} -->|"yes"| BODY["Body"]
        BODY --> W
        W -->|"no"| E(["continue"])
    end
```

Each box of a structure can in turn contain another structure (a selection inside a loop, a loop inside a branch): this
nesting is enough to describe any algorithm. The same three structures are the basis of **pseudocode**, the textual
alternative to a flowchart:

```text
connect to the broker
repeat                             # iteration
    measure                        # sequence
    publish the measurement
    if the publish failed then     # selection
        log a warning
    wait 10 s
until stop requested
disconnect
```

Use a flowchart when the decisions and the paths are the important part (they are visible at a glance); use pseudocode
when the algorithm is mostly a sequence of steps or when it must fit in a table or a comment.

## 3. Decisions and Loops

Every decision has one arrow for **each possible answer**, and each arrow is labeled. A loop is simply an arrow that goes
back to a previous step: if the decision comes **before** the body, the body may never be executed (`while`); if it
comes **after** the body, the body is executed at least once (*do-while*, written in Python as `while True:` with a
`break`).

**Example - the Room Monitor handles a received measurement (FR-02, FR-03, FR-04):**

```mermaid
flowchart TB
    START(["Message received"]) --> PARSE["Decode the SenML payload"]
    PARSE --> VALID{"Valid payload?"}
    VALID -->|"no"| WARN[/"Log a warning"/] --> DONE(["End"])
    VALID -->|"yes"| STORE["Update the latest value of the sensor"]
    STORE --> RANGE{"Value inside the<br/>comfort range?"}
    RANGE -->|"yes"| WASALERT{"Alert active<br/>for the sensor?"}
    WASALERT -->|"yes"| CLEAR["Clear the alert"] --> DONE
    WASALERT -->|"no"| DONE
    RANGE -->|"no"| ACTIVE{"Alert already active?"}
    ACTIVE -->|"yes"| DONE
    ACTIVE -->|"no"| ALERT["Raise an out-of-range alert"] --> LOG[/"Log the alert"/] --> DONE
```

**Example - a sensor publishing periodically (a loop with the decision after the body):**

```mermaid
flowchart TB
    START(["Start"]) --> CONNECT["Connect to the broker"]
    CONNECT --> MEASURE["Measure"]
    MEASURE --> PUBLISH[/"Publish the SenML measurement"/]
    PUBLISH --> WAIT["Wait 10 s"]
    WAIT --> STOP{"Stop requested?"}
    STOP -->|"no"| MEASURE
    STOP -->|"yes"| DISCONNECT["Disconnect"] --> DONE(["End"])
```

## 4. Flowchart, Sequence or State Diagram?

| Question | Diagram |
|---|---|
| What does **one part** do, step by step, and which decisions does it take? | **Flowchart** |
| Which **messages** do **several parts** exchange, and in which order? | [Sequence diagram](05-uml-sequence-diagrams.md) |
| In which **states** can an entity be, and which events change them? | [State diagram](06-uml-state-diagrams.md) |

The three diagrams often describe the same behavior from different angles. In the example above, the flowchart shows the
logic inside the Room Monitor; a sequence diagram would show the sensor, the broker and the monitor exchanging the
message; a state diagram would show the alert of a sensor moving between *normal* and *alerting*. Draw only the ones that
make the behavior clearer.

## 5. Good Practices

- One start and clearly marked ends; every path reaches an end (or loops on purpose).
- Build the flowchart only from the three control structures (Section 2): arrows that jump into the middle of another
  structure produce "spaghetti" flowcharts that are hard to read and to translate into code.
- Write steps as actions (*"Decode the payload"*) and decisions as questions (*"Valid payload?"*).
- Label every arrow that leaves a decision; cover all the answers (*yes/no*, or every value of an enumeration).
- Keep the flowchart at the level of the design, not of the code: no variable assignments or library calls.
- If a flowchart grows beyond a screen, move a part into a sub-procedure (`[[...]]`) with its own diagram.

## 6. From the Flowchart to the Code

Because a flowchart is built from the same control structures as a program, mapping it to code is mechanical:

| Flowchart element | Code |
|---|---|
| Start | The signature of a method (the trigger: a received message, a timer, a call) |
| Step | A statement or a method call |
| Decision | An `if` (or the `try` / `except` of an operation that can fail) |
| Arrow back to a previous step | A `while` or `for` loop |
| Input / Output | Reading a message, writing a log line, publishing a message |
| Sub-procedure | A call to another method, described by its own flowchart |
| End | `return` (or the end of the method) |

The first example of Section 3 becomes a method of the Room Monitor:

```python
import logging

logger: logging.Logger = logging.getLogger(__name__)


class RoomMonitor:

    def __init__(self, min_value: float, max_value: float) -> None:
        self.min_value: float = min_value
        self.max_value: float = max_value
        self.latest_values: dict[str, float] = {}
        self.active_alerts: set[str] = set()

    def on_measurement(self, sensor_id: str, payload: bytes) -> None:     # Start: "Message received"
        try:
            value: float = self.decode_senml(payload)                     # Step: "Decode the SenML payload"
        except ValueError:                                                # Decision: "Valid payload?" -> no
            logger.warning("Invalid payload from %s", sensor_id)          # Output: "Log a warning"
            return                                                        # End
        self.latest_values[sensor_id] = value                             # Step: "Update the latest value"
        if self.min_value <= value <= self.max_value:                     # Decision: "Inside the comfort range?"
            if sensor_id in self.active_alerts:                           # Decision: "Alert active?"
                self.active_alerts.remove(sensor_id)                      # Step: "Clear the alert"
        elif sensor_id not in self.active_alerts:                         # Decision: "Alert already active?"
            self.active_alerts.add(sensor_id)                             # Step: "Raise an alert"
            logger.warning("Out-of-range value %s from %s", value, sensor_id)  # Output: "Log the alert"

    def decode_senml(self, payload: bytes) -> float:                      # Sub-procedure
        ...
```

The mapping also works in the other direction: drawing the flowchart of existing code is a good way to understand it
or to check it against the design.

Each path from start to end is a possible execution: the example has five paths (invalid payload; valid inside the
range with and without an active alert; outside the range with and without an active alert). Counting the paths is a
quick way to check that no case was forgotten, and each path is a natural candidate for a **test case**.

## References

- Mermaid, *Flowcharts* - [https://mermaid.js.org/syntax/flowchart.html](https://mermaid.js.org/syntax/flowchart.html)
- ISO 5807:1985, *Information processing - Documentation symbols and conventions for data, program and system
  flowcharts* - [https://www.iso.org/standard/11955.html](https://www.iso.org/standard/11955.html)
- OMG, *UML 2.5.1*, Activities - [https://www.omg.org/spec/UML/2.5.1](https://www.omg.org/spec/UML/2.5.1)
- C. Böhm, G. Jacopini, *Flow Diagrams, Turing Machines and Languages with Only Two Formation Rules*, Communications
  of the ACM 9(5), 1966

---

[← UML State Diagrams](06-uml-state-diagrams.md) · [↑ Background](README.md) · [Data Models and DTOs →](08-data-models-and-dtos.md)
