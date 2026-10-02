# CSCI 360: Logical Architecture and Interaction Diagrams

**Student Name:** Grant Petitt  
**Date:** 10/2  
**Project:** Excalidraw

---

# Part 1: Identify the Architectural Style

Excalidraw uses a **hybrid architecture** rather than following one textbook architectural style. The project primarily combines a layered architecture with event-driven and client-server elements. At the application level, `excalidraw-app/App.tsx` coordinates the main user interface and imports the reusable editor from `@excalidraw/excalidraw`. The editor and its components are primarily contained in `packages/excalidraw`, while lower-level drawable element definitions and operations are separated into `packages/element`. Collaboration is handled separately in `excalidraw-app/collab`, where `Collab.tsx` manages collaboration state and coordinates operations while `Portal.tsx` handles Socket.IO communication. The dependency direction can be seen in the imports: `App.tsx` imports the editor and `Collab`, while `Collab.tsx` imports editor operations, element operations, persistence utilities, encryption functionality, and `Portal`. The collaboration subsystem also demonstrates an event-driven/client-server architecture because socket events are sent and received asynchronously. For example, `Portal` listens for events such as `init-room`, `new-user`, and `room-user-change`, while `_broadcastSocketData()` encrypts outgoing data before sending it through the socket. Therefore, I would classify Excalidraw as a **hybrid layered, event-driven, and client-server architecture**, with different parts of the system using different architectural styles.

---

# Part 2: Logical Architecture Diagram

The following diagram represents the logical architecture of the Excalidraw project. The arrows show the main dependency direction between the application layer, editor functionality, domain functionality, collaboration subsystem, and supporting data/network