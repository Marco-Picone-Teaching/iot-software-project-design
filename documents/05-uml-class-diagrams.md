# UML Class Diagrams

[← Data Model](04-data-model.md) · [↑ Project documents](../04-project-documents.md) · [Sequence (and State) Diagrams →](06-sequence-and-state-diagrams.md)

> Examples use the [Room running example](../03-running-example.md): a Temperature Sensor and a Humidity Sensor
> publishing SenML over MQTT, and a Room Monitor offering an HTTP API to the Building Management Platform.

> **New to the notation?** Read the background guide on [UML Class Diagrams](../background/04-uml-class-diagrams.md) first.

**Document:** class section of `design/02-design.md` - **Answers:** *what is the static structure of the software?*

Include class names, main methods (with parameters and return types where meaningful), relationships (association,
dependency, composition, inheritance, interface realization) with multiplicities, and the attributes that help explain
the model. Getters, setters and library internals are generally unnecessary. Separate diagrams per component improve
readability. In the final version, **class and method names must match the code**.

**Example (Room Monitor):**

```mermaid
classDiagram
    class RoomMonitor {
        +on_message(topic: str, payload: str) None
        +check_silent_sensors(now: float) None
    }
    class MonitorApi {
        +create_room() Response
        +list_rooms() Response
        +delete_room(room_id: str) Response
        +get_sensors(room_id: str) Response
        +get_alerts(room_id: str) Response
        +get_policy(room_id: str) Response
        +replace_policy(room_id: str) Response
    }
    class MeasurementMapper {
        +from_senml(payload: str, sensor_id: str) Measurement
    }
    class JsonMapper {
        +room_from_json(data: dict) Room
        +room_to_json(room: Room) dict
        +policy_from_json(data: dict) ComfortPolicy
        +policy_to_json(policy: ComfortPolicy) dict
        +sensor_to_json(status: SensorStatus) dict
        +alert_to_json(alert: Alert) dict
    }
    class Configuration {
        +mqtt_host: str
        +mqtt_port: int
        +http_port: int
        +data_dir: str
        +load(path: str)$ Configuration
    }
    class RoomRepository {
        +load() None
        +add_room(room: Room) None
        +remove_room(room_id: str) None
        +rooms() list~Room~
        +room_of_sensor(sensor_id: str) Room
        +policy_of(room_id: str) ComfortPolicy
        +replace_policy(room_id: str, policy: ComfortPolicy) None
    }
    class SensorRegistry {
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
        +raise_alert(alert: Alert) bool
        +clear(sensor_id: str, type: str) None
        +remove_room(room_id: str) None
        +active(room_id: str) list~Alert~
    }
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
    class SensorStatus {
        +sensor_id: str
        +room_id: str
        +state: SensorState
        +last_seen: float
    }
    class Measurement {
        +sensor_id: str
        +kind: str
        +value: float
        +timestamp: float
    }
    class Alert {
        +sensor_id: str
        +room_id: str
        +type: str
        +timestamp: float
    }

    RoomMonitor --> MeasurementMapper : decodes with
    RoomMonitor --> SensorRegistry : stores in
    RoomMonitor --> ComfortEvaluator : evaluates with
    RoomMonitor --> AlertRegistry : raises and clears
    MonitorApi --> JsonMapper : converts with
    MonitorApi --> RoomRepository : adds, removes, replaces
    MonitorApi --> SensorRegistry : reads, adds, removes
    MonitorApi --> AlertRegistry : reads, removes
    RoomRepository ..> Configuration : data_dir from
    ComfortEvaluator --> RoomRepository : reads the policy from
    ComfortEvaluator ..> Alert : creates
    MeasurementMapper ..> Measurement : creates
    JsonMapper ..> Room : creates
    JsonMapper ..> ComfortPolicy : creates
    RoomRepository "1" o-- "0..*" Room : registered
    RoomRepository "1" o-- "0..*" ComfortPolicy : one per room
    Room "1" *-- "1..*" Sensor : contains
    ComfortPolicy "1" *-- "2" Limits : temperature, humidity
    SensorRegistry "1" *-- "0..*" SensorStatus : one per registered sensor
    SensorStatus "1" o-- "0..1" Measurement : latest valid
    AlertRegistry "1" o-- "0..*" Alert : active
```

| Class | Main responsibility | Example operation |
|---|---|---|
| `RoomMonitor` | MQTT adapter: receive messages, call the logic, log the results | `on_message(topic, payload)` |
| `MonitorApi` | HTTP adapter (Flask): map each endpoint (C-04 ... C-10) to the logic and the result to a status code | `create_room()` |
| `MeasurementMapper` | Decode and validate a SenML payload | `from_senml(payload, sensor_id)` |
| `JsonMapper` | Convert between the domain classes and the JSON DTOs of the API, validating the requests | `room_from_json(data)` |
| `Configuration` | Load the static configuration: broker address, HTTP port, data directory (QR-03) | `Configuration.load("config.json")` |
| `RoomRepository` | Keep the registered rooms and their policies **in memory** and **save them to files** at every change (`rooms.json`, `policies/<room_id>.json`); load them at start-up (FR-08) | `add_room(room)`, `replace_policy(room_id, policy)` |
| `SensorRegistry` | Keep the status and the latest measurement of each registered sensor (unknown sensors are rejected), find silent sensors | `find_silent(now, timeout_s)` |
| `ComfortEvaluator` | Compare a measurement with the policy of its room | `evaluate(room_id, measurement)` |
| `AlertRegistry` | Keep the active alerts, avoiding duplicates | `raise_alert(alert)` |

These are illustrative responsibilities, not a mandatory structure: use inheritance, interfaces and design patterns
when they address a real need. Note the structure: the logic in the middle (`RoomRepository`, `SensorRegistry`,
`ComfortEvaluator`, `AlertRegistry`) does not depend on MQTT or on HTTP, and receives the current time as a parameter.
Two **adapters** connect it to the outside world: `RoomMonitor` on the MQTT side and `MonitorApi` on the HTTP side, each
with its own mapper. `RoomRepository` is the only class that reads and writes the data files: if the storage changes
(e.g., a database instead of JSON files), only this class changes.

---

[← Data Model](04-data-model.md) · [↑ Project documents](../04-project-documents.md) · [Sequence (and State) Diagrams →](06-sequence-and-state-diagrams.md)
