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
project-specific one such as `<<DTO>>`. A class that comes from an external library, drawn only because
a class of the project extends it, is marked `<<external library>>`, and the library is named in the text. Generic types are written with `~`: `list~Measurement~` is `list[Measurement]`.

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
| Association | `A --> B` | A **knows** B and uses it over time: B is an attribute of A, named on the arrow | `RoomMonitor --> SensorRegistry : sensors` |
| Dependency | `A ..> B` | A **uses** B temporarily (parameter, local variable, class method, creates it) | `RoomMonitor ..> SenmlCodec : decodes with` |
| Aggregation | `A o-- B` | A **groups** B, but B can exist without A | Rarely needed: a plain association says the same, and this guide does not use it |
| Composition | `A *-- B` | A **owns** B: B belongs only to A, is created with A and dies with A | `Room *-- Sensor : sensors` |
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
    }
    class RoomMonitor
    class SensorRegistry

    Sensor <|-- TemperatureSensor
    Sensor <|-- HumiditySensor
    Room "1" *-- "1..*" Sensor : sensors
    RoomMonitor "1" --> "1" SensorRegistry : sensors
```

**Multiplicity** is written in quotes at the ends of the line: `"1"`, `"0..1"`, `"0..*"` (zero or more), `"1..*"`
(one or more). `Room "1" *-- "1..*" Sensor` reads: *a room contains one or more sensors; each sensor belongs to one
room*. The **label** after `:` is the name of the attribute that holds the other object (`sensors`); on a dependency
it says what the use is (`decodes with`).

### 2.1 Attribute or Association?

The same field of a class could be written in the box or drawn as an arrow. Choose one rule and keep it:

- **values** (`str`, `float`, enumerations, data classes) are **attributes**, inside the box;
- the **objects** that a class works with are **associations**, with the name of the attribute on the arrow;
- a **composition** (◆) when the other object belongs only to this class and lives as long as it; a **plain arrow**
  when it is shared, or belongs to someone else;
- each attribute appears **once**: never both in the box and on an arrow.

```python
class RoomMonitor:

    def __init__(self, sensors: SensorRegistry, silent_timeout_s: float) -> None:
        self.sensors: SensorRegistry = sensors          # an object, shared: plain arrow "sensors"
        self.silent_timeout_s: float = silent_timeout_s  # a value: attribute in the box
```

```mermaid
classDiagram
    class RoomMonitor {
        +silent_timeout_s: float
    }
    class SensorRegistry
    RoomMonitor --> "1" SensorRegistry : sensors
```

With the rule, the diagram answers a question that the code hides: who **owns** each object, and who only uses it.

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
| Used in | [Data Model](../documents/05-data-model.md) | [UML Class Diagrams](../documents/06-uml-class-diagrams.md) |

The same concept (e.g., *Measurement*) often appears in both: as an entity in the data model and as a class in the code.

## 5. Common Mistakes

| Mistake | Better |
|---|---|
| Every arrow is a plain association | Choose the relationship that says something (composition, dependency, ...) |
| The same attribute in the box and on an arrow | Once: values in the box, objects on the arrows |
| A verb on an association (`stores in`) | The name of the attribute (`sensors`) |
| Missing multiplicities on important relationships | `"1" *-- "1..*"` |
| Methods without parameters and return types | `evaluate(measurement: Measurement) Alert` |
| Names that do not exist in the code | Update the diagram when the code changes |

## 6. A Complete Example: from the Diagram to the Code

A very small IoT example, focused on **inheritance**: every device has an identifier, a name and a connection state;
a **sensor** is a device that also measures a value; an **actuator** is a device that can also be turned on and off.
Each level **adds attributes and methods**, and some methods are **redefined** (overridden) to add information.

```mermaid
classDiagram
    class Device {
        +device_id: str
        +name: str
        +online: bool
        +connect() None
        +disconnect() None
        +describe() str
    }
    class Sensor {
        <<abstract>>
        +unit: str
        +last_value: float
        +read()* float
        +describe() str
    }
    class TemperatureSensor {
        +min_value: float
        +max_value: float
        +read() float
    }
    class Actuator {
        +is_on: bool
        +turn_on() None
        +turn_off() None
        +describe() str
    }
    class SmartLamp {
        +brightness: int
        +set_brightness(level: int) None
        +describe() str
    }

    Device <|-- Sensor
    Device <|-- Actuator
    Sensor <|-- TemperatureSensor
    Actuator <|-- SmartLamp
