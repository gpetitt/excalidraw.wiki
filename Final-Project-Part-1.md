
# Final Project: Code Complete

**CSCI 360: Software Architecture, Security, and Testing**  
**Semester:** Fall 2026  
**Student:** Grant Petitt  
**Project:** Excalidraw Version History and Rollback  
**Repository:** https://github.com/gpetitt/excalidraw  
**Branch:** feat/diagram-version-history

---

## 1. Project Overview

For my final project, I implemented a Version History and Rollback feature for Excalidraw.

The purpose of this feature is to allow users to save different versions of their drawings, compare changes between versions, and restore earlier work without permanently losing newer versions.

Excalidraw already has undo and redo functionality, but version history serves a different purpose. Undo and redo help users reverse recent actions, while saved versions allow users to return to important points in a drawing's development even after restarting the application.

The feature introduces three main capabilities:

1. **Version Management:** Save, rename, delete, and retrieve previous versions of a drawing.
2. **Version Comparison:** Visually compare two snapshots and identify changes between them.
3. **Version Restoration:** Restore an earlier snapshot while preserving existing history.

The feature is integrated directly into the Excalidraw web application and can be accessed through Main Menu > Version History.

---

## 2. Feature Scope

The final project satisfies the five required scope conditions.

| Requirement | How the Project Satisfies It |
|---|---|
| Modify existing files | Changes existing editor, application, collaboration, storage, menu, and dialog components. |
| Make a real architectural decision | Evaluates full snapshots against incremental changes and independent history against existing undo history. |
| Extend public functionality | Introduces a user-facing version history interface and an optional successful file-import callback in the public editor API. |
| Test at two levels | Includes repository and comparison unit tests along with real editor workflow tests. |
| Substantial enough for review | Introduces persistence, comparison algorithms, UI components, restoration logic, security controls, and editor integration. |

### Feature Origin

I selected this feature because I wanted to introduce a version control concept into Excalidraw.

The motivation was to give users more control over their drawings and allow them to recover previous work without depending entirely on undo and redo.

This was a student-selected feature rather than a contribution associated with a specific upstream issue.

---

## 3. Feature Requirements and Acceptance Criteria

All listed functional acceptance criteria were verified following implementation.

| ID | Acceptance Criterion | Status |
|---|---|---|
| AC1 | Users can create snapshots of their drawings. | PASS |
| AC2 | Snapshots persist after refreshing the browser. | PASS |
| AC3 | Users can browse previously saved versions. | PASS |
| AC4 | Users can name and rename versions. | PASS |
| AC5 | Users can delete selected versions. | PASS |
| AC6 | Users can preview historical versions without modifying the active drawing. | PASS |
| AC7 | Users can compare two saved versions. | PASS |
| AC8 | Added, removed, moved, and modified elements are detected. | PASS |
| AC9 | Visual differences are displayed correctly. | PASS |
| AC10 | Users can restore previous versions. | PASS |
| AC11 | Restoration preserves existing historical versions. | PASS |
| AC12 | The outgoing drawing is saved before restoration. | PASS |
| AC13 | Undo and redo work after restoration. | PASS |
| AC14 | Different imported drawings maintain separate histories. | PASS |
| AC15 | Failed storage transactions leave the active drawing unchanged. | PASS |
| AC16 | Unit tests and system-level tests pass. | PASS |
| AC17 | The full existing automated test suite passes. | PASS |

**Acceptance Criteria Results: 17/17 Verified**

### Deliberate Exclusions

The feature does not attempt to recreate a complete distributed version control system.

The following functionality was deliberately excluded:

- Git-style branching and merging.
- Automatic snapshot creation.
- Automatic snapshot retention policies.
- Cloud synchronization.
- Shared collaboration history.
- Version history export.
- Browsing archived timelines from previously replaced drawings.

These exclusions keep the project focused on reliable local version management.

---

## 4. Design and Architecture

The feature separates version management into several responsibilities.

### Snapshot Management

The snapshot management component captures historical drawing states and prepares them for storage or restoration.

A snapshot contains information such as:

- Schema version.
- Unique snapshot identifier.
- Diagram identifier.
- Creation timestamp.
- Optional version name.
- Change summary.
- Active drawing elements.
- Drawing name and background.
- Referenced image data.

Deleted elements are represented by their absence from a snapshot.

Snapshots are independent of later drawing changes.

**Implementation file:**

`excalidraw-app/data/versionSnapshots.ts`

### Version History Repository

The version history repository manages saved snapshots.

Its responsibilities include:

- Retrieving historical versions.
- Adding new versions.
- Renaming versions.
- Deleting versions.
- Coordinating restoration.
- Preventing duplicate identifiers.
- Handling storage failures.
- Preserving unsupported future-schema records.

The `VersionHistory` class provides operations including:

- `list()`
- `get()`
- `append()`
- `restore()`
- `rename()`
- `remove()`

**Implementation file:**

`excalidraw-app/data/versionHistory.ts`

### Persistence

The feature uses IndexedDB through Excalidraw's existing `idb-keyval` dependency.

The database is named `excalidraw-version-history` and uses a store named `diagrams`.

Each drawing timeline has its own identifier.

Storage updates use transactions so that multiple browser tabs do not simply overwrite one another's history changes.

The history database is opened only when needed.

This approach provides persistent local storage without introducing a new backend or external service.

### Comparison Engine

The comparison engine identifies differences between two saved drawing states.

Elements are matched using their existing stable identifiers.

| Change Type | Description |
|---|---|
| Added | An element exists only in the newer version. |
| Removed | An element exists only in the older version. |
| Moved | An element's position changed. |
| Resized | An element's dimensions changed. |
| Text | The textual content changed. |
| Style | Visual properties changed. |
| Relationships | Connections, bindings, or grouping changed. |
| Stacking | Relative element order changed. |
| Other | Other meaningful element properties changed. |

