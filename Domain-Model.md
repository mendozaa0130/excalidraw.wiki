# Domain Model

This is a conceptual **domain model** of Excalidraw's problem domain — collaborative
whiteboard drawing — not a class diagram of the codebase. It shows the real-world
concepts a user or product owner would recognize, the associations between them
(with multiplicities and role names), and attributes only where they matter. It
deliberately has **no methods, no visibility markers, and no types**, since those
belong to a class diagram, a different artifact used later in design.

![Excalidraw domain model](https://raw.githubusercontent.com/mendozaa0130/excalidraw/master/docs/domain-model.png)

## Classes

| Class | What it represents |
|---|---|
| **Drawing** | A whiteboard document a user creates, made up of elements. |
| **Element** | A single visual object placed on a drawing — a shape, text, image, or arrow. |
| **Group** | A set of elements bundled so they can be selected and manipulated together. |
| **Frame** | A named region that organizes a subset of elements, e.g. for export or presentation. |
| **Collaborator** | A person viewing or editing a drawing, live or asynchronously. |
| **CollaborationSession** | A live real-time session that lets multiple collaborators edit the same drawing together. |
| **Library** | A saved collection of reusable element templates a user can drop into any drawing. |

## Associations

- **Drawing** *(1 owner)* contains *(0..\* elements)* **Element**
- **Drawing** *(1 hostedDrawing)* is hosted in *(0..1 session)* **CollaborationSession**
- **CollaborationSession** *(1 session)* includes *(2..\* participants)* **Collaborator**
- **Collaborator** *(1 author)* creates *(0..\* authoredElements)* **Element**
- **Element** *(0..\* members)* belongs to *(0..1 group)* **Group**
- **Element** *(0..\* placedElements)* is organized within *(0..1 frame)* **Frame**
- **Library** *(0..\* libraries)* supplies templates to *(0..\* drawings)* **Drawing**

## Source

The diagram source (Mermaid) is committed at
[`docs/domain-model.mmd`](https://github.com/mendozaa0130/excalidraw/blob/master/docs/domain-model.mmd)
in the main repo, alongside the rendered image at
[`docs/domain-model.png`](https://github.com/mendozaa0130/excalidraw/blob/master/docs/domain-model.png).

```mermaid
classDiagram
    class Drawing {
        title
        createdOn
        lastModifiedOn
    }
    class Element {
        category
        position
        rotation
        opacity
    }
    class Group {
        label
    }
    class Frame {
        name
    }
    class Collaborator {
        displayName
        cursorColor
    }
    class CollaborationSession {
        roomCode
        startedOn
    }
    class Library {
        title
        source
    }

    Drawing "1 owner" --> "0..* elements" Element : contains
    Drawing "1 hostedDrawing" --> "0..1 session" CollaborationSession : hosted in
    CollaborationSession "1 session" --> "2..* participants" Collaborator : includes
    Collaborator "1 author" --> "0..* authoredElements" Element : creates
    Element "0..* members" --> "0..1 group" Group : belongs to
    Element "0..* placedElements" --> "0..1 frame" Frame : organized within
    Library "0..* libraries" --> "0..* drawings" Drawing : supplies templates to
```
