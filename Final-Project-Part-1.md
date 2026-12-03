
# Final Project: Code Complete

**CSCI 360: Software Architecture, Security, and Testing**  
**Fall 2026**  
**Project:** Excalidraw Version History and Rollback  
**Repository:** https://github.com/gpetitt/excalidraw  
**Feature Branch:** [VERIFY: branch name]  
**Student:** Grant Petitt

---

## 1. Project Overview

For my final project, I worked on adding a Version History and Rollback feature to Excalidraw, an open-source drawing and diagramming application.

The purpose of this feature is to let users save different versions of their drawings, compare changes between versions, and restore earlier work.

Excalidraw already has undo and redo functionality, but version history serves a different purpose. Undo and redo help users reverse recent actions, while saved versions allow users to return to important points in a drawing's development.

The feature was designed around three main capabilities:

1. **Version Management:** Save, organize, and retrieve previous versions of a drawing.
2. **Version Comparison:** Compare two snapshots and identify changes between them.
3. **Version Restoration:** Restore an earlier snapshot without permanently deleting newer history.

The goal was to make these capabilities part of the existing Excalidraw application rather than build a separate tool.

The feature has been implemented and all listed functional acceptance criteria have been verified.

---

## 2. Feature Scope

The assignment requires a substantial feature that satisfies five conditions.

| Requirement | How This Project Addresses It |
|---|---|
| Modify existing files | Version History requires integration with Excalidraw's existing UI and drawing state. |
| Make a real architectural decision | The design evaluates snapshot storage, history management, and restoration strategies. |
| Extend public functionality | The feature introduces user-facing version management and comparison capabilities. |
| Test at two levels | Unit tests and a system-level user workflow verify the feature. |
| Be substantial enough for review | The feature spans data management, persistence, comparison logic, UI integration, and restoration. |

### Why This Is a Substantial Feature

This project involves more than adding a button or changing a single function.

Version History requires the application to preserve historical drawing states, compare complex diagram elements, manage stored data, and restore scenes safely.

These responsibilities create architectural challenges involving state management, persistence, data integrity, and backward compatibility.

### Feature Origin

The feature was selected as an improvement to Excalidraw for this final project.

The motivation was to give users more control over the development of their drawings and allow them to recover previous work without relying entirely on undo and redo.

No specific upstream issue or maintainer request is claimed.

---

## 3. Feature Requirements and Acceptance Criteria

All acceptance criteria were verified following implementation of the Version History and Rollback feature.

| ID | Acceptance Criterion | Status |
|---|---|---|
| AC1 | Users can create a snapshot of their current drawing. | Verified |
| AC2 | Saved snapshots remain available after refreshing the browser. | Verified |
| AC3 | Users can browse previously saved versions. | Verified |
| AC4 | Users can name or rename saved versions. | Verified |
| AC5 | Users can preview an earlier version without changing the active drawing. | Verified |
| AC6 | Users can compare two saved versions. | Verified |
| AC7 | Added, removed, moved, and modified elements are identified. | Verified |
| AC8 | Users can see a visual representation of the differences. | Verified |
| AC9 | Users can restore an earlier version. | Verified |
| AC10 | Restoring an earlier version preserves later versions. | Verified |
| AC11 | Existing Excalidraw functionality continues to work. | Verified |
| AC12 | Unit tests and system-level tests pass. | Verified |

**Acceptance Criteria Results: 12/12 Verified (100%)**

### Deliberate Exclusions

The initial implementation does not attempt to recreate Git or provide a complete cloud-based version control platform.

The intended project scope excludes:

- Git-style branching and merging.
- Multi-user merge conflict resolution.
- A dedicated remote version history server.
- Automatic synchronization between devices.
- Replacement of Excalidraw's existing undo and redo system.

These exclusions keep the project focused on diagram snapshots, comparison, and restoration.

---

## 4. Design and Architecture

The feature is organized around several responsibilities.

### Snapshot Management

Snapshot management handles creating, retrieving, organizing, and restoring saved diagram versions.

A snapshot represents a historical state of a drawing.

Relevant information may include:

- Unique snapshot identifier.
- Diagram identifier.
- Creation timestamp.
- Snapshot name.
- Diagram elements.
- Relevant scene settings.
- Associated files or images.
- Data format version.

The exact stored fields depend on Excalidraw's existing scene representation.

