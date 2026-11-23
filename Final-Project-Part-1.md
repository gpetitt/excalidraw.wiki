
# Final Project: Code Complete

**CSCI 360: Software Architecture, Security, and Testing**  
**Fall 2026**  
**Project:** Excalidraw Version History and Rollback  
**Repository:** https://github.com/gpetitt/excalidraw  
**Feature Branch:** [VERIFY: branch name]  
**Student:** [Your name]

---

## 1. Project Overview

For my final project, I worked on adding a Version History and Rollback feature to Excalidraw, an open-source drawing and diagramming application.

The purpose of this feature is to let users save different versions of their drawings, compare changes between versions, and restore earlier work.

Excalidraw already has undo and redo functionality, but version history is intended to serve a different purpose. Undo and redo help users reverse recent actions, while saved versions allow users to return to important points in a drawing's development.

The feature was designed around three main capabilities:

1. **Version Management:** Save, organize, and retrieve previous versions of a drawing.
2. **Version Comparison:** Compare two snapshots and identify changes between them.
3. **Version Restoration:** Restore an earlier snapshot without permanently deleting newer history.

The goal was to make these capabilities part of the existing Excalidraw application rather than build a separate tool.

**Implementation status:** Codex completed an implementation pass. The exact behavior and verification results are documented below and must be confirmed against the finished branch.

---

## 2. Feature Scope

The assignment requires a substantial feature that satisfies five conditions.

| Requirement | How This Project Addresses It |
|---|---|
| Modify existing files | Version History requires integration with Excalidraw's existing UI and drawing state. |
| Make a real architectural decision | The design evaluates snapshot storage, history management, and restoration strategies. |
| Extend public functionality | The feature introduces user-facing version management and comparison capabilities. |
| Test at two levels | Unit tests and a system-level user workflow are required. |
| Be substantial enough for review | The feature spans data management, persistence, comparison logic, UI integration, and restoration. |

The completed implementation must be checked against these requirements, particularly the actual existing files changed and tests executed.

### Why This Is a Substantial Feature

This project involves more than adding a button or changing a single function.

Version History requires the application to preserve historical drawing states, compare complex diagram elements, manage stored data, and restore scenes safely.

These responsibilities create architectural challenges involving state management, persistence, data integrity, and backward compatibility.

---

## 3. Feature Requirements and Acceptance Criteria

The following acceptance criteria define the intended behavior.

| ID | Acceptance Criterion | Verification |
|---|---|---|
| AC1 | Users can create a snapshot of their current drawing. | [VERIFY] |
| AC2 | Saved snapshots remain available after refreshing the browser. | [VERIFY] |
| AC3 | Users can browse previously saved versions. | [VERIFY] |
| AC4 | Users can name or rename saved versions. | [VERIFY] |
| AC5 | Users can preview an earlier version without changing the active drawing. | [VERIFY] |
| AC6 | Users can compare two saved versions. | [VERIFY] |
| AC7 | Added, removed, moved, and modified elements are identified. | [VERIFY] |
| AC8 | Users can see a visual representation of the differences. | [VERIFY] |
| AC9 | Users can restore an earlier version. | [VERIFY] |
| AC10 | Restoring an earlier version preserves later versions. | [VERIFY] |
| AC11 | Existing Excalidraw functionality continues to work. | [VERIFY] |
| AC12 | Unit tests and at least one system-level test pass. | [VERIFY] |

### Deliberate Exclusions

The initial project is not intended to recreate Git or provide a complete cloud-based version control platform.

The proposed scope excludes:

- Git-style branching and merging.
- Multi-user merge conflict resolution.
- A dedicated remote version history server.
- Automatic synchronization between devices.
- A complete replacement for Excalidraw's undo and redo system.

These exclusions keep the project focused on diagram snapshots, comparison, and restoration.

[VERIFY: Confirm these exclusions match the implemented feature.]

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

Restoration is intended to be non-destructive.

When a user restores an older snapshot, the system should preserve the previous current state and create a new history entry representing the restoration.

This allows users to recover earlier work without permanently losing later changes.

---

## 5. Logical Architecture

The following diagram shows the proposed logical separation of responsibilities.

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

**Implementation note:** This is the intended logical architecture. It should be updated to match the actual modules created by Codex.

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

**Approach A: Full Snapshots**

Each version stores the drawing state at a particular point in time.

Advantages:

- Simpler restoration.
- Easier to reason about.
- Versions are less dependent on one another.
- Easier to test.

Disadvantages:

- Higher storage usage.
- Potential duplication of diagram data.

**Approach B: Incremental Changes**

Each version stores only changes made since an earlier version.

Advantages:

- Potentially lower storage usage.
- Efficient for small edits.

Disadvantages:

- More complicated reconstruction.
- Greater dependency between versions.
- More difficult corruption recovery.
- More complicated testing.

**Selected approach:** [VERIFY]

