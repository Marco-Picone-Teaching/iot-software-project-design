# Background - UML Class Diagrams

[← Entity-Relationship Diagrams](03-er-diagrams.md) · [↑ Background](README.md) · [UML Sequence Diagrams →](05-uml-sequence-diagrams.md)

A **class diagram** describes the **static structure** of the software: the classes, what they contain and how they
are related. It is part of UML (*Unified Modeling Language*), the standard notation for software design. Unlike an
[ER diagram](03-er-diagrams.md), it shows **behavior** (methods) and code-level relationships (inheritance, dependencies).

## 1. A Class

A class is a box with three compartments: **name**, **attributes**, **methods**.

```mermaid
classDiagram
    class Measurement {
        +sensor_id: str
        +value: float
        +timestamp: float
        -_unit: str
        +is_in_range(min_value: float, max_value: float) bool
        +from_json(payload: str)$ Measurement
    }
```

| Notation | Meaning | Python |
|---|---|---|
| `+name` | Public | `self.name` |
| `-name` | Private | `self._name` (convention: leading underscore) |
| `#name` | Protected | (no direct equivalent in Python) |
| `name: type` | Attribute with its type | `self.name: type` |
| `method(param: type) return_type` | Method with parameters and return type | `def method(self, param: type) -> return_type:` |
| `method()$` | Static or class method | `@staticmethod` / `@classmethod` |
| `method()*` | Abstract method | `@abstractmethod` |

The class above corresponds to this Python code (plain class, type hints everywhere):

```python
class Measurement:

    def __init__(self, sensor_id: str, value: float, timestamp: float, unit: str) -> None:
        self.sensor_id: str = sensor_id
        self.value: float = value
        self.timestamp: float = timestamp
        self._unit: str = unit

    def is_in_range(self, min_value: float, max_value: float) -> bool:
        return min_value <= self.value <= max_value

    @classmethod
    def from_json(cls, payload: str) -> "Measurement":
        ...
```

**Stereotypes** (`<<...>>`) add a category to a class: `<<interface>>`, `<<abstract>>`, `<<enumeration>>`, or a
project-specific one such as `<<DTO>>`. Generic types are written with `~`: `list~Measurement~` is `list[Measurement]`.

```mermaid
classDiagram
    class SensorKind {
        <<enumeration>>
        TEMPERATURE
        HUMIDITY
    }
    class MeasurementSource {
        <<interface>>
        +read() float
    }
```

## 2. Relationships

| Relationship | Mermaid | Meaning | Example |
|---|---|---|---|
| Association | `A --> B` | A **knows** B and uses it over time (usually an attribute) | `RoomMonitor --> SensorRegistry` |
| Dependency | `A ..> B` | A **uses** B temporarily (parameter, local variable, creates it) | `MeasurementMapper ..> Measurement : creates` |
| Aggregation | `A o-- B` | A **groups** B, but B can exist without A | `SensorRegistry o-- Measurement` |
| Composition | `A *-- B` | A **owns** B: B is created with A and dies with A | `Room *-- Sensor` |
| Inheritance | `A <\|-- B` | B **is a** A (subclass) | `Sensor <\|-- TemperatureSensor` |
| Realization | `A <\|.. B` | B **implements** the interface A | `MeasurementSource <\|.. RandomSource` |

```mermaid
classDiagram
    class Sensor {
        <<abstract>>
        +sensor_id: str
        +measure()* float
    }
    class TemperatureSensor {
        +measure() float
    }
    class HumiditySensor {
        +measure() float
    }
    class Room {
        +room_id: str
        +sensors: list~Sensor~
    }
    class RoomMonitor
    class SensorRegistry

    Sensor <|-- TemperatureSensor
    Sensor <|-- HumiditySensor
    Room "1" *-- "1..*" Sensor : contains
    RoomMonitor "1" --> "1" SensorRegistry : stores in
```

**Multiplicity** is written in quotes at the ends of the line: `"1"`, `"0..1"`, `"0..*"` (zero or more), `"1..*"`
(one or more). `Room "1" *-- "1..*" Sensor` reads: *a room contains one or more sensors; each sensor belongs to one
room*. A **label** after `:` says what the relationship means.

## 3. How Much Detail?

A class diagram is a communication tool, not a copy of the code:

- show the classes that explain the design; omit trivial helpers, getters, setters and library classes;
- show the methods that other classes call and the attributes that explain the state;
- draw one diagram per component (or per package) rather than one huge diagram;
- in the final version, **names must match the code** (classes, methods, parameters).

## 4. Class Diagram vs ER Diagram

| | ER diagram | Class diagram |
|---|---|---|
| Describes | Data and their relationships | Software structure: data **and** behavior |
| Contains methods | No | Yes |
| Typical relationships | 1-1, 1-N, N-M with keys | Association, composition, inheritance, dependency |
| Used in | [Data Model](../documents/04-data-model.md) | [UML Class Diagrams](../documents/05-uml-class-diagrams.md) |

The same concept (e.g., *Measurement*) often appears in both: as an entity in the data model and as a class in the code.

## 5. Common Mistakes

| Mistake | Better |
|---|---|
| Every arrow is a plain association | Choose the relationship that says something (composition, dependency, ...) |
| Missing multiplicities on important relationships | `"1" *-- "1..*"` |
| Methods without parameters and return types | `evaluate(measurement: Measurement) Alert` |
| Names that do not exist in the code | Update the diagram when the code changes |

## References

- Mermaid, *Class Diagrams* - [https://mermaid.js.org/syntax/classDiagram.html](https://mermaid.js.org/syntax/classDiagram.html)
- OMG, *Unified Modeling Language (UML) Specification, Version 2.5.1* - [https://www.omg.org/spec/UML/2.5.1](https://www.omg.org/spec/UML/2.5.1)
- M. Fowler, *UML Distilled: A Brief Guide to the Standard Object Modeling Language*, 3rd ed., Addison-Wesley, 2003

---

[← Entity-Relationship Diagrams](03-er-diagrams.md) · [↑ Background](README.md) · [UML Sequence Diagrams →](05-uml-sequence-diagrams.md)
