# Background - Entity-Relationship Diagrams

[← Architecture Diagrams](02-architecture-diagrams.md) · [↑ Background](README.md) · [UML Class Diagrams →](04-uml-class-diagrams.md)

An **Entity-Relationship (ER) diagram** describes the **data** of a system: which things are stored or exchanged
(*entities*), which properties they have (*attributes*) and how they are connected (*relationships*). It says nothing
about code, methods or protocols: it is part of the [data model](../documents/05-data-model.md).

An ER diagram is **not always required**: it pays off when there are several related entities, when data are stored
persistently, or when the relationships are not obvious. For a few independent values, the data dictionary (Section 5)
is enough.

## 1. Entities and Attributes

An **entity** is a kind of thing about which the system keeps data (Room, Sensor, Measurement). Each entity has
**attributes**, with a type. A **primary key** (`PK`) identifies one instance; a **foreign key** (`FK`) refers to the
primary key of another entity.

```mermaid
erDiagram
    SENSOR {
        string sensor_id PK "e.g., temp-01"
        string room_id FK "room where it is installed"
        string kind "temperature or humidity"
    }
```

In Mermaid each attribute is written as `type name [PK|FK|UK] ["comment"]`. Types are free words (`string`, `float`,
`int`, `datetime`, ...); the comment is useful for units and allowed values.

## 2. Relationships and Cardinality

A relationship connects two entities and states **how many** instances of one can be associated with one instance of
the other (*cardinality*). Mermaid uses the *crow's foot* notation: each end of the line has a symbol.

| Symbol (left / right) | Meaning |
|---|---|
| `\|o` / `o\|` | Zero or one |
| `\|\|` / `\|\|` | Exactly one |
| `}o` / `o{` | Zero or more |
| `}\|` / `\|{` | One or more |

The line is read from each side: `ROOM ||--|{ SENSOR : contains` means *"a room contains one or more sensors; a sensor
is contained in exactly one room"*.

```mermaid
erDiagram
    ROOM ||--|{ SENSOR : contains
    SENSOR ||--o{ MEASUREMENT : produces
    ROOM ||--o| DISPLAY : "may have"
```

| Relationship | Read as |
|---|---|
| `ROOM \|\|--\|{ SENSOR` | One room has **one or more** sensors; each sensor belongs to **exactly one** room (1-N) |
| `SENSOR \|\|--o{ MEASUREMENT` | One sensor produces **zero or more** measurements (a new sensor has none yet) |
| `ROOM \|\|--o\| DISPLAY` | A room has **zero or one** display (1-1, optional) |

## 3. The Three Kinds of Relationship

**One-to-one (1-1)**: rare; often the two entities can be merged, unless one part is optional or owned by someone else.

**One-to-many (1-N)**: the most common. The "many" side keeps a foreign key to the "one" side (each `SENSOR` has a
`room_id`).

**Many-to-many (N-M)**: e.g., a sensor can be part of several *monitoring groups* and a group contains several sensors.
It is represented with an **association entity** that holds the two foreign keys (and possibly its own attributes):

```mermaid
erDiagram
    SENSOR ||--o{ GROUP_MEMBERSHIP : "is part of"
    MONITORING_GROUP ||--o{ GROUP_MEMBERSHIP : includes
    GROUP_MEMBERSHIP {
        string sensor_id FK
        string group_id FK
        datetime added_at
    }
```

## 4. Identifying and Non-Identifying Relationships

Sometimes an entity can be identified only **together with** its parent: a device id that is unique only inside its
location, an order line inside its order. The child is a *weak entity* and its key includes the key of the parent
(*composite key*). Mermaid draws an identifying relationship with a **solid** line (`--`) and a non-identifying one with
a **dashed** line (`..`):

```mermaid
erDiagram
    LOCATION ||--o{ DEVICE : "contains (identifying)"
    DEVICE }o..|| DEVICE_TYPE : "is of (non-identifying)"
    DEVICE {
        string location_id PK, FK
        string device_id PK
        string type_id FK
    }
```

The composite key `(location_id, device_id)` says that two locations can each have a device `d01`. Deleting a location
also deletes its devices (they cannot exist without it), while deleting a device type is not allowed while devices
refer to it: these **lifecycle rules** belong to the data model too.

## 5. From the Diagram to the Data Dictionary

An ER diagram shows the structure, but not everything a developer needs. The guidelines complete it with a **data
dictionary**, one table per entity:

| Attribute | Type | Unit | Values / constraints | Required | Meaning |
|---|---|---|---|---|---|
| `sensor_id` | string | - | `A-Z a-z 0-9 -`, unique | yes | Identifier, also used in the topic |
| `kind` | enum | - | `temperature`, `humidity` | yes | Measured quantity |

## 6. Common Mistakes

| Mistake | Better |
|---|---|
| Drawing classes with methods in an ER diagram | Keep only data; methods belong to the [class diagram](04-uml-class-diagrams.md) |
| A relationship without cardinality or label | Always state both ends and a verb (`contains`, `produces`) |
| Storing a list inside an attribute (`sensor_ids: list`) | Use a 1-N relationship |
| Using names different from the code and the contracts | One name per concept everywhere |
| Forgetting units in attributes | Write them in the comment or in the data dictionary |

## References

- Mermaid, *Entity Relationship Diagrams* - [https://mermaid.js.org/syntax/entityRelationshipDiagram.html](https://mermaid.js.org/syntax/entityRelationshipDiagram.html)
- P. P. Chen, *The Entity-Relationship Model - Toward a Unified View of Data*, ACM Transactions on Database Systems, 1976 - [https://doi.org/10.1145/320434.320440](https://doi.org/10.1145/320434.320440)
- R. Elmasri, S. B. Navathe, *Fundamentals of Database Systems*, Pearson (chapters on ER modeling)

---

[← Architecture Diagrams](02-architecture-diagrams.md) · [↑ Background](README.md) · [UML Class Diagrams →](04-uml-class-diagrams.md)
