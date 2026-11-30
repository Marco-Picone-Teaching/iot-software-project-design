# Background - UML State Diagrams

[← UML Sequence Diagrams](05-uml-sequence-diagrams.md) · [↑ Background](README.md) · [Flowcharts →](07-flowcharts.md)

A **state diagram** (or *state machine*) describes an entity whose behavior **depends on its current state**: which
states it can be in, which **events** make it change state (*transitions*) and what happens during a transition. Use it
when a sentence like *"it depends on whether the device is ..."* appears in the requirements.

If you already know **Finite State Machines (FSMs)** from other courses: a UML state diagram is the graphical notation
of a finite state machine, with a few extensions. [Section 4](#4-state-diagrams-and-finite-state-machines) explains the
relationship.

## 1. States and Transitions

```mermaid
stateDiagram-v2
    [*] --> Unknown
    Unknown --> Online: first measurement
    Online --> Silent: no measurement for 30 s
    Silent --> Online: new measurement
    Online --> Offline: status "offline"
    Offline --> [*]: sensor removed
```

| Syntax | Meaning |
|---|---|
| `[*] --> A` | Initial state (the black dot) |
| `A --> [*]` | Final state |
| `A --> B: event` | Transition from A to B when the event happens |
| `A --> B: event [condition] / action` | UML convention: the transition happens only if the condition (*guard*) holds, and executes the action |

The diagram above is the view of a sensor **as seen by the Room Monitor**: it is not the sensor itself, but the state
the monitor keeps about it.

## 2. Guards and Actions

Guards and actions make the rules precise. Mermaid treats the text after `:` as a label, so the UML convention
`event [guard] / action` can be written directly:

```mermaid
stateDiagram-v2
    [*] --> Normal
    Normal --> Alerting: measurement [value above 26] / raise alert
    Alerting --> Normal: measurement [value 26 or less] / clear alert
    Alerting --> Alerting: measurement [value above 26]
```

The self-transition on `Alerting` shows that a second high value does **not** produce a second alert: a detail that
would be easy to miss in plain text.

## 3. Composite States and Notes

A state can contain sub-states, and notes can explain what happens inside a state:

```mermaid
stateDiagram-v2
    [*] --> Connected
    state Connected {
        [*] --> Measuring
        Measuring --> Publishing: period elapsed
        Publishing --> Measuring: message sent
    }
    Connected --> Disconnected: connection lost
    Disconnected --> Connected: reconnected
    note right of Disconnected
        the broker publishes the Last Will
    end note
```

## 4. State Diagrams and Finite State Machines

A **Finite State Machine (FSM)** is a model of computation defined by:

- a **finite set of states**, one of which is the **initial state**;
- a set of **events** (the inputs);
- a **transition function** *state × event → next state*.

A state diagram draws exactly these elements: the boxes are the states, `[*]` marks the initial state and each arrow
labeled with an event is one entry of the transition function. The same machine can therefore be written as a
**transition table**, with one row per state and one column per event. For the diagram of
[Section 1](#1-states-and-transitions):

| State \ Event | measurement | no measurement for 30 s | status "offline" | sensor removed |
|---|---|---|---|---|
| **Unknown** | Online | - | - | - |
| **Online** | - | Silent | Offline | - |
| **Silent** | Online | - | **?** | - |
| **Offline** | **?** | - | - | final |

The table is a useful check of the diagram, because every cell must be filled with a decision. A `-` means *"no
transition: the event is ignored and the state does not change"* (a deliberate choice), while a **?** is a case nobody
has decided yet. For example: what happens if a *Silent* sensor sends `status "offline"`, or if an *Offline* sensor
starts publishing again? In a diagram these cases are simply missing arrows, easy to overlook; in a table they are
empty cells. The diagram in the [Sequence (and State) Diagrams](../documents/06-sequence-and-state-diagrams.md) page
shows how the Room example resolves them.

UML state diagrams **extend** the classical FSM with the elements of the *statecharts* introduced by D. Harel:

| UML element | Relationship with the classical FSM |
|---|---|
| Actions on transitions (`event / action`) | The output depends on state and event, as in a **Mealy** machine |
| Actions on states (`entry /`, `exit /`, `do /`) | The output depends only on the state, as in a **Moore** machine |
| Guards (`event [condition]`) | The same event can lead to different states depending on a condition |
| Composite (nested) states and parallel regions | Avoid duplicating transitions and the explosion of the number of states |
| Variables (e.g., `last_seen`, a target temperature) | *Extended state*: the full state is the current state **plus** the values of the variables |

Because of the variables, a state machine in software is often an *extended* state machine and is no longer strictly
"finite". In practice, the diagram shows only the **qualitative** states (the modes: `Online`, `Silent`, ...), while
the variables are attributes of the class, used by the guards. For the documents of a project, "state diagram",
"state machine" and "FSM" can be used as synonyms.

## 5. From the Diagram to the Code

A state diagram maps naturally to an enumeration and a class whose methods apply the transitions, each in its own
file:

`monitor/sensor_state.py`

```python
from enum import Enum


class SensorState(Enum):
    UNKNOWN = "unknown"
    ONLINE = "online"
    SILENT = "silent"
    OFFLINE = "offline"
```

`monitor/sensor_tracker.py`

```python
from monitor.sensor_state import SensorState


class SensorTracker:

    def __init__(self, timeout_s: float) -> None:
        self.state: SensorState = SensorState.UNKNOWN
        self.last_seen: float | None = None
        self.timeout_s: float = timeout_s

    def on_measurement(self, now: float) -> None:
        self.last_seen = now
        self.state = SensorState.ONLINE

    def on_tick(self, now: float) -> None:
        if self.state == SensorState.ONLINE and self.last_seen is not None \
                and now - self.last_seen > self.timeout_s:
            self.state = SensorState.SILENT
```

Each transition of the diagram corresponds to a condition in the code: *"from ONLINE, 31 s without measurements → SILENT"*.
The enumeration holds the finite states of the machine, while `last_seen` and `timeout_s` are the variables of the
extended state used by the guard. Each `on_...` method handles one event, so each method implements one column of the
transition table.

Note that `on_measurement` moves to `ONLINE` from **any** state, including `OFFLINE`: the code silently answers one of
the **?** cells of the table. Whenever the code takes a decision that the diagram does not show, update the diagram (or
the code) so that the two stay consistent.

## 6. Good Practices

- Name states with adjectives or nouns (`Online`, `Charging`), transitions with events (`connection lost`).
- Check that every state has a way out (no unintended dead ends) and that every event is handled in every state: a
  transition table (Section 4) makes the missing cases visible.
- Draw a state diagram only for entities with real modes: not every class needs one.

## References

- Mermaid, *State Diagrams* - [https://mermaid.js.org/syntax/stateDiagram.html](https://mermaid.js.org/syntax/stateDiagram.html)
- OMG, *UML 2.5.1*, State Machines - [https://www.omg.org/spec/UML/2.5.1](https://www.omg.org/spec/UML/2.5.1)
- M. Fowler, *UML Distilled*, 3rd ed., Addison-Wesley, 2003 (chapter on state machine diagrams)
- D. Harel, *Statecharts: A Visual Formalism for Complex Systems*, Science of Computer Programming 8(3), 1987
- J. E. Hopcroft, R. Motwani, J. D. Ullman, *Introduction to Automata Theory, Languages, and Computation*, 3rd ed.,
  Pearson, 2006 (finite automata)

---

[← UML Sequence Diagrams](05-uml-sequence-diagrams.md) · [↑ Background](README.md) · [Flowcharts →](07-flowcharts.md)
