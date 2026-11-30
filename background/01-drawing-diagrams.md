# Background - Drawing Diagrams

[↑ Background](README.md) · [Architecture Diagrams →](02-architecture-diagrams.md)

Diagrams are the fastest way to explain the structure and the behavior of a system. This guide answers two practical
questions: **which tool** should be used to draw them, and **how** to write the diagrams used in the guidelines with
Mermaid.

## 1. Two Families of Tools

| Family | How it works | Examples |
|---|---|---|
| **Visual editors** | The diagram is drawn with the mouse: shapes, connectors, free positioning | [draw.io / diagrams.net](https://www.drawio.com), [Excalidraw](https://excalidraw.com), Lucidchart, Miro, Figma |
| **Diagrams as code** | The diagram is described as text and a tool computes the layout | [Mermaid](https://mermaid.js.org), [PlantUML](https://plantuml.com), [Graphviz](https://graphviz.org), [Structurizr DSL](https://docs.structurizr.com/dsl) |
| **Dedicated modeling tools** | Full UML or database modeling, with validation and code generation | StarUML, Visual Paradigm, Enterprise Architect, [dbdiagram.io](https://dbdiagram.io) (ER) |

### Visual Editors: draw.io and Others

**draw.io** (also called diagrams.net) is free, works in the browser, as a desktop application and as an extension of
VS Code and IntelliJ/PyCharm. It has libraries of shapes for UML, ER, networks, cloud providers and IoT devices.

- **Works well for**: architecture and deployment diagrams with icons and a precise layout; diagrams for slides and
  reports; whiteboard-like sketches during a design discussion (Excalidraw is even faster for rough sketches).
- **Limits**: the file is not readable text, so changes are hard to review; diagrams tend to become outdated because
  updating them requires opening the tool and moving shapes.
- **Tip**: save draw.io diagrams as `.drawio.svg` (or `.drawio.png`) in the repository. The file is an image that GitHub
  shows directly **and** still contains the editable diagram, so it can be opened again with draw.io.

### Diagrams as Code: Mermaid and PlantUML

**Mermaid** is a text language whose diagrams are rendered directly in Markdown by GitHub, GitLab, PyCharm, VS Code (with
an extension) and many documentation tools.

- **Works well for**: sequence, class, state, ER diagrams and simple flowcharts of small or medium size; documents that
  live in the repository next to the code and change often; reviews (a renamed method is a one-line diff).
- **Limits**: little control over the layout (the tool decides where boxes go); large diagrams become hard to read;
  only a subset of UML is supported; no icons or free positioning.

**PlantUML** supports UML more completely (component, deployment, activity, use case diagrams) and gives more control on
the layout, but needs Java or a server to render and is not rendered natively by GitHub.

## 2. Which Tool for Which Diagram

| Diagram | Suggested tool | Why |
|---|---|---|
| Sequence diagram | Mermaid | Text is natural for an ordered list of messages; easy to keep aligned with the code |
| Class diagram | Mermaid | Names must match the code: text makes the comparison easy |
| State diagram | Mermaid | Small, precise, changes together with the logic |
| Flowchart (steps and decisions) | Mermaid | Follows the logic of the code; one path = one possible execution |
| ER diagram | Mermaid (or dbdiagram.io) | Entities and keys are naturally textual |
| Architecture overview (few boxes) | Mermaid | Lives in the design document and is versioned |
| Architecture or deployment with many elements, icons, precise layout | draw.io (`.drawio.svg`) | Layout and visual clarity matter more than diffs |
| Sketch during a meeting | Paper, whiteboard, Excalidraw | Speed; redraw the result properly afterwards |

The guidelines and the examples use **Mermaid** for all the diagrams, so that the documents can be read on GitHub and
updated together with the code. Using draw.io for a complex architecture diagram is perfectly fine: what matters is that
the diagram is **in the repository**, **referenced by the documents** and **kept up to date**.

Whatever the tool, the same rules apply: one diagram answers one question, every arrow has a label, the names are the
same as in the requirements, contracts and code.

## 3. Mermaid in Practice

A Mermaid diagram is a fenced code block whose language is `mermaid`. The first line declares the **type** of the
diagram:

````markdown
```mermaid
flowchart LR
    A["Temperature Sensor"] --> B["Room Monitor"]
```
````

which is rendered as:

```mermaid
flowchart LR
    A["Temperature Sensor"] --> B["Room Monitor"]
```

| Diagram type | First line | Used for | Background guide |
|---|---|---|---|
| Flowchart | `flowchart LR` (or `TB`) | Architecture and components; steps and decisions of a procedure; plans | [Architecture Diagrams](02-architecture-diagrams.md), [Flowcharts](07-flowcharts.md) |
| Entity-relationship | `erDiagram` | Data model | [ER Diagrams](03-er-diagrams.md) |
| Class | `classDiagram` | Static structure of the software | [UML Class Diagrams](04-uml-class-diagrams.md) |
| Sequence | `sequenceDiagram` | Interactions over time | [UML Sequence Diagrams](05-uml-sequence-diagrams.md) |
| State | `stateDiagram-v2` | States and transitions | [UML State Diagrams](06-uml-state-diagrams.md) |
| Mindmap | `mindmap` | Concept maps (e.g., the principles) | - |

### Previewing and Checking

- **Mermaid Live Editor** ([mermaid.live](https://mermaid.live)): paste the text and see the result immediately; the
  editor shows the line of a syntax error. It can also export PNG or SVG images.
- **IDE**: PyCharm renders Mermaid in the Markdown preview; VS Code needs an extension (e.g., *Markdown Preview Mermaid
  Support*).
- **GitHub/GitLab**: the diagram is rendered when the Markdown file is displayed.

Always look at the rendered diagram before committing: a syntax error makes the whole diagram disappear and shows an
error message instead.

### Rules that Avoid Most Errors

| Rule | Example |
|---|---|
| Use short ids for nodes and put the visible text in quotes | `TS["Temperature Sensor"]` instead of `Temperature Sensor` |
| Put text with special characters (`( ) [ ] { } : ; # < >`) in quotes | `M["Room Monitor (process)"]` |
| Use `<br/>` for a line break inside a label | `M["Room Monitor<br/><i>validates data</i>"]` |
| Avoid `<` and `>` in labels (or write `&lt;` and `&gt;`) | `T["topic: room/{room_id}"]` |
| One statement per line, consistent indentation | |
| Comments start with `%%` | `%% this line is ignored` |

### Keep Diagrams Readable

- **One diagram, one question**: split a crowded diagram into several smaller ones (e.g., one class diagram per
  component).
- **Label the arrows**: an arrow without a label forces the reader to guess what it means.
- **Prefer left-to-right** (`LR`) for flows and **top-to-bottom** (`TB`) for hierarchies or layers.
- When Mermaid cannot produce a readable layout, it is a sign that the diagram is too big: split it, or switch to
  draw.io for that diagram.

## References

- Mermaid documentation - [https://mermaid.js.org/intro/](https://mermaid.js.org/intro/)
- Mermaid Live Editor - [https://mermaid.live](https://mermaid.live)
- GitHub, *Creating diagrams* - [https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams)
- draw.io (diagrams.net) - [https://www.drawio.com](https://www.drawio.com) and its VS Code extension - [https://marketplace.visualstudio.com/items?itemName=hediet.vscode-drawio](https://marketplace.visualstudio.com/items?itemName=hediet.vscode-drawio)
- PlantUML - [https://plantuml.com](https://plantuml.com)
- Excalidraw - [https://excalidraw.com](https://excalidraw.com)

---

[↑ Background](README.md) · [Architecture Diagrams →](02-architecture-diagrams.md)
