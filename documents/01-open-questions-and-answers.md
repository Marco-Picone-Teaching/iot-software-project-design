# Open Questions and Answers

[← Running Example](../03-running-example.md) · [↑ Project documents](../04-project-documents.md) · [Requirements →](02-requirements.md)

> Examples use the [Room running example](../03-running-example.md): a Temperature Sensor and a Humidity Sensor
> publishing SenML over MQTT, and a Room Monitor offering an HTTP API to the Building Management Platform.

**Document:** `design/v1/01-open-questions-and-answers.md` (OQ) - **Answers:** *what was unclear in the
specification, and what did the stakeholders answer?*

The team reads the project specification one statement at a time and writes down every point that cannot be checked
as it is written, or that does not say what happens when something goes wrong. The questions are then asked to the
stakeholders, usually in a meeting, and their answers are written next to the questions. The requirements are written
**after** this document, and cite the answers they come from.

## Why a Specification Has Open Questions

It may seem that a good specification should define everything from the start. In practice it does not, and should
not try to:

- **it is written by who has the need, not by who builds the system**: the building managers know what "comfortable"
  means, but not how often a sensor can fail to publish before it is worth worrying;
- **some answers depend on technical choices that have not been made yet**: the time after which a sensor is "not
  working" depends on its publishing period and on the protocol; *"almost real time"* is a number only once the cost
  of each option is known;
- **fixing every detail too early is expensive and often wrong**: details decided before understanding the problem
  are likely to change, and every change costs a discussion.

For these reasons the team **asks instead of guessing**. A guess written in a requirement looks exactly like an
agreed expectation: nobody notices it until the system is delivered and the stakeholders find a different behavior.

