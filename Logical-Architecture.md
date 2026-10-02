# CSCI 360: Logical Architecture and Interaction Diagrams

**Student Name:** Grant Petitt  
**Date:** 10/2  
**Project:** Excalidraw

---

# Part 1: Identify the Architectural Style

Excalidraw uses a **hybrid architecture** rather than following one textbook architectural style. The project primarily combines a layered architecture with event-driven and client-server elements. At the application level, `excalidraw-app/App.tsx` coordinates the main user interface and imports the reusable editor from `@excalidraw/excalidraw`. The editor and its components are primarily contained in `packages/excalidraw`, while lower-level drawable element definitions and operations are separated into `packages/element`. Collaboration is handled separately in `excalidraw-app/collab`, where `Collab.tsx` manages collaboration state and coordinates operations while `Portal.tsx` handles Socket.IO communication. The dependency direction can be seen in the imports: `App.tsx` imports the editor and `Collab`, while `Collab.tsx` imports editor operations, element operations, persistence utilities, encryption functionality, and `Portal`. The collaboration subsystem also demonstrates an event-driven/client-server architecture because socket events are sent and received asynchronously. For example, `Portal` listens for events such as `init-room`, `new-user`, and `room-user-change`, while `_broadcastSocketData()` encrypts outgoing data before sending it through the socket. Therefore, I would classify Excalidraw as a **hybrid layered, event-driven, and client-server architecture**, with different parts of the system using different architectural styles.

---

# Part 2: Logical Architecture Diagram

The following diagram represents the logical architecture of the Excalidraw project. The arrows show the main dependency direction between the application layer, editor functionality, domain functionality, collaboration subsystem, and supporting data/network services.

```mermaid
flowchart TD

    subgraph UI["Application / UI Layer"]
        APP["excalidraw-app/App.tsx"]
    end

    subgraph EDITOR["Editor Layer"]
        EX["packages/excalidraw"]
        COMP["packages/excalidraw/components"]
        ACTIONS["packages/excalidraw/actions"]
    end

    subgraph DOMAIN["Domain / Element Layer"]
        ELEMENT["packages/element"]
        TYPES["packages/element/types"]
    end

    subgraph COLLAB["Collaboration Layer"]
        COL["excalidraw-app/collab/Collab.tsx"]
        PORTAL["excalidraw-app/collab/Portal.tsx"]
    end

    subgraph DATA["Data / Persistence Layer"]
        FM["excalidraw-app/data/FileManager.ts"]
        FIREBASE["excalidraw-app/data/firebase.ts"]
        LOCAL["excalidraw-app/data/LocalData.ts"]
        ENCRYPT["packages/excalidraw/data/encryption.ts"]
    end

    subgraph NETWORK["External Communication"]
        SOCKET["Socket.IO Server"]
    end

    APP --> EX
    APP --> COL

    EX --> COMP
    EX --> ACTIONS
    EX --> ELEMENT

    COL --> EX
    COL --> ELEMENT
    COL --> PORTAL
    COL --> FM
    COL --> FIREBASE
    COL --> LOCAL
    COL --> ENCRYPT

    PORTAL --> FM
    PORTAL --> ENCRYPT
    PORTAL --> SOCKET
```

The diagram shows that the application depends on the reusable editor and collaboration functionality. The collaboration subsystem then coordinates lower-level services such as file management, Firebase persistence, local data, encryption, and Socket.IO communication. The architecture is not perfectly layered because some collaboration classes communicate with several different areas of the application.

---

# Part 3: Two Interaction Diagrams

## Interaction Diagram 1: Synchronizing a Scene Change

This diagram expands the system event in which a user changes the drawing while collaboration is active. Instead of treating Excalidraw as one system box, this diagram shows how the collaboration objects work together internally.

When the drawing changes, the application's `onChange` callback calls `Collab.syncElements()`. `Collab` checks and broadcasts the changed elements through its `Portal`. `Portal.broadcastScene()` determines which elements actually need to be synchronized, queues any required file upload, and then sends the update through its encrypted socket communication method.

```mermaid
sequenceDiagram
    actor User
    participant Collab as :Collab
    participant Portal as :Portal
    participant FileManager as :FileManager

    User->>Collab: syncElements(elements)

    Collab->>Collab: broadcastElements(elements)
    Collab->>Collab: getSceneVersion(elements)

    alt Scene contains a newer version
        Collab->>Portal: broadcastScene(UPDATE, elements, false)

        Portal->>Portal: determine syncable elements
        Portal->>Portal: update broadcasted element versions

        Portal->>FileManager: saveFiles(...)
        FileManager-->>Portal: file save result

        Portal->>Portal: _broadcastSocketData(data)
        Portal->>Portal: encrypt outgoing scene data
        Portal-->>Collab: broadcast complete
    else Scene has no newer version
        Collab-->>Collab: no immediate broadcast
    end

    Collab->>Collab: queueSaveToFirebase()
    Collab-->>User: scene synchronization continues
```

This interaction demonstrates that `Collab` coordinates the synchronization operation while `Portal` is responsible for preparing and transmitting collaboration messages. `FileManager` is given responsibility for managing files associated with the synchronized elements.

---

## Interaction Diagram 2: Closing a Collaboration Session

The second interaction shows what happens when the collaboration connection is destroyed. This operation is useful because it demonstrates how collaboration objects clean up their responsibilities rather than simply terminating the application.

`Collab` initiates the cleanup and delegates socket cleanup to `Portal`. `Portal.close()` flushes pending file uploads, closes the socket, and resets its room and connection state. `Collab` then resets its file-management and collaboration state.