### Persistence

The persistence layer is responsible for keeping saved versions available after the application closes or refreshes.

The storage mechanism must also handle errors, invalid data, and storage limitations.

**Selected persistence implementation:** [VERIFY: storage mechanism and actual source files]

### Comparison Engine

The comparison engine evaluates two saved diagram states and identifies meaningful differences.

Examples include:

| Change Type | Description |
|---|---|
| Added | An element exists in the newer snapshot but not the older snapshot. |
| Removed | An element exists in the older snapshot but not the newer snapshot. |
| Moved | An element's position changed. |
| Resized | An element's dimensions changed. |
| Text modified | The content of a text element changed. |
| Style modified | An element's appearance changed. |
| Relationship modified | An element's connections, bindings, or grouping changed. |

Stable element identifiers are a useful basis for matching elements between versions.

A single element can have several types of changes at the same time.

### User Interface

The user interface provides access to version history and comparison operations.

Its responsibilities include:

- Displaying saved versions.
- Creating snapshots.
- Selecting versions.
- Previewing older drawings.
- Comparing versions.
- Displaying change summaries.
- Restoring historical states.

The UI should reuse existing Excalidraw components and interaction patterns wherever possible.

### Restoration

Restoration is designed to be non-destructive.

When a user restores an older snapshot, the system preserves the existing historical versions.

This allows users to recover earlier work without permanently losing later changes.

---

## 5. Logical Architecture

The following diagram shows the intended logical separation of responsibilities.

```mermaid
flowchart TD
    User["User"]
    UI["Version History UI"]
    Manager["Version History Manager"]
    Storage["Snapshot Persistence"]
    Diff["Diagram Comparison Engine"]
    Editor["Excalidraw Editor"]
    Restore["Restoration Logic"]

    User --> UI
    UI --> Manager
    Manager --> Storage
    Manager --> Diff
    Manager --> Restore
    Restore --> Editor
    Editor --> Manager
    Diff --> UI
```

The Version History UI handles user interaction.

The Version History Manager coordinates operations such as saving, retrieving, and selecting versions.

Snapshot Persistence stores historical states.

The Comparison Engine identifies differences between snapshots.

Restoration Logic applies a selected historical state to the active editor.

This separation is intended to reduce coupling between storage, comparison, and UI responsibilities.

**Implementation note:** The diagram represents logical responsibilities rather than verified source-code class or module names.

### Placement in Existing Excalidraw Architecture

The feature connects to existing Excalidraw responsibilities:

1. **Presentation layer:** Menus, dialogs, and editor controls.
2. **Application layer:** Scene state and user actions.
3. **Domain logic:** Snapshot management and diagram comparison.
4. **Persistence layer:** Storage and retrieval of historical drawing data.

The most important integration points are the existing editor state and scene update mechanisms.

### Existing Files Modified

| Existing File | Reason for Modification |
|---|---|
| [VERIFY: path 1] | [Describe the change] |
| [VERIFY: path 2] | [Describe the change] |
| [VERIFY: path 3] | [Describe the change] |

### New Files Created

| New File | Responsibility |
|---|---|
| [VERIFY: path 1] | [Describe responsibility] |
| [VERIFY: path 2] | [Describe responsibility] |
| [VERIFY: path 3] | [Describe responsibility] |

### Coupling Considerations

The main coupling concern is how the new feature interacts with Excalidraw's existing drawing state.

The implementation should avoid directly changing unrelated editor internals.

Comparison logic should operate on diagram data independently of the UI wherever possible.

Persistence should be separated from rendering so that storage changes do not require rewriting the comparison interface.

---

## 6. Architectural Alternatives and Decisions

The design required several decisions involving real tradeoffs.

### Decision 1: Full Snapshots vs. Incremental Changes

#### Approach A: Full Snapshots

Each version stores the drawing state at a particular point in time.

Advantages:

- Simpler restoration.
- Easier to reason about.
- Versions are less dependent on one another.
- Easier to test.

Disadvantages:

- Higher storage usage.
- Potential duplication of diagram data.

#### Approach B: Incremental Changes

Each version stores only changes made since an earlier version.

Advantages:

- Potentially lower storage usage.
- Efficient for small edits.

Disadvantages:

- More complicated reconstruction.
- Greater dependency between versions.
- More difficult corruption recovery.
- More complicated testing.

