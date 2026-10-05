<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>SSDs and Operation Contracts</span></h1><p><strong><span>CSCI 360: Software Architecture, Security, and Testing</span></strong><br><strong><span>Student Name:</span></strong><span> Grant Petitt</span><br><strong><span>Date:</span></strong><span> 10/5/2026</span><br><strong><span>Project:</span></strong><span> Excalidraw</span></p><div><hr></div><h1><span>Part 1: Tighten the Domain Model</span></h1><p><span>I reviewed the nouns and noun phrases from the three fully-dressed use cases: </span><strong><span>Create System Architecture Diagram</span></strong><span>, </span><strong><span>Export Canvas to PNG Image</span></strong><span>, and </span><strong><span>Collaborate in Live Room Session</span></strong><span>. The table below classifies the important noun phrases as conceptual classes, attributes, or neither.</span></p>
Noun Phrase | Found In | Decision | Why
-- | -- | -- | --
User | All three use cases | Conceptual class | Represents the person interacting with Excalidraw.
Canvas | Create Diagram / Export PNG | Conceptual class | Represents the drawing area containing the user's elements.
Element | Create Diagram / Collaboration | Conceptual class | Represents an object placed on the canvas.
element type | Create Diagram | Attribute of Element | Describes what kind of element was created.
position | Create Diagram | Attribute of Element | Describes the location of an element.
status | Create Diagram | Attribute of Element | Describes the current state of an element.
shape tool | Create Diagram | Neither | A user-interface tool rather than a domain concept.
Scene | Create Diagram / Collaboration | Conceptual class | Represents the collection of elements making up a drawing.
History Entry | Create Diagram | Conceptual class | Represents a recorded change that can be undone.
Undo History | Create Diagram | Conceptual class | Represents the history of changes made to the drawing.
Export Settings | Export PNG | Conceptual class | Represents the selected configuration for an export.
scale | Export PNG | Attribute of Export Settings | Describes the scale of the exported image.
background | Export PNG | Attribute of Export Settings | Describes the background setting for the export.
dark mode | Export PNG | Attribute of Export Settings | Describes whether dark mode is used for the export.
PNG image | Export PNG | Conceptual class | Represents an image produced from the canvas.
image format | Export PNG | Attribute of Exported Image | Describes the format of the exported image.
export dialog | Export PNG | Neither | Part of the user interface rather than the domain.
preview | Export PNG | Neither | Temporary UI feedback rather than a domain concept.
Collaboration Session | Live Collaboration | Conceptual class | Represents an active collaborative drawing session.
room ID | Live Collaboration | Attribute of Collaboration Session | Identifies a particular collaboration room.
encryption key | Live Collaboration | Attribute of Collaboration Session | Represents the key associated with securing the session.
session status | Live Collaboration | Attribute of Collaboration Session | Describes whether the session is active or inactive.
Room URL | Live Collaboration | Conceptual class | Represents the shareable reference for a collaboration room.
Collaborator | Live Collaboration | Conceptual class | Represents a participant in the collaboration session.
Socket.IO connection | Live Collaboration | Neither | A networking implementation detail rather than a domain concept.
collaboration dialog | Live Collaboration | Neither | Part of the user interface rather than the domain.

<h2><span>Updated Domain Model</span></h2><p><span>The updated domain model includes the conceptual classes identified from the three use cases.</span></p><pre><sider-code-explain></sider-code-explain><code><span>classDiagram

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
    CollaborationSession "1" --&gt; "*" Collaborator : includes</span></code></pre><h2><span>Changes From Previous Domain Model</span></h2><p><span>I refined the previous domain model using the three fully-dressed use cases. I added concepts such as </span><code><span>HistoryEntry</span></code><span>, </span><code><span>ExportSettings</span></code><span>, </span><code><span>ExportedImage</span></code><span>, </span><code><span>CollaborationSession</span></code><span>, </span><code><span>RoomURL</span></code><span>, and </span><code><span>Collaborator</span></code><span> because they are important to the behaviors described in the use cases and operation contracts. I left out implementation-specific concepts such as Socket.IO connections, dialogs, controllers, and managers because those describe the software implementation rather than the Excalidraw domain.</span></p><div><hr></div><h1><span>Part 2: System Sequence Diagrams</span></h1><h2><span>SSD 1: Create System Architecture Diagram</span></h2><p><span>This SSD represents the main success scenario for creating elements on the Excalidraw canvas. The user selects a tool, creates and adjusts an element, completes it, and saves the scene.</span></p><pre><code><span>sequenceDiagram
    actor User
    participant S as :ExcalidrawSystem

    User-&gt;&gt;S: selectTool(toolType)
    S--&gt;&gt;User: activeTool

    loop for each element
        User-&gt;&gt;S: beginElement(toolType, startX, startY)
        User-&gt;&gt;S: updateElement(currentX, currentY)
        S--&gt;&gt;User: updatedElementPreview
        User-&gt;&gt;S: finishElement(endX, endY)
        S--&gt;&gt;User: completedElement
    end

    User-&gt;&gt;S: saveScene()
    S--&gt;&gt;User: sceneSaved</span></code></pre><div><hr></div><h2><span>SSD 2: Export Canvas to PNG Image</span></h2><p><span>This SSD represents the main success scenario for exporting an Excalidraw canvas. The user begins the export process, selects the desired export settings, and exports the finished canvas as a PNG file.</span></p><pre><code><span>sequenceDiagram
    actor User
    participant S as :ExcalidrawSystem

    User-&gt;&gt;S: startExport()
    S--&gt;&gt;User: exportPreview

    User-&gt;&gt;S: setExportOptions(background, scale, darkMode)
    S--&gt;&gt;User: updatedPreview

    User-&gt;&gt;S: exportPNG()
    S--&gt;&gt;User: pngFile</span></code></pre><div><hr></div><h2><span>SSD 3: Collaborate in Live Room Session</span></h2><p><span>This SSD represents the main success scenario for starting and using a live collaboration session. The user starts a collaboration session, receives a room URL, and then makes changes that are synchronized through the session.</span></p><pre><code><span>sequenceDiagram
    actor User
    participant S as :ExcalidrawSystem

    User-&gt;&gt;S: openCollaboration()
    S--&gt;&gt;User: collaborationOptions

    User-&gt;&gt;S: startSession()
    S--&gt;&gt;User: roomURL

    User-&gt;&gt;S: editElement(elementId, changes)
    S--&gt;&gt;User: synchronizedScene</span></code></pre><div><hr></div><h1><span>Part 3: Operation Contracts</span></h1><h2><span>Contract 1: Finish Element</span></h2><p><strong><span>Operation:</span></strong><br><code><span>finishElement(endX, endY)</span></code></p><p><strong><span>Cross-references:</span></strong><br><span>Use Case: Create System Architecture Diagram</span></p><p><strong><span>Preconditions:</span></strong></p><ul><li><p><span>A </span><code><span>Canvas</span></code><span> exists and is active.</span></p></li><li><p><span>An </span><code><span>Element</span></code><span> is currently being created.</span></p></li><li><p><span>The </span><code><span>Element</span></code><span> has a starting position and selected element type.</span></p></li></ul><p><strong><span>Postconditions:</span></strong></p><ul><li><p><code><span>Element.endX</span></code><span> was set to </span><code><span>endX</span></code><span>.</span></p></li><li><p><code><span>Element.endY</span></code><span> was set to </span><code><span>endY</span></code><span>.</span></p></li><li><p><code><span>Element.status</span></code><span> was set to </span><code><span>completed</span></code><span>.</span></p></li><li><p><span>The </span><code><span>Element</span></code><span> was associated with the </span><code><span>Canvas</span></code><span>.</span></p></li><li><p><span>A </span><code><span>HistoryEntry</span></code><span> instance was created.</span></p></li><li><p><span>The </span><code><span>HistoryEntry</span></code><span> was associated with the completed </span><code><span>Element</span></code><span>.</span></p></li></ul><div><hr></div><h2><span>Contract 2: Export PNG</span></h2><p><strong><span>Operation:</span></strong><br><code><span>exportPNG()</span></code></p><p><strong><span>Cross-references:</span></strong><br><span>Use Case: Export Canvas to PNG Image</span></p><p><strong><span>Preconditions:</span></strong></p><ul><li><p><span>A </span><code><span>Canvas</span></code><span> exists.</span></p></li><li><p><span>The </span><code><span>Canvas</span></code><span> contains at least one </span><code><span>Element</span></code><span>.</span></p></li><li><p><code><span>ExportSettings</span></code><span> have been selected.</span></p></li></ul><p><strong><span>Postconditions:</span></strong></p><ul><li><p><span>An </span><code><span>ExportedImage</span></code><span> instance was created.</span></p></li><li><p><code><span>ExportedImage.format</span></code><span> was set to </span><code><span>PNG</span></code><span>.</span></p></li><li><p><code><span>ExportedImage.scale</span></code><span> was set to </span><code><span>ExportSettings.scale</span></code><span>.</span></p></li><li><p><code><span>ExportedImage.background</span></code><span> was set to </span><code><span>ExportSettings.background</span></code><span>.</span></p></li><li><p><span>The </span><code><span>ExportedImage</span></code><span> was associated with the </span><code><span>Canvas</span></code><span>.</span></p></li></ul><div><hr></div><h2><span>Contract 3: Start Collaboration Session</span></h2><p><strong><span>Operation:</span></strong><br><code><span>startSession()</span></code></p><p><strong><span>Cross-references:</span></strong><br><span>Use Case: Collaborate in Live Room Session</span></p><p><strong><span>Preconditions:</span></strong></p><ul><li><p><span>A </span><code><span>Canvas</span></code><span> exists and is active.</span></p></li><li><p><span>The user has an active internet connection.</span></p></li><li><p><span>No </span><code><span>CollaborationSession</span></code><span> is currently active.</span></p></li></ul><p><strong><span>Postconditions:</span></strong></p><ul><li><p><span>A </span><code><span>CollaborationSession</span></code><span> instance was created.</span></p></li><li><p><code><span>CollaborationSession.roomId</span></code><span> was set to a unique room identifier.</span></p></li><li><p><code><span>CollaborationSession.encryptionKey</span></code><span> was set to a newly generated encryption key.</span></p></li><li><p><code><span>CollaborationSession.status</span></code><span> was set to </span><code><span>active</span></code><span>.</span></p></li><li><p><span>The </span><code><span>CollaborationSession</span></code><span> was associated with the </span><code><span>Canvas</span></code><span>.</span></p></li><li><p><span>A </span><code><span>RoomURL</span></code><span> instance was created.</span></p></li><li><p><span>The </span><code><span>RoomURL</span></code><span> was associated with the </span><code><span>CollaborationSession</span></code><span>.</span></p></li></ul></body></html><!--EndFragment-->
</body>
</html>