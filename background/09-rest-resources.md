# Background - REST Resources

[← Data Models and DTOs](08-data-models-and-dtos.md) · [↑ Background](README.md)

**REST** (*Representational State Transfer*) is the architectural style of the Web, and the usual way to design an
HTTP API. Instead of a list of operations (`addRoom`, `getAlerts`, ...), a REST API offers a set of **resources**, all
handled with the same few methods. This guide introduces only what is needed to design the resources of a small API.

## 1. The Concepts

| Concept | Meaning | Example |
|---|---|---|
| **Resource** | A thing of the domain that a client can name and handle | A room, its comfort policy, the list of the rooms |
| **URI** | The name of a resource: a **noun**, never a verb | `/rooms/101/comfort-policy` |
| **Method** | What to do with the resource: the same few methods for every resource | `GET`, `POST`, `PUT`, `DELETE` |
| **Representation** | The resource as it is sent: a document in a format | The policy in JSON |
| **Status code** | The outcome of the request, as a number | `200`, `201`, `404` |

The server keeps no memory of the previous requests of a client (*stateless*): every request carries everything
needed to answer it.

## 2. Collections, Items and Sub-resources

Resources are organized as a tree, which the URIs follow:

```
/rooms                      a collection
└── <room_id>               an item of the collection
    └── comfort-policy      a sub-resource: it exists only with its room
```

- A **collection** is read with `GET` (the list) and grows with `POST` (a new item, whose URI is returned in the
  `Location` header).
- An **item** is read with `GET`, replaced with `PUT`, removed with `DELETE`.
- A **sub-resource** belongs to its parent: if the parent does not exist, neither does the sub-resource (`404`).

## 3. The Methods

| Method | Effect | Changes the resource? | Repeating it gives the same result? |
|---|---|---|---|
| `GET` | Reads the representation | No (*safe*) | Yes |
| `POST` | Creates a new item in a collection | Yes | No: two requests create two items, or the second is refused |
| `PUT` | Replaces the whole resource with the one sent | Yes | Yes (*idempotent*) |
| `DELETE` | Removes the resource | Yes | Yes: the resource stays removed |

A method that a resource does not offer is refused with `405 Method Not Allowed`.

## 4. The Status Codes

| Code | Meaning | Typical use |
|---|---|---|
| `200 OK` | Success, with a body | `GET`, `PUT` |
| `201 Created` | An item was created; `Location` gives its URI | `POST` |
| `204 No Content` | Success, without a body | `DELETE` |
| `400 Bad Request` | The request is not valid (format, fields) | A wrong body |
| `404 Not Found` | The resource does not exist | An unknown identifier |
| `405 Method Not Allowed` | The resource does not offer the method | `DELETE /rooms` |
| `409 Conflict` | The request conflicts with the current state | Adding an item that exists |
| `500 Internal Server Error` | The server failed | A file that cannot be written |

## 5. Common Mistakes

| Mistake | Better |
|---|---|
| Verbs in the URI: `POST /rooms/101/delete` | The method says what to do: `DELETE /rooms/101` |
| `GET` that changes something | `GET` only reads: use `POST`, `PUT` or `DELETE` |
| `200` with `{"error": ...}` in the body | The status code tells the outcome: `400`, `404`, ... |
| One endpoint for each operation of the code | One resource for each thing of the domain, with the methods it needs |

## 6. Where It Appears in the Guidelines

- The **endpoints**, with their requests, responses and errors, are part of the
  [Communication Contracts](../documents/08-communication-contracts.md).
- The **resource model** (tree, rules, resources and methods) and the classes that realize it are in the
  [class diagrams](../documents/06-uml-class-diagrams.md#21-restful-resource-modeling).

## References

- R. T. Fielding, *Architectural Styles and the Design of Network-based Software Architectures*, PhD thesis, UC
  Irvine, 2000, chapter 5 - [https://www.ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm](https://www.ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm)
- IETF, *RFC 9110 - HTTP Semantics* - [https://www.rfc-editor.org/rfc/rfc9110](https://www.rfc-editor.org/rfc/rfc9110)
- L. Richardson, M. Amundsen, S. Ruby, *RESTful Web APIs*, O'Reilly, 2013

---

[← Data Models and DTOs](08-data-models-and-dtos.md) · [↑ Background](README.md)
