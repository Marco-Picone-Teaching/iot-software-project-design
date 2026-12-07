# UML Class Diagrams

[← Data Model](05-data-model.md) · [↑ Project documents](../04-project-documents.md) · [Sequence (and State) Diagrams →](07-sequence-and-state-diagrams.md)

> Examples use the [Room running example](../03-running-example.md): a Temperature Sensor and a Humidity Sensor
> publishing SenML over MQTT, and a Room Monitor offering an HTTP API to the Building Management Platform.

> **New to the notation?** Read the background guide on [UML Class Diagrams](../background/04-uml-class-diagrams.md) first.

**Document:** class sections of `design/v1/07-software-design.md` (SWD) - **Answers:** *what is the static structure of the software?*

Include class names, main methods (with parameters and return types where meaningful), relationships with
multiplicities, and the attributes that help explain the model. Getters, setters and library internals are generally
unnecessary. Separate diagrams per component, or per side of a component, improve readability. In the final version,
**class and method names must match the code**.

Write the conventions at the start of the document, and keep them in every diagram:

- **values** (`str`, `float`, enumerations, the data classes of the data model) are written as **attributes**, inside
  the box;
- the **objects** that a class works with are drawn as **associations**, with the **name of the attribute** on the
  arrow;
- a filled diamond (◆, **composition**) means that the other object belongs only to that class and lives as long as
  it; a plain arrow means that the object is shared, or belongs to someone else;
- each attribute appears **once**, in one of the two forms;
- a class of an external library is marked `<<external library>>`, and the library is named in the text.

## 1. Example: the Logic and the MQTT Side

```mermaid
classDiagram
    class RoomMonitor {
        +silent_timeout_s: float
        +on_message(topic: str, payload: str) None
        +check_silent_sensors(now: float) None
    }
    class SenmlCodec {
        +encode(measurement: Measurement)$ str
        +decode(payload: str, sensor_id: str)$ Measurement
    }
    class JsonCodec
    class StatusDto {
        +status: str
    }
    class SensorRegistry {
        -_statuses: list~SensorStatus~
        +add_sensors(room: Room) None
        +remove_sensors(room_id: str) None
        +update(measurement: Measurement) None
        +sensors_of(room_id: str) list~SensorStatus~
        +find_silent(now: float, timeout_s: float) list~str~
    }
    class ComfortEvaluator {
        +evaluate(room_id: str, measurement: Measurement) Alert
    }
    class AlertRegistry {
        -_active: list~Alert~
        +raise_alert(alert: Alert) bool
        +clear(sensor_id: str, type: str) None
        +remove_room(room_id: str) None
        +active(room_id: str) list~Alert~
    }
    class RoomRepository {
        +data_dir: str
        -_rooms: list~Room~
        -_policies: list~ComfortPolicy~
        +load() None
        +add_room(room: Room, policy: ComfortPolicy) None
        +remove_room(room_id: str) None
        +rooms() list~Room~
        +room_of_sensor(sensor_id: str) Room
        +policy_of(room_id: str) ComfortPolicy
        +replace_policy(room_id: str, policy: ComfortPolicy) None
    }

    RoomMonitor ..> SenmlCodec : decodes measurements with
    RoomMonitor ..> JsonCodec : decodes status with
    JsonCodec ..> StatusDto : creates
    RoomMonitor --> "1" SensorRegistry : sensors
    RoomMonitor --> "1" ComfortEvaluator : evaluator
    RoomMonitor --> "1" AlertRegistry : alerts
    ComfortEvaluator --> "1" RoomRepository : repository
```

