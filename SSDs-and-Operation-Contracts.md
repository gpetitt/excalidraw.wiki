# SSDs and Operation Contracts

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


# Part 2: System Sequence Diagrams

## SSD 1: Create System Architecture Diagram

This SSD represents the main success scenario for creating elements on the Excalidraw canvas. The user selects a tool, creates and adjusts an element, completes it, and saves the scene.

```mermaid
sequenceDiagram
    actor User
    participant S as :ExcalidrawSystem

    User->>S: selectTool(toolType)
    S-->>User: activeTool

    loop for each element
        User->>S: beginElement(toolType, startX, startY)
        User->>S: updateElement(currentX, currentY)
        S-->>User: updatedElementPreview
        User->>S: finishElement(endX, endY)
        S-->>User: completedElement
    end

    User->>S: saveScene()
    S-->>User: sceneSaved
```

---

## SSD 2: Export Canvas to PNG Image

This SSD represents the main success scenario for exporting an Excalidraw canvas. The user begins the export process, selects the desired export settings, and exports the finished canvas as a PNG file.

```mermaid
sequenceDiagram
    actor User
    participant S as :ExcalidrawSystem

    User->>S: startExport()
    S-->>User: exportPreview

    User->>S: setExportOptions(background, scale, darkMode)
    S-->>User: updatedPreview

    User->>S: exportPNG()
    S-->>User: pngFile
```

---

## SSD 3: Collaborate in Live Room Session

This SSD represents the main success scenario for starting and using a live collaboration session. The user starts a collaboration session, receives a room URL, and then makes changes that are synchronized through the session.

```mermaid
sequenceDiagram
    actor User
    participant S as :ExcalidrawSystem

    User->>S: openCollaboration()
    S-->>User: collaborationOptions

    User->>S: startSession()
    S-->>User: roomURL

    User->>S: editElement(elementId, changes)
    S-->>User: synchronizedScene
```

---

# Part 3: Operation Contracts

## Contract 1: Finish Element

**Operation:**  
`finishElement(endX, endY)`

**Cross-references:**  
Use Case: Create System Architecture Diagram

**Preconditions:**
- A `Canvas` exists and is active.
- An `Element` is currently being created.
- The `Element` has a starting position and selected element type.

**Postconditions:**
- `Element.endX` was set to `endX`.
- `Element.endY` was set to `endY`.
- `Element.status` was set to `completed`.
- The `Element` was associated with the `Canvas`.
- A `HistoryEntry` instance was created.
- The `HistoryEntry` was associated with the completed `Element`.

---

## Contract 2: Export PNG

**Operation:**  
`exportPNG()`

**Cross-references:**  
Use Case: Export Canvas to PNG Image

**Preconditions:**
- A `Canvas` exists.
- The `Canvas` contains at least one `Element`.
- `ExportSettings` have been selected.

**Postconditions:**
- An `ExportedImage` instance was created.
- `ExportedImage.format` was set to `PNG`.
- `ExportedImage.scale` was set to `ExportSettings.scale`.
- `ExportedImage.background` was set to `ExportSettings.background`.
- The `ExportedImage` was associated with the `Canvas`.

---

## Contract 3: Start Collaboration Session

**Operation:**  
`startSession()`

**Cross-references:**  
Use Case: Collaborate in Live Room Session

**Preconditions:**
- A `Canvas` exists and is active.
- The user has an active internet connection.
- No `CollaborationSession` is currently active.

**Postconditions:**
- A `CollaborationSession` instance was created.
- `CollaborationSession.roomId` was set to a unique room identifier.
- `CollaborationSession.encryptionKey` was set to a newly generated encryption key.
- `CollaborationSession.status` was set to `active`.
- The `CollaborationSession` was associated with the `Canvas`.
- A `RoomURL` instance was created.
- The `RoomURL` was associated with the `CollaborationSession`.