An open question is about **what** the system must do, and only the stakeholders can answer it. A question about
**how** to do it (a protocol, a file format, a class) is not asked to the stakeholders: the team decides it later, as
an [ADR](03-architecture-decision-records.md). The difference is explained with examples in
[Requirements](02-requirements.md#the-questions-to-ask-about-each-statement).

## Structure

The document starts with a **summary table**: one row for each question, with the sections of the specification it
comes from and its **importance**:

- **High** when a wrong guess would change the interfaces or lose data, and would be expensive to fix later;
- **Medium** when it changes a behavior that can be corrected locally.

Then each question has its own numbered section, so that it can be cited as `OQ.2`, with three parts:

| Part | Content |
|---|---|
| **Question** | The question, written so that the answer can be a number, a list or a clear choice |
| **Why it matters** | What would go wrong with a guess: who would notice it, and when |
| **Answer** | The words of the stakeholders, quoted as they were given |

An answer may leave part of the question to the team, for example *"we do not care how, as long as..."*: the
section then ends with a line **Left to the team**, which will become an open point of the requirements.

## Example

The open questions of the Room Monitor, with the answers given by the facility management company.

| Section | Question | From | Importance |
|---|---|---|---|
| [OQ.1](#1-almost-real-time) | What does *"almost real time"* mean, in seconds, and under which load? | [SPEC.5](../03-running-example.md#5-expectations) | Medium |
| [OQ.2](#2-sensors-that-stop-working) | After how long is a sensor considered *"not working"*? | [SPEC.3](../03-running-example.md#3-what-the-system-must-do) | Medium |
| [OQ.3](#3-wrong-measurements) | What is a *"wrong"* measurement? | [SPEC.3](../03-running-example.md#3-what-the-system-must-do) | Medium |
| [OQ.4](#4-signaling-without-a-user-interface) | How are the rooms that are too hot or too cold *"signaled"* without a user interface? | [SPEC.3](../03-running-example.md#3-what-the-system-must-do), [SPEC.4](../03-running-example.md#4-interfaces-and-constraints) | High |
| [OQ.5](#5-adding-and-removing-a-room) | How are the sensors of a room registered, and what happens to the data of a room that is removed? | [SPEC.3](../03-running-example.md#3-what-the-system-must-do) | High |
| [OQ.6](#6-comfort-limits-for-each-room) | Are the comfort limits the same for the whole floor, or can each room have its own? | [SPEC.3](../03-running-example.md#3-what-the-system-must-do), [SPEC.4](../03-running-example.md#4-interfaces-and-constraints) | High |
| [OQ.7](#7-a-room-without-comfort-limits) | Can a room exist without comfort limits? Should the typical ones be used when none are given? | [SPEC.4](../03-running-example.md#4-interfaces-and-constraints) | High |

### 1. Almost Real Time

**Question.** How many seconds may pass between a measurement and the moment the problem it shows is visible in the
API, and with how many sensors publishing?

**Why it matters.** *"Quickly"* cannot be checked: without a number, any delay can be called acceptable, or not.

**Answer.**
> A problem must be visible **within 2 seconds** of the measurement that shows it, with all the **20 sensors** of the
> pilot floor publishing.

### 2. Sensors That Stop Working

**Question.** After how long without measurements is a sensor considered *"not working"*? Is a sensor that disconnects
different from one that stays connected but sends nothing?

**Why it matters.** Too short a time signals sensors that are only late; too long a time lets a broken sensor go
unnoticed for minutes.

**Answer.**
> A sensor that sends **no measurement for 30 seconds**, so three missed measurements in a row, is not working. If you
> can also tell us that a sensor **disconnected**, show it: the technician checks the network first.

**Left to the team:** how a stopped or disconnected sensor is detected.

### 3. Wrong Measurements

**Question.** Which measurements are *"wrong"*, and what happens to them?

**Why it matters.** A wrong value accepted by the Room Monitor reaches the platform and may raise a false alert.

**Answer.**
> A measurement is wrong when it cannot be read, when it has the wrong unit, or when its value is outside what the
> sensor can measure: **-40..85 °C** for temperature, **0..100 %RH** for humidity. A measurement from a sensor that we
> did not register is wrong too. Wrong measurements must be **ignored**, but written in a log, so that a technician can
> find the faulty sensor.

### 4. Signaling without a User Interface

**Question.** How does the platform learn that a room is too hot, too cold, too humid or too dry? How long does the
signal last?

**Why it matters.** It decides what the API offers. A signal that disappears too early, or that never disappears, is
useless to the building managers.

**Answer.**
> The platform asks for the **active alerts of a room** when it shows the room. An alert stays active while the
> values are outside the limits, and disappears by itself when the next measurement is back inside. A sensor that is
> not working is an alert too.

**Left to the team:** the resources and the format of the API.

### 5. Adding and Removing a Room

**Question.** Which information is given when a room is added? What happens to its sensors, its limits and its alerts
when it is removed?

**Why it matters.** It decides what the platform sends, what is saved to files, and which messages are accepted.

**Answer.**
> A room is added with its **identifier**, its **sensors** (identifier and kind of each one) and its **limits**. Adding
> a room that already exists is an error. When a room is removed, **everything about it is removed**: sensors, limits
> and alerts. Measurements that keep arriving from its sensors must be ignored.

### 6. Comfort Limits for Each Room

**Question.** Is there one set of comfort limits for the whole floor, or does each room have its own? Can they be
changed one at a time?

**Why it matters.** One set is simpler, but a server room and an office need different limits: changing the decision
later changes the API and the saved files.

**Answer.**
> **Each room has its own limits**, for temperature and for humidity. The platform reads them and replaces them, one
> room at a time; the new limits apply to the next measurements.

### 7. A Room without Comfort Limits

**Question.** Can a room exist without comfort limits, for example right after it is added? Should the typical limits
be used when none are given?

**Why it matters.** A room without limits can never raise an alert, and nobody would notice it.

**Answer.**
> **No**: a room is always added together with its limits. We do not want default limits: each building manager must
> choose them, even when they are the typical ones.

---

[← Running Example](../03-running-example.md) · [↑ Project documents](../04-project-documents.md) · [Requirements →](02-requirements.md)