**Rejected approach and justification:** [VERIFY using docs/DESIGN.md]

### Decision 2: Existing Undo/Redo vs. Independent Version History

**Approach A: Reuse Undo/Redo**

This could reduce duplicated state-management logic.

However, undo/redo history is intended for recent editing operations and may not provide the persistence and historical management required for named versions.

**Approach B: Independent Version History**

This separates long-term snapshots from short-term editing history.

Advantages:

- Clear separation of responsibilities.
- Independent snapshot retention.
- Easier to support named versions.
- Reduced dependence on undo stack behavior.

Disadvantages:

- Additional storage and management logic.
- More integration work.

**Selected approach:** [VERIFY]

**Reason for rejecting the alternative:** [VERIFY]

### Decision 3: Destructive vs. Non-Destructive Restoration

**Approach A: Destructive Restoration**

Replace the current drawing with the older state and discard newer versions.

This is simpler, but it risks losing later work.

**Approach B: Non-Destructive Restoration**

Restore the selected snapshot while preserving the existing history.

This allows users to return to an older version without permanently losing newer versions.

**Preferred design:** Non-destructive restoration.

**Actual implementation:** [VERIFY]

### Design Revisions During Implementation

[Describe any decisions that changed after implementation began. If no revisions were needed, explain that and provide supporting evidence.]

---

## 7. GRASP Principles and Design Patterns

### High Cohesion

Each component should have a focused responsibility.

For example, comparison logic should determine differences between snapshots rather than manage UI rendering or browser storage.

### Low Coupling

The comparison engine should not depend directly on UI components.

Separating storage, comparison, and presentation makes the system easier to modify and test.

### Information Expert

Components should perform operations using the information they are responsible for managing.

For example, snapshot management is a natural location for operations involving saved versions.

### Controller

A history management layer can coordinate user requests without placing all application logic inside UI event handlers.

### Protected Variations

A storage abstraction can reduce the impact of future changes to the persistence mechanism.

### Pure Fabrication

A dedicated comparison service may be appropriate because diagram comparison is a separate technical responsibility that does not naturally belong to a visual element.

**Implementation verification:** [Identify which principles are demonstrated by actual modules and functions.]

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

### STRIDE Considerations

| Threat | Potential Risk | Intended Countermeasure |
|---|---|---|
| Spoofing | Confusion about which drawing a version belongs to | Associate versions with a defined diagram identity |
| Tampering | Corrupted or modified snapshot data | Validate stored data before loading |
| Repudiation | Unclear history of restoration actions | Preserve timestamps and restoration records |
| Information Disclosure | Historical versions expose previously removed content | Keep access consistent with existing application storage boundaries |
| Denial of Service | Large histories consume excessive storage | Handle storage failures and consider retention limits |
| Elevation of Privilege | Unsafe interpretation of imported data | Use existing trusted scene-loading mechanisms and avoid executing stored content |

These are identified risks and proposed controls. The completed implementation must be checked to determine which controls are actually enforced.

### Security Impact

The main security concern is preserving the integrity and confidentiality of saved diagram data.

Version History should not bypass Excalidraw's existing data validation or introduce unnecessary external services.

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

**Actual backward compatibility results:** [VERIFY]

**Known limitations:** [VERIFY]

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

---

## 11. Implementation and Testing

Testing is necessary because Version History changes application state and must preserve historical data correctly.

### Unit Testing

Unit tests should verify individual responsibilities, including:

- Snapshot creation.
- Snapshot retrieval.
- Snapshot renaming.
- Snapshot deletion.
- Version persistence.
- Added and removed element detection.
- Moved and modified element detection.
- Comparison of identical versions.
- Empty diagram handling.
- Restoration behavior.
- Invalid or corrupted stored data.

### System-Level Testing

At least one test must exercise the feature through the application.

The intended workflow is:

1. Open Excalidraw.
2. Create a drawing.
3. Save the first version.
4. Modify the drawing.
5. Save the second version.
6. Open Version History.
7. Compare the two versions.
8. Confirm the expected changes appear.
9. Restore the first version.
10. Confirm the drawing matches the restored version.
11. Confirm the second version still exists.

### Actual Test Results

**Unit test command:**

```bash
[VERIFY: exact command]
```

**Unit test output:**

```text
[PASTE ACTUAL TERMINAL OUTPUT]
```

**System-level test command:**

```bash
[VERIFY: exact command]
```

**System-level test output:**

```text
[PASTE ACTUAL TERMINAL OUTPUT]
```

**Full existing test suite command:**

```bash
[VERIFY: exact command]
```

**Full suite output:**

```text
[PASTE ACTUAL TERMINAL OUTPUT]
```

### Lint, Format, Type Checking, and Build

| Check | Command | Actual Result |
|---|---|---|
| Lint | [VERIFY] | [VERIFY] |
| Formatting | [VERIFY] | [VERIFY] |
| Type checking | [VERIFY] | [VERIFY] |
| Production build | [VERIFY] | [VERIFY] |