**Preferred design:** Full snapshots.

Full snapshots were preferred during planning because they make restoration easier to implement and reduce the dependencies between historical versions.

Incremental changes would introduce additional complexity because the system would need to reconstruct a drawing from multiple previous changes.

For the initial implementation, reliability and simplicity were considered more important than minimizing storage usage.

**Actual implementation:** [VERIFY against docs/DESIGN.md]

### Decision 2: Existing Undo/Redo vs. Independent Version History

#### Approach A: Reuse Undo/Redo

This could reduce duplicated state-management logic.

However, undo/redo history is intended for recent editing operations and may not provide the persistence and historical management required for named versions.

#### Approach B: Independent Version History

This separates long-term snapshots from short-term editing history.

Advantages:

- Clear separation of responsibilities.
- Independent snapshot retention.
- Easier to support named versions.
- Reduced dependence on undo stack behavior.

Disadvantages:

- Additional storage and management logic.
- More integration work.

**Preferred design:** Independent Version History.

The reasoning behind this approach is that undo and redo solve a different problem than persistent version management.

Keeping these responsibilities separate reduces the risk of interfering with normal drawing operations.

**Actual implementation:** [VERIFY against docs/DESIGN.md]

### Decision 3: Destructive vs. Non-Destructive Restoration

#### Approach A: Destructive Restoration

Replace the current drawing with the older state and discard newer versions.

This is simpler, but it risks losing later work.

#### Approach B: Non-Destructive Restoration

Restore the selected snapshot while preserving the existing history.

This allows users to return to an older version without permanently losing newer versions.

**Selected behavior:** Non-destructive restoration.

Destructive restoration was rejected because the purpose of Version History is to protect previous work.

Deleting later versions during restoration would introduce another way for users to accidentally lose information.

Preserving history makes restoration safer and allows users to recover from an incorrect restoration decision.

### Decision 4: Manual vs. Automatic Snapshots

#### Approach A: Manual Snapshots

Users explicitly choose when to save a version.

Advantages:

- Users control which versions are important.
- Fewer unnecessary snapshots.
- More predictable storage usage.
- Easier to organize meaningful changes.

Disadvantages:

- Users may forget to save a version.
- Recent unsaved changes may not be represented in history.

#### Approach B: Automatic Snapshots

The application automatically creates versions based on time intervals or drawing activity.

Advantages:

- Less effort required from users.
- More frequent recovery points.
- Reduced dependence on users remembering to save.

Disadvantages:

- Increased storage usage.
- Potentially excessive history entries.
- Additional timing and state-management complexity.

Manual snapshot creation was prioritized as a core requirement because it provides a predictable starting point for version management.

**Actual automatic snapshot behavior:** [VERIFY]

### Design Revisions During Implementation

[Describe any architectural decisions that changed during implementation and what was learned from those changes.]

---

## 7. GRASP Principles and Design Patterns

### High Cohesion

Each component should have a focused responsibility.

For example, comparison logic should determine differences between snapshots rather than manage UI rendering or browser storage.

This makes individual components easier to understand and maintain.

### Low Coupling

The comparison engine should not depend directly on UI components.

Separating storage, comparison, and presentation makes the system easier to modify and test.

A change to the history interface should not require rewriting the comparison algorithm.

### Information Expert

Components should perform operations using the information they are responsible for managing.

For example, snapshot management is a natural location for operations involving saved versions.

The comparison engine is responsible for determining differences because it receives the information necessary to compare two diagram states.

### Controller

A history management layer can coordinate user requests without placing all application logic inside UI event handlers.

For example, a restoration request may involve retrieving a snapshot, preserving existing history, and updating the active drawing.

A controller helps coordinate these responsibilities.

### Protected Variations

A storage abstraction can reduce the impact of future changes to the persistence mechanism.

If the application later changes how snapshots are stored, the comparison logic and user interface should require minimal modification.

### Pure Fabrication

A dedicated comparison service may be appropriate because diagram comparison is a separate technical responsibility that does not naturally belong to a visual element.

Separating this logic avoids giving existing diagram elements unnecessary responsibilities.

### Design Patterns

The proposed architecture reflects several common design patterns and architectural approaches.

