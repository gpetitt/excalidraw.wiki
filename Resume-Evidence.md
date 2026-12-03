
# Resume Evidence

**Student:** Grant Petitt  
**Course:** CSCI 360: Software Architecture, Security, and Testing  
**Semester:** Fall 2026  
**Project:** Excalidraw — Version History and Rollback

## Project Overview

Excalidraw is an open-source browser-based whiteboard and diagram editor.

My contribution was implementing persistent version history, visual comparison, and recoverable restoration within my course project fork.

**Role:** Student Software Developer

**Technologies:** TypeScript, React, IndexedDB, idb-keyval, Vitest, Vite, and Git.

[Project Repository](https://github.com/gpetitt/excalidraw)

---

## Resume Bullet 1: Feature Implementation

> Extended an open-source diagram editor in a course project fork; implemented persistent version history, visual comparison and rollback using IndexedDB.

### Supporting Source Code

- [Version History Dialog](https://github.com/gpetitt/excalidraw/blob/feat/a8-design-patterns/excalidraw-app/components/VersionHistoryDialog.tsx)
- [Version History Repository](https://github.com/gpetitt/excalidraw/blob/feat/a8-design-patterns/excalidraw-app/data/versionHistory.ts)
- [Scene Comparison Engine](https://github.com/gpetitt/excalidraw/blob/feat/a8-design-patterns/excalidraw-app/data/versionComparison.ts)
- [Snapshot and Restoration Utilities](https://github.com/gpetitt/excalidraw/blob/feat/a8-design-patterns/excalidraw-app/data/versionSnapshots.ts)

### Supporting Commits

- [Storage and Comparison Implementation](https://github.com/gpetitt/excalidraw/commit/0b201039fe7602616a3fb8278e8757a04a3e6c1f)
- [Editor Integration](https://github.com/gpetitt/excalidraw/commit/7691f10807081f66c23641459758bb57cab10ae4)
- [Preserve Recovery After Partial Failure](https://github.com/gpetitt/excalidraw/commit/7a83cfcdbae1761de5d67e0a8212813a279f8bda)

### Verification

The implemented feature supports seven workflows:

1. Save a version.
2. Browse version history.
3. Preview a version.
4. Compare two versions.
5. Restore a version.
6. Rename a version.
7. Delete a version.

Checkpoints persist locally through IndexedDB.

Restoration preserves existing checkpoints and creates a recovery snapshot of the outgoing drawing.

System tests verify saving, comparison, restoration, and persistence across remounts. Part 1 also documents browser checks for renaming and deletion.

### Supporting Documentation

- [Feature Design](https://github.com/gpetitt/excalidraw/blob/feat/a8-design-patterns/docs/DESIGN.md)
- [Final Project Part 1](https://github.com/gpetitt/excalidraw/blob/feat/a8-design-patterns/docs/Final-Project-Code-Complete.md)

---

## Resume Bullet 2: Design Patterns and Refactoring

> Applied the Strategy pattern to scene comparison and refactored restoration logic for High Cohesion in separate commits.

### Supporting Source Code

- [Strategy-Based Comparison Engine](https://github.com/gpetitt/excalidraw/blob/feat/a8-design-patterns/excalidraw-app/data/versionComparison.ts)
- [Restoration Snapshot Preparation](https://github.com/gpetitt/excalidraw/blob/feat/a8-design-patterns/excalidraw-app/data/versionRestoreSnapshots.ts)

### Supporting Commits

**Strategy Pattern**

[A8: Apply Strategy to compareScenes](https://github.com/gpetitt/excalidraw/commit/2b700fa9ade6b547c3f3091ef7a5e84ff4a1df9e)

**High Cohesion**

[A8-GRASP: Refactor VersionHistory to apply High Cohesion](https://github.com/gpetitt/excalidraw/commit/18310ebcf403e12d2f42c3108e7a56e1ad66650b)

### Verification

The Strategy pattern separates specialized comparison rules from the main scene comparison function.

The High Cohesion refactoring moves restoration snapshot preparation into a separate helper, allowing the repository to focus on transaction coordination and recovery.

Both refactorings were implemented in separate commits.

All 11 Version History tests passed after each refactoring.

### Supporting Documentation

- [Design Patterns Assignment](https://github.com/gpetitt/excalidraw/blob/feat/a8-design-patterns/docs/A8-Design-Patterns.md)

---

## Resume Bullet 3: Testing and Documentation

> Added regression tests and documented architecture, security considerations and design decisions; recorded 11 passing feature tests.

### Supporting Source Code

- [Version History Unit and Repository Tests](https://github.com/gpetitt/excalidraw/blob/feat/a8-design-patterns/excalidraw-app/tests/versionHistory.test.ts)
- [Version History System Tests](https://github.com/gpetitt/excalidraw/blob/feat/a8-design-patterns/excalidraw-app/tests/versionHistory.system.test.tsx)

### Validation Results

| Validation | Result |
|---|---|
| Version History tests | 11 passed |
| Full application tests | 1,944 passed |
| Test files | 131 passed |
| Failed tests | 0 |
| Skipped tests | 47 |
| Todo tests | 1 |
| TypeScript validation | PASS |
| ESLint validation | PASS |
| Production build | PASS |

These results are documented in the A8 assignment and the final Software Architecture Document.

### Regression Testing

Regression tests verify:

- Scene comparison categories.
- Stacking order changes.
- Historical image content.
- Drawing identity isolation.
- Storage transaction failures.
- Recovery after partial editor failure.
- Undo and redo following restoration.

### Architecture Documentation

The final Software Architecture Document contains twelve required sections, nineteen figures, and four Architecture Decision Records.

It documents the feature from user requirements through implementation, security analysis, and testing.

### Supporting Documentation

- [Software Architecture Document](https://github.com/gpetitt/excalidraw/blob/feat/final-project-part-2/docs/SAD.md)
- [Design Patterns and Validation](https://github.com/gpetitt/excalidraw/blob/feat/a8-design-patterns/docs/A8-Design-Patterns.md)
- [Feature Design Decisions](https://github.com/gpetitt/excalidraw/blob/feat/a8-design-patterns/docs/DESIGN.md)

---

## Additional Course Skills

| Skill | Supporting Evidence |
|---|---|
| TypeScript | Version History implementation |
| React | Version History dialog and preview components |
| IndexedDB | Persistent checkpoint repository |
| Git | Feature and refactoring commits |
| Software Architecture | Software Architecture Document |
| UML and Mermaid | Architecture and design diagrams |
| GoF Design Patterns | Strategy implementation |
| GRASP | High Cohesion refactoring |
| Automated Testing | Vitest unit and system tests |
| Security Analysis | STRIDE and trust boundary analysis |
| Software Supply Chain Analysis | CycloneDX SBOM and OSV reports |

---

## Accuracy Statement

All accomplishments described on this page refer to work completed within my Excalidraw course project fork.

No upstream merge or accepted upstream pull request is claimed.

Test results are taken from documented repository validation. No unsupported coverage improvements or user statistics are claimed.