Any failing tests must be reported, including whether they were pre-existing failures or introduced by this feature.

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

---

## 13. Code Complete Checklist

| Requirement | Status |
|---|---|
| Feature works in the running application | [VERIFY] |
| Acceptance criteria satisfied | [VERIFY] |
| Unit tests pass | [VERIFY] |
| System-level test passes | [VERIFY] |
| Full existing test suite passes | [VERIFY] |
| Linter passes | [VERIFY] |
| Formatter passes | [VERIFY] |
| No unrelated code changes | [VERIFY] |
| No debugging artifacts committed | [VERIFY] |
| Documentation updated | [VERIFY] |
| Focused commit history | [VERIFY] |
| `docs/DESIGN.md` committed | [VERIFY] |
| `docs/PR.md` committed | [VERIFY] |

---

## 14. Self-Review

The assignment requires reviewing the complete feature diff.

Command:

```bash
git diff main...your-feature-branch
```

### Three Changes Made During Self-Review

**1. [VERIFY: first actual improvement]**

Original issue: [Describe what was found.]

Change made: [Describe the correction.]

Why it improved the implementation: [Explain.]

**2. [VERIFY: second actual improvement]**

Original issue: [Describe.]

Change made: [Describe.]

Why it improved the implementation: [Explain.]

**3. [VERIFY: third actual improvement]**

Original issue: [Describe.]

Change made: [Describe.]

Why it improved the implementation: [Explain.]

### Most Likely Reviewer Objection

**Potential objection:** [Identify the actual part of the implementation most likely to concern a maintainer.]

**Reason for the chosen implementation:** [Explain the tradeoff and why the chosen approach was appropriate.]

**Possible future improvement:** [Explain what could be changed later.]

---

## 15. Pull Request Documentation

Although an upstream pull request is optional, the assignment requires a reviewable pull request description.

The required file is:

`docs/PR.md`

It should include:

- The problem being solved.
- Relevant issue number, if any.
- Overview of the implementation.
- Important architectural changes.
- Testing commands and results.
- Instructions to reproduce the feature.
- Deliberate exclusions.
- Risks and backward compatibility.
- Areas needing reviewer attention.

**PR document:** [VERIFY: link to docs/PR.md in the feature branch]

**Upstream pull request status:** Not claimed.

A merged upstream pull request is optional extra credit, not a requirement for completing Part 1.

---

## 16. Five-Minute Demonstration Plan

### Minute 1 — Introduce the Feature

Explain that the feature adds persistent diagram versions to Excalidraw.

Show the Version History entry point and explain the difference between saved versions and undo/redo.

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

Explain the most important design decision, such as full snapshots versus incremental changes or independent version history versus undo/redo reuse.

Explain why the rejected approach was not chosen.

### Minute 5 — Code Review and Reflection

Open the Git diff.

Explain the existing-code change that required the most care.

Show the relevant test results.

Finish by explaining what could be improved if the feature were redesigned or expanded.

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
- Preparing an implementation prompt for Codex.
- Drafting this Wiki documentation.

### Codex

Codex was instructed to:

- Investigate the existing Excalidraw architecture.
- Create the design document.
- Implement the Version History feature.
- Add unit and system-level tests.
- Run validation commands.
- Review changes.
- Prepare documentation.

**Actual Codex execution summary:** [VERIFY: paste or summarize the final Codex report.]

**Human review and verification:** [Describe what you personally reviewed, tested, changed, or approved.]

**AI-generated code or documentation limitations:** [Record any remaining limitations or corrections.]

---

## 18. Reflection

This project demonstrates how adding a feature to an existing open-source application requires more than writing new code.

The difficult part is integrating new behavior without disrupting the existing architecture.

Version History introduces several responsibilities that must work together, including storing historical data, comparing versions, updating the user interface, and restoring application state.

The main architectural lesson is that a feature should be designed around clear responsibilities and the existing system's constraints.

Testing is especially important because a version history feature must protect user data rather than create new opportunities to lose it.

The final implementation should be evaluated not only by whether it works, but also by whether another developer could understand, maintain, and safely extend it.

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
| Optional upstream PR | [Only if applicable] |

The feature branch and Wiki page links must be submitted on OAKS.

### Repository Links

- [Excalidraw Fork](https://github.com/gpetitt/excalidraw)
- [Feature Branch](https://github.com/gpetitt/excalidraw/branches)
- [GitHub Wiki](https://github.com/gpetitt/excalidraw/wiki)

---

## Conclusion

The Excalidraw Version History and Rollback project focuses on preserving diagram states, comparing revisions, and safely restoring earlier work.

The project addresses software architecture through data modeling, persistence, separation of responsibilities, integration with existing code, security analysis, and backward compatibility.

The completed feature, design documentation, automated tests, and self-review together provide the evidence required for the CSCI 360 Final Project Part 1: Code Complete assignment.