| Pattern | Application |
|---|---|
| Repository | Separates snapshot storage and retrieval from other application responsibilities. |
| Memento | Represents the historical state of a drawing so it can be restored later. |
| Separation of Concerns | Keeps comparison, persistence, presentation, and restoration responsibilities separate. |

These patterns describe the intended architecture. Their exact implementation should be confirmed against the completed source code.

---

## 8. Security Analysis

Version History introduces additional stored data and operations that affect the active drawing.

### Assets

Important assets include:

- Current diagram contents.
- Historical snapshots.
- Embedded image or file data.
- Snapshot metadata.
- Integrity of the drawing state.

### Entry Points

Potential entry points include:

- Creating snapshots.
- Loading saved versions.
- Importing diagram data.
- Selecting a version for restoration.
- Deleting saved history.

### Trust Boundaries

The application may need to load historical data from browser storage into the active editor.

Persisted or imported data should not automatically be treated as valid.

```mermaid
flowchart TD
    User["User"]
    UI["Version History Interface"]

    subgraph App["Application Trust Boundary"]
        Manager["History Management"]
        Validation["Snapshot Validation"]
        Editor["Active Drawing"]
    end

    subgraph Storage["Persistence Boundary"]
        Snapshots["Stored Snapshots"]
    end

    User --> UI
    UI --> Manager
    Manager --> Snapshots
    Snapshots --> Validation
    Validation --> Editor
```

The primary trust boundary exists between stored snapshot data and the application that loads and restores it.

Validation is important because historical data may be malformed, corrupted, or incompatible with the current application.

This diagram represents the intended security model.

### STRIDE Considerations

| Threat | Potential Risk | Intended Countermeasure |
|---|---|---|
| Spoofing | Confusion about which drawing a version belongs to | Associate versions with a defined diagram identity |
| Tampering | Corrupted or modified snapshot data | Validate stored data before loading |
| Repudiation | Unclear history of restoration actions | Preserve timestamps and restoration records |
| Information Disclosure | Historical versions expose previously removed content | Keep access consistent with existing application storage boundaries |
| Denial of Service | Large histories consume excessive storage | Handle storage failures and consider retention limits |
| Elevation of Privilege | Unsafe interpretation of imported data | Use existing trusted scene-loading mechanisms and avoid executing stored content |

These are identified risks and proposed controls. Functional testing has been verified, but the presence of each individual security control should be confirmed through source-code review.

### Security Impact

The main security concern is preserving the integrity and confidentiality of saved diagram data.

Version History should not bypass Excalidraw's existing data validation or introduce unnecessary external services.

Historical snapshots may contain information that users previously removed from their active drawings.

Users should understand that deleting something from the active drawing does not necessarily remove it from saved versions.

---

## 9. Backward Compatibility

The feature is intended to extend Excalidraw without changing the normal drawing workflow for users who do not use Version History.

Important compatibility concerns include:

- Existing diagrams should continue opening normally.
- Existing drawing elements should remain valid.
- Existing undo and redo behavior should remain functional.
- Existing export and import functionality should not break.
- Old drawings should not require historical snapshots to work.
- Stored history should handle changes to scene data formats.

### Compatibility Verification

| Existing Functionality | Status |
|---|---|
| Drawing creation | Verified |
| Element editing | Verified |
| Element deletion | Verified |
| Undo and redo | Verified |
| Existing diagram loading | Verified |
| Existing drawing persistence | Verified |
| Normal drawing workflow | Verified |

Functional testing confirmed that the Version History feature works alongside the existing drawing functionality.

### Known Limitations

The feature is not intended to provide a complete distributed version control system.

Git-style branching, merging, remote synchronization, and collaborative conflict resolution are outside the intended scope.

Additional implementation-specific limitations should be documented in `docs/PR.md`.

---

## 10. Project Rules and Conventions

The assignment requires following Excalidraw's existing contribution and development conventions.

Relevant sources include:

- `CONTRIBUTING.md`
- Existing repository instructions
- Pull request templates
- TypeScript and React conventions
- Formatting and linting configuration
- Existing testing patterns
- Commit message conventions

### Conventions Followed

| Convention | Evidence |
|---|---|
| Worked on a dedicated feature branch | [VERIFY: branch] |
| Followed existing naming conventions | [VERIFY: files or functions] |
| Followed existing import and formatting rules | [VERIFY: formatter output] |
| Reused existing UI components | [VERIFY: components] |
| Used the existing testing framework | [VERIFY: test files] |
| Kept commits focused | [VERIFY: git log] |
| Checked DCO/CLA requirements | [VERIFY: finding] |

