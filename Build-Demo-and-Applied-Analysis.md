```mermaid
classDiagram
    class Board {
        title
        theme
        gridType
        exportFormat
    }

    class DiagramElement {
        strokeStyle
        strokeColor
        fillColor
        opacity
        positionCoordinates
    }

    class Collaborator {
        displayName
        avatarColor
        cursorPosition
        permissionLevel
    }

    class Session {
        sessionKey
        isEncrypted
        startTime
        activeUserCount
    }

    class LibraryStencil {
        stencilName
        category
        authorName
    }

    Collaborator "1" -- "1" Session : hosts
    Collaborator "1..*" -- "1" Board : participatesIn
    Session "1" -- "1" Board : synchronizes
    Board "1" -- "0..*" DiagramElement : contains
    Board "1" -- "0..*" LibraryStencil : utilizes
    LibraryStencil "1" -- "0..*" DiagramElement : generates
```

### Mapping Domain Model Concepts to the Codebase

| Domain concept | Where it lives in the code | How close is the match? |
|---|---|---|
| **DiagramElement** | `packages/excalidraw/element/types.ts` (`_ExcalidrawElementBase` interface and concrete element type unions) | **Very High**: Maps almost 1:1. Attributes like `x`, `y`, `strokeColor`, `backgroundColor`, `strokeStyle`, and `opacity` exist directly on the TypeScript interface. |
| **Board** | Split across `packages/excalidraw/types.ts` (`AppState`), `readonly ExcalidrawElement[]` arrays, and `packages/excalidraw/renderer/renderScene.ts` | **Moderate (Split)**: The single conceptual canvas is decomposed in code into immutable state (`AppState`), raw element arrays, and functional canvas rendering modules. |
| **Collaborator** | `packages/excalidraw/types.ts` (`AppState.collaborators: Map<SocketId, Collaborator>`) | **Poor (Buried/Stripped)**: Reduced to a passive pointer map for rendering remote cursor tags (`username`, `pointer`). User identity, permissions, and session hosting are stripped from the core canvas engine and pushed out to `excalidraw-app` socket wrappers. |

#### Architectural Cost of the Poor Match (`Collaborator`)
Because the core canvas engine treats a `Collaborator` as a passive cursor-rendering artifact rather than a first-class domain entity, logic such as multi-user element locks, permission rules (e.g., read-only viewers), and user action attribution cannot be enforced natively within `packages/excalidraw`. Instead, these rules must be manually wrapped around the engine in `excalidraw-app` or external WebSocket servers, creating architectural fragmentation and redundant state checks.