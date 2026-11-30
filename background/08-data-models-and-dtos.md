# Background - Data Models and DTOs

[← Flowcharts](07-flowcharts.md) · [↑ Background](README.md)

Two kinds of data structures appear in every distributed application, and keeping them separate is one of the most
useful design habits:

- the **data model** (or *domain model*) is the data as the application **keeps and uses it internally**;
- a **DTO** (*Data Transfer Object*) is the data as it is **exchanged** with another component, in one specific message,
  request or response.

## 1. Why Two Different Structures?

| | Data model | DTO |
|---|---|---|
| Purpose | Represent the internal state | Represent the content of one message or request/response |
| Who sees it | Only the component that owns it | Producer **and** consumers (it is part of the contract) |
| How many | One per entity | Often several per entity (e.g., creation request, response) |
| Changes when | The internal design changes | The contract changes (and all the consumers must agree) |
| Contains | Everything the logic needs (also internal fields) | Only what the other side needs |

If the internal model were sent directly, every internal change (a renamed attribute, a new field, a different
structure) would break the other components. The DTO is a **stable boundary**.

## 2. An Example

The Room Monitor keeps, for each sensor, an internal state that is richer than what a sensor sends:

```mermaid
classDiagram
    class Measurement {
        <<DTO>>
        +sensor_id: str
        +kind: str
        +value: float
        +timestamp: float
    }
    class SensorStatus {
        <<data model>>
        +sensor_id: str
        +room_id: str
        +latest: Measurement
        +state: SensorState
        +alert_active: bool
        +last_seen: float
    }
    SensorStatus --> Measurement : latest valid
```

- `Measurement` is the **DTO** of the telemetry contract: the sensor builds it and encodes it (e.g., in SenML), the
  monitor decodes the payload into the same DTO and validates it.
- `SensorStatus` is the **data model** of the monitor: it adds the room, the state (online, silent, ...), the alert
  flag. None of these fields travel on the network.
- When the Building Management Platform calls `GET /rooms/{room_id}/sensors`, the monitor answers with a third
  structure, the `SensorStateDto` of the API contract: it is built **from** `SensorStatus`, but contains only what the
  platform needs (sensor id, kind, status, latest value). The same entity has therefore one data model and two DTOs,
  one per contract.

## 3. DTO vs Encoding

A DTO is the **logical content** of a message, not its bytes. The same DTO can be encoded in different formats:

```text
Measurement(sensor_id="temp-01", kind="temperature", value=21.5, timestamp=1764000000.0)

SenML+JSON:  [{"bn": "urn:dev:sensor:temp-01:", "bt": 1764000000.0, "n": "temperature", "u": "Cel", "v": 21.5}]
Plain JSON:  {"sensorId": "temp-01", "kind": "temperature", "value": 21.5, "timestamp": 1764000000.0}
```

The code that converts a DTO to and from a payload is a **mapper** (or *codec*). Keeping it in one place means that
the format can change without touching the logic.

## 4. The Flow of Data

```mermaid
flowchart LR
    subgraph Producer["Temperature Sensor"]
        A["reading<br/>(internal)"] -->|"build"| B["Measurement<br/>DTO"]
        B -->|"encode<br/>(mapper)"| C["SenML payload"]
    end
    C -->|"MQTT"| D
    subgraph Consumer["Room Monitor"]
        D["SenML payload"] -->|"decode + validate<br/>(mapper)"| E["Measurement<br/>DTO"]
        E -->|"update"| F["SensorStatus<br/>data model"]
    end
```

Validation happens **at the boundary**, when the payload becomes a DTO: invalid data are rejected before they reach the
data model.

## 5. In Python

Both are plain classes with type hints, each in its own file; the mapper is a separate class with class methods:

`monitor/measurement.py`

```python
class Measurement:
    """ DTO of the telemetry contract (C-01, C-02) """

    def __init__(self, sensor_id: str, kind: str, value: float, timestamp: float) -> None:
        self.sensor_id: str = sensor_id
        self.kind: str = kind
        self.value: float = value
        self.timestamp: float = timestamp
```

`monitor/measurement_mapper.py`

```python
from monitor.measurement import Measurement


class MeasurementMapper:
    """ Conversion between Measurement and its SenML+JSON payload """

    @classmethod
    def to_senml(cls, measurement: Measurement) -> str:
        ...

    @classmethod
    def from_senml(cls, payload: str, sensor_id: str) -> Measurement:
        """ Raises ValueError if the payload does not respect the contract """
        ...
```

## 6. Where they Appear in the Guidelines

- The **data model** is described in the [Data Model](../documents/04-data-model.md) page (ER diagram and data
  dictionary).
- The **DTOs** are part of the [Communication Contracts](../documents/07-communication-contracts.md), next to the
  protocol specifications and the messages.
- The **mapping** between them is shown in the [class diagrams](../documents/05-uml-class-diagrams.md).

## References

- M. Fowler, *Patterns of Enterprise Application Architecture*, Addison-Wesley, 2002 (*Data Transfer Object* pattern) -
  [https://martinfowler.com/eaaCatalog/dataTransferObject.html](https://martinfowler.com/eaaCatalog/dataTransferObject.html)
- E. Evans, *Domain-Driven Design*, Addison-Wesley, 2003 (domain model)

---

[← Flowcharts](07-flowcharts.md) · [↑ Background](README.md)