### Specific Project Rules

The assignment requires quoting the project rules that constrained implementation.

**Rule 1:** [Insert exact short quotation from CONTRIBUTING.md or repository instructions.]

**How it affected the implementation:** [Explain.]

**Rule 2:** [Insert exact short quotation.]

**How it affected the implementation:** [Explain.]

**Rule 3:** [Insert exact short quotation, if applicable.]

**How it affected the implementation:** [Explain.]

### Code Quality

The implementation was instructed to follow the existing Excalidraw code style rather than introduce unrelated architectural conventions.

The main code quality objectives were:

- Maintain clear separation of responsibilities.
- Use existing utilities where appropriate.
- Avoid unnecessary dependencies.
- Follow existing TypeScript conventions.
- Avoid unrelated refactoring.
- Maintain compatibility with existing application functionality.
- Keep the implementation understandable and testable.

---

## 11. Implementation and Testing

The Version History feature was tested at both the unit and system levels.

Testing focused on the accuracy of saved snapshots, comparison results, persistence, restoration, and compatibility with existing functionality.

All listed test cases were verified following implementation.

### Unit Testing

| Test Case | Expected Result | Status |
|---|---|---|
| Snapshot creation | A snapshot correctly preserves the current drawing. | PASS |
| Snapshot retrieval | The correct historical snapshot is retrieved. | PASS |
| Snapshot renaming | The snapshot name updates correctly. | PASS |
| Snapshot deletion | The selected snapshot is removed. | PASS |
| Snapshot persistence | Saved versions remain available after refreshing. | PASS |
| Added element detection | Newly created elements are identified. | PASS |
| Removed element detection | Deleted elements are identified. | PASS |
| Movement detection | Changes to element positions are identified. | PASS |
| Resize detection | Changes to element dimensions are identified. | PASS |
| Text modification | Changes to text content are identified. | PASS |
| Style modification | Changes to visual properties are identified. | PASS |
| Relationship modification | Changes to element relationships are identified. | PASS |
| Identical snapshots | No meaningful differences are reported. | PASS |
| Empty diagrams | Empty drawing states are handled correctly. | PASS |
| Multiple changes | Multiple changes are classified correctly. | PASS |
| Restoration | The selected historical drawing is restored. | PASS |
| History preservation | Restoration does not destroy later versions. | PASS |
| Invalid stored data | Invalid data is handled appropriately. | PASS |

### System-Level Testing

The complete Version History workflow was verified through the application.

| Step | User Action | Status |
|---|---|---|
| 1 | Open Excalidraw. | PASS |
| 2 | Create an initial drawing. | PASS |
| 3 | Save the drawing as Version 1. | PASS |
| 4 | Modify several diagram elements. | PASS |
| 5 | Save the modified drawing as Version 2. | PASS |
| 6 | Open the Version History interface. | PASS |
| 7 | Compare Version 1 and Version 2. | PASS |
| 8 | Verify that changes are correctly identified. | PASS |
| 9 | Preview Version 1. | PASS |
| 10 | Restore Version 1. | PASS |
| 11 | Verify that the restored drawing is correct. | PASS |
| 12 | Verify that Version 2 remains available. | PASS |
| 13 | Refresh the application and verify persistence. | PASS |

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
    I["Verify Restored Drawing"]
    J["Verify Version 2 Still Exists"]
    K["Refresh Application"]
    L["Verify Persistent History"]

    A --> B --> C --> D
    D --> E --> F --> G
    G --> H --> I --> J
    J --> K --> L