An element can belong to multiple change categories.

The comparison engine also considers relevant scene settings.

**Implementation file:**

`excalidraw-app/data/versionComparison.ts`

### User Interface

The Version History interface is accessible through the application's main menu.

The interface allows users to:

- Save new versions.
- Browse saved versions.
- Rename versions.
- Delete versions with confirmation.
- Preview historical drawings.
- Select two versions for comparison.
- Inspect individual changes.
- Restore historical versions.

The interface uses existing Excalidraw dialog and rendering capabilities.

**Implementation files:**

- `excalidraw-app/components/VersionHistoryDialog.tsx`
- `excalidraw-app/components/VersionHistoryDialog.scss`
- `excalidraw-app/components/VersionPreview.tsx`

### Visual Comparison

The comparison interface displays two drawings side by side using a shared rendering scale.

This allows users to identify differences without modifying the active drawing.

| Visual Indicator | Meaning |
|---|---|
| Green outline | Added element |
| Red outline | Removed element |
| Amber outline | Modified element |
| Dashed blue outline | Moved element |

The previews retain the original drawing styles.

A change selector allows users to inspect the categories associated with individual elements.

Side-by-side comparison also ensures that removed elements remain visible in the older drawing.

---

## 5. Logical Architecture

The Version History feature extends the existing presentation, application, and persistence responsibilities of Excalidraw.

```mermaid
flowchart TD
    User["User"]
    Menu["Application Main Menu"]
    Dialog["Version History Dialog"]
    Preview["Version Preview"]
    Comparison["Comparison Engine"]
    History["VersionHistory Repository"]
    Snapshots["Snapshot Management"]
    Database["IndexedDB"]
    Editor["Excalidraw Editor API"]
    Autosave["Existing Autosave"]

    User --> Menu
    Menu --> Dialog
    Dialog --> Preview
    Dialog --> Comparison
    Dialog --> History
    History --> Snapshots
    History --> Database
    Snapshots --> Editor
    Editor --> Autosave
```

### Presentation Layer

The presentation layer contains the main menu, Version History dialog, and historical drawing previews.

It handles user interactions and displays the results of version operations.

### Application Layer

The application layer coordinates version creation, retrieval, comparison, and restoration.

The snapshot management and history components interact with existing editor APIs.

### Persistence Layer

The persistence layer stores historical versions using IndexedDB.

It is separated from the comparison and rendering logic.

### Existing Editor Integration

The feature uses Excalidraw's existing scene update, restoration, rendering, and autosave mechanisms.

This avoids introducing a second independent drawing engine.

### Architecture Documentation

