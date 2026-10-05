# SSDs and Operation Contracts

# Part 1:

<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Part 1: Tighten the Domain Model</span></h1><p><span>I reviewed the nouns and noun phrases from the three fully-dressed use cases: </span><strong><span>Create System Architecture Diagram</span></strong><span>, </span><strong><span>Export Canvas to PNG Image</span></strong><span>, and </span><strong><span>Collaborate in Live Room Session</span></strong><span>. The following table classifies the important noun phrases as conceptual classes, attributes, or neither.</span></p>
Noun phrase | Found in | Decision | Why
-- | -- | -- | --
User | All three use cases | Conceptual class | Represents the person interacting with Excalidraw.
Canvas | Create Diagram / Export PNG | Conceptual class | Represents the drawing area containing the user's elements.
Element | Create Diagram / Collaboration | Conceptual class | Represents an object placed on the canvas, such as a rectangle, arrow, or text element.
element type | Create Diagram | Attribute of Element | Describes what kind of element was created.
position | Create Diagram | Attribute of Element | Describes the location of an element on the canvas.
status | Create Diagram | Attribute of Element | Describes the current state of an element.
shape tool | Create Diagram | Neither | A user-interface tool rather than a domain concept.
scene | Create Diagram / Collaboration | Conceptual class | Represents the collection of elements making up the drawing.
history entry | Create Diagram | Conceptual class | Represents a recorded change that can be used for undo history.
undo history | Create Diagram | Conceptual class | Represents the history of changes made to the drawing.
export settings | Export PNG | Conceptual class | Represents the user's selected configuration for an export.
scale | Export PNG | Attribute of ExportSettings | A value describing the size or resolution of the export.
background | Export PNG | Attribute of ExportSettings | Describes whether/how the background is included.
dark mode | Export PNG | Attribute of ExportSettings | Describes the selected appearance for the export.
PNG image | Export PNG | Conceptual class (ExportedImage) | Represents the image produced from the canvas.
image format | Export PNG | Attribute of ExportedImage | Describes the format of the exported image, such as PNG.
export dialog | Export PNG | Neither | Part of the user interface, not the problem domain.
preview | Export PNG | Neither | Temporary UI feedback rather than a persistent domain concept.
collaboration session | Live Collaboration | Conceptual class | Represents an active collaborative drawing session.
room ID | Live Collaboration | Attribute of CollaborationSession | Identifies a particular collaboration room.
encryption key | Live Collaboration | Attribute of CollaborationSession | Describes the key associated with securing a collaboration session.
session status | Live Collaboration | Attribute of CollaborationSession | Describes whether the collaboration session is active or inactive.
room URL | Live Collaboration | Conceptual class | Represents the shareable reference used to join a collaboration room.
collaborator | Live Collaboration | Conceptual class | Represents another participant in a live collaboration session.
Socket.IO connection | Live Collaboration | Neither | An implementation/networking mechanism rather than a domain concept.
collaboration dialog | Live Collaboration | Neither | User-interface functionality rather than a domain concept.

<h2><span>Updated Domain Model</span></h2><p><span>The domain model was updated so that the conceptual classes identified from the use cases are represented explicitly. The model focuses on concepts in the Excalidraw problem domain rather than implementation classes from the source code.</span></p><pre><code><span>classDiagram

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

    User "1" --&gt; "1" Canvas : works on
    Canvas "1" --&gt; "1" Scene : displays
    Scene "1" --&gt; "*" Element : contains

    Canvas "1" --&gt; "1" UndoHistory : has
    UndoHistory "1" --&gt; "*" HistoryEntry : contains
    HistoryEntry "*" --&gt; "1" Element : records change to

    Canvas "1" --&gt; "0..*" ExportedImage : exported as
    ExportSettings "1" --&gt; "0..*" ExportedImage : configures

    Canvas "1" --&gt; "0..1" CollaborationSession : shared through
    CollaborationSession "1" --&gt; "1" RoomURL : identified by
    CollaborationSession "1" --&gt; "*" Collaborator : includes</span></code></pre><h2><span>Changes From the Previous Domain Model</span></h2><p><span>I refined the previous domain model by using the three fully-dressed use cases to identify concepts that needed to be represented more clearly. I added concepts such as </span><code><span>HistoryEntry</span></code><span>, </span><code><span>ExportSettings</span></code><span>, </span><code><span>ExportedImage</span></code><span>, </span><code><span>CollaborationSession</span></code><span>, </span><code><span>RoomURL</span></code><span>, and </span><code><span>Collaborator</span></code><span> because they are important to the behaviors described in the use cases and operation contracts. I also left out implementation-specific concepts such as Socket.IO connections, dialogs, controllers, and managers because those describe how the software is implemented rather than the Excalidraw domain itself.</span></p></body></html><!--EndFragment-->
</body>
</html>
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