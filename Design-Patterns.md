
# Design Patterns

**CSCI 360: Software Architecture, Security, and Testing**  
**Semester:** Fall 2026  
**Student:** Grant Petitt  
**Project:** Excalidraw  
**Branch:** feat/a8-design-patterns

---

# Part 1: Three Existing GoF Design Patterns

## Pattern 1: Command

**Classification:** Behavioral

### Source Files

- `packages/excalidraw/actions/manager.tsx`
- `packages/excalidraw/actions/types.ts`
- `packages/excalidraw/actions/actionHistory.tsx`
- `packages/excalidraw/components/App.tsx`

### Pattern Participants

| Participant | Role |
|---|---|
| App | Client |
| ActionManager | Invoker |
| Action | Command interface |
| Object returned by createUndoAction | Concrete command |
| Object returned by createRedoAction | Concrete command |
| History | Receiver |

### UML Design Class Diagram

```mermaid
classDiagram
    direction TB

    class App

    class ActionManager {
        +registerAction(action: Action) void
        +executeAction(action: T, source: ActionSource, value) void
    }

    class Action {
        <<interface>>
        +perform: ActionFn
    }

    class createUndoAction {
        <<function>>
    }

    class createRedoAction {
        <<function>>
    }

    class History {
        +undo(elements: SceneElementsMap, appState: AppState)
        +redo(elements: SceneElementsMap, appState: AppState)
    }

    App --> ActionManager : creates
    App ..> createUndoAction : calls
    App ..> createRedoAction : calls
    ActionManager --> Action : executes
    createUndoAction ..> Action : returns command
    createRedoAction ..> Action : returns command
    createUndoAction ..> History : receiver
    createRedoAction ..> History : receiver
```

### Code Example

The ActionManager dispatches an action through its perform function.

```typescript
this.updater(action.perform(elements, appState, value, this.app));
```

The App registers the undo and redo commands.

```typescript
this.actionManager.registerAction(createUndoAction(this.history));
this.actionManager.registerAction(createRedoAction(this.history));
```

### Problem Solved in Excalidraw

Excalidraw has many editing operations that can be triggered through buttons, keyboard shortcuts, and API calls.

The Command pattern prevents the ActionManager from needing to contain the implementation of every editing operation.

For example, undo and redo are represented by command objects that communicate with History. The ActionManager only needs to know how to execute an Action.

Without this pattern, adding new editing operations would require more changes to the central action management logic.

### Related GRASP Principles

- Controller
- Polymorphism
- Low Coupling
- High Cohesion