[View DESIGN.md](https://github.com/gpetitt/excalidraw/blob/feat/diagram-version-history/docs/DESIGN.md)

---

## 6. Architectural Alternatives and Decisions

### Decision 1: Full Snapshots vs. Incremental Changes

#### Approach A: Full Snapshots

Store an independent copy of the drawing at each saved version.

Advantages:

- Straightforward restoration.
- Independent historical versions.
- Simpler deletion of individual versions.
- Easier testing.
- Reduced reconstruction complexity.

Disadvantages:

- Increased storage requirements.
- Potential duplication of image data.

#### Approach B: Incremental Changes

Store only the differences between versions.

Advantages:

- Potentially lower storage usage.
- Less duplication for small drawing changes.

Disadvantages:

- More complicated reconstruction.
- Dependencies between historical versions.
- Additional migration and compaction logic.
- More complicated version deletion.

**Selected Approach:** Full snapshots.

Incremental changes were rejected because they introduce additional dependencies and reconstruction complexity.

Full snapshots allow each version to remain independently recoverable.

The tradeoff is increased storage usage, particularly for drawings containing large images.

---

### Decision 2: Existing Undo History vs. Independent Version History

#### Approach A: Reuse Existing Undo History

Use the existing undo and redo system as the foundation for persistent versions.

Advantages:

- Potential reuse of existing functionality.
- Less initial infrastructure.

Disadvantages:

- Existing history is designed around editing operations.
- Undo history includes temporary changes and selection information.
- Named persistent versions have different requirements.

#### Approach B: Independent Version History

Maintain a separate repository for durable drawing checkpoints.

Advantages:

- Independent version management.
- Persistent named versions.
- Clear separation of responsibilities.
- Reduced interference with normal editing history.

Disadvantages:

- Additional persistence and management logic.

**Selected Approach:** Independent version history.

The existing undo history was rejected as the primary storage mechanism because its purpose is different from long-term checkpoint management.

The implementation still uses the existing undo and redo system when applying a restoration.

---

### Decision 3: IndexedDB vs. LocalStorage

#### Approach A: LocalStorage

Store serialized snapshots using the browser's LocalStorage API.

Advantages:

- Simple implementation.
- Familiar browser API.

Disadvantages:

- Relatively limited storage capacity.
- Synchronous operations.
- Poor fit for large image-heavy drawings.

#### Approach B: IndexedDB

Store snapshots using an asynchronous browser database.

Advantages:

- Better suited to larger structured data.
- Supports transactional updates.
- Reuses the existing idb-keyval dependency.
- Does not require a backend.

Disadvantages:

- More complicated storage operations.
- Still subject to browser storage limits.

**Selected Approach:** IndexedDB.

LocalStorage was rejected because full snapshots can contain substantial amounts of drawing and image data.

IndexedDB is more appropriate for this type of persistence.

---

### Decision 4: Destructive vs. Non-Destructive Restoration

#### Approach A: Destructive Restoration

Restore an earlier version and remove the newer history.

Advantages:

- Simpler history management.

Disadvantages:

- Users could permanently lose newer work.
- Incorrect restoration decisions could cause data loss.

#### Approach B: Non-Destructive Restoration

Restore an earlier version while preserving the existing history.

Advantages:

- Later versions remain recoverable.
- The outgoing drawing is preserved.
- Users can reverse an incorrect restoration decision.

Disadvantages:

- Additional snapshots consume more storage.
- Restoration requires coordinated storage operations.

**Selected Approach:** Non-destructive restoration.

Destructive restoration was rejected because the purpose of the feature is to protect user work.

---

### Decision 5: Overlay vs. Side-by-Side Comparison

#### Approach A: Overlay Comparison

Render historical drawings on top of one another.

Advantages:

- Direct comparison of element positions.
- Compact presentation.

Disadvantages:

- Overlapping elements may obscure differences.
- Removed elements may be difficult to distinguish.
- Complex diagrams can become visually confusing.

#### Approach B: Side-by-Side Comparison

Display each version separately using the same scale.

Advantages:

- Both drawing states remain visible.
- Removed elements can be inspected.
- Existing canvas rendering can be reused.

Disadvantages:

- Requires more screen space.

**Selected Approach:** Side-by-side comparison.

The selected design makes differences easier to inspect without applying historical drawing states to the active editor.

---

### Decision 6: Manual vs. Automatic Snapshots

Manual snapshots allow users to decide which points in a drawing's development are important.

Automatic snapshots could provide additional recovery opportunities, but would also increase storage usage and introduce timing and retention complexity.

**Selected Approach:** Manual snapshot creation.

Automatic checkpoints were deliberately excluded from the initial implementation.

---

## 7. Restoration Workflow

Restoration is one of the most important operations because it changes the active drawing.

The implementation uses a non-destructive restoration process.

1. The user selects a historical version.
2. The user confirms the restoration.
3. The system prepares and validates the historical scene.
4. The current drawing is captured.
5. A backup version named Before restore is created.
6. A new version representing the restored scene is created.
7. Both entries are written in a single storage transaction.
8. The active drawing is checked for unexpected changes.
9. The historical scene is applied through the existing editor API.
10. The existing autosave mechanism persists the restored drawing.

```mermaid
sequenceDiagram
    actor User
    participant Dialog as History Dialog
    participant History as VersionHistory
    participant Storage as IndexedDB
    participant Editor as Excalidraw Editor

    User->>Dialog: Select version and confirm restore
    Dialog->>History: restore()
    History->>Editor: Capture current scene
    Editor-->>History: Current drawing
    History->>History: Prepare backup and restored snapshots
    History->>Storage: Save both snapshots

    alt Storage succeeds
        Storage-->>History: Transaction complete
        History->>Editor: Verify active drawing
        History->>Editor: Apply restored scene
        Editor-->>History: Scene updated
        History-->>Dialog: Restoration complete
        Dialog-->>User: Show updated history
    else Storage fails
        Storage-->>History: Storage error
        History-->>Dialog: Report error
        Dialog-->>User: Original drawing remains unchanged
    end
```

If the storage operation fails, the active drawing is not replaced.

If the editor fails after the historical records are saved, the outgoing backup remains available for recovery.

### Example

Before restoration:

- Version 1: Initial drawing.
- Version 2: Modified drawing.

After restoring Version 1:

- Version 1: Initial drawing.
- Version 2: Modified drawing.
- Before restore: Backup of the outgoing drawing.
- Restored version: New checkpoint representing the restored state.

The original versions remain accessible.

---

## 8. GRASP Principles and Design Patterns

### High Cohesion

The feature separates comparison, persistence, snapshot preparation, and presentation.

The comparison engine focuses on identifying differences rather than managing the interface or database.

This gives each component a more focused responsibility.

### Low Coupling

The comparison engine operates independently of the editor's undo system.

The history repository communicates with storage through a defined interface.

This reduces dependencies between the user interface, comparison logic, and persistence implementation.

### Information Expert

The snapshot management component handles scene capture and validation because it has the information needed to perform those operations.

The comparison engine handles change classification because it receives both drawing states.

### Controller

The Version History dialog acts as a controller for user requests.

It coordinates operations such as saving, comparing, deleting, and restoring versions without requiring the main editor to manage the entire workflow.

### Protected Variations

The `HistoryStorage` interface separates storage operations from the `VersionHistory` class.

The repository depends on defined read and update operations rather than requiring every component to interact directly with IndexedDB.

This reduces the impact of future storage changes.

### Pure Fabrication

The comparison engine is a dedicated technical component.

Diagram elements do not need to be responsible for comparing themselves against entire historical drawings.

Creating a separate comparison component improves organization and testability.

### Design Patterns

| Pattern | Application |
|---|---|
| Repository | VersionHistory manages access to historical snapshots. |
| Adapter | HistoryStorage provides a defined interface to the persistence mechanism. |
| Memento | Saved snapshots represent historical drawing states that can be restored. |

The implementation follows Excalidraw's existing TypeScript and React architecture rather than introducing unnecessary class hierarchies.

---

## 9. Security Analysis

Version History introduces additional stored data and operations that affect the active drawing.

### Assets

Important assets include:

- Current drawing contents.
- Historical drawing snapshots.
- Embedded image data.
- Diagram identifiers.
- Snapshot metadata.
- Integrity of the active drawing.

### Entry Points

The feature introduces several operations that interact with stored data:

- Creating snapshots.
- Retrieving saved versions.
- Comparing historical scenes.
- Restoring historical scenes.
- Renaming versions.
- Deleting versions.

### Trust Boundaries

Stored snapshot data must be validated before being used to restore an active drawing.

Historical data could be malformed, corrupted, or incompatible with the current application.

```mermaid
flowchart TD
    User["User"]
    Dialog["Version History Dialog"]

    subgraph Application["Application Boundary"]
        History["Version History Repository"]
        Validation["Snapshot Validation"]
        Repair["Existing Scene Repair"]
        Editor["Active Drawing"]
    end

    subgraph Browser["Browser Storage Boundary"]
        Database["IndexedDB Snapshots"]
    end

    User --> Dialog
    Dialog --> History
    History --> Database
    Database --> Validation
    Validation --> Repair
    Repair --> Editor
```

### STRIDE Analysis

| Threat | Potential Risk | Countermeasure |
|---|---|---|
| Spoofing | A snapshot is associated with the wrong drawing. | Separate drawing identifiers and validation of snapshot ownership. |
| Tampering | Stored snapshot records are corrupted or modified. | Validate schemas, identifiers, element structures, and relevant scene data. |
| Repudiation | Users cannot determine when a restoration occurred. | Maintain timestamps and restoration descriptions. |
| Information Disclosure | Historical versions expose previously removed drawing content. | Keep history within the local browser and exclude it from cloud synchronization and exports. |
| Denial of Service | Large snapshots exhaust available storage. | Handle failed storage operations and allow users to delete individual versions. |
| Elevation of Privilege | Historical embedded content becomes active during restoration. | Disable generated iframe content and remove external embed sources during restoration. |

Timestamps provide useful history information but are not a tamper-proof audit log.

### Embedded Content Security

Historical previews are rendered using canvas rather than inserting saved HTML into the page.

Historical preview links are not interactive.

During restoration, generated iframe content is disabled and external embed sources are removed.

Ordinary drawing links continue to use Excalidraw's existing link handling.

### Image Data Integrity

Historical snapshots preserve referenced image data.

If a historical image identifier conflicts with a different image in the active drawing, restoration assigns a new identifier to the historical image.

This prevents the historical image from overwriting image data required by the current drawing or undo history.

### Storage Failure Protection

The outgoing drawing and restored checkpoint are saved together before the active drawing is replaced.

A failed storage transaction leaves the active drawing unchanged.

This reduces the risk of losing work when the browser cannot save additional history.

### Remaining Security Limitations

Historical versions remain in local browser storage.

They are not protected by a separate version history authentication system.

A user who deletes an element from the current drawing should understand that the element may still exist in a historical snapshot.

Archived timelines may also remain in browser storage after another drawing replaces the current drawing.

---

## 10. Backward Compatibility

The feature is additive and preserves the existing Excalidraw file format.

Users who do not use Version History can continue using the normal drawing workflow.

### Compatibility Decisions

- Existing drawing files do not require version history metadata.
- The public file-import callback is optional.
- Existing editor consumers do not need to implement the new callback.
- Normal scene autosave remains responsible for saving the active drawing.
- Existing undo and redo mechanisms are reused for restoration.
- Version history is excluded from scene exports.
- Version history is excluded from collaboration and cloud synchronization.
- Unsupported future snapshot schemas are preserved during repository mutations.

### Drawing Identity

The web application maintains a local drawing timeline identifier.

Opening another file, dropping a new scene, or accepting a replacement drawing creates a separate timeline.

Retaining a collaborative drawing after a collaboration session also creates a separate local timeline.

Clearing the canvas is treated as an edit within the current drawing rather than creating a new timeline.

This prevents unrelated drawings from sharing historical versions.

### Compatibility Verification

| Functionality | Status |
|---|---|
| Existing drawing creation | PASS |
| Existing element editing | PASS |
| Undo and redo | PASS |
| Scene restoration | PASS |
| Existing autosave | PASS |
| File import | PASS |
| Separate drawing histories | PASS |
| Full existing test suite | PASS |

---

## 11. Changes to Existing Code

The feature required modifications to existing application and editor components.

### Existing Files Modified

#### Application and Collaboration

| File | Purpose |
|---|---|
| `excalidraw-app/App.tsx` | Integrates Version History with application state and drawing identity. |
| `excalidraw-app/collab/Collab.tsx` | Handles timeline boundaries when retaining collaborative drawings. |
| `excalidraw-app/components/AppMainMenu.tsx` | Adds the Version History entry point. |

#### Persistence

| File | Purpose |
|---|---|
| `excalidraw-app/data/LocalData.ts` | Integrates drawing identity with existing local persistence. |
| `excalidraw-app/data/localStorage.ts` | Supports the local drawing timeline identifier. |

#### Editor Integration

| File | Purpose |
|---|---|
| `packages/excalidraw/actions/actionExport.tsx` | Supports integration with successful file loading. |
| `packages/excalidraw/actions/types.ts` | Extends relevant editor action definitions. |
| `packages/excalidraw/components/App.tsx` | Supports editor-level integration and scene transitions. |
| `packages/excalidraw/components/Dialog.tsx` | Supports dialog behavior required by the history interface. |
| `packages/excalidraw/history.ts` | Supports history behavior at drawing replacement boundaries. |
| `packages/excalidraw/index.tsx` | Integrates the optional editor callback. |
| `packages/excalidraw/types.ts` | Extends public editor type definitions. |

### New Files Created

#### Feature Logic

| File | Responsibility |
|---|---|
| `excalidraw-app/data/versionSnapshots.ts` | Snapshot capture, validation, and restoration preparation. |
| `excalidraw-app/data/versionHistory.ts` | Persistent version management and restoration coordination. |
| `excalidraw-app/data/versionComparison.ts` | Classification of differences between saved scenes. |

#### User Interface

| File | Responsibility |
|---|---|
| `excalidraw-app/components/VersionHistoryDialog.tsx` | Version management and comparison interface. |
| `excalidraw-app/components/VersionHistoryDialog.scss` | Styling for the history interface. |
| `excalidraw-app/components/VersionPreview.tsx` | Historical drawing previews and visual differences. |

#### Testing

| File | Responsibility |
|---|---|
| `excalidraw-app/tests/versionHistory.test.ts` | Repository, snapshot, and comparison tests. |
| `excalidraw-app/tests/versionHistory.system.test.tsx` | Real editor workflow tests. |

#### Documentation

| File | Responsibility |
|---|---|
| `docs/DESIGN.md` | Architectural decisions and rejected alternatives. |
| `docs/PR.md` | Pull request description and validation evidence. |
| `docs/Final-Project-Code-Complete.md` | Final project implementation summary. |

### Important Changes to Existing Code

#### Change 1: Editor Import Integration

The editor was extended with an optional successful file-import callback.

This allows the application to recognize when another drawing replaces the current drawing and create a separate history timeline.

The change introduces a new integration point without requiring existing editor consumers to change their implementations.

#### Change 2: Existing Autosave Integration

The drawing timeline identifier follows the existing local persistence and synchronization mechanisms.

This allows historical versions to remain associated with the correct drawing after refreshing the browser.

Reusing existing autosave responsibilities avoids creating a separate persistence system for the active drawing.

#### Change 3: Undo and Redo Integration

Restoration uses the existing editor change tracking mechanisms.

Historical elements receive appropriate revisions so that the editor recognizes restoration as a meaningful change.

This allows users to undo and redo restoration operations.

### Overall Architectural Impact

The feature adds new responsibilities without replacing the existing drawing engine.

The main application and editor require integration changes, but most of the new feature logic is located in dedicated files.

This improves cohesion and limits the amount of version management logic placed inside existing editor components.

---

## 12. Project Rules and Conventions

The repository's CONTRIBUTING.md directs contributors to the official Excalidraw contribution documentation.

The file states:

> Head over to the docs

### Contribution Resources

- [Repository CONTRIBUTING.md](https://github.com/gpetitt/excalidraw/blob/feat/diagram-version-history/CONTRIBUTING.md)
- [Official Excalidraw Contribution Guide](https://docs.excalidraw.com/docs/introduction/contributing)

### Project Conventions Followed

| Convention | Implementation |
|---|---|
| Dedicated feature branch | feat/diagram-version-history |
| TypeScript | Feature logic and UI components use TypeScript. |
| React components | History interface follows the existing React architecture. |
| Existing persistence dependency | Reuses idb-keyval. |
| Existing editor APIs | Reuses scene update and restoration mechanisms. |
| Existing rendering | Reuses canvas export and rendering capabilities. |
| Existing testing framework | Uses the repository's Vitest test configuration. |
| Existing lint configuration | Uses yarn.cmd test:code. |
| Existing type checking | Uses yarn.cmd test:typecheck. |
| Existing build configuration | Uses yarn.cmd build:app. |
| Formatting | Uses the repository's Prettier configuration. |

### Feature Branch

`feat/diagram-version-history`

The implementation was developed on a separate feature branch rather than directly on the main branch.

### Implementation Commits

| Commit | Description |
|---|---|
| `0b201039f` | Snapshot infrastructure, architectural design, and comparison logic. |
| `7691f1080` | Editor integration and visual history interface. |
| `40fed998c` | Repository and editor workflow tests. |
| `7a83cfcdb` | Restoration failure recovery and scene settings validation. |
| `74f32a4bc` | Keyboard and clipboard isolation inside Version History. |

[View Feature Branch](https://github.com/gpetitt/excalidraw/tree/feat/diagram-version-history)

---

## 13. Implementation and Testing

The feature was tested at the unit, integration, and system levels.

Testing focused on snapshot management, comparison accuracy, persistence, restoration, and compatibility with existing editor behavior.

### Unit and Repository Tests

**Test file:**

`excalidraw-app/tests/versionHistory.test.ts`

The tests cover version management and comparison responsibilities.

| Tested Functionality | Status |
|---|---|
| Snapshot management | PASS |
| Repository persistence | PASS |
| Snapshot mutations | PASS |
| Comparison categories | PASS |
| Comparison metadata | PASS |
| Drawing identity isolation | PASS |
| Failed restoration storage transaction | PASS |
| Historical image identifier collision | PASS |

**Repository and comparison tests passed: 8**

### System-Level Tests

**Test file:**

`excalidraw-app/tests/versionHistory.system.test.tsx`

The system tests exercise Version History through the actual editor.

The workflows verify restoration, undo and redo, persistence, and drawing isolation following file import.

**Editor workflow tests passed: 2**

### System-Level Test Workflow

```mermaid
flowchart TD
    A["Open Excalidraw"]
    B["Create Drawing"]
    C["Save Version 1"]
    D["Modify Drawing"]
    E["Save Version 2"]
    F["Compare Versions"]
    G["Verify Differences"]
    H["Restore Version 1"]
    I["Verify Restored Scene"]
    J["Verify Existing History"]
    K["Undo and Redo"]
    L["Refresh Application"]
    M["Verify Persistence"]

    A --> B --> C --> D
    D --> E --> F --> G
    G --> H --> I --> J
    J --> K --> L --> M
```

### Feature Test Command

```powershell
yarn.cmd test:app run excalidraw-app/tests/versionHistory.test.ts excalidraw-app/tests/versionHistory.system.test.tsx
```

### Feature Test Results

| Category | Result |
|---|---|
| Repository and comparison tests | 8 passed |
| Editor workflow tests | 2 passed |
| Total feature tests | 10 passed |
| Overall result | PASS |

### Full Existing Test Suite

The full application test suite was executed to check for regressions.

```powershell
yarn.cmd test:app run --maxWorkers=4 --minWorkers=1 --silent
```

### Full Suite Results

| Category | Result |
|---|---|
| Test files passed | 131 |
| Tests passed | 1,943 |
| Tests failed | 0 |
| Tests skipped | 47 |
| Todo tests | 1 |
| Overall result | PASS |

All 131 test files passed.

The skipped and todo tests are reported separately and are not counted as passing tests.

### TypeScript Validation

```powershell
yarn.cmd test:typecheck
```

**Result:** PASS

### ESLint Validation

```powershell
yarn.cmd test:code
```

**Result:** PASS

The repository's configured warning limit was satisfied.

### Formatting Validation

```powershell
node_modules/.bin/prettier.cmd --check docs/DESIGN.md docs/PR.md docs/Final-Project-Code-Complete.md
```

**Result:** PASS

The new TypeScript and SCSS files also passed their scoped formatting checks.

### Production Build

```powershell
yarn.cmd build:app
```

**Result:** PASS

The production build successfully generated the web application and service worker.

The build reported non-blocking warnings involving:

- Assistant font URLs.
- Large generated chunks.
- Outdated Browserslist data.

These warnings did not prevent the build from completing.

### Git Diff Validation

```powershell
git diff --check 9734ee4e2..HEAD
```

**Result:** PASS

### Overall Validation Summary

| Validation | Result |
|---|---|
| Feature tests | 10 passed |
| Full test suite | 1,943 passed |
| Test files | 131 passed |
| TypeScript | PASS |
| ESLint | PASS |
| Scoped Prettier checks | PASS |
| Production build | PASS |
| Git diff check | PASS |

### Detailed Testing Documentation

[View PR.md](https://github.com/gpetitt/excalidraw/blob/feat/diagram-version-history/docs/PR.md)

---

## 14. Browser and Functional Testing

The production application was also tested using Headless Chrome.

### Production Preview Command

```powershell
yarn.cmd --cwd excalidraw-app vite preview --host 127.0.0.1 --port 4173 --strictPort
```

### Browser Test Results

| Test Case | Status |
|---|---|
| Create and save two drawing versions | PASS |
| Restore an earlier drawing | PASS |
| Preserve existing versions after restoration | PASS |
| Reload and retrieve historical versions | PASS |
| Display green outlines for additions | PASS |
| Display red outlines for removals | PASS |
| Display amber outlines for modifications | PASS |
| Display dashed blue outlines for movement | PASS |
| Rename a version | PASS |
| Cancel version deletion | PASS |
| Confirm version deletion | PASS |
| Prevent Undo from modifying the active scene during comparison | PASS |
| Prevent Delete from modifying the active scene during comparison | PASS |

The visual comparison indicators were checked using actual rendered canvas pixels.

A restoration test confirmed that four historical entries remained available after restoring an earlier version and reloading the application.

These tests demonstrate that the feature works beyond isolated unit testing.

---

## 15. Code Complete Checklist

### Feature Completion

- [x] Version History implemented.
- [x] Snapshot creation verified.
- [x] Persistent storage verified.
- [x] Version browsing verified.
- [x] Version renaming verified.
- [x] Version deletion verified.
- [x] Historical preview verified.
- [x] Version comparison verified.
- [x] Visual difference detection verified.
- [x] Non-destructive restoration verified.
- [x] Drawing identity isolation verified.
- [x] Undo and redo integration verified.
- [x] Storage failure protection verified.

### Testing and Validation

- [x] Unit tests passed.
- [x] System-level tests passed.
- [x] Full existing test suite passed.
- [x] Browser workflow tests passed.
- [x] TypeScript validation passed.
- [x] ESLint validation passed.
- [x] Scoped formatting checks passed.
- [x] Production build passed.
- [x] Git diff check passed.

### Documentation and Repository

- [x] Dedicated feature branch created.
- [x] Implementation organized into focused commits.
- [x] Architectural design document created.
- [x] Pull request description created.
- [x] Self-review findings documented.
- [x] Known limitations documented.
- [x] AI-assisted development documented.

### Completion Summary

The Version History and Rollback feature is implemented and functionally verified.

All ten feature tests and all 131 existing test files passed.

The implementation also passed the documented type checking, linting, formatting, production build, and Git diff checks.

---

## 16. Self-Review

The self-review process identified several problems that were corrected during development.

### Improvement 1: Restoration and Undo Tracking

**Original Problem**

Restoring historical element revisions could prevent the editor from correctly recognizing the changes associated with restoration.

This affected undo and redo behavior.

**Change Made**

Restoration now provides fresh revisions for historical elements that already exist in the active drawing.

The editor workflow test was updated to exercise restoration through the supported scene update mechanisms.

**Why This Improved the Design**

The feature now works with the existing editor change tracking system rather than bypassing it.

This allows restoration to behave like a normal reversible editing operation.

---

### Improvement 2: Drawing History Isolation

**Original Problem**

The initial scope test checked whether separate repository identifiers produced separate histories.

However, this did not fully verify the actual file-import workflow.

**Change Made**

A real editor workflow test was added to open a different drawing and verify that its history remains separate.

The test also checks the behavior after remounting the editor.

**Why This Improved the Design**

The updated test verifies the complete integration between drawing identity, file import, and persistent history.

This provides stronger evidence than testing repository keys alone.

---

### Improvement 3: Historical Image Identifier Collisions

**Original Problem**

A historical image could use the same identifier as an active image containing different data.

Restoration could therefore interfere with image data required by the existing drawing or undo history.

**Change Made**

Historical images receive a fresh identifier when a conflicting image identifier is detected.

A unit test verifies that the restored drawing references the correct image while preserving the original image data.

**Why This Improved the Design**

The correction protects drawing integrity and makes restoration safer for drawings containing embedded images.

---

### Additional Review Improvements

Additional issues identified and corrected during development included:

- Incorrect preview labeling.
- Dialog accessibility behavior.
- An undo test fixture that bypassed normal editor revision tracking.
- Restoring unsupported application settings.
- Opening the history database before it was needed.
- Preserving the outgoing backup when an editor operation fails.
- Preventing keyboard and clipboard actions from modifying the active drawing during history interactions.

### Most Likely Reviewer Objection

The most likely reviewer concern is the storage cost of full drawing snapshots.

Large drawings containing many images could consume significant browser storage if users create many historical versions.

Full snapshots were selected because each historical version remains independently recoverable.

This makes restoration and version deletion easier to implement reliably.

The tradeoff is increased storage usage.

A future implementation could investigate compression, deduplication, or incremental storage.

### Additional Reviewer Concerns

#### Why does reopening the same file create a new timeline?

Browser file handles are not always available, and different files may have identical names.

Creating a new drawing identifier avoids incorrectly combining unrelated histories.

#### What happens if storage fills during restoration?

The active drawing is not replaced until the outgoing and restored snapshots have been saved successfully.

A failed storage transaction leaves the active drawing unchanged.

#### Can historical embedded content become active?

Historical previews use canvas rendering.

Restoration disables generated iframe content and external embed sources.

---

## 17. Pull Request Description

The assignment requires a pull request description even if the feature is not submitted upstream.

The completed document is available here:

[View docs/PR.md](https://github.com/gpetitt/excalidraw/blob/feat/diagram-version-history/docs/PR.md)

### Problem Being Solved

Users need a way to preserve important versions of their drawings and recover previous work without relying entirely on undo and redo.

### Solution

Introduce an integrated local version history system that supports saving, comparing, previewing, renaming, deleting, and restoring drawing snapshots.

### Major Changes

- Added persistent snapshot storage.
- Added drawing timeline identifiers.
- Added version comparison logic.
- Added a Version History menu entry and dialog.
- Added side-by-side historical drawing previews.
- Added non-destructive restoration.
- Integrated restoration with existing undo and redo.
- Added unit and system-level tests.
- Added architectural and testing documentation.

### Risks and Backward Compatibility

The primary concerns are storage usage, drawing replacement boundaries, image integrity, and coordination between snapshot storage and existing autosave.

The existing Excalidraw file format remains unchanged.

The public editor callback is optional, preserving compatibility with existing consumers.

### Areas Requiring Reviewer Attention

- Drawing replacement and timeline identity.
- Storage quota failure handling.
- Restoration transaction behavior.
- Image identifier collisions.
- Integration with existing undo and redo.
- Separation between IndexedDB history storage and active drawing autosave.

### Upstream Pull Request

No upstream pull request or merged contribution is claimed for extra credit.

---

## 18. How to Run and Demonstrate the Feature

### Install Dependencies

From the repository root:

```powershell
yarn.cmd install --frozen-lockfile
```

### Launch Excalidraw

```powershell
yarn.cmd --cwd excalidraw-app vite --host 127.0.0.1
```

Open the local address displayed by Vite.

### Demonstration Instructions

1. Draw a rectangle and add a text label.
2. Open Main Menu > Version History.
3. Enter Version 1 and select Save version.
4. Close the Version History dialog.
5. Move the rectangle.
6. Change the text label.
7. Add an arrow.
8. Open Version History and save Version 2.
9. Select Compare versions.
10. Choose Version 1 and Version 2.
11. Inspect the visual differences.
12. Exit comparison mode.
13. Select Version 1.
14. Select Restore and confirm the restoration.
15. Verify that Version 2 remains available.
16. Verify that Before restore appears in history.
17. Close the dialog and undo the restoration.
18. Redo the restoration.
19. Refresh the application.
20. Reopen Version History and confirm that saved versions remain available.
21. Rename a version.
22. Delete a version with confirmation.
23. Open a different drawing and confirm that it has a separate timeline.

---

## 19. Five-Minute Presentation Plan

| Time | Demonstration |
|---|---|
| 0:00 - 1:00 | Introduce Version History and create Version 1. |
| 1:00 - 2:00 | Modify the drawing and create Version 2. |
| 2:00 - 3:00 | Compare both versions and explain the visual indicators. |
| 3:00 - 4:00 | Restore Version 1 and demonstrate preserved history and undo/redo. |
| 4:00 - 5:00 | Demonstrate persistence, explain the architecture, and discuss a design tradeoff. |

### Architectural Decision to Present

The main decision is using full snapshots instead of incremental changes.

Full snapshots require more storage but allow each historical version to remain independently recoverable.

### Existing-Code Change to Present

The editor's restoration and revision tracking integration is an important change to review.

It allows the restored drawing to participate in the existing undo and redo system.

### What I Would Do Differently

If I were starting the project again, I would evaluate storage performance earlier.

Full snapshots are reliable, but drawings containing many images can consume significant storage.

I would also test drawing identity and undo integration earlier because those areas depend heavily on existing application behavior.

---

## 20. Known Limitations and Future Improvements

### Current Limitations

- History is specific to the local browser and application origin.
- History does not synchronize between devices.
- History is not included in exported drawing files.
- History is not shared during collaboration.
- Reopening a previously opened file creates a new timeline.
- Archived timelines cannot currently be browsed or deleted through the interface.
- Large drawings can consume significant storage.
- Large historical drawings may render slowly.
- Clearing browser site data removes stored history.
- The interface currently uses English.
- Automatic snapshots and retention policies are not included.

### Future Improvements

Possible future improvements include:

- Automatic checkpoint creation.
- Configurable retention limits.
- Snapshot compression.
- Image data deduplication.
- Archived timeline management.
- History import and export.
- Cloud synchronization.
- Shared collaborative version history.
- More detailed comparison filters.
- Additional language support.

These improvements could expand the feature without changing its primary purpose.

---

## 21. AI Use Log

AI assistance was used during the planning, implementation, testing, and documentation of this project.

### ChatGPT

ChatGPT assisted with:

- Brainstorming possible final project features.
- Exploring diagram comparison and version control.
- Defining the Version History requirements.
- Evaluating architectural alternatives.
- Preparing the implementation prompt for Codex.
- Reviewing the assignment requirements.
- Preparing and updating the GitHub Wiki.
- Reviewing repository documentation and implementation details.

### Codex

Codex was used locally within the Excalidraw repository.

Codex investigated the existing scene import, persistence, undo, dialog, and rendering mechanisms.

It created the design documentation before implementing production code.

Codex assisted with:

- Snapshot storage and management.
- Comparison logic.
- Version History interface.
- Restoration functionality.
- Editor integration.
- Unit tests.
- System-level tests.
- Debugging.
- Type checking and linting.
- Production build validation.
- Documentation.

A comprehensive implementation prompt was used to guide the development process.

### AI-Assisted Debugging

A failing undo test helped identify a problem involving historical element revisions and the editor's existing change tracking.

The restoration logic was corrected to provide appropriate revisions.

Additional review identified issues involving drawing identity, image collisions, preview labels, and keyboard interaction.

These issues were corrected and included in the documented validation process.

### AI-Related Development Issues

An overly broad formatting command was stopped during development.

Two affected generated artifacts were recovered using their original reporting inputs.

The original whitespace of an untracked characterization Markdown document could not be recovered.

This demonstrates why AI-generated commands and repository modifications require review.

### Human Involvement

My involvement included:

- Selecting the feature.
- Defining the intended functionality.
- Choosing to include visual comparison and rollback.
- Providing the implementation requirements.
- Running Codex in the local repository.
- Verifying the functional test cases.
- Confirming the acceptance criteria.
- Preparing the final project submission.

### Reflection on AI Use

AI was useful for implementing a substantial feature within an existing codebase.

However, the development process also demonstrated the importance of testing and understanding existing architecture.

AI-generated code can contain incorrect assumptions, especially when interacting with complex state-management systems.

The testing and review process was necessary to identify and correct these issues.

---

## 22. Project Reflection

This project demonstrates how adding a substantial feature to an existing application requires more than writing new code.

The main challenge was integrating version management with Excalidraw's existing drawing state, persistence, and undo mechanisms.

One important architectural lesson was the value of separating responsibilities.

Snapshot management, comparison, persistence, and presentation solve different problems. Keeping these responsibilities separate makes the feature easier to understand and test.

Another important lesson was the importance of protecting user data.

A version history system would not be useful if restoring an older drawing permanently removed newer work.

Non-destructive restoration addresses this problem by preserving both the outgoing drawing and the restored state.

The project also demonstrates that architectural decisions involve tradeoffs.

Full snapshots are easier to restore independently, but they consume more storage than incremental changes.

For this implementation, reliability and maintainability were prioritized over storage optimization.

Overall, the project provided practical experience with software architecture, security, testing, existing-code integration, and AI-assisted development.

---

## 23. Final Submission

### Required Deliverables

| Deliverable | Location |
|---|---|
| Feature branch | [feat/diagram-version-history](https://github.com/gpetitt/excalidraw/tree/feat/diagram-version-history) |
| Design document | [DESIGN.md](https://github.com/gpetitt/excalidraw/blob/feat/diagram-version-history/docs/DESIGN.md) |
| Pull request description | [PR.md](https://github.com/gpetitt/excalidraw/blob/feat/diagram-version-history/docs/PR.md) |
| Implementation summary | [Final-Project-Code-Complete.md](https://github.com/gpetitt/excalidraw/blob/feat/diagram-version-history/docs/Final-Project-Code-Complete.md) |
| GitHub Wiki | Final Project: Code Complete |
| AI Use Log | Section 21 of this Wiki |

### Source Code Links

- [Version History Repository](https://github.com/gpetitt/excalidraw/blob/feat/diagram-version-history/excalidraw-app/data/versionHistory.ts)
- [Snapshot Management](https://github.com/gpetitt/excalidraw/blob/feat/diagram-version-history/excalidraw-app/data/versionSnapshots.ts)
- [Comparison Engine](https://github.com/gpetitt/excalidraw/blob/feat/diagram-version-history/excalidraw-app/data/versionComparison.ts)
- [Version History Dialog](https://github.com/gpetitt/excalidraw/blob/feat/diagram-version-history/excalidraw-app/components/VersionHistoryDialog.tsx)
- [Version Preview](https://github.com/gpetitt/excalidraw/blob/feat/diagram-version-history/excalidraw-app/components/VersionPreview.tsx)
- [Unit Tests](https://github.com/gpetitt/excalidraw/blob/feat/diagram-version-history/excalidraw-app/tests/versionHistory.test.ts)
- [System Tests](https://github.com/gpetitt/excalidraw/blob/feat/diagram-version-history/excalidraw-app/tests/versionHistory.system.test.tsx)

### Repository Links

- [Original Excalidraw Repository](https://github.com/excalidraw/excalidraw)
- [My Excalidraw Fork](https://github.com/gpetitt/excalidraw)
- [Feature Branch](https://github.com/gpetitt/excalidraw/tree/feat/diagram-version-history)
- [GitHub Wiki](https://github.com/gpetitt/excalidraw/wiki)

The feature branch and completed Wiki page are the required links for submission on OAKS.

---

## 24. Conclusion

The Excalidraw Version History and Rollback feature introduces persistent drawing snapshots, visual version comparison, and safe restoration of historical drawing states.

The feature is integrated into the existing Excalidraw application and reuses its editor, rendering, persistence, and undo mechanisms.

### Final Project Results

| Category | Result |
|---|---|
| Functional acceptance criteria | 17/17 Verified |
| Feature tests | 10 passed |
| Full test suite | 1,943 passed |
| Test files | 131 passed |
| Failed tests | 0 |
| TypeScript | PASS |
| ESLint | PASS |
| Scoped formatting checks | PASS |
| Production build | PASS |
| Git diff validation | PASS |
| Version creation | Verified |
| Visual comparison | Verified |
| Non-destructive restoration | Verified |
| Persistent storage | Verified |
| Drawing isolation | Verified |
| Architectural documentation | Complete |
| Pull request documentation | Complete |
| Functional implementation | Complete |

The completed project demonstrates the practical application of software architecture, GRASP principles, design patterns, security analysis, automated testing, and integration with an existing open-source application.
