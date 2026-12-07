# Running Example - Project Specification

[← Background](background/README.md) · [↑ README](README.md) · [Open Questions and Answers →](documents/01-open-questions-and-answers.md)

All the pages of the guide use the same small IoT system as running example. This page plays the role of the
**project specification**: the document that describes the need and starts the project, before any requirement or
design has been written.

Like most real specifications, it describes the need from the point of view of who asks for the system: it is clear on
the goals, partly informal and it leaves some points open. Turning it into precise and verifiable requirements is the
first job of the team: the points that are not clear become [open questions](documents/01-open-questions-and-answers.md),
answered by the stakeholders, and the [Requirements](documents/02-requirements.md#from-the-project-specification-to-the-requirements)
page shows how each statement below becomes a requirement, a constraint, an assumption or an exclusion.
The examples of the guide focus on **one room** with a **Temperature Sensor** and a **Humidity Sensor**, which is
enough to show what each document looks like.

---

## Room Comfort Monitoring - Project Specification

**Version:** 1.0 · **Scope:** pilot on one floor of an office building

### 1. Goal

A facility management company (fictional) manages office buildings. The building managers follow the state of the
buildings through the **Building Management Platform**, an existing web application. The goal of the project is to add
the monitoring of the **comfort of the rooms** (temperature and humidity), starting with a pilot on one floor.

The project develops the **Room Monitor**: the system that collects the measurements of the sensors installed in the
rooms and makes the comfort information available to the Building Management Platform.

**High-level view** (one room shown; the pilot floor has about 10):

```mermaid
flowchart LR
    subgraph ROOM["Room 101"]
        T["Temperature Sensor"]
        H["Humidity Sensor"]
    end
    B[("MQTT Broker")]
    M["Room Monitor"]
    P["Building Management Platform<br/><i>existing web application</i>"]

    T -->|"temperature (SenML)"| B
    H -->|"humidity (SenML)"| B
    B -->|"measurements"| M
    P -->|"HTTP API (JSON)"| M
```

The sensors **push** their measurements through the broker; the Building Management Platform **asks** the Room Monitor
for the state of the rooms and the alerts, and sets the comfort limits, through an HTTP API.

### 2. Context: What Already Exists and What Is to Be Developed

> [!IMPORTANT]
> Only the parts marked **"to be developed"** are part of the project. The other parts are described because the
> Room Monitor must work with them: they define its boundaries and its interfaces, but they are **not** implemented.

```mermaid
flowchart LR
    subgraph DEV["To be developed"]
        RM["Room Monitor"]
        S["Emulated sensors<br/><i>Python, for the pilot</i>"]
    end
    subgraph EXT["Existing or external: NOT to be developed"]
        B[("MQTT Broker")]
        P["Building Management Platform<br/><i>with its user interface</i>"]
    end
    S -->|"MQTT, SenML"| B --> RM
    P -->|"HTTP API, JSON"| RM

    style EXT stroke-dasharray: 5 5
```

| Part | Role in the system | To be developed? |
|---|---|---|
| **Room Monitor** | Collects and validates the measurements, evaluates the comfort, detects faulty sensors, offers an HTTP API | **Yes** |
| **Emulated sensors** | Stand in for the real sensors during the pilot: they behave as the real ones (MQTT, SenML, every 10 s) | **Yes** (only for the pilot) |
| MQTT broker | Routes the messages of the sensors | No: an existing broker (e.g., Mosquitto) is used |
| Building Management Platform | Calls the API of the Room Monitor and shows the data to the building managers in its own user interface | **No**: it already exists and is maintained by the company |
| Real sensors | Will replace the emulated ones after the pilot; they publish over MQTT in SenML | **No**: the hardware is not chosen yet |

### 3. What the System Must Do

- It must be possible to know, at any moment, the **temperature** and the **humidity** of each room.
- Rooms that are **too hot, too cold, too humid or too dry** must be signaled.
- What "too hot" or "too dry" means is decided by the building managers, and it changes over time (for example between
  summer and winter): the **comfort limits must be settable and changeable later** by the Building Management Platform,
  without restarting anything.
- The **rooms** of the floor, with their sensors, are **added and removed** by the Building Management Platform (e.g.,
  when the pilot is extended to new rooms), without restarting anything.
- The registered rooms and their comfort limits must be **saved to files** on the machine of the Room Monitor: after a
  restart (e.g., an update or a power failure) they must still be valid, without being set again.
- Sensors that **stop working** must be signaled, so that a technician can check them.
- Wrong data coming from a faulty sensor must not reach the Building Management Platform.

### 4. Interfaces and Constraints

- The Room Monitor has **no user interface**: it offers an **HTTP API with JSON**, called by the Building Management
  Platform to add and remove rooms, to read the state of the rooms and the active alerts, and to set the comfort
  limits.
- The sensors under evaluation send their data over **MQTT** in **SenML** format: the Room Monitor must work with them.
  For the pilot, the sensors are **emulated in software (Python)**.
- Each sensor sends a measurement **every 10 seconds**.
- Typical comfort limits in the offices are **18-26 °C** and **30-60 %RH**, but each building manager may choose
  different ones.

### 5. Expectations

- The information must be **almost real time**: a building manager must notice a problem quickly.
- The pilot floor has about **10 rooms with 20 sensors**.
- The Room Monitor runs on the **local network** of the building, together with the MQTT broker; the Building
  Management Platform is the only system that calls its API.

### 6. Out of Scope for the Pilot

> [!NOTE]
> The following features are **not** to be implemented. They are listed to make the boundaries of the pilot explicit.

- A user interface (provided by the Building Management Platform).
- The history of the measurements (possibly in a second phase).
- The control of heaters or air conditioners.
- User authentication (the pilot runs on an isolated network).

### 7. Expected Deliverables

- Working software, demonstrated with emulated sensors and with HTTP calls like the ones the Building Management
  Platform will make.
- The documentation of the system and, in particular, of the API that the Building Management Platform must call.
- The instructions to install, configure and run it.

---

[← Background](background/README.md) · [↑ README](README.md) · [Open Questions and Answers →](documents/01-open-questions-and-answers.md)
