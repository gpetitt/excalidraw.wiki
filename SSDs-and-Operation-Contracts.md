# Part 1: Tighten the Domain Model

I reviewed the nouns and noun phrases from the three fully-dressed use cases: **Create System Architecture Diagram**, **Export Canvas to PNG Image**, and **Collaborate in Live Room Session**. Each noun phrase is classified below as a conceptual class, an attribute, or neither.

## Create System Architecture Diagram

**User**  
- Found in: All three use cases
- Decision: **Conceptual class**
- Why: Person interacting with Excalidraw.

**Canvas**  
- Found in: Create Diagram / Export PNG
- Decision: **Conceptual class**
- Why: Contains the drawing.

**Element**  
- Found in: Create Diagram / Collaboration
- Decision: **Conceptual class**
- Why: Object placed on the canvas.

**element type**  
- Found in: Create Diagram
- Decision: **Attribute of Element**
- Why: Describes the type of element.

**position**  
- Found in: Create Diagram
- Decision: **Attribute of Element**
- Why: Describes the element's location.

**status**  
- Found in: Create Diagram
- Decision: **Attribute of Element**
- Why: Describes the element's current state.

**shape tool**  
- Found in: Create Diagram
- Decision: **Neither**
- Why: It is part of the user interface.

**Scene**  
- Found in: Create Diagram / Collaboration
- Decision: **Conceptual class**
- Why: Represents a collection of elements.

**History Entry**  
- Found in: Create Diagram
- Decision: **Conceptual class**
- Why: Represents a recorded change.

**Undo History**  
- Found in: Create Diagram
- Decision: **Conceptual class**
- Why: Represents the collection of previous changes.

---

## Export Canvas to PNG Image

**Export Settings**  
- Found in: Export PNG
- Decision: **Conceptual class**
- Why: Represents the configuration of an export.

**scale**  
- Found in: Export PNG
- Decision: **Attribute of Export Settings**
- Why: Describes the export scale.

**background**  
- Found in: Export PNG
- Decision: **Attribute of Export Settings**
- Why: Describes the export background.

**dark mode**  
- Found in: Export PNG
- Decision: **Attribute of Export Settings**
- Why: Describes the export appearance.

**PNG image**  
- Found in: Export PNG
- Decision: **Conceptual class**
- Why: Represents the image produced by an export.

**image format**  
- Found in: Export PNG
- Decision: **Attribute of Exported Image**
- Why: Describes the image's file format.

**export dialog**  
- Found in: Export PNG
- Decision: **Neither**
- Why: It is part of the user interface.

**preview**  
- Found in: Export PNG
- Decision: **Neither**
- Why: It is temporary user-interface feedback.

---

## Collaborate in Live Room Session

**Collaboration Session**  
- Found in: Live Collaboration
- Decision: **Conceptual class**
- Why: Represents an active shared drawing session.

**room ID**  
- Found in: Live Collaboration
- Decision: **Attribute of Collaboration Session**
- Why: Identifies the collaboration room.

**encryption key**  
- Found in: Live Collaboration
- Decision: **Attribute of Collaboration Session**
- Why: Represents the key used to secure the session.

**session status**  
- Found in: Live Collaboration
- Decision: **Attribute of Collaboration Session**
- Why: Describes the session's current state.

**Room URL**  
- Found in: Live Collaboration
- Decision: **Conceptual class**
- Why: Represents the shareable reference for the room.

**Collaborator**  
- Found in: Live Collaboration
- Decision: **Conceptual class**
- Why: Represents a participant in the session.

**Socket.IO connection**  
- Found in: Live Collaboration
- Decision: **Neither**
- Why: It is an implementation detail.

**collaboration dialog**  
- Found in: Live Collaboration
- Decision: **Neither**
- Why: It is part of the user interface.

---

## Updated Domain Model

```mermaid id="8tfbmo"
classDiagram
    direction TB

    class User
    class Canvas
    class Scene

    class Element {
        elementType
        position
        endX
        endY
        status
    }

    class UndoHistory
    class HistoryEntry

    class ExportSettings {
        scale
        background
        darkMode
    }

    class ExportedImage {
        format
        scale
        background
    }

    class CollaborationSession {
        roomId
        encryptionKey
        status
    }

    class RoomURL
    class Collaborator

    User --> Canvas : works on

    Canvas --> Scene : displays
    Scene --> Element : contains

    Canvas --> UndoHistory : has
    UndoHistory --> HistoryEntry : contains
    HistoryEntry --> Element : records

    Canvas --> ExportedImage : exported as
    ExportSettings --> ExportedImage : configures

    Canvas --> CollaborationSession : shared through
    CollaborationSession --> RoomURL : has
    CollaborationSession --> Collaborator : includes
```

## Changes From Previous Domain Model

I refined the previous domain model based on the three fully-dressed use cases. I added concepts needed for creating elements, exporting images, and collaborating. I left out UI and implementation details such as dialogs and Socket.IO because they describe the software implementation rather than the Excalidraw domain.