[View ActionManager](https://github.com/gpetitt/excalidraw/blob/feat/a8-design-patterns/packages/excalidraw/actions/manager.tsx)

---

## Pattern 2: Observer

**Classification:** Behavioral

### Source Files

- `packages/excalidraw/history.ts`
- `packages/common/src/emitter.ts`
- `packages/excalidraw/hooks/useEmitter.ts`
- `packages/excalidraw/actions/actionHistory.tsx`

### Pattern Participants

| Participant | Role |
|---|---|
| History | Subject |
| Emitter | Notification mechanism |
| HistoryChangedEvent | Event data |
| Subscriber | Observer callback type |
| useEmitter | React subscription hook |

### UML Design Class Diagram

```mermaid
classDiagram
    direction TB

    class History {
        +onHistoryChangedEmitter: Emitter
        +record(delta: StoreDelta) void
        +clear() void
    }

    class Emitter~T~ {
        +on(...handlers) UnsubscribeCallback
        +off(...handlers) void
        +trigger(...payload: T) Emitter
    }

    class HistoryChangedEvent {
        +isUndoStackEmpty: boolean
        +isRedoStackEmpty: boolean
    }

    class Subscriber~T~ {
        <<function type>>
    }

    class useEmitter {
        <<React hook>>
    }

    History *-- Emitter : owns
    History ..> HistoryChangedEvent : publishes
    Emitter --> Subscriber : notifies
    useEmitter ..> Emitter : subscribes
    useEmitter ..> Subscriber : supplies callback
```

### Code Example

History publishes information about its undo and redo stacks.

```typescript
this.onHistoryChangedEmitter.trigger(
  new HistoryChangedEvent(this.isUndoStackEmpty, this.isRedoStackEmpty),
);
```

### Problem Solved in Excalidraw

The undo and redo buttons need to reflect whether the user has any actions available to undo or redo.

Instead of directly controlling these buttons, History publishes an event when its stacks change.

React components subscribe through useEmitter and update their interface state when notified.

Without Observer, History would need to know more about the components that display its information. This would increase coupling between the editing history and the interface.

### Related GRASP Principles

- Low Coupling
- Indirection
- Protected Variations

[View History](https://github.com/gpetitt/excalidraw/blob/feat/a8-design-patterns/packages/excalidraw/history.ts)

[View Emitter](https://github.com/gpetitt/excalidraw/blob/feat/a8-design-patterns/packages/common/src/emitter.ts)

---

## Pattern 3: Adapter

**Classification:** Structural

### Source Files

- `excalidraw-app/data/versionHistory.ts`
- `excalidraw-app/tests/versionHistory.test.ts`

### Pattern Participants

| Participant | Role |
|---|---|
| VersionHistory | Client |
| HistoryStorage | Target interface |
| createHistoryStorage | Adapter factory |
| Returned HistoryStorage object | Adapter |
| idb-keyval | Adaptee |

### UML Design Class Diagram

```mermaid
classDiagram
    direction TB

    class VersionHistory {
        +list() Promise~Snapshot[]~
    }

    class HistoryStorage {
        <<type alias>>
        +read(id: string) Promise~unknown~
        +update(id: string, transform) Promise~void~
    }

    class createHistoryStorage {
        <<factory function>>
    }

    class idbKeyval["idb-keyval"] {
        <<module>>
        +createStore(dbName: string, storeName: string) UseStore
        +get(key: IDBValidKey, customStore) Promise
        +update(key: IDBValidKey, updater, customStore) Promise~void~
    }

    VersionHistory --> HistoryStorage : uses
    VersionHistory ..> createHistoryStorage : defaults to
    createHistoryStorage ..> HistoryStorage : creates adapter
    createHistoryStorage ..> idbKeyval : delegates
```

### Code Example

The storage adapter translates the application's storage operations into calls to idb-keyval.

```typescript
return {
  read: (id) => get(id, getStore()),
  update: (id, transform) => update(id, transform, getStore()),
};
```

### Problem Solved in Excalidraw

The Version History feature uses IndexedDB to store previous drawing states.

VersionHistory does not need to manage the database directly. It communicates through HistoryStorage while the adapter handles the underlying storage library.

This also improves testing because a different storage implementation can be supplied to simulate situations such as a failed database write.

Without the adapter, the version management logic would be more dependent on browser storage and harder to test independently.

### Related GRASP Principles

- Protected Variations
- Low Coupling
- Indirection

[View VersionHistory](https://github.com/gpetitt/excalidraw/blob/feat/a8-design-patterns/excalidraw-app/data/versionHistory.ts)

---

# Part 2: Identifying a Missing Design Pattern

## Missing Pattern: Strategy

**Classification:** Behavioral

### Target Component

`compareScenes`

### Source File

`excalidraw-app/data/versionComparison.ts`

### Existing Problem

Before the refactoring, compareScenes handled several different comparison rules inside its main algorithm.

These included:

- Movement
- Resizing
- Text modifications
- Style modifications
- Relationship changes
- Stacking order
- Image content
- Other element properties

Although the original implementation grouped some properties together, specialized comparison rules were still implemented directly inside compareScenes.

This meant that adding another specialized comparison rule could require changing the main comparison function.

### Selected Solution

The Strategy pattern was selected to separate the different comparison algorithms.

Each strategy determines whether a particular category of modification occurred.

All strategies follow the same ComparisonStrategy interface.

The main compareScenes function executes the strategies and collects their results.

### Strategy Responsibilities

| Component | Responsibility |
|---|---|
| ComparisonStrategy | Defines the common comparison contract |
| fieldStrategies | Detects changes to grouped element properties |
| createOrderStrategy | Detects changes to relative stacking order |
| createOtherStrategy | Detects remaining changes and image content differences |
| compareScenes | Coordinates comparison and produces the final result |

### GRASP Principle Violated

**High Cohesion**

The original comparison function was responsible for both coordinating the comparison and implementing specialized comparison algorithms.

These responsibilities could be separated to make the function easier to maintain.

### GRASP Principles Restored

**High Cohesion:** Each comparison strategy has a more focused responsibility.

**Polymorphism:** Different comparison behaviors use the same hasChanged interface.

**Protected Variations:** Specialized comparison algorithms can change without requiring substantial changes to the main comparison loop.

---

# Part 3: Strategy Pattern Implementation

## Implementation Status

Complete.

The Strategy pattern was implemented in the existing Version History comparison engine.

### Modified Files

- `excalidraw-app/data/versionComparison.ts`
- `excalidraw-app/tests/versionHistory.test.ts`

### Before Refactoring

The original compareScenes implementation directly evaluated property groups and stacking order.

```typescript
for (const kind of Object.keys(fields) as (keyof typeof fields)[]) {
  if (fields[kind].some((key) => !equal(a[key], b[key]))) {
    kinds.push(kind);
  }
}

if (reordered.has(element.id)) {
  kinds.push("order");
}
```

Additional conditional logic handled image content and other properties.

The main comparison function therefore needed to understand multiple different comparison algorithms.

### After Refactoring

A common Strategy interface was introduced.

```typescript
interface ComparisonStrategy {
  kind: ModificationKind;
  hasChanged: (before: ComparisonElement, after: ComparisonElement) => boolean;
}
```

Each strategy contains a modification category and a function that determines whether the corresponding change occurred.

### Strategy Composition

The implementation constructs the comparison strategies in a defined order.

```typescript
const strategies = [
  ...fieldStrategies,
  createOrderStrategy(
    older.elements.filter(({ id }) => after.has(id)),
    newer.elements.filter(({ id }) => before.has(id)),
  ),
  createOtherStrategy(older, newer),
];
```

The order strategy receives the elements shared by both versions. This prevents adding or removing an element from incorrectly appearing as a stacking order modification.

### Executing the Strategies

The comparison function now uses the same loop for all registered strategies.

```typescript
for (const strategy of strategies) {
  if (strategy.hasChanged(a, b)) {
    kinds.push(strategy.kind);
  }
}
```

The comparison function no longer needs a separate conditional for every specialized comparison behavior.

### UML Design Class Diagram

```mermaid
classDiagram
    direction TB

    class compareScenes {
        <<function>>
    }

    class ComparisonStrategy {
        <<interface>>
        +kind: ModificationKind
        +hasChanged(before: ComparisonElement, after: ComparisonElement) boolean
    }

    class fieldStrategies {
        <<collection>>
    }

    class createOrderStrategy {
        <<factory function>>
    }

    class createOtherStrategy {
        <<factory function>>
    }

    class ComparisonElement {
        <<type>>
    }

    compareScenes --> ComparisonStrategy : executes
    ComparisonStrategy ..> ComparisonElement : compares
    fieldStrategies --> ComparisonStrategy : contains
    createOrderStrategy ..> ComparisonStrategy : creates
    createOtherStrategy ..> ComparisonStrategy : creates
```

The implementation uses TypeScript functions and objects rather than introducing unnecessary class hierarchies.

### Before and After Comparison

| Before | After |
|---|---|
| Specialized rules were inside compareScenes. | Specialized rules are represented by strategies. |
| Different rules required separate conditionals. | All strategies use hasChanged. |
| Comparison coordination and rule implementation were mixed. | Coordination and rule implementation are separated. |
| Adding specialized behavior could expand the main comparison loop. | New strategies can use the existing execution loop. |

### Behavior Preserved

The refactoring preserves:

- Element matching by identifier.
- Added and removed element detection.
- Existing modification categories.
- Comparison category ordering.
- Relative stacking order detection.
- Image content comparison.
- Change counts and summaries.
- Scene settings comparison.

### Regression Testing

Additional regression coverage checks that:

- Stacking order and image content changes can be detected simultaneously.
- Identical image content is treated consistently even when file identifiers differ.

The Version History test suite passed after the Strategy implementation.

### What Is Now Easier to Change?

New comparison rules can be introduced as strategies without adding more specialized conditional logic to the main comparison loop.

### Implementation Commit

`2b700fa9ade6b547c3f3091ef7a5e84ff4a1df9e`

[A8: Apply Strategy to compareScenes](https://github.com/gpetitt/excalidraw/commit/2b700fa9ade6b547c3f3091ef7a5e84ff4a1df9e)

[View Updated Comparison Engine](https://github.com/gpetitt/excalidraw/blob/feat/a8-design-patterns/excalidraw-app/data/versionComparison.ts)

---

# Part 4: GRASP Refactoring

## Selected Principle: High Cohesion

### Target Class

VersionHistory

### Implementation Status

Complete.

### Source Files

- `excalidraw-app/data/versionHistory.ts`
- `excalidraw-app/data/versionRestoreSnapshots.ts`

### Existing Problem

VersionHistory.restore originally handled both restoration coordination and the construction of historical snapshots.

The method was responsible for:

- Preparing the historical drawing.
- Capturing the current drawing.
- Creating the outgoing backup.
- Creating the restored checkpoint.
- Generating the restoration summary.
- Performing the storage transaction.
- Checking whether the active drawing changed.
- Applying the restored drawing.
- Handling restoration failures.

Although these operations are related, preparing snapshot data is a different responsibility from coordinating a repository transaction.

### Before Refactoring

Snapshot preparation occurred directly inside VersionHistory.restore.

```typescript
const target = prepareRestore(version.scene);
const current = captureScene(editor);
const timestamp = Date.now();
```

The same method then constructed the backup and restored snapshots before continuing with the storage transaction.

### After Refactoring

The snapshot preparation responsibility was extracted into a new helper called prepareRestorationSnapshots.

VersionHistory.restore now delegates preparation to that helper.

```typescript
const { target, current, backup, restored } =
  prepareRestorationSnapshots(version, editor);

const updated = await this.append([backup, restored], version.id);
```

### New Module

`excalidraw-app/data/versionRestoreSnapshots.ts`

The new helper prepares the target scene, captures the current scene, constructs the backup and restored snapshots, and returns the prepared restoration data.

The helper uses the existing snapshot and comparison modules.

A separate module was selected to avoid introducing a circular dependency between snapshot preparation and comparison.

### Responsibilities After Refactoring

| Component | Responsibility |
|---|---|
| prepareRestorationSnapshots | Prepares restoration data and constructs historical records |
| VersionHistory.restore | Coordinates the transaction and restoration workflow |
| versionSnapshots.ts | Provides existing snapshot capture and preparation utilities |
| versionComparison.ts | Produces comparison information for the restoration summary |
| HistoryStorage | Provides persistent storage operations |

### UML Design Class Diagram

```mermaid
classDiagram
    direction TB

    class VersionHistory {
        +restore(version, editor, isCurrent) Promise
        +append(entries, versionId) Promise
    }

    class prepareRestorationSnapshots {
        <<function>>
        +prepareRestorationSnapshots(version: Snapshot, editor: SnapshotEditor)
    }

    class Snapshot {
        <<type>>
    }

    class SnapshotEditor {
        <<type>>
    }

    class HistoryStorage {
        <<type alias>>
        +read(id: string) Promise~unknown~
        +update(id: string, transform) Promise~void~
    }

    VersionHistory --> HistoryStorage : uses
    VersionHistory ..> prepareRestorationSnapshots : delegates
    prepareRestorationSnapshots ..> Snapshot : constructs
    prepareRestorationSnapshots ..> SnapshotEditor : captures scene
```

### Behavior Preserved

The refactoring preserves the existing restoration behavior.

- Drawing identity is checked.
- The outgoing drawing is backed up.
- Both new historical records are stored together.
- Unexpected drawing changes are detected.
- The active drawing remains unchanged if storage fails.
- Newly created restoration records are discarded if drawing drift is detected.
- The outgoing backup remains recoverable if applying the restored scene fails.

### Explanation of the GRASP Improvement

Snapshot preparation was moved from VersionHistory.restore into prepareRestorationSnapshots. This improves High Cohesion because the new helper focuses on constructing restoration data while VersionHistory remains responsible for storage transactions, editor updates, and failure recovery.

### Implementation Commit

`18310ebcf403e12d2f42c3108e7a56e1ad66650b`

[A8-GRASP: Refactor VersionHistory to apply High Cohesion](https://github.com/gpetitt/excalidraw/commit/18310ebcf403e12d2f42c3108e7a56e1ad66650b)

[View Restoration Helper](https://github.com/gpetitt/excalidraw/blob/feat/a8-design-patterns/excalidraw-app/data/versionRestoreSnapshots.ts)

[View Updated VersionHistory](https://github.com/gpetitt/excalidraw/blob/feat/a8-design-patterns/excalidraw-app/data/versionHistory.ts)

---

# Part 5: Relationship Between GoF and GRASP

GoF design patterns and GRASP principles both help developers organize code so that it is easier to maintain and change. GRASP focuses on deciding which components should be responsible for different tasks, while GoF patterns provide established ways to organize those responsibilities. An example from my Excalidraw project is the comparison engine. High Cohesion helped identify that the main comparison function was responsible for too many specialized comparison rules. The Strategy pattern provided a way to separate those rules while allowing them to work through the same interface. GRASP helped identify the design problem and Strategy provided a solution that could be implemented in the code.

---

# Part 6: In-Class Presentation

## Two-Minute Presentation Plan

### 0:00 - 0:45: Existing Command Pattern

One of the patterns I found in Excalidraw was the Command pattern.

Excalidraw has an ActionManager that executes different editing operations. Instead of putting all of the editing logic inside the manager, each action provides its own perform function.

For example, undo and redo are registered as separate command objects that communicate with the History class.

This makes it easier to add editing operations without rewriting the ActionManager.

### 0:45 - 1:30: Strategy Implementation

For my implementation, I chose the comparison engine from my Version History feature.

Originally the comparison function contained several different rules for detecting changes between drawings.

I implemented the Strategy pattern so that these comparison rules now use the same interface.

The main comparison function loops through the strategies instead of handling every specialized rule directly.

Show the Strategy commit diff during this explanation.

### 1:30 - 1:50: GRASP Refactoring

For my separate GRASP refactoring, I focused on High Cohesion.

I moved snapshot preparation out of VersionHistory.restore and into a separate helper.

This allows the restoration method to focus more on coordinating the transaction and updating the editor.

### 1:50 - 2:00: Final Improvement

The main improvement is that individual comparison rules and snapshot preparation logic can now be changed more independently without expanding the main coordination functions.

---

# Testing and Validation

Both refactorings were tested independently.

The full application test suite was also executed after implementation to verify that the changes did not introduce regressions.

## Feature Tests

```powershell
yarn.cmd test:app --run versionHistory
```

| Category | Result |
|---|---|
| Test files | 2 passed |
| Feature tests | 11 passed |
| Failed tests | 0 |
| Strategy validation | PASS |
| GRASP validation | PASS |

The feature tests passed after each implementation change.

## Full Application Test Suite

```powershell
yarn.cmd test:app --run --maxWorkers=3 --minWorkers=3
```

| Category | Result |
|---|---|
| Test files | 131 passed |
| Tests passed | 1,944 |
| Tests failed | 0 |
| Tests skipped | 47 |
| Todo tests | 1 |
| Overall result | PASS |

The skipped and todo tests are not included in the passing test count.

## TypeScript Validation

```powershell
yarn.cmd test:typecheck
```

**Result:** PASS

Type checking passed after both implementation changes.

## ESLint Validation

```powershell
yarn.cmd test:code
```

**Result:** PASS

No ESLint warnings or errors were reported.

## Scoped ESLint Validation

```powershell
yarn.cmd eslint --max-warnings=0 excalidraw-app/data/versionComparison.ts excalidraw-app/data/versionHistory.ts excalidraw-app/data/versionRestoreSnapshots.ts excalidraw-app/tests/versionHistory.test.ts
```

**Result:** PASS

## Formatting Validation

```powershell
node_modules/.bin/prettier.cmd --check excalidraw-app/data/versionComparison.ts excalidraw-app/data/versionHistory.ts excalidraw-app/data/versionRestoreSnapshots.ts excalidraw-app/tests/versionHistory.test.ts docs/A8-Design-Patterns.md
```

**Result:** PASS

## Production Build

```powershell
yarn.cmd build:app
```

**Result:** PASS

The production application and service worker were generated successfully.

The build produced non-blocking warnings involving font paths, mixed imports, and generated chunk sizes.

## Git Diff Validation

```powershell
git diff --check
git diff --check e13bf7868 HEAD
```

**Result:** PASS

## Mermaid Diagram Validation

The three existing-pattern diagrams committed in the assignment documentation were parsed successfully using Mermaid 11.12.2.

## Development Issues Encountered

The initial feature test attempt encountered a sandbox file-access error. Running the same command outside the sandbox resolved the issue.

The initial formatting command also attempted to process existing coverage reports and exhausted the available Node.js heap. Running Prettier directly against the assignment files resolved this issue.

Neither issue prevented the final validation from passing.

## Comparison With Previous Project Results

| Validation | Before A8 | After A8 |
|---|---|---|
| Feature tests passed | 10 | 11 |
| Full suite tests passed | 1,943 | 1,944 |
| Test files passed | 131 | 131 |
| Failed tests | 0 | 0 |
| TypeScript | PASS | PASS |
| ESLint | PASS | PASS |
| Production build | PASS | PASS |

The refactorings preserved the existing Version History functionality and introduced additional regression coverage.

---

# AI Use Log

## Tools Used

- ChatGPT
- Codex

## AI Assistance

| Activity | AI Contribution | Verification |
|---|---|---|
| Pattern identification | Examined existing architecture and identified Command, Observer, and Adapter. | Compared pattern participants against source files. |
| Strategy implementation | Refactored comparison rules behind a shared interface. | Reviewed changes and executed feature tests. |
| GRASP implementation | Extracted restoration snapshot preparation into a separate module. | Reviewed responsibilities and executed restoration tests. |
| Regression testing | Added coverage for stacking order and image comparison. | Executed feature and full application test suites. |
| UML documentation | Generated Mermaid design class diagrams. | Parsed the three existing-pattern diagrams using Mermaid. |
| Wiki documentation | Organized the assignment into its six required parts. | Compared implementation details against committed documentation. |

## Human Involvement

I selected the Excalidraw project and the Version History feature as the basis for the assignment.

I provided the assignment requirements and used Codex within the local repository to implement the two refactorings.

The completed work was committed to a separate assignment branch.

## Reflection on AI Use

AI was useful for identifying patterns within an existing codebase and implementing focused refactorings.

However, the original behavior still needed to be preserved. Automated testing was important because changes to comparison or restoration logic could affect the existing Version History functionality.

---

# Submission Requirements

| Requirement | Status |
|---|---|
| Three existing GoF patterns identified | Complete |
| UML diagrams for all three patterns | Complete |
| Existing source code examples | Complete |
| Explanation of each pattern | Complete |
| Missing pattern identified | Complete |
| Missing pattern implemented | Complete |
| Separate Strategy commit | Complete |
| Separate GRASP refactoring | Complete |
| Separate GRASP commit | Complete |
| Feature tests | PASS |
| Full application test suite | PASS |
| Production build | PASS |
| Diagram source committed under docs | Complete |
| GoF and GRASP comparison | Complete |
| Presentation plan | Complete |
| AI Use Log | Complete |

---

# Submission Links

## Repository

[Excalidraw Fork](https://github.com/gpetitt/excalidraw)

## Assignment Branch

[feat/a8-design-patterns](https://github.com/gpetitt/excalidraw/tree/feat/a8-design-patterns)

## Strategy Implementation Commit

[2b700fa9ade6b547c3f3091ef7a5e84ff4a1df9e](https://github.com/gpetitt/excalidraw/commit/2b700fa9ade6b547c3f3091ef7a5e84ff4a1df9e)

## GRASP Refactoring Commit

[18310ebcf403e12d2f42c3108e7a56e1ad66650b](https://github.com/gpetitt/excalidraw/commit/18310ebcf403e12d2f42c3108e7a56e1ad66650b)

## Documentation and Diagram Source

[A8-Design-Patterns.md](https://github.com/gpetitt/excalidraw/blob/feat/a8-design-patterns/docs/A8-Design-Patterns.md)

## Test Source

[Version History Tests](https://github.com/gpetitt/excalidraw/blob/feat/a8-design-patterns/excalidraw-app/tests/versionHistory.test.ts)

---

# Conclusion

This assignment demonstrates how existing design patterns and GRASP principles can improve the organization of a software application.

The Command pattern separates editing operations from the action manager.

The Observer pattern keeps the interface synchronized with changes to editing history.

The Adapter pattern separates version management from the underlying storage library.

The implemented Strategy pattern separates specialized comparison algorithms from the main comparison function.

The separate High Cohesion refactoring improves restoration by separating snapshot preparation from transaction coordination.

Both refactorings were implemented in separate commits and passed the documented feature tests, full application test suite, type checking, linting, formatting checks, and production build.

The final result is a more maintainable Version History implementation that preserves its existing functionality.