```

How to read it:

| In the diagram | Meaning | In the code |
|---|---|---|
| `Device <\|-- Sensor` | A `Sensor` **is a** `Device`: it has everything a device has | `class Sensor(Device, ABC):` |
| Attributes listed only in `Sensor` (`unit`, `last_value`) | Each subclass **adds** its own attributes; the inherited ones are not repeated | `super().__init__(device_id, name)`, then `self.unit = unit` |
| `<<abstract>>` and `read()*` | `Sensor` cannot be created: each concrete sensor must define how it reads | `@abstractmethod def read(self) -> float` |
| `read()` repeated in `TemperatureSensor` | The concrete class **implements** the abstract method | `def read(self) -> float:` with the simulated measurement |
| `describe()` repeated in a subclass | The method is **overridden**: the subclass extends the inherited behavior | `return f"{super().describe()} - ..."` |
| `set_brightness(level: int)` only in `SmartLamp` | A **new** method, available only from this class down | It also calls the inherited `turn_on()` / `turn_off()` |

The complete code: **one class per file**, grouped in the `devices` package, and the program that uses them in a
separate `main.py` (plain classes, type hints everywhere):

```text
devices-example/
├── devices/
│   ├── __init__.py
│   ├── device.py              # Device
│   ├── sensor.py              # Sensor (abstract)
│   ├── temperature_sensor.py  # TemperatureSensor
│   ├── actuator.py            # Actuator
│   └── smart_lamp.py          # SmartLamp
└── main.py                    # creates the devices and uses them
```

Each subclass imports only the class it extends: the `import` lines follow the arrows of the diagram.

`devices/device.py`

```python
class Device:
    """ Any device of the system: it has an identifier, a name and can be online or offline """

    def __init__(self, device_id: str, name: str) -> None:
        self.device_id: str = device_id
        self.name: str = name
        self.online: bool = False

    def connect(self) -> None:
        self.online = True

    def disconnect(self) -> None:
        self.online = False

    def describe(self) -> str:
        state: str = "online" if self.online else "offline"
        return f"{self.device_id} ({self.name}) - {state}"
```

`devices/sensor.py`

```python
from abc import ABC, abstractmethod

from devices.device import Device


class Sensor(Device, ABC):
    """ A device that measures a quantity: adds the unit and the last measured value (abstract) """

    def __init__(self, device_id: str, name: str, unit: str) -> None:
        super().__init__(device_id, name)
        self.unit: str = unit
        self.last_value: float | None = None

    @abstractmethod
    def read(self) -> float:
        """ Each kind of sensor reads its value in its own way """

    def describe(self) -> str:
        value: str = "no value yet" if self.last_value is None else f"{self.last_value:.1f} {self.unit}"
        return f"{super().describe()} - last value: {value}"
```

`devices/temperature_sensor.py`

```python
import random

from devices.sensor import Sensor


class TemperatureSensor(Sensor):
    """ A sensor that measures the temperature, inside a valid range """

    def __init__(self, device_id: str, name: str, min_value: float, max_value: float) -> None:
        super().__init__(device_id, name, "Cel")
        self.min_value: float = min_value
        self.max_value: float = max_value

    def read(self) -> float:
        self.last_value = random.uniform(self.min_value, self.max_value)  # simulated measurement
        return self.last_value
```

`devices/actuator.py`

```python
from devices.device import Device


class Actuator(Device):
    """ A device that acts on the environment: adds an on/off state """

    def __init__(self, device_id: str, name: str) -> None:
        super().__init__(device_id, name)
        self.is_on: bool = False

    def turn_on(self) -> None:
        self.is_on = True

    def turn_off(self) -> None:
        self.is_on = False

    def describe(self) -> str:
        state: str = "ON" if self.is_on else "OFF"
        return f"{super().describe()} - {state}"
```

`devices/smart_lamp.py`

```python
from devices.actuator import Actuator


class SmartLamp(Actuator):
    """ An actuator with a brightness level, from 0 to 100 % """

    def __init__(self, device_id: str, name: str) -> None:
        super().__init__(device_id, name)
        self.brightness: int = 0

    def set_brightness(self, level: int) -> None:
        if not 0 <= level <= 100:
            raise ValueError("The brightness must be between 0 and 100")
        self.brightness = level
        if level > 0:
            self.turn_on()
        else:
            self.turn_off()

    def describe(self) -> str:
        return f"{super().describe()} - brightness {self.brightness} %"
```

`main.py`

```python
from devices.device import Device
from devices.smart_lamp import SmartLamp
from devices.temperature_sensor import TemperatureSensor


def main() -> None:
    sensor: TemperatureSensor = TemperatureSensor("temp-01", "Office temperature", 18.0, 26.0)
    lamp: SmartLamp = SmartLamp("lamp-01", "Office lamp")
    devices: list[Device] = [sensor, lamp]

    for device in devices:
        device.connect()
    sensor.read()
    lamp.set_brightness(70)

    for device in devices:
        print(device.describe())  # the same call, a different behavior for each class


if __name__ == "__main__":
    main()
```

Run it from the `devices-example/` folder with `python main.py`.

Output of one run (the temperature is simulated, so it changes at every run):

```text
temp-01 (Office temperature) - online - last value: 25.9 Cel
lamp-01 (Office lamp) - online - ON - brightness 70 %
```

The last loop of `main` calls `describe()` on a list of `Device`: each object answers with **its own** version of the
method. This is **polymorphism**, and it is the reason why the diagram shows `describe()` again in the subclasses that
redefine it.

## References

- Mermaid, *Class Diagrams* - [https://mermaid.js.org/syntax/classDiagram.html](https://mermaid.js.org/syntax/classDiagram.html)
- OMG, *Unified Modeling Language (UML) Specification, Version 2.5.1* - [https://www.omg.org/spec/UML/2.5.1](https://www.omg.org/spec/UML/2.5.1)
- M. Fowler, *UML Distilled: A Brief Guide to the Standard Object Modeling Language*, 3rd ed., Addison-Wesley, 2003

---

[← Entity-Relationship Diagrams](03-er-diagrams.md) · [↑ Background](README.md) · [UML Sequence Diagrams →](05-uml-sequence-diagrams.md)
