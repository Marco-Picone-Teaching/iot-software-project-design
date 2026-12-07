# Implementation Plan

[← Communication Contracts](08-communication-contracts.md) · [↑ Project documents](../04-project-documents.md)

> Examples use the [Room running example](../03-running-example.md): a Temperature Sensor and a Humidity Sensor
> publishing SenML over MQTT, and a Room Monitor offering an HTTP API to the Building Management Platform.

**Document:** `design/v1/08-implementation-plan.md` (PLAN) - **Answers:** *how will the team build and integrate the system?*

Prepare the plan after the design and before substantial development; keep it short and update it. Organize the work
into **phases** (the increments of [principle P6](../01-principles.md#p6---build-incrementally-and-integrate-early)), each one built around one component and ending with **programs that run together**: integration
happens at every phase, not at the end.

The document has two parts:

- a **table** of the phases, in order: the component, what is implemented, the phases it depends on and the owner;
- a short **section for each phase**: what it delivers (a few bullets), the code it touches, the requirements it
  realizes, and **Done when**: an observable check that says the phase is finished.

**Example:**

| Phase | Component | What is implemented | Depends on | Owner |
|---|---|---|---|---|
| 1 | Room Monitor | Rooms and temperatures | - | Alice, Bob |
| 2 | Humidity Sensor | Humidity | 1 | Carol |
| 3 | Room Monitor | Saved rooms and comfort policies | 1 | Carol |
| 4 | Room Monitor | Alerts | 2, 3 | Bob |
| 5 | Room Monitor | Removal of a room | 3, 4 | Alice |
| 6 | Whole system | Stopped sensors and reconnection | 1, 2 | All |

**1. Room Monitor: Rooms and Temperatures**

- The Temperature Sensor publishes its measurement every 10 s.
- The Room Monitor receives, validates and keeps the measurements of the registered sensors.
- Rooms are added and listed through the API, kept in memory.
- The settings are read from the configuration file.

**Code:** `Configuration`, `SenmlCodec`, `JsonCodec`, `RoomMonitor`, `SensorRegistry`, `RoomRepository` (in memory),
`MonitorApi`, `RoomListResource`, `SensorListResource`, `RoomDto`, `SensorStateDto`, `ErrorDto` · **Requirements:** FR-01, FR-02, FR-04, FR-10, QR-03

**Done when:** after `POST /rooms` for room 101, a valid temperature is returned by `GET /rooms/101/sensors`; a
message from an unregistered sensor is logged and discarded.

**2. Humidity Sensor: Humidity**

- The Humidity Sensor publishes its measurement every 10 s, like the Temperature Sensor.

**Code:** the sensor program, `SenmlCodec` · **Requirements:** FR-01, FR-02

**Done when:** both values of room 101 are returned by `GET /rooms/101/sensors`.

**3. Room Monitor: Saved Rooms and Comfort Policies**

- The rooms and their policies are saved at every change and loaded at start-up.
- The policy of a room is read and replaced through the API.

**Code:** `RoomRepository` (files), `ComfortPolicyResource`, `ComfortPolicyDto` · **Requirements:** FR-07, FR-08, FR-09

**Done when:** `POST /rooms` without a policy returns `400`; `PUT` with a lower limit not below the upper one returns
`400`; after a restart the rooms and their policies are still there.

**4. Room Monitor: Alerts**

- Each measurement is compared with the policy of its room; the active alerts are offered through the API.

**Code:** `ComfortEvaluator`, `AlertRegistry`, `AlertListResource`, `AlertDto` · **Requirements:** FR-03, FR-06

**Done when:** with 18..26 °C, 27 °C produces exactly one alert in `GET /rooms/101/alerts`; 25 °C clears it.

**5. Room Monitor: Removal of a Room**

- A room is removed with its files, its sensors and its alerts; the later messages of its sensors are discarded.

**Code:** `RoomResource`, `RoomRepository`, `SensorRegistry`, `AlertRegistry` · **Requirements:** FR-11

**Done when:** after `DELETE /rooms/101`, the room returns `404`, its policy file no longer exists, and its sensors
are discarded.

**6. Whole System: Stopped Sensors and Reconnection**

- Each sensor declares its status and leaves its Last Will; the Room Monitor detects silent sensors.
- The Room Monitor reconnects by itself when the broker is back.

**Code:** the sensor programs, `StatusDto`, `RoomMonitor`, `SensorRegistry` · **Requirements:** FR-05, QR-02

**Done when:** stopping the measurements of a sensor makes it `silent` in the API, killing its process makes it
`offline`; after a restart of the broker the measurements arrive again without restarting anything.

Since the Room Monitor has no user interface, every *Done when* is checked through the API (e.g., with `curl` or an
HTTP client), exactly as the Building Management Platform will use it.

---

[← Communication Contracts](08-communication-contracts.md) · [↑ Project documents](../04-project-documents.md)