| Class | Main responsibility | Example operation |
|---|---|---|
| `RoomMonitor` | MQTT adapter: receive messages, call the logic, log the results | `on_message(topic, payload)` |
| `SenmlCodec` | Translate between `Measurement` and its SenML payload (C-01, C-02), validating it; used by the sensors (`encode`) and by the Room Monitor (`decode`) | `SenmlCodec.decode(payload, sensor_id)` |
| `StatusDto` | DTO of the sensor status (C-03) | `StatusDto(status="online")` |
| `JsonCodec` | Convert every DTO to and from JSON, validating it (Section 2.2) | `JsonCodec.decode_status(payload)` |
| `SensorRegistry` | Keep the status and the latest measurement of each registered sensor (unknown sensors are rejected), find silent sensors | `find_silent(now, timeout_s)` |
| `ComfortEvaluator` | Compare a measurement with the policy of its room | `evaluate(room_id, measurement)` |
| `AlertRegistry` | Keep the active alerts, avoiding duplicates | `raise_alert(alert)` |
| `RoomRepository` | Keep the registered rooms and their policies **in memory** and **save them to files** at every change; load them at start-up (FR-08, ADR-0003) | `add_room(room, policy)`, `replace_policy(room_id, policy)` |
| `Configuration` (not drawn) | Load the static configuration: broker address, HTTP port, data directory (QR-03) | `Configuration.load("config.json")` |

The arrows are all plain: `SensorRegistry`, `AlertRegistry` and `RoomRepository` are **shared** with the HTTP side
(Section 2), so they do not belong to `RoomMonitor`. The codecs have only class methods: `RoomMonitor` uses them
without keeping them, so the relationships are **dependencies**. The rooms, the policies and the alerts are data
classes: they are attributes (`_rooms: list~Room~`), not arrows.

The two MQTT messages are handled in two ways. The status (C-03) is a JSON object defined by the project: it has a
DTO, `StatusDto`. The measurements (C-01, C-02) follow a standard, SenML: `SenmlCodec` translates them directly into
the data class `Measurement`, with no DTO in between.

**The data classes** of the data model, shared by both sides. They are values: each one refers to the others through
its attributes, so the diagram has no arrows.

```mermaid
classDiagram
    class Room {
        +room_id: str
        +name: str
        +sensors: list~Sensor~
    }
    class Sensor {
        +sensor_id: str
        +kind: str
    }
    class ComfortPolicy {
        +temperature: Limits
        +humidity: Limits
        +limits_for(kind: str) Limits
    }
    class Limits {
        +min_value: float
        +max_value: float
        +unit: str
        +contains(value: float) bool
    }
    class Measurement {
        +sensor_id: str
        +kind: str
        +value: float
        +timestamp: float
    }
    class SensorStatus {
        +sensor_id: str
        +room_id: str
        +state: SensorState
        +last_seen: float
        +latest: Measurement
    }
    class Alert {
        +sensor_id: str
        +room_id: str
        +type: str
        +timestamp: float
    }
```

`SensorRegistry` keeps one `SensorStatus` for each registered sensor, and `latest` is the last valid `Measurement`
decoded by `SenmlCodec`: this is where a measurement lives after it has been received.

## 2. Example: the HTTP Side

### 2.1 RESTful Resource Modeling

The HTTP API is designed as a set of **resources**: each one is a thing of the domain, named by a noun and identified
by a URI, and it is handled only through the standard methods of HTTP (see
[REST Resources](../background/09-rest-resources.md)). The model does not depend on how it is implemented.

**Resources and URIs:**

```
/rooms                      the collection of the registered rooms
└── <room_id>               one registered room
    ├── sensors             the state of its sensors
    ├── alerts              its active alerts
    └── comfort-policy      its comfort policy
```

**Modeling rules:**

| Rule | In this API |
|---|---|
| A URI names a **thing**, never an action | `/rooms`, not `/addRoom` |
| A **collection** and its **items** | `/rooms` is the collection: `GET` lists it, `POST` adds an item. `/rooms/<room_id>` is one item: `DELETE` removes it |
| A created item can be found at once | `POST` answers with `Location: /rooms/<room_id>` |
| A **sub-resource** belongs to its parent | The sensors, the alerts and the policy of a room are under its URI: a room that is not registered has none of them, `404` |
| The **method** says what to do | `GET` reads and never changes anything; `POST` creates; `PUT` replaces the whole resource; `DELETE` removes |
| A method that a resource does not offer is refused | `405 Method Not Allowed` |

**Resources and methods:**

