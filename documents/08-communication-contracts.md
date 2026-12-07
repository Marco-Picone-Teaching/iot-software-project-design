# Communication Contracts

[← Sequence (and State) Diagrams](07-sequence-and-state-diagrams.md) · [↑ Project documents](../04-project-documents.md) · [Implementation Plan →](09-implementation-plan.md)

> Examples use the [Room running example](../03-running-example.md): a Temperature Sensor and a Humidity Sensor
> publishing SenML over MQTT, and a Room Monitor offering an HTTP API to the Building Management Platform.

> **New to the notation?** Read the background guide on [Data Models and DTOs](../background/08-data-models-and-dtos.md) first.

**Document:** `design/v1/06-contracts.md` (CTR) - **Answers:** *exactly how do the components communicate?*

A **contract** makes the expectations at an interface explicit, so that different developers can build compatible
components without looking at each other's code. An example message alone is not a contract: the units, the time
convention, the required fields, the valid values and the behavior with invalid input are part of it too.

## How a Contract Document Is Organized

For **each protocol** used by the system, the document has three parts:

| Part | Content |
|---|---|
| **Protocol specifications** | The rules shared by all the messages of that protocol: version, server or broker, identifiers, sessions, reconnection, security, topic or path namespace, delivery guarantees, encoding, time conventions, error format |
| **DTOs** | The content of each message whose structure the project defines: fields, types, units, meaning. A message in a standard format (e.g., SenML) has no DTO: its fields are mapped directly onto the data model |
| **Contracts** | One section per message or endpoint (`C-01`, `C-02`, ...), always with the same structure: summary table, complete example, field table, invalid input and errors |

When a component sends **commands** to an actuator, distinguish command transmission from successful execution: if the
system needs evidence of execution, specify how it is obtained (e.g., a state message) and what happens when it is
missing.

## Contracts of the Room Monitor

The Room Monitor has two interfaces, with two protocols and two interaction styles:

| ID | Protocol | Contract | From | To |
|---|---|---|---|---|
| [C-01](#13-c-01---temperature-telemetry) | MQTT | Temperature telemetry | Temperature Sensor | Room Monitor |
| [C-02](#14-c-02---humidity-telemetry) | MQTT | Humidity telemetry | Humidity Sensor | Room Monitor |
| [C-03](#15-c-03---sensor-status) | MQTT | Sensor status (and Last Will) | Each sensor (or the broker) | Room Monitor |
| [C-04](#23-c-04---add-a-room) | HTTP | Add a room, with its sensors and its comfort policy | Building Management Platform | Room Monitor |
| [C-05](#24-c-05---list-the-rooms) | HTTP | List the registered rooms | Building Management Platform | Room Monitor |
| [C-06](#25-c-06---remove-a-room) | HTTP | Remove a room | Building Management Platform | Room Monitor |
| [C-07](#26-c-07---read-the-sensors-of-a-room) | HTTP | Read the sensors of a room | Building Management Platform | Room Monitor |
| [C-08](#27-c-08---read-the-active-alerts-of-a-room) | HTTP | Read the active alerts of a room | Building Management Platform | Room Monitor |
| [C-09](#28-c-09---read-the-comfort-policy-of-a-room) | HTTP | Read the comfort policy of a room | Building Management Platform | Room Monitor |
| [C-10](#29-c-10---replace-the-comfort-policy-of-a-room) | HTTP | Replace the comfort policy of a room | Building Management Platform | Room Monitor |

---

## 1. MQTT Contracts (Sensors → Room Monitor)

The sensors **push** their data: they publish on the broker and the Room Monitor subscribes.

### 1.1 Protocol Specifications

| Item | Value |
|---|---|
| Protocol | MQTT 3.1.1 |
| Broker | `localhost:1883` (configuration), no TLS and no authentication (OUT-02, ASM-02) |
| Client identifiers | `room-<room_id>-<sensor_id>` for the sensors, `room-monitor` for the Room Monitor (one instance for all the rooms) |
| Subscriptions (ADR-0004) | The Room Monitor subscribes to all the rooms with one filter per kind of message (see *Topics*); the messages of rooms and sensors that are not registered are discarded and logged (FR-04) |
| Session | Clean session; keep alive 30 s |
| Reconnection (QR-02) | Automatic, waiting at most 8 s between two attempts. The subscriptions are renewed in the connection callback (`on_connect`) at every connection |
| Content type | Telemetry `application/senml+json` (SenML+JSON, RFC 8428); status `application/json`; UTF-8. MQTT 3.1.1 has no field for the content type in the message, so it is fixed **per topic** by the contract (MQTT 5 can also carry it as a message property) |
| Times | Unix time in seconds, UTC |

**Topics:**

| Topic | Contracts | Publisher | Subscriber |
|---|---|---|---|
| `home/room/<room_id>/sensor/<sensor_id>/telemetry` | C-01, C-02 | The sensor | Room Monitor (`home/room/+/sensor/+/telemetry`) |
| `home/room/<room_id>/sensor/<sensor_id>/status` | C-03 | The sensor (and the broker, for the Last Will) | Room Monitor (`home/room/+/sensor/+/status`) |

**Delivery guarantees:**

| Message | Contract | Content type | QoS | Retained | Reason |
|---|---|---|---|---|---|
| Temperature | C-01 | `application/senml+json` | 0 | No | Periodic: a lost measurement is replaced by the next one after 10 s |
| Humidity | C-02 | `application/senml+json` | 0 | No | Same as C-01 |
| Status | C-03 | `application/json` | 1 | Yes | It is a state: a Room Monitor that connects later must receive it immediately |

**Disconnections and lost messages:** telemetry published while the Room Monitor is disconnected is lost and replaced by
the next measurement. When the Room Monitor reconnects, the broker delivers again the retained status of every sensor.

### 1.2 DTOs and Standard Formats

**Telemetry** (C-01, C-02): **no DTO**. The structure is imposed by a standard: a SenML+JSON pack with one record
(RFC 8428), shown field by field in each contract. The codec translates it directly into the data class `Measurement`
of the [data model](05-data-model.md):

| SenML field | Meaning | Data model field (`Measurement`) |
|---|---|---|
| `bn` (base name) | `urn:dev:sensor:<sensor_id>:` | `sensor_id` |
| `bt` (base time) | Time of the measurement, Unix time (UTC) | `timestamp` |
| `n` (name) | `temperature` or `humidity` | `kind` |
| `u` (unit) | `Cel` or `%RH` | - : checked, not kept |
| `v` (value) | Measured value | `value` |

**`StatusDto`** (C-03): the availability declared by a sensor. The sensor is identified by the topic.

| Field | Type | Unit | Meaning |
|---|---|---|---|
| `status` | string | - | `online` or `offline` |

### 1.3 C-01 - Temperature Telemetry

| Item | Value |
|---|---|
| Producer | Temperature Sensor |
| Consumer | Room Monitor |
| Topic | `home/room/<room_id>/sensor/<sensor_id>/telemetry` |
| QoS | 0 |
| Retained | No |
| Content type | `application/senml+json` (SenML+JSON, RFC 8428) |
| Data model | `Measurement`, with `kind` = `temperature` |
| Trigger | Every 10 s (FR-01) |

**Example:** sensor `temp-01` of room `101`.

```text
Topic:        home/room/101/sensor/temp-01/telemetry
QoS:          0
Retained:     no
Content type: application/senml+json
Payload:      [{"bn": "urn:dev:sensor:temp-01:", "bt": 1764000000.0, "n": "temperature", "u": "Cel", "v": 21.5}]
```

**Fields (SenML → data model):**

| SenML field | Example | Type | Unit | Required | Data model field | Validation |
|---|---|---|---|---|---|---|
| `bn` (base name) | `urn:dev:sensor:temp-01:` | string | - | yes | `sensor_id` | Must be `urn:dev:sensor:<sensor_id>:`, with the same `sensor_id` of the topic |
| `bt` (base time) | `1764000000.0` | number | s | yes | `timestamp` | Unix time (UTC) |
| `n` (name) | `temperature` | string | - | yes | `kind` | Must be `temperature` |
| `u` (unit) | `Cel` | string | - | yes | - | Must be `Cel` |
| `v` (value) | `21.5` | number | `Cel` | yes | `value` | -40..85 |

**Invalid input:** not JSON, not a SenML array, missing field, wrong name or unit, value out of range, `sensor_id`
different from the topic, room not registered, sensor not registered in that room or registered for another kind (FR-10, FR-11). The message is discarded and a warning is logged (FR-04); the state of the sensor does not
change.

### 1.4 C-02 - Humidity Telemetry

| Item | Value |
|---|---|
| Producer | Humidity Sensor |
| Consumer | Room Monitor |
| Topic | `home/room/<room_id>/sensor/<sensor_id>/telemetry` |
| QoS | 0 |
| Retained | No |
| Content type | `application/senml+json` (SenML+JSON, RFC 8428) |
| Data model | `Measurement`, with `kind` = `humidity` |
| Trigger | Every 10 s (FR-01) |

**Example:** sensor `hum-01` of room `101`.

```text
Topic:        home/room/101/sensor/hum-01/telemetry
QoS:          0
Retained:     no
Content type: application/senml+json
Payload:      [{"bn": "urn:dev:sensor:hum-01:", "bt": 1764000000.0, "n": "humidity", "u": "%RH", "v": 45.0}]
```

**Fields (SenML → data model):**

| SenML field | Example | Type | Unit | Required | Data model field | Validation |
|---|---|---|---|---|---|---|
| `bn` (base name) | `urn:dev:sensor:hum-01:` | string | - | yes | `sensor_id` | Must be `urn:dev:sensor:<sensor_id>:`, with the same `sensor_id` of the topic |
| `bt` (base time) | `1764000000.0` | number | s | yes | `timestamp` | Unix time (UTC) |
| `n` (name) | `humidity` | string | - | yes | `kind` | Must be `humidity` |
| `u` (unit) | `%RH` | string | - | yes | - | Must be `%RH` |
| `v` (value) | `45.0` | number | `%RH` | yes | `value` | 0..100 |

**Invalid input:** as C-01 (FR-04).

### 1.5 C-03 - Sensor Status

| Item | Value |
|---|---|
| Producer | Each sensor; the broker, on behalf of the sensor, for the Last Will |
| Consumer | Room Monitor |
| Topic | `home/room/<room_id>/sensor/<sensor_id>/status` |
| QoS | 1 |
| Retained | Yes |
| Content type | `application/json` |
| DTO | `StatusDto` |
| Trigger | `online`: published by the sensor at **every** connection, including reconnections. `offline`: registered by the sensor as **Last Will** when it connects, and published by the broker if the sensor disconnects without notice |

**Examples:**

```text
Topic:        home/room/101/sensor/temp-01/status
QoS:          1
Retained:     yes
Content type: application/json
Payload:      {"status": "online"}
```

```text
Topic:        home/room/101/sensor/temp-01/status   (Last Will, published by the broker)
QoS:          1
Retained:     yes
Content type: application/json
Payload:      {"status": "offline"}
```

**Fields:**

| Field | Example | Type | Required | DTO field | Validation |
|---|---|---|---|---|---|
| `status` | `online` | string | yes | `status` | `online` or `offline` |

The payload has no timestamp: the Last Will is registered at connection time, so it cannot contain the time of the
disconnection. The `online` message is needed also after a **restart of the broker**: in that case no Last Will is
published, and the sensor declares itself again when it reconnects. The effect of these messages on the state of a
sensor is described by the [state diagram and its transition table](07-sequence-and-state-diagrams.md#2-state-diagrams).

**Invalid input:** not JSON, missing `status`, unknown value, room not registered, sensor not registered in that room (FR-10, FR-11).
The message is discarded and logged (FR-04).

---

## 2. HTTP Contracts (Building Management Platform → Room Monitor)

The Building Management Platform **manages** the rooms and **pulls** the data: it calls the HTTP API of the Room
Monitor to add and remove rooms, to read their state and to change their comfort policies.

### 2.1 Protocol Specifications

| Item | Value |
|---|---|
| Protocol | HTTP/1.1 |
| Server | The Room Monitor, at `http://<monitor-host>:5000` (configuration) |
| Security | No TLS and no authentication (OUT-02, ASM-02) |
| Content type | Every request and response body is `application/json` (UTF-8), declared in the `Content-Type` header; requests and responses without a body have no `Content-Type` |
| Units and times | As in the telemetry: `Cel`, `%RH`; Unix time in seconds (UTC) |
| Resources | A **room** (`/rooms/{room_id}`) contains its sensors and has exactly one **comfort policy** (`/rooms/{room_id}/comfort-policy`) |
| Persistence | Every change (C-04, C-06, C-10) is saved to the [data files](05-data-model.md#files-read-and-written-by-the-room-monitor) **before** the response; if saving fails, nothing changes and the answer is `500` |
| Errors | Every error response has an `ErrorDto` body (Section 2.2) |
| Idempotency | `GET`, `PUT` and `DELETE` are idempotent in their effect; `POST` is not: adding the same room twice is rejected with `409` |

**Endpoints:**

| Contract | Method | Path | Request content type | Request body | Success | Response content type | Response body | Errors |
|---|---|---|---|---|---|---|---|---|
| C-04 | `POST` | `/rooms` | `application/json` | `RoomDto` | `201` | `application/json` | `RoomDto` | `400`, `409`, `500` |
| C-05 | `GET` | `/rooms` | - | - | `200` | `application/json` | list of `RoomDto` | - |
| C-06 | `DELETE` | `/rooms/{room_id}` | - | - | `204` | - | - | `404`, `500` |
| C-07 | `GET` | `/rooms/{room_id}/sensors` | - | - | `200` | `application/json` | list of `SensorStateDto` | `404` |
| C-08 | `GET` | `/rooms/{room_id}/alerts` | - | - | `200` | `application/json` | list of `AlertDto` | `404` |
| C-09 | `GET` | `/rooms/{room_id}/comfort-policy` | - | - | `200` | `application/json` | `ComfortPolicyDto` | `404` |
| C-10 | `PUT` | `/rooms/{room_id}/comfort-policy` | `application/json` | `ComfortPolicyDto` | `200` | `application/json` | `ComfortPolicyDto` | `400`, `404`, `500` |

Every error response has content type `application/json` and an `ErrorDto` body.

**Status codes used by the API:**

| Code | Meaning in this API |
|---|---|
| `200 OK` | The request succeeded; the body contains the result |
| `201 Created` | The room was added; the `Location` header contains its path |
| `204 No Content` | The room was removed; there is no body |
| `400 Bad Request` | The body is not valid JSON or a field is not valid; nothing changes |
| `404 Not Found` | The room is not registered, or the path does not exist |
| `405 Method Not Allowed` | The resource exists but does not offer the method; the `Allow` header lists the methods it offers |
| `409 Conflict` | The room, or one of its sensors, is already registered |
| `500 Internal Server Error` | The data files cannot be written; nothing changes |

**Errors common to every endpoint:**

| Case | Code | Body |
|---|---|---|
| The path does not exist (e.g., `GET /room/101`) | `404` | `{"error": "not_found", "message": "/room/101 does not exist"}` |
| The resource does not offer the method (e.g., `DELETE /rooms`) | `405`, with `Allow: GET, POST` | `{"error": "method_not_allowed", "message": "DELETE is not allowed on /rooms"}` |

```http
DELETE /rooms HTTP/1.1
Host: monitor.local:5000
```

```http
HTTP/1.1 405 Method Not Allowed
Allow: GET, POST
Content-Type: application/json

{"error": "method_not_allowed", "message": "DELETE is not allowed on /rooms"}
```

### 2.2 DTOs

**`RoomDto`** (C-04, C-05): a room with its sensors and its comfort policy.

| Field | Type | Unit | Meaning |
|---|---|---|---|
| `room_id` | string | - | Identifier of the room, `A-Z a-z 0-9 -` |
| `name` | string | - | Name of the room (optional) |
| `sensors` | list of `{sensor_id, kind}` | - | The sensors of the room (at least one); `kind` is `temperature` or `humidity` |
| `comfort_policy` | `ComfortPolicyDto` | - | The comfort policy of the room (**mandatory**: there is no default, FR-09) |

**`ComfortPolicyDto`** (C-04, C-09, C-10): the comfort limits of a room, for both quantities.

| Field | Type | Unit | Meaning |
|---|---|---|---|
| `temperature.min_value` / `temperature.max_value` | float | `Cel` | Lower and upper temperature limits |
| `temperature.unit` | string | - | Must be `Cel` |
| `humidity.min_value` / `humidity.max_value` | float | `%RH` | Lower and upper humidity limits |
| `humidity.unit` | string | - | Must be `%RH` |

**`SensorStateDto`** (C-07): the state of one sensor, as seen by the Room Monitor.

| Field | Type | Unit | Meaning |
|---|---|---|---|
| `sensor_id` | string | - | Identifier of the sensor |
| `kind` | string | - | `temperature` or `humidity` |
| `status` | string | - | `unknown`, `online`, `silent` or `offline` (see the [state diagram](07-sequence-and-state-diagrams.md#2-state-diagrams)) |
| `latest` | object or `null` | - | The latest valid measurement: `value`, `unit`, `timestamp`; `null` before the first one |

**`AlertDto`** (C-08): one active alert.

| Field | Type | Unit | Meaning |
|---|---|---|---|
| `sensor_id` | string | - | Sensor the alert is about |
| `type` | string | - | `out_of_range` or `silent` |
| `timestamp` | float | s | When the alert was raised |

**`ErrorDto`** (every error response): what went wrong.

| Field | Type | Meaning |
|---|---|---|
| `error` | string | A stable code, for the program: `invalid_json`, `invalid_field`, `invalid_range`, `room_exists`, `sensor_in_use`, `unknown_room`, `storage_error`, `not_found`, `method_not_allowed` |
| `message` | string | A readable description, for the developer |

The DTOs contain only what the platform needs: the internal fields of the data model (e.g., `last_seen`) are not
exposed.

**Validation of a `ComfortPolicyDto`** (used by C-04 and C-10):

| Field | Required | Validation |
|---|---|---|
| `temperature`, `humidity` | yes | Both present: a policy always contains both quantities |
| `min_value`, `max_value` | yes | Numbers inside the sensor range (-40..85 °C, 0..100 %RH); `min_value` < `max_value` |
| `unit` | yes | `Cel` for `temperature`, `%RH` for `humidity` |

### 2.3 C-04 - Add a Room

| Item | Value |
|---|---|
| Caller | Building Management Platform |
| Server | Room Monitor |
| Method | `POST` |
| Path | `/rooms` |
| Request content type | `application/json` |
| Request body | `RoomDto` |
| Success | `201 Created`, with the `Location` header |
| Response content type | `application/json` |
| Response body | `RoomDto` (the added room) |
| Error responses | `application/json`, `ErrorDto` (see *Errors*) |
| Effect | The room is added to `rooms.json` and its policy is saved to `policies/<room_id>.json`, **before** the response. Its sensors start in state `unknown`, and their messages are accepted from now on |
| Requirements | FR-08, FR-09, FR-10 |

**Request:**

```http
POST /rooms HTTP/1.1
Host: monitor.local:5000
Content-Type: application/json

{
  "room_id": "101",
  "name": "Meeting room 1",
  "sensors": [{"sensor_id": "temp-01", "kind": "temperature"},
              {"sensor_id": "hum-01", "kind": "humidity"}],
  "comfort_policy": {
    "temperature": {"min_value": 18.0, "max_value": 26.0, "unit": "Cel"},
    "humidity": {"min_value": 30.0, "max_value": 60.0, "unit": "%RH"}
  }
}
```

**Response (success):** the body repeats the added room.

```http
HTTP/1.1 201 Created
Location: /rooms/101
Content-Type: application/json

{
  "room_id": "101",
  "name": "Meeting room 1",
  "sensors": [{"sensor_id": "temp-01", "kind": "temperature"},
              {"sensor_id": "hum-01", "kind": "humidity"}],
  "comfort_policy": {
    "temperature": {"min_value": 18.0, "max_value": 26.0, "unit": "Cel"},
    "humidity": {"min_value": 30.0, "max_value": 60.0, "unit": "%RH"}
  }
}
```

**Validation of the body:** `room_id` valid; at least one sensor; every `sensor_id` valid and not repeated; `kind` is
`temperature` or `humidity`; `comfort_policy` present and valid (Section 2.2).

**Errors:** in every case, nothing is added.

| Case | Code | Body |
|---|---|---|
| Body is not valid JSON | `400` | `{"error": "invalid_json", "message": "The body is not valid JSON"}` |
| Missing or wrong field (e.g., no `comfort_policy`, no sensors, wrong unit) | `400` | `{"error": "invalid_field", "message": "comfort_policy is required"}` |
| `min_value` ≥ `max_value` in the policy | `400` | `{"error": "invalid_range", "message": "temperature: min_value must be less than max_value"}` |
| A room with the same `room_id` is already registered | `409` | `{"error": "room_exists", "message": "Room 101 is already registered"}` |
| A sensor is already registered in another room | `409` | `{"error": "sensor_in_use", "message": "Sensor temp-01 already belongs to room 102"}` |
| The data files cannot be written | `500` | `{"error": "storage_error", "message": "The room could not be saved"}` |

### 2.4 C-05 - List the Rooms

| Item | Value |
|---|---|
| Caller | Building Management Platform |
| Server | Room Monitor |
| Method | `GET` |
| Path | `/rooms` |
| Request content type | - (no body) |
| Request body | - |
| Success | `200 OK` |
| Response content type | `application/json` |
| Response body | List of `RoomDto` (an empty list if no room is registered) |
| Requirements | FR-10 |

**Request:**

```http
GET /rooms HTTP/1.1
Host: monitor.local:5000
```

**Response (success):**

```http
HTTP/1.1 200 OK
Content-Type: application/json

[
  {"room_id": "101", "name": "Meeting room 1",
   "sensors": [{"sensor_id": "temp-01", "kind": "temperature"}, {"sensor_id": "hum-01", "kind": "humidity"}],
   "comfort_policy": {"temperature": {"min_value": 18.0, "max_value": 26.0, "unit": "Cel"},
                      "humidity": {"min_value": 30.0, "max_value": 60.0, "unit": "%RH"}}}
]
```

With no room registered, the body is an empty list: `[]`.

**Errors:** none specific to this contract.

### 2.5 C-06 - Remove a Room

| Item | Value |
|---|---|
| Caller | Building Management Platform |
| Server | Room Monitor |
| Method | `DELETE` |
| Path | `/rooms/{room_id}` |
| Request content type | - (no body) |
| Request body | - |
| Success | `204 No Content` |
| Response content type | - (no body) |
| Response body | - |
| Error responses | `application/json`, `ErrorDto` (see *Errors*) |
| Effect | The room is removed from `rooms.json` and `policies/<room_id>.json` is deleted, **before** the response; its sensors, their latest values and its active alerts are removed from memory. From now on, the messages of its sensors are discarded and logged |
| Requirements | FR-08, FR-11 |

**Request:**

```http
DELETE /rooms/101 HTTP/1.1
Host: monitor.local:5000
```

**Response (success):**

```http
HTTP/1.1 204 No Content
```

**Errors:** in every case, nothing is removed.

| Case | Code | Body |
|---|---|---|
| Unknown room | `404` | `{"error": "unknown_room", "message": "Room 999 is not registered"}` |
| The data files cannot be written | `500` | `{"error": "storage_error", "message": "The room could not be removed"}` |

### 2.6 C-07 - Read the Sensors of a Room

| Item | Value |
|---|---|
| Caller | Building Management Platform |
| Server | Room Monitor |
| Method | `GET` |
| Path | `/rooms/{room_id}/sensors` |
| Request content type | - (no body) |
| Request body | - |
| Success | `200 OK` |
| Response content type | `application/json` |
| Response body | List of `SensorStateDto` (one per sensor of the room) |
| Error responses | `application/json`, `ErrorDto` (see *Errors*) |
| Requirements | FR-02, FR-05 |

**Request:**

```http
GET /rooms/101/sensors HTTP/1.1
Host: monitor.local:5000
```

**Response (success):** `temp-01` is online and measured 27.0 °C; `hum-01` has not published for more than 30 s (the
same moment as the example of C-08).

```http
HTTP/1.1 200 OK
Content-Type: application/json

[
  {"sensor_id": "temp-01", "kind": "temperature", "status": "online",
   "latest": {"value": 27.0, "unit": "Cel", "timestamp": 1764000010.0}},
  {"sensor_id": "hum-01", "kind": "humidity", "status": "silent",
   "latest": {"value": 45.0, "unit": "%RH", "timestamp": 1763999950.0}}
]
```

**Response (success, right after the room is added):** no sensor has published yet.

```http
HTTP/1.1 200 OK
Content-Type: application/json

[
  {"sensor_id": "temp-01", "kind": "temperature", "status": "unknown", "latest": null},
  {"sensor_id": "hum-01", "kind": "humidity", "status": "unknown", "latest": null}
]
```

**Errors:**

| Case | Code | Body |
|---|---|---|
| Unknown room | `404` | `{"error": "unknown_room", "message": "Room 999 is not registered"}` |

### 2.7 C-08 - Read the Active Alerts of a Room

| Item | Value |
|---|---|
| Caller | Building Management Platform |
| Server | Room Monitor |
| Method | `GET` |
| Path | `/rooms/{room_id}/alerts` |
| Request content type | - (no body) |
| Request body | - |
| Success | `200 OK` |
| Response content type | `application/json` |
| Response body | List of `AlertDto`: the alerts raised and not yet cleared; an empty list if there are none |
| Error responses | `application/json`, `ErrorDto` (see *Errors*) |
| Requirements | FR-03, FR-05, FR-06 |

**Request:**

```http
GET /rooms/101/alerts HTTP/1.1
Host: monitor.local:5000
```

**Response (success):** the temperature is out of range and the humidity sensor is silent.

```http
HTTP/1.1 200 OK
Content-Type: application/json

[
  {"sensor_id": "temp-01", "type": "out_of_range", "timestamp": 1764000010.0},
  {"sensor_id": "hum-01", "type": "silent", "timestamp": 1763999980.0}
]
```

**Response (success, no alerts):**

```http
HTTP/1.1 200 OK
Content-Type: application/json

[]
```

**Errors:**

| Case | Code | Body |
|---|---|---|
| Unknown room | `404` | `{"error": "unknown_room", "message": "Room 999 is not registered"}` |

### 2.8 C-09 - Read the Comfort Policy of a Room

| Item | Value |
|---|---|
| Caller | Building Management Platform |
| Server | Room Monitor |
| Method | `GET` |
| Path | `/rooms/{room_id}/comfort-policy` |
| Request content type | - (no body) |
| Request body | - |
| Success | `200 OK` |
| Response content type | `application/json` |
| Response body | `ComfortPolicyDto` |
| Error responses | `application/json`, `ErrorDto` (see *Errors*) |
| Requirements | FR-07 |

**Request:**

```http
GET /rooms/101/comfort-policy HTTP/1.1
Host: monitor.local:5000
```

**Response (success):**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "temperature": {"min_value": 18.0, "max_value": 26.0, "unit": "Cel"},
  "humidity": {"min_value": 30.0, "max_value": 60.0, "unit": "%RH"}
}
```

**Errors:**

| Case | Code | Body |
|---|---|---|
| Unknown room | `404` | `{"error": "unknown_room", "message": "Room 999 is not registered"}` |

### 2.9 C-10 - Replace the Comfort Policy of a Room

| Item | Value |
|---|---|
| Caller | Building Management Platform |
| Server | Room Monitor |
| Method | `PUT` |
| Path | `/rooms/{room_id}/comfort-policy` |
| Request content type | `application/json` |
| Request body | `ComfortPolicyDto` |
| Success | `200 OK` |
| Response content type | `application/json` |
| Response body | `ComfortPolicyDto` (the new policy) |
| Error responses | `application/json`, `ErrorDto` (see *Errors*) |
| Effect | The policy is **replaced as a whole** (both quantities) and saved to `policies/<room_id>.json` **before** the response; the new limits apply to the following measurements |
| Requirements | FR-07, FR-08 |

**Request:** the upper temperature limit of room 101 becomes 24 °C; the humidity limits are sent again unchanged.

```http
PUT /rooms/101/comfort-policy HTTP/1.1
Host: monitor.local:5000
Content-Type: application/json

{
  "temperature": {"min_value": 18.0, "max_value": 24.0, "unit": "Cel"},
  "humidity": {"min_value": 30.0, "max_value": 60.0, "unit": "%RH"}
}
```

**Response (success):**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "temperature": {"min_value": 18.0, "max_value": 24.0, "unit": "Cel"},
  "humidity": {"min_value": 30.0, "max_value": 60.0, "unit": "%RH"}
}
```

**Validation of the body:** as every `ComfortPolicyDto` (Section 2.2).

**Errors:** in every case, the previous policy is kept.

| Case | Code | Body |
|---|---|---|
| Body is not valid JSON | `400` | `{"error": "invalid_json", "message": "The body is not valid JSON"}` |
| Missing or wrong field (e.g., `humidity` missing) | `400` | `{"error": "invalid_field", "message": "humidity is required"}` |
| `min_value` ≥ `max_value` | `400` | `{"error": "invalid_range", "message": "temperature: min_value must be less than max_value"}` |
| Unknown room | `404` | `{"error": "unknown_room", "message": "Room 999 is not registered"}` |
| The policy file cannot be written | `500` | `{"error": "storage_error", "message": "The policy could not be saved"}` |

**Why `POST` for the room and `PUT` for the policy:** a room is a new resource, created once: `POST` fails with `409`
if it exists. The policy always exists together with its room, so it is never created on its own: it is only read and
replaced. The choice and its alternatives are explained in [ADR-0002](03-architecture-decision-records.md).

---

[← Sequence (and State) Diagrams](07-sequence-and-state-diagrams.md) · [↑ Project documents](../04-project-documents.md) · [Implementation Plan →](09-implementation-plan.md)
