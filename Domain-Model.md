# Domain Model

This is a conceptual **domain model** of Excalidraw's problem domain — collaborative
whiteboard drawing — not a class diagram of the codebase. It shows the real-world
concepts a user or product owner would recognize, the associations between them
(with multiplicities and role names), and attributes only where they matter. It
deliberately has **no methods, no visibility markers, and no types**, since those
belong to a class diagram, a different artifact used later in design.

> Revised in [SSDs and Operation Contracts](SSDs-and-Operation-Contracts) (Part 1: Tighten the Domain Model), which walked the noun phrases of the three fully-dressed use cases and added the **Export** class plus the `Element.size` and `CollaborationSession.encryptionKey` attributes below.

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
| **Export** | A PNG or SVG file produced from a drawing, with the options (format, scale, padding, background) it was produced with. |

## Associations

- **Drawing** *(1 owner)* contains *(0..\* elements)* **Element**
- **Drawing** *(1 hostedDrawing)* is hosted in *(0..1 session)* **CollaborationSession**
- **CollaborationSession** *(1 session)* includes *(2..\* participants)* **Collaborator**
- **Collaborator** *(1 author)* creates *(0..\* authoredElements)* **Element**
- **Element** *(0..\* members)* belongs to *(0..1 group)* **Group**
- **Element** *(0..\* placedElements)* is organized within *(0..1 frame)* **Frame**
- **Library** *(0..\* libraries)* supplies templates to *(0..\* drawings)* **Drawing**
- **Drawing** *(1 source)* produces *(0..\* exports)* **Export**
- **Collaborator** *(1 requestedBy)* requests *(0..\* requestedExports)* **Export**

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
        size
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
        encryptionKey
        startedOn
    }
    class Library {
        title
        source
    }
    class Export {
        format
        scale
        padding
        includesBackground
        createdOn
    }

    Drawing "1 owner" --> "0..* elements" Element : contains
    Drawing "1 hostedDrawing" --> "0..1 session" CollaborationSession : hosted in
    CollaborationSession "1 session" --> "2..* participants" Collaborator : includes
    Collaborator "1 author" --> "0..* authoredElements" Element : creates
    Element "0..* members" --> "0..1 group" Group : belongs to
    Element "0..* placedElements" --> "0..1 frame" Frame : organized within
    Library "0..* libraries" --> "0..* drawings" Drawing : supplies templates to
    Drawing "1 source" --> "0..* exports" Export : produces
    Collaborator "1 requestedBy" --> "0..* requestedExports" Export : requests
```

## Part 4: The Representational Gap

Tracing three domain concepts into the actual code:

| Domain concept | Where it lives in the code | How close is the match? |
|---|---|---|
| **Element** | `packages/element/src/types.ts` — the `ExcalidrawElement` discriminated union (`ExcalidrawRectangleElement`, `ExcalidrawTextElement`, `ExcalidrawArrowElement`, etc., all built on a shared `_ExcalidrawElementBase`) | **Close.** Every domain notion of "a shape/text/arrow on the drawing" maps onto one variant of this union, and the base fields (`x`/`y`, `angle`, `opacity`) line up with what the domain model calls `position`, `rotation`, `opacity`. |
| **Collaborator** | `packages/excalidraw/types.ts:74` — the `Collaborator` type (`username`, `color`, `pointer`, `id`, `socketId`, …) | **Very close, almost 1:1.** The code even uses the same name. It carries a bit more than the domain model needs (`isSpeaking`, `isMuted`, `isInCall` for voice chat) but the core shape — "a person, their cursor, their color" — matches directly. |
| **Drawing** | No single class. Split across `Scene` (`packages/element/src/Scene.ts` — just an element array + lookup caches, no metadata), `AppState.name` (held as React component state inside `App`, `packages/excalidraw/components/App.tsx`), and two independent persistence keys, `LOCAL_STORAGE_ELEMENTS` and `LOCAL_STORAGE_APP_STATE` (`excalidraw-app/data/localStorage.ts`) | **Poor.** There is no object anywhere that represents "one drawing" as a single thing bundling its content and its metadata. |

**The gap that costs something:** `Drawing` is the poor match. `Scene` only ever manages the elements array; the document's name lives in `AppState`, owned by the `App` React component; and on save, those two pieces are written to two separate `localStorage` keys that have to be read back and re-joined by convention rather than through any interface that enforces they stay together. There's no field anywhere for `createdOn`/`lastModifiedOn` at the drawing level — because there's no "drawing" object to put it on, only a bag of elements and a separately-tracked name. That absence is exactly why the domain model called for a `Drawing` class: without one, a feature like "list my saved drawings with a last-modified date" or "duplicate this whole drawing" has to be built by hand-stitching Scene + AppState + storage each time, instead of operating on one entity — the representational gap directly becomes implementation cost the moment the product needs to treat a drawing as a first-class thing.