| Resource | URI | `GET` | `POST` | `PUT` | `DELETE` |
|---|---|---|---|---|---|
| Rooms | `/rooms` | C-05: the list | C-04: add | - | - |
| Room | `/rooms/<room_id>` | - | - | - | C-06: remove |
| Sensors of a room | `/rooms/<room_id>/sensors` | C-07 | - | - | - |
| Alerts of a room | `/rooms/<room_id>/alerts` | C-08 | - | - | - |
| Comfort policy | `/rooms/<room_id>/comfort-policy` | C-09 | - | C-10: replace | - |

### 2.2 HTTP Resources in the Code

Each resource is **one class**, with one method for each HTTP method it offers; a method that is not defined is
refused with `405`.

```mermaid
classDiagram
    class Api {
        <<external library>>
    }
    class Resource {
        <<external library>>
    }
    class MonitorApi {
        +handle_error(error) Response
    }
    class RoomListResource {
        +get()
        +post()
    }
    class SensorListResource {
        +get(room_id)
    }
    class ComfortPolicyResource {
        +get(room_id)
        +put(room_id)
    }
    class JsonCodec {
        +decode_room(body: str)$ RoomDto
        +decode_policy(body: str)$ ComfortPolicyDto
        +decode_status(payload: str)$ StatusDto
        +encode(dto: object)$ str
    }
    class RoomDto {
        +room_id: str
        +name: str
        +sensors: list~dict~
        +comfort_policy: ComfortPolicyDto
        +from_room(room: Room, policy: ComfortPolicy)$ RoomDto
        +to_room() Room
    }
    class ComfortPolicyDto {
        +temperature: dict
        +humidity: dict
        +from_policy(policy: ComfortPolicy)$ ComfortPolicyDto
        +to_policy() ComfortPolicy
    }
    class SensorStateDto {
        +sensor_id: str
        +kind: str
        +status: str
        +latest: dict
        +from_status(status: SensorStatus)$ SensorStateDto
    }
    class RoomRepository
    class SensorRegistry

    Api <|-- MonitorApi
    Resource <|-- RoomListResource
    Resource <|-- SensorListResource
    Resource <|-- ComfortPolicyResource
    RoomListResource --> "1" RoomRepository : repository
    RoomListResource --> "1" SensorRegistry : sensors
    SensorListResource --> "1" SensorRegistry : sensors
    ComfortPolicyResource --> "1" RoomRepository : repository
    RoomListResource ..> JsonCodec : converts with
    SensorListResource ..> JsonCodec : converts with
    ComfortPolicyResource ..> JsonCodec : converts with
    RoomListResource ..> RoomDto : builds
    SensorListResource ..> SensorStateDto : builds
    ComfortPolicyResource ..> ComfortPolicyDto : builds
```

`Api` and `Resource` are the base classes of an external library, in this case Flask-RESTful. Only three resources are
drawn: `RoomResource` and `AlertListResource` are like them. `MonitorApi` registers every resource on its URI and
turns every error into a response with an `ErrorDto` body, as the HTTP contracts require. A resource only translates between HTTP and the logic: it decodes the
request with `JsonCodec` into a DTO, turns the DTO into data classes (`to_room()`), calls the logic, and builds
the DTO of the response from the data classes (`SensorStateDto.from_status(...)`), which `JsonCodec` encodes. The DTOs
of the contracts are classes of their own: `RoomDto`, `ComfortPolicyDto` and `SensorStateDto` are drawn; `AlertDto`
and `ErrorDto` are like them.

## 3. The Structure

These are illustrative responsibilities, not a mandatory structure: use inheritance, interfaces and design patterns
when they address a real need. Note the structure: the logic in the middle (`RoomRepository`, `SensorRegistry`,
`ComfortEvaluator`, `AlertRegistry`) does not depend on MQTT or on HTTP, and receives the current time as a parameter.
**Adapters** connect it to the outside world: `RoomMonitor` on the MQTT side and the resources on the HTTP side, each
with its own codec. `RoomRepository` is the only class that reads and writes the data files: if the storage changes
(e.g., a database instead of JSON files), only this class changes.

---

[← Data Model](05-data-model.md) · [↑ Project documents](../04-project-documents.md) · [Sequence (and State) Diagrams →](07-sequence-and-state-diagrams.md)
