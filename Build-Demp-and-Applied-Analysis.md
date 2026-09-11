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