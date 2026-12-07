# Data Model

[← Architecture and Components](04-architecture-and-components.md) · [↑ Project documents](../04-project-documents.md) · [UML Class Diagrams →](06-uml-class-diagrams.md)

> Examples use the [Room running example](../03-running-example.md): a Temperature Sensor and a Humidity Sensor
> publishing SenML over MQTT, and a Room Monitor offering an HTTP API to the Building Management Platform.

> **New to the notation?** Read the background guides on [Entity-Relationship Diagrams](../background/03-er-diagrams.md) and [Data Models and DTOs](../background/08-data-models-and-dtos.md) first.

**Document:** `design/v1/05-data-model.md` (DM) - **Answers:** *which data does the system handle, and who
owns them?*

The data model describes the information independently of the classes that process it. It has two complementary
parts:

- a **data dictionary** (one table per entity) describes each attribute: **type, unit, valid range or values, whether it
  is required, its meaning** and the **owner** of the data (who writes it, who keeps a copy, how long it lives). It is
  always useful;
- an **entity-relationship (ER) diagram** shows the entities and their **relationships** with multiplicities. It is
  **optional**: draw it when it helps.

**When is an ER diagram worth drawing?**

| Situation | ER diagram |
|---|---|
| Several entities connected by relationships (1-N, N-M), e.g., locations that contain devices of a given type | Recommended |
| Data stored persistently (database, files) with keys, references and deletion rules | Recommended |
| The relationships are not obvious, or the team disagrees on them | Recommended: drawing them is the fastest way to agree |
| A few independent messages or values (e.g., one sensor publishing one measurement) | Not needed: the data dictionary is enough |
| The relationships are already clear from the class diagram and nothing is persisted | Optional |

In doubt, start from the data dictionary: if, while writing it, many attributes refer to other entities (`room_id`,
`device_id`, ...), an ER diagram will make the structure clearer.

Distinguish:

- **domain data**: the state kept by the components (e.g., the registered rooms, their comfort policies, the latest
  value of each sensor, the active alerts);
- **exchanged data**: the data transmitted between components, defined as DTOs in the contracts ([Communication Contracts](08-communication-contracts.md));
- **configuration and static data**: values read at start-up (broker address, HTTP port, data directory).

The two examples below describe the **same data** of the Room Monitor: first with the data dictionary only, then with
an ER diagram added. Comparing them shows what the diagram adds.

## Example 1 - Without an ER Diagram (Data Dictionary Only)

*Room*

| Attribute | Type | Unit | Values / constraints | Required | Meaning |
|---|---|---|---|---|---|
| `room_id` | string | - | `A-Z a-z 0-9 -`, unique in the system | yes | Identifier, also used in the topics and in the API paths |
| `name` | string | - | Free text | no | Name shown by the platform (e.g., "Meeting room 1") |

*Sensor*

| Attribute | Type | Unit | Values / constraints | Required | Meaning |
|---|---|---|---|---|---|
| `sensor_id` | string | - | `A-Z a-z 0-9 -`, unique in the system | yes | Identifier, also used in the topic |
| `room_id` | string | - | Registered room; at least one sensor per room | yes | Room where the sensor is installed |
| `kind` | enum | - | `temperature`, `humidity` | yes | Measured quantity |
| `status` | enum | - | `unknown` (just registered), `online`, `offline` (disconnected), `silent` (no data for 30 s) | yes | Availability as seen by the monitor |

*Measurement*

| Attribute | Type | Unit | Values / constraints | Required | Meaning |
|---|---|---|---|---|---|
| `sensor_id` | string | - | Must match the sensor of the topic; only the latest valid measurement per sensor is kept | yes | Producer |
| `value` | float | `Cel` or `%RH` | -40..85 °C; 0..100 %RH | yes | Measured value |
| `timestamp` | float | s | Unix time, UTC | yes | Time of the measurement (SenML `bt`) |

*Comfort policy*

| Attribute | Type | Unit | Values / constraints | Required | Meaning |
|---|---|---|---|---|---|
| `room_id` | string | - | Registered room; exactly one policy per room | yes | Room the policy applies to |
| `temperature_min` | float | `Cel` | -40..85; less than `temperature_max` | yes | Lower temperature limit |
| `temperature_max` | float | `Cel` | -40..85 | yes | Upper temperature limit |
| `humidity_min` | float | `%RH` | 0..100; less than `humidity_max` | yes | Lower humidity limit |
| `humidity_max` | float | `%RH` | 0..100 | yes | Upper humidity limit |

*Alert*

| Attribute | Type | Unit | Values / constraints | Required | Meaning |
|---|---|---|---|---|---|
| `sensor_id` | string | - | Registered sensor; at most one active alert per sensor and type | yes | Sensor the alert is about |
| `room_id` | string | - | Room of the sensor | yes | Copied from the sensor, to list the alerts of a room quickly |
| `type` | enum | - | `out_of_range`, `silent` | yes | Cause of the alert |
| `timestamp` | float | s | Unix time, UTC | yes | When the alert was raised |

**Ownership:** the **rooms**, their **sensors** and their **comfort policies** are owned by the Building Management
Platform, which creates, replaces and removes them through the API (FR-07, FR-09, FR-10, FR-11). The Room Monitor keeps
them in memory and saves them to files at every change, loading them again at start-up (FR-08, CON-04): they are the
only **persistent** data of the system. The `status` of the sensors, the latest measurements and the active alerts are
owned by the Room Monitor and live only in memory (history is out of scope, OUT-03): an alert is removed when it is
cleared (FR-03, FR-06). Removing a room removes its sensors, its policy and its alerts (FR-11).

The dictionary is **complete**: every attribute has a type, a unit, its valid values and a meaning. But the
**structure** of the data is hidden in the *Values / constraints* column, written as text in different tables. To answer
questions such as *"how many sensors can a room have?"*, *"can a room have no policy?"*, *"how many alerts can a sensor
have?"* or *"which attributes refer to another entity?"*, the reader has to read all the tables and put the pieces
together.

## Example 2 - With an ER Diagram

The same data, with the ER diagram drawn **before** the data dictionary (which stays as in Example 1):

```mermaid
erDiagram
    ROOM ||--|{ SENSOR : contains
    ROOM ||--|| COMFORT_POLICY : "is evaluated with"
    SENSOR ||--o| MEASUREMENT : "has latest"
    SENSOR ||--o{ ALERT : "is the subject of"

    ROOM {
        string room_id PK
        string name
    }
    SENSOR {
        string sensor_id PK
        string room_id FK
        string kind "temperature, humidity"
        string status "unknown, online, offline, silent"
    }
    MEASUREMENT {
        string sensor_id PK, FK
        float value
        float timestamp "Unix time, s"
    }
    COMFORT_POLICY {
        string room_id PK, FK
        float temperature_min "Cel"
        float temperature_max "Cel"
        float humidity_min "%RH"
        float humidity_max "%RH"
    }
    ALERT {
        string sensor_id PK, FK
        string type PK "out_of_range, silent"
        float timestamp "Unix time, s"
    }
```

Now the questions of Example 1 are answered **at a glance**:

| Question | Where the answer is in Example 1 | Where the answer is in Example 2 |
|---|---|---|
| How many sensors can a room have? | In the *Values / constraints* of `room_id` in *Sensor* | `ROOM \|\|--\|{ SENSOR`: one or more |
| Can a room have no comfort policy? | In the *Values / constraints* of `room_id` in *Comfort policy* | `ROOM \|\|--\|\| COMFORT_POLICY`: exactly one |
| How many measurements are kept per sensor? | In the *Values / constraints* of `sensor_id` | `SENSOR \|\|--o\| MEASUREMENT`: zero or one (the latest) |
| What identifies a policy, or an alert? | In the text: "exactly one policy per room", "one per sensor and type" | The keys: `room_id`; `sensor_id` + `type` |
| Which attributes refer to another entity? | "Registered room", "Registered sensor" in different tables | Marked `FK`, and drawn as relationships |

The diagram also makes a **redundancy** visible: `ALERT` is related only to `SENSOR`, so its room can always be found
through the sensor. The `room_id` copied into *Alert* (Example 1) is therefore a derived value, kept only for
convenience: the team must keep it consistent with the room of the sensor, or remove it.

What the ER diagram does **not** show: units, valid ranges, meanings and ownership. This is why it **complements** the
data dictionary and never replaces it:

| | Data dictionary | ER diagram |
|---|---|---|
| Shows | Every attribute: type, unit, values, meaning, owner | The entities, their keys and their relationships with multiplicities |
| Best for | Writing the data classes, the DTOs and the validation | Understanding and discussing the structure of the data |
| When | Always | When there are relationships between entities, or persisted data (see the table above) |

## Files Read and Written by the Room Monitor

The data model is not only in memory: three files complete it. Their formats are part of the design, because the team
(and later the operators) read them, and the Room Monitor must load them again after a restart.

**Configuration file** (`config.json`, read at start-up, never written by the Room Monitor; QR-03): only static values.

```json
{
  "mqtt": {"host": "localhost", "port": 1883},
  "http": {"port": 5000},
  "data_dir": "data"
}
```

**Rooms file** (`data/rooms.json`, written at every `POST /rooms` and `DELETE /rooms/{room_id}`; FR-08, FR-10, FR-11):
the list of the registered rooms with their sensors.

```json
[
  {"room_id": "101", "name": "Meeting room 1",
   "sensors": [{"sensor_id": "temp-01", "kind": "temperature"},
               {"sensor_id": "hum-01", "kind": "humidity"}]},
  {"room_id": "102", "name": "Office 2",
   "sensors": [{"sensor_id": "temp-02", "kind": "temperature"}]}
]
```

**Policy files** (`data/policies/<room_id>.json`, one per room; created with the room, rewritten at every
`PUT /rooms/{room_id}/comfort-policy`, deleted with the room; FR-07, FR-08, FR-09). Example, `data/policies/101.json`:

```json
{
  "temperature": {"min_value": 18.0, "max_value": 24.0, "unit": "Cel"},
  "humidity": {"min_value": 30.0, "max_value": 60.0, "unit": "%RH"}
}
```

| Rule | Reason |
|---|---|
| A file is written **before** the API answers; if writing fails, the change is undone in memory and the API answers `500` | Memory and files must never disagree |
| At the first start `data/` is empty: there are no rooms until the platform adds them | Everything is created through the API (FR-10) |
| At start-up, a room without its policy file, or a file that cannot be read, is reported in the log and the Room Monitor does not start | Every room must have exactly one policy (FR-09): running without it would hide the error |

---

[← Architecture and Components](04-architecture-and-components.md) · [↑ Project documents](../04-project-documents.md) · [UML Class Diagrams →](06-uml-class-diagrams.md)