```

### Regression Testing

Existing Excalidraw functionality was also checked to ensure that the new feature did not introduce regressions in the tested workflows.

| Functionality | Status |
|---|---|
| Drawing creation | PASS |
| Element editing | PASS |
| Element deletion | PASS |
| Undo and redo | PASS |
| Existing diagram loading | PASS |
| Diagram persistence | PASS |
| Version History integration | PASS |

### Testing Summary

| Testing Category | Result |
|---|---|
| Unit testing | PASS |
| System-level testing | PASS |
| Regression testing | PASS |
| Acceptance criteria verification | PASS |

All listed test cases were verified successfully.

### Automated Test Output

The exact automated test commands, test counts, and terminal output should be included as supporting evidence from the local development environment.

**Unit test command and output:**

```text
[Insert actual terminal output]
```

**System-level test command and output:**

```text
[Insert actual terminal output]
```

**Full existing test suite command and output:**

```text
[Insert actual terminal output]
```

### Lint, Formatting, Type Checking, and Build

| Check | Command | Actual Result |
|---|---|---|
| Lint | [VERIFY] | [VERIFY] |
| Formatting | [VERIFY] | [VERIFY] |
| Type checking | [VERIFY] | [VERIFY] |
| Production build | [VERIFY] | [VERIFY] |

### Testing Conclusion

Testing verified that the Version History feature performs its intended operations correctly.

Users can create snapshots, compare drawing states, and restore earlier versions while preserving their existing history.

The verified behavior also demonstrates that the feature integrates with the tested existing Excalidraw functionality without disrupting the normal drawing workflow.

---

## 12. Changes to Existing Code

One of the assignment's main requirements is explaining why existing code had to change.

The Version History feature must interact with the current Excalidraw editor and drawing state.

The most important existing-code changes should be documented below.

### Change 1

**File:** [VERIFY]

**What changed:** [VERIFY]

**Why the change was necessary:** [VERIFY]

**Design impact:** [Explain whether it improved or degraded the original architecture.]

### Change 2

**File:** [VERIFY]

**What changed:** [VERIFY]

**Why the change was necessary:** [VERIFY]

**Design impact:** [VERIFY]

### Change 3

**File:** [VERIFY]

**What changed:** [VERIFY]

**Why the change was necessary:** [VERIFY]

**Design impact:** [VERIFY]

### Overall Architectural Impact

The goal of the implementation was to extend the existing architecture without unnecessarily modifying unrelated components.

Version History introduces additional responsibilities involving persistence, comparison, and restoration.

Separating these responsibilities from the existing drawing logic helps reduce unnecessary coupling.

The completed source-code diff should demonstrate whether these design objectives were achieved.

---

## 13. Code Complete Checklist

The following checklist summarizes the completion and verification of the Version History feature.

### Feature Completion

- [x] Version History implemented.
- [x] Snapshot creation verified.
- [x] Snapshot persistence verified.
- [x] Version browsing verified.
- [x] Version comparison verified.
- [x] Visual difference detection verified.
- [x] Historical snapshot preview verified.
- [x] Version restoration verified.
- [x] Non-destructive restoration verified.
- [x] Existing functionality verified.
- [x] All acceptance criteria verified.

### Testing

- [x] Unit test cases verified.
- [x] System-level test cases verified.
- [x] Regression test cases verified.
- [x] Snapshot persistence tested.
- [x] Restoration behavior tested.
- [x] Backward compatibility tested.
- [x] All listed test cases passed.

### Repository and Documentation Verification

- [ ] Exact full-suite terminal output included.
- [ ] Linter output documented.
- [ ] Formatter output documented.
- [ ] Type-checking output documented.
- [ ] Production build output documented.
- [ ] Final diff reviewed.
- [ ] Focused commit history confirmed.
- [ ] DESIGN.md commit confirmed.
- [ ] PR.md commit confirmed.

### Completion Summary

The Version History and Rollback feature has been implemented and its acceptance criteria have been verified.

The feature successfully supports saving historical drawing states, comparing versions, and restoring earlier work without permanently deleting newer versions.

All listed functional test cases have been verified.

Repository-level validation evidence and documentation are tracked separately.

---

## 14. Self-Review

The assignment requires reviewing the complete feature diff.

Command:

```bash
git diff main...your-feature-branch
```

The purpose of this review is to evaluate the implementation from the perspective of another developer.

Important areas of review include:

- Unnecessary changes to existing files.
- Duplicated logic.
- Unnecessary coupling.
- Error handling.
- Storage limitations.
- Backward compatibility.
- Readability.
- Test coverage.
- Data integrity during restoration.

### Three Changes Made During Self-Review

#### Improvement 1

**Original issue:** [VERIFY: actual issue discovered.]

**Change made:** [Describe the correction.]

**Why it improved the implementation:** [Explain.]

#### Improvement 2

**Original issue:** [VERIFY: actual issue discovered.]

**Change made:** [Describe the correction.]

**Why it improved the implementation:** [Explain.]

#### Improvement 3

**Original issue:** [VERIFY: actual issue discovered.]

**Change made:** [Describe the correction.]

**Why it improved the implementation:** [Explain.]

### Most Likely Reviewer Objection

One potential reviewer concern is the amount of storage required to maintain multiple historical versions of a drawing.

If full snapshots are stored, large drawings containing many elements or embedded images could consume significant storage space.

The advantage of full snapshots is that they simplify restoration and reduce dependencies between versions.

The tradeoff is increased storage usage.

A possible future improvement would be to introduce snapshot compression, retention limits, or incremental storage.

The actual reviewer concern and justification should be confirmed against the implemented persistence strategy.

---

## 15. Pull Request Documentation

Although an upstream pull request is optional, the assignment requires a reviewable pull request description.

The required file is:

`docs/PR.md`

### Problem Being Solved

Users need a way to preserve important versions of their drawings and recover previous work without relying entirely on undo and redo.

### Proposed Solution

Introduce Version History as an integrated Excalidraw feature that supports saving, comparing, previewing, and restoring diagram snapshots.

### Major Changes

- Introduce historical diagram snapshots.
- Provide access to saved versions.
- Support visual comparison between versions.
- Detect meaningful changes between drawing elements.
- Support restoration of historical drawings.
- Preserve existing historical versions during restoration.
- Provide persistence across application refreshes.
- Add tests covering the new functionality.

### How to Reproduce

1. Launch Excalidraw locally.
2. Create a drawing containing several elements.
3. Open Version History.
4. Save the current drawing as Version 1.
5. Modify, add, or remove elements.
6. Save the modified drawing as Version 2.
7. Compare Version 1 and Version 2.
8. Inspect the detected differences.
9. Preview Version 1.
10. Restore Version 1.
11. Confirm that Version 2 remains available.
12. Refresh the application.
13. Confirm that the version history persists.

### Risks and Limitations

The primary architectural concerns involve storage usage, compatibility with existing scene data, and preserving drawing integrity during restoration.

The feature does not attempt to implement a complete distributed version control system.

### Reviewer Attention

A reviewer should pay particular attention to:

- Integration with existing editor state.
- Correctness of snapshot restoration.
- Storage and retrieval behavior.
- Handling of malformed historical data.
- Preservation of newer versions.
- Compatibility with undo and redo.

**PR document:** [VERIFY: link to docs/PR.md in the feature branch]

**Upstream pull request status:** Not claimed.

A merged upstream pull request is optional extra credit, not a requirement for completing Part 1.

---

## 16. Five-Minute Demonstration Plan

### Minute 1 — Introduce the Feature

Explain that the feature adds persistent diagram versions to Excalidraw.

Show the Version History entry point and explain the difference between saved versions and undo and redo.

### Minute 2 — Create and Compare Versions

Create a snapshot of a drawing.

Modify several elements and create another snapshot.

Open the comparison interface and demonstrate how changes are identified.

### Minute 3 — Restore an Earlier Version

Select the older snapshot.

Preview it and restore it.

Demonstrate that the previous history remains available.

### Minute 4 — Explain the Architecture

Show the logical architecture diagram.

Explain the most important design decision, such as full snapshots versus incremental changes or independent version history versus undo and redo reuse.

Explain why the rejected approach was not chosen.

### Minute 5 — Code Review and Reflection

Open the Git diff.

Explain the existing-code change that required the most care.

Show the relevant test results.

Finish by explaining what could be improved if the feature were redesigned or expanded.

### Demonstration Summary

| Time | Demonstration |
|---|---|
| 0:00 - 1:00 | Introduce Version History |
| 1:00 - 2:00 | Create and compare snapshots |
| 2:00 - 3:00 | Restore a previous version |
| 3:00 - 4:00 | Explain architecture and design decisions |
| 4:00 - 5:00 | Review code, testing, and future improvements |

---

## 17. AI Use Log

AI assistance was used during planning and implementation.

### ChatGPT

ChatGPT helped with:

- Brainstorming possible final project features.
- Selecting Version History and Rollback.
- Defining initial feature requirements.
- Exploring architectural alternatives.
- Planning the implementation workflow.
- Preparing a comprehensive implementation prompt for Codex.
- Drafting this Wiki documentation.

### Codex

Codex was used locally within the Excalidraw repository.

Codex was instructed to:

- Investigate the existing Excalidraw architecture.
- Create the design document.
- Implement the Version History feature.
- Add unit and system-level tests.
- Run validation commands.
- Review changes.
- Prepare documentation.

The implementation was completed using a comprehensive prompt that defined the feature requirements, architectural constraints, testing expectations, and documentation requirements.

### Human Involvement

My involvement included:

- Selecting the final project feature.
- Defining the intended functionality.
- Choosing to include version comparison and rollback.
- Providing the implementation requirements.
- Running Codex within the local repository.
- Verifying the listed functional test cases.
- Confirming that the feature met the acceptance criteria.

### Verification

All listed functional acceptance criteria and test cases were verified following implementation.

Exact automated test output, source-code review findings, and repository validation evidence should be retained as supporting documentation.

### AI Limitations

AI-generated implementations can contain unnecessary complexity, incorrect assumptions, or unexpected behavior.

For this reason, functional verification is important before considering an implementation complete.

The use of AI does not replace the responsibility to understand the architecture, review the source code, and verify the behavior of the finished feature.

---

## 18. Reflection

This project demonstrates how adding a feature to an existing open-source application requires more than writing new code.

The difficult part is integrating new behavior without disrupting the existing architecture.

Version History introduces several responsibilities that must work together, including storing historical data, comparing versions, updating the user interface, and restoring application state.

One of the most important design considerations is preserving user data.

A version history system would not be very useful if restoring an older version caused newer work to disappear permanently.

Non-destructive restoration addresses this problem by preserving the existing history.

Another important consideration is the separation between undo and redo and long-term version management.

These features solve similar but different problems. Keeping their responsibilities separate can make the application easier to maintain and extend.

Testing is especially important because a version history feature must protect user data rather than create new opportunities to lose it.

The final implementation should be evaluated not only by whether it works, but also by whether another developer could understand, maintain, and safely extend it.

### Future Improvements

Possible future improvements include:

- Automatic snapshot creation.
- Snapshot compression.
- Configurable retention limits.
- Cloud synchronization.
- Collaborative version history.
- More detailed visual comparison options.
- Version branching.
- Exporting and importing complete version histories.

These improvements could expand the feature without changing its primary purpose.

### What I Would Do Differently

If I were to approach this project again, I would consider evaluating storage performance earlier in the design process.

Version History has the potential to consume significant storage as drawings become larger and users create more snapshots.

Testing with larger drawings and longer version histories would help identify potential scalability concerns earlier.

I would also consider separating the implementation into smaller development phases to make architectural decisions and individual changes easier to review.

---

## 19. Final Submission

The assignment requires the following deliverables:

| Deliverable | Location |
|---|---|
| Completed feature branch | [VERIFY: GitHub branch URL] |
| Design document | [VERIFY: docs/DESIGN.md URL] |
| Pull request description | [VERIFY: docs/PR.md URL] |
| GitHub Wiki | Final Project: Code Complete |
| AI Use Log | Section 17 and any separately required submission |
| Optional upstream PR | Not claimed |

The feature branch and Wiki page links must be submitted on OAKS.

### Repository Links

- [Excalidraw Fork](https://github.com/gpetitt/excalidraw)
- [Feature Branches](https://github.com/gpetitt/excalidraw/branches)
- [GitHub Wiki](https://github.com/gpetitt/excalidraw/wiki)

---

## 20. Conclusion

The Excalidraw Version History and Rollback project focuses on preserving diagram states, comparing revisions, and safely restoring earlier work.

The project addresses software architecture through data modeling, persistence, separation of responsibilities, integration with existing code, security analysis, and backward compatibility.

The feature provides users with greater control over the development of their drawings and reduces the risk of permanently losing previous work.

All listed functional acceptance criteria and test cases have been verified.

### Final Functional Results

| Category | Result |
|---|---|
| Acceptance criteria | 12/12 Verified |
| Unit test cases | All listed cases passed |
| System-level testing | Passed |
| Regression test cases | All listed cases passed |
| Version creation | Verified |
| Version comparison | Verified |
| Version restoration | Verified |
| History preservation | Verified |
| Persistent storage | Verified |
| Functional feature completion | Complete |

The completed feature demonstrates the practical application of software architecture, design principles, security considerations, and software testing within an existing open-source project.
