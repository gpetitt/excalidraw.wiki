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

| Domain Concept | Where It Lives in the Code | How Close Is the Match? |
|---|---|---|
| **DiagramElement** | `packages/excalidraw/element/types.ts` (`_ExcalidrawElementBase` interface and concrete union types) | **Very High**: Maps almost 1:1. Attributes like `x`, `y`, `strokeColor`, `backgroundColor`, `strokeStyle`, and `opacity` exist directly on the TypeScript interface. |
| **Board** | Split across `packages/excalidraw/types.ts` (`AppState`), `readonly ExcalidrawElement[]` arrays, and `packages/excalidraw/renderer/renderScene.ts` | **Moderate (Split)**: The single conceptual canvas is decomposed in code into immutable UI state (`AppState`), raw element arrays, and functional canvas rendering modules. |
| **Collaborator** | `packages/excalidraw/types.ts` (`AppState.collaborators: Map<SocketId, Collaborator>`) | **Poor (Buried/Stripped)**: Reduced to a passive pointer map for rendering remote cursor tags (`username`, `pointer`). User identity, permissions, and session hosting are stripped from the core canvas engine and pushed out to `excalidraw-app` socket wrappers. |
| **Session** | `excalidraw-app/data/glitch.ts` & `excalidraw-app/collab/Collab.tsx` | **Poor (Fragmented/Wrapper)**: Does not exist inside the core canvas engine (`packages/excalidraw`). The concept of a live encrypted room session is completely handled as an external wrapper layer in `excalidraw-app` via WebSocket listeners. |
| **LibraryStencil** | `packages/excalidraw/data/library.ts` (`LibraryItems` type & `LibraryData` interface) | **High**: Maps very closely to the codebase. Stencils are stored as arrays of elements (`LibraryItem`) that can be serialized, imported/exported as `.excalidrawlib` files, and instantiated onto the canvas. |

---

### Architectural Costs of the Gaps

#### 1. Cost of the `Collaborator` Gap
Because the core canvas engine treats a `Collaborator` as a passive cursor-rendering artifact rather than a first-class domain entity, logic such as multi-user element locks, permission rules (e.g., read-only viewers), and user action attribution cannot be enforced natively within `packages/excalidraw`. Instead, these rules must be manually wrapped around the engine in `excalidraw-app` or external WebSocket servers, creating architectural fragmentation and redundant state checks.

#### 2. Cost of the `Session` Gap
Because the core drawing engine has zero innate awareness of a live network `Session`, real-time state synchronization cannot happen automatically within element mutations. Every canvas action must emit events outward to a socket manager in `excalidraw-app`, which manually serializes, encrypts, and broadcasts state deltas. This decoupling makes the core npm package highly re-usable for offline apps, but forces any multi-user application embedding `@excalidraw/excalidraw` to re-implement its own session networking layer from scratch.