```mermaid
sequenceDiagram
    actor User
    participant Collab as :Collab
    participant Portal as :Portal
    participant FileManager as :FileManager

    User->>Collab: stopCollaboration()

    Collab->>Collab: saveCollabRoomToFirebase()

    alt Collaboration should be destroyed
        Collab->>Collab: destroySocketClient()
        Collab->>Portal: close()

        alt Socket exists
            Portal->>Portal: flush queued file uploads
            Portal->>Portal: close socket
            Portal->>Portal: clear roomId and roomKey
            Portal->>Portal: reset socket state
        else No socket exists
            Portal-->>Collab: return
        end

        Collab->>FileManager: reset()
        FileManager-->>Collab: reset complete

        Collab->>Collab: clear collaborators
        Collab->>Collab: reset collaboration state
    end

    Collab-->>User: collaboration stopped
```

This interaction demonstrates separation between collaboration coordination and communication cleanup. `Collab` controls the larger operation, while `Portal` handles the details of shutting down the network connection.

---

# Part 4: One Architectural Concern

## Concern: Tight Coupling Between `Portal` and `Collab`

One architectural concern is the amount of coupling between `Portal.tsx` and `Collab.tsx`. `Portal` stores a direct reference to the complete `Collab` object:

```typescript
class Portal {
  collab: TCollabClass;

  constructor(collab: TCollabClass) {
    this.collab = collab;
  }
}
```

`Portal` then reaches back through the `Collab` object to access other responsibilities. For example:

```typescript
await this.collab.fileManager.saveFiles({
    elements: this.collab.excalidrawAPI.getSceneElementsIncludingDeleted(),
    files: this.collab.excalidrawAPI.getFiles(),
});
```

This creates relatively high coupling because `Portal` is not dependent only on a small communication interface; it knows about `Collab`, its `FileManager`, and its Excalidraw API. As a result, changes to collaboration state, file management, or the editor API can potentially require changes to `Portal`. It also makes isolated testing of `Portal` harder because a test may need to provide a larger `Collab` object with several dependencies instead of a small interface containing only the operations that `Portal` actually needs.

---

# Part 5: GRASP in the Project

## GRASP Example 1 — Creator

**Pattern:** Creator  
**Class:** `Collab`  
**File:** `excalidraw-app/collab/Collab.tsx`

The `Collab` class demonstrates the **Creator** GRASP pattern because it creates and maintains the objects that are closely associated with the collaboration process. In particular, the `Collab` constructor creates its `Portal` and `FileManager`. This responsibility makes sense because `Collab` coordinates the overall collaboration session and continuously uses both objects.

### Code

```typescript
this.portal = new Portal(this);

this.fileManager = new FileManager({
    onFileStatusChange: FileStatusStore.updateStatuses.bind(FileStatusStore),
});
```

This is a good use of Creator because `Collab` owns and closely interacts with these objects throughout the lifetime of a collaboration session. Giving `Collab` responsibility for creating them keeps their creation near the object that manages them.

---

## GRASP Example 2 — Controller

**Pattern:** Controller  
**Class:** `Collab`  
**Method:** `syncElements()`  
**File:** `excalidraw-app/collab/Collab.tsx`

`Collab` also demonstrates the **Controller** GRASP pattern. The application does not directly perform all of the networking and persistence work when the scene changes. Instead, the application sends the collaboration request through the `Collab` API, and `Collab.syncElements()` coordinates the work required to synchronize the scene.

### Code

```typescript
syncElements = (elements) => {
    this.broadcastElements(elements);
    this.queueSaveToFirebase();
};
```

This is a good placement of responsibility because the application layer does not need to know every step required to synchronize collaborative data. `Collab` acts as the controller for collaboration-related system events and delegates lower-level communication work to `Portal`.

---

## GRASP Violation — Low Coupling

**Pattern:** Low Coupling  
**Class:** `Portal`  
**File:** `excalidraw-app/collab/Portal.tsx`

A possible GRASP violation occurs with **Low Coupling**. `Portal` contains a reference to the complete `Collab` class and accesses several pieces of state and behavior through that reference. For example:

```typescript
class Portal {
    collab: TCollabClass;

    constructor(collab: TCollabClass) {
        this.collab = collab;
    }
}
```

Elsewhere, `Portal` reaches through `Collab` to access additional objects:

```typescript
this.collab.fileManager.saveFiles(...);
this.collab.excalidrawAPI.updateScene(...);
```

This weakens Low Coupling because `Portal` knows more about the internal structure of `Collab` than is necessary for basic network communication. If the collaboration controller, file manager, or editor API changes, `Portal` may also have to change. A smaller interface between `Collab` and `Portal` could reduce this dependency and make the two classes easier to change and test independently.

---

# Conclusion

Excalidraw does not follow one perfectly separated textbook architecture. Instead, it uses a hybrid design consisting primarily of layered, event-driven, and client-server architectural ideas. The application and editor functionality are separated into packages, while the collaboration subsystem uses `Collab` to coordinate collaboration operations and `Portal` to handle communication.

The interaction diagrams show how these responsibilities work together during scene synchronization and collaboration shutdown. The GRASP analysis also shows both strengths and weaknesses in the design. `Collab` provides good examples of Creator and Controller because it creates collaboration-related objects and coordinates collaboration operations. However, the direct relationship between `Portal` and the complete `Collab` object creates higher coupling than necessary, making Low Coupling an area where the design could potentially be improved.