# Background - Data Models and DTOs

[← Flowcharts](07-flowcharts.md) · [↑ Background](README.md) · [REST Resources →](09-rest-resources.md)

The same data appear in two forms in every distributed application, and keeping them apart is one of the most useful
design habits:

- the **data model** (or *domain model*) is the data as a component **keeps and uses them**: in the code, the
  **data classes**;
- a **DTO** (*Data Transfer Object*) is the data as they are **exchanged** in one specific message, request or
  response: a class whose structure **is the structure of the message**, field by field.

The code that converts an object into the bytes of a message, and back, is a **codec**.

## 1. Why Two Different Structures?

| | Data model | DTO |
|---|---|---|
| Purpose | Represent the state of a component | Represent the content of one message or request/response |
| Where it is defined | The data model | The contracts |
| Who sees it | Only the component that owns the data | The producer **and** every consumer |
| How many | One per entity | Often several per entity (e.g., creation request, response) |
| Changes when | The internal design changes | The contract changes, and all the consumers must agree |
| Contains | Everything the logic needs, also internal fields | Only what the other side needs |

If the data classes were sent as they are, every internal change (a renamed attribute, a new field) would break the
other components. The DTO is a **stable boundary**.

## 2. An Example

The Room Monitor keeps, for each sensor, a state that is richer than what the platform needs:

```mermaid
classDiagram
    class SensorStatus {
        <<data model>>
        +sensor_id: str
        +room_id: str
        +state: SensorState
        +last_seen: float
        +latest: Measurement
    }
    class SensorStateDto {
        <<DTO>>
        +sensor_id: str
        +kind: str
        +status: str
        +latest: dict
        +from_status(status: SensorStatus)$ SensorStateDto
    }
    SensorStateDto ..> SensorStatus : built from
```

- `SensorStatus` is the **data model** of the Room Monitor: it has the room and the time of the last message, which
  never leave the component.
- `SensorStateDto` is the **DTO** of the HTTP contract that reads the sensors of a room: exactly the fields of the
  JSON object in the response. It is built **from** `SensorStatus`, and then encoded in JSON.

The same happens in the other direction: a sensor declares itself `online` with a small JSON object,
`{"status": "online"}`. The sensor builds a `StatusDto`, encodes it and publishes it; the Room Monitor decodes the
payload into a `StatusDto`, and uses it to change the state of the sensor in its data model.

## 3. DTO vs Encoding

A DTO is the **content** of a message, not its bytes: the codec encodes it, for example in JSON.

```text
DTO:      StatusDto(status="online")
Payload:  {"status": "online"}
```

Keeping the encoding in a codec means that the format of the bytes can change without touching the DTO or the logic.

## 4. When There Is No DTO: Standard Formats

A DTO makes sense when the **project defines** the structure of the message. When the structure is imposed by a
**standard**, such as SenML (RFC 8428) for the measurements, the payload has its own fields (`bn`, `bt`, `n`, `u`,
`v`), which have nothing to do with the classes of the project:

```text
Payload:     [{"bn": "urn:dev:sensor:temp-01:", "bt": 1764000010.0, "n": "temperature", "u": "Cel", "v": 27.0}]
Data class:  Measurement(sensor_id="temp-01", kind="temperature", value=27.0, timestamp=1764000010.0)
```

Here the codec **translates** directly between the payload and the data class (`bt` → `timestamp`, `v` → `value`,
...), and the contract writes the correspondence in its field table. A class that mirrored the SenML record would add a
step without adding anything: `Measurement` is a data class, not a DTO.

| The structure of the message is... | In the code | Example |
|---|---|---|
| Defined by the project | A **DTO**, encoded and decoded by a codec | `StatusDto`, `SensorStateDto` |
| Imposed by a standard | **No DTO**: the codec translates between the payload and the data class | SenML ↔ `Measurement` |

> [!NOTE]
> When a message carries **exactly** the fields of an entity, one class can play both roles: the data class is
> encoded as it is. This is the case of the *IoT Software Project Design Playground*, whose JSON messages have the same
> fields as its data classes. Separate the DTO as soon as the message and the stored data start to differ.

## 5. The Flow of Data

```mermaid
flowchart LR
    subgraph Sensor["Temperature Sensor"]
        A["StatusDto"] -->|"encode<br/>(codec)"| B["JSON payload"]
        M1["Measurement<br/>data class"] -->|"encode<br/>(codec)"| S1["SenML payload"]
    end
    B -->|"MQTT"| C
    S1 -->|"MQTT"| S2
    subgraph Monitor["Room Monitor"]
        C["JSON payload"] -->|"decode + validate<br/>(codec)"| D["StatusDto"]
        S2["SenML payload"] -->|"decode + validate<br/>(codec)"| M2["Measurement<br/>data class"]
        D -->|"update"| F["SensorStatus<br/>data model"]
        M2 -->|"update"| F
    end
```

Validation happens **at the boundary**, in the codec: invalid data are rejected before they reach the data model.

## 6. In Python

DTOs, data classes and codecs are plain classes with type hints, each in its own file; the codecs have class methods:

`monitor/dto/status_dto.py`

```python
class StatusDto:
    """ DTO of the sensor status (C-03) """

    def __init__(self, status: str) -> None:
        self.status: str = status
```

`monitor/codec/json_codec.py`

```python
import json

from monitor.dto.status_dto import StatusDto


class JsonCodec:
    """ Conversion between the DTOs and their JSON payloads """

    @classmethod
    def encode_status(cls, dto: StatusDto) -> str:
        return json.dumps({"status": dto.status})

    @classmethod
    def decode_status(cls, payload: str) -> StatusDto:
        """ Raises ValueError if the payload does not respect the contract """
        ...
```

`monitor/codec/senml_codec.py`

```python
from monitor.model.measurement import Measurement


class SenmlCodec:
    """ Translation between Measurement and its SenML+JSON payload (C-01, C-02) """

    @classmethod
    def encode(cls, measurement: Measurement) -> str:
        ...

    @classmethod
    def decode(cls, payload: str, sensor_id: str) -> Measurement:
        """ Raises ValueError if the payload does not respect the contract """
        ...
```

## 7. Where They Appear in the Guidelines

- The **data model** is described in the [Data Model](../documents/05-data-model.md) page (ER diagram and data
  dictionary).
- The **DTOs**, and the standard formats such as SenML, are part of the
  [Communication Contracts](../documents/08-communication-contracts.md), next to the protocol specifications and the
  messages.
- The **data classes**, the **DTOs** and the **codecs** are in the [class diagrams](../documents/06-uml-class-diagrams.md).

## References

- M. Fowler, *Patterns of Enterprise Application Architecture*, Addison-Wesley, 2002 (*Data Transfer Object* pattern) -
  [https://martinfowler.com/eaaCatalog/dataTransferObject.html](https://martinfowler.com/eaaCatalog/dataTransferObject.html)
- IETF, *RFC 8428 - Sensor Measurement Lists (SenML)* - [https://www.rfc-editor.org/rfc/rfc8428](https://www.rfc-editor.org/rfc/rfc8428)
- E. Evans, *Domain-Driven Design*, Addison-Wesley, 2003 (domain model)

---

[← Flowcharts](07-flowcharts.md) · [↑ Background](README.md) · [REST Resources →](09-rest-resources.md)
