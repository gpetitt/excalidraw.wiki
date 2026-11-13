A7: Automated Testing
Course: CSCI 360 — Software Architecture, Security, and Testing (Fall 2026)  
Project: Excalidraw (my fork)  
Repository: https://github.com/gpetitt/excalidraw  
Assignment: Automated Testing and Test-Driven Development
Overview
For this assignment, I tested existing Excalidraw behavior instead of adding features. I measured the project's baseline coverage, wrote characterization tests for three Mermaid-related workflows, and reproduced a real upstream defect using a failing regression test. The Red–Green–Refactor work is documented separately so that the failing test and subsequent correction can be reviewed as distinct changes.
Part 1 — Find the Gaps: Baseline Coverage
I ran Excalidraw's existing Vitest suite with coverage enabled before adding characterization tests. The coverage report was saved to `docs/a7-coverage-before/` without changing production code or test configuration.
```powershell
yarn.cmd test:coverage --run --coverage.reportsDirectory=docs/a7-coverage-before --coverage.reportOnFailure
```
Baseline measurement	Result
Line coverage	66.45%
Branch coverage	82.22%
Passed tests	1,920
Failed tests	1
Skipped tests	47
Todo tests	1
Report	`docs/a7-coverage-before/index.html`
Run details	`docs/a7-coverage-before/README.md`
Full output	`docs/a7-coverage-before/run.log`
The coverage thresholds passed, but the overall command exited with code 1 because `exportToSvg > with a CJK font` timed out after 30 seconds. This failure is part of the baseline and should not be attributed to the new characterization tests.
Do I trust these numbers? They measure execution, not correctness. A line can be covered without an assertion verifying its result. The existing coverage scope also includes dependency/generated entries, so the overall percentages are not a clean measure of application-authored code alone. I will compare the final report using the same coverage configuration.
Part 2 — Characterize What Exists
I selected three important existing behaviors: conversion of Mermaid diagrams, Mermaid handling during clipboard paste, and automatic repair of invalid Mermaid definitions. I added nine characterization tests across three test files. The targeted run passed 30 out of 30 tests in those files, and TypeScript and lint checks passed. No production code was changed during this stage.
Component	Normal case	Boundary case	Failure or error case
Mermaid conversion	Successful conversion replaces the preview	Empty input clears the preview without parsing	Canvas export failure preserves the preview and reports an error
Clipboard paste	Plain-text paste bypasses Mermaid parsing	A Mermaid input of exactly 100,000 characters converts	Oversized input falls back to text
Mermaid auto-fix	First valid candidate is offered and applied	Candidate expansion stops at depth four	Failed candidates do not make a repair available
Test files:
`packages/excalidraw/components/TTDDialog/common.characterization.test.ts`
`packages/excalidraw/components/TTDDialog/MermaidToExcalidraw.characterization.test.tsx`
`packages/excalidraw/tests/clipboard.test.tsx` (new cases near line 650 at time of testing)
Evidence: `docs/a7-characterization-review.md` and `docs/a7-characterization-run.log`.
A7-Tests commit: 9734ee4e2ad4c07a4d2cb073c4c8db35fa879cc1 (created locally; not yet pushed when reported).
An early test fixture was incorrect: clipboard handling trims trailing whitespace, so padding the end of a diagram did not actually test the 100,000-character boundary. I corrected the fixture by placing padding inside the diagram, reran the tests, and confirmed they passed. This was a test-fixture mistake, not a production defect or evidence for the Red phase.
Part 3 — Red, Green, Refactor on a Real Defect
Defect: Mermaid line breaks appear as literal HTML tags
I reproduced upstream Excalidraw issue #10952. Mermaid labels can contain HTML-style line-break tags, but after conversion those tags remain visible in the resulting Excalidraw text instead of becoming actual line breaks.
Affected code: `convertMermaidToExcalidraw` in `packages/excalidraw/components/TTDDialog/common.ts` (around line 45 in the inspected version). The conversion path passes parser-produced labels into Excalidraw element conversion without normalizing `<br>` variants into newline characters.
Mermaid label input	Expected Excalidraw label	Observed Excalidraw label
`User Registration<br>Process`	`User Registration` followed by a newline and `Process`	Literal `<br>` remains
`User Registration<br/>Process`	Two lines	Literal `<br/>` remains
`User Registration<br />Process`	Two lines	Literal `<br />` remains
Red — Reproduce the bug
I added `packages/excalidraw/components/TTDDialog/common.regression.test.ts` (cases beginning near line 62 in the inspected version). The tests exercise real element conversion using the parser payload from the upstream issue rather than only checking a string-replacement helper.
Observed result: All three regression cases failed for the intended reason. Vitest exited with code 1 and three assertion failures. TypeScript and lint checks passed; no production code was changed.
```diff
- User Registration
- Process
+ User Registration<br>Process
```
Evidence: `docs/a7-red-review.md` and `docs/a7-red-failure.log`.
Red commit: Record the separate `A7-Red: Failing test for Mermaid line breaks` commit hash after committing the regression test and failure evidence. The Red commit had not been created at the last reported checkpoint.
Green — Correct the behavior
The smallest targeted correction is to normalize Mermaid HTML-style line-break tags into newline characters before labels become Excalidraw text elements. The implementation should handle `<br>`, `<br/>`, and `<br />` without enabling HTML rendering, changing unrelated text, or modifying the regression tests. The same three assertions must pass afterward, and the full test suite must be rerun with the pre-existing CJK timeout reported separately if it recurs.
Green evidence to record after execution: production diff, targeted regression results, full-suite results, TypeScript/lint results, and separate `A7-Green` commit link.
Refactor — Improve structure without changing behavior
After Green, assess whether the normalization logic should be isolated or named more clearly. Keep all characterization and regression tests unchanged, rerun them, and record the separate `A7-Refactor` commit. Any refactoring should improve readability or separation of responsibilities rather than introduce an unrelated change.
Refactor evidence to record after execution: code diff, unchanged test results, rationale, and separate `A7-Refactor` commit link.
Part 4 — What the Code Told Me: Testability and Design
The characterization work revealed several design considerations:
Observed testing consideration	Design connection	Possible improvement
Mermaid conversion involves parsing and canvas export, so a failure must preserve existing preview state	Low Coupling / Protected Variations: external conversion and export behavior should be isolated from preview state management	Use clear boundaries or injectable wrappers around parser/export dependencies
Clipboard paste normalizes whitespace before Mermaid detection, which affected the original boundary-test fixture	High Cohesion: input normalization and diagram classification have distinct responsibilities	Keep normalization behavior explicit and test its interaction with size checks
Auto-fix explores candidate definitions asynchronously and has a depth limit	Protected Variations: candidate generation and parser failures should not destabilize UI behavior	Isolate candidate selection from rendering and keep depth limits directly testable
These are design observations based on the reported tests; they are not claims that a particular GRASP violation has been conclusively proven.
Testing Evolution: Before and After
Measurement	Before characterization and fix	After full Red–Green–Refactor cycle
Line coverage	66.45%	Enter measured result from `docs/a7-coverage-after/`
Branch coverage	82.22%	Enter measured result from `docs/a7-coverage-after/`
Suite outcome	1,920 passed, 1 failed (CJK timeout), 47 skipped, 1 todo	Enter exact final run result
Report	`docs/a7-coverage-before/`	`docs/a7-coverage-after/`
A coverage increase would indicate that more code paths executed, not necessarily that the tests are better. The new tests use assertions on preview state, fallback behavior, repair selection, and converted labels, which provides stronger evidence than execution counts alone.
Upstream reporting: This defect was already reported in issue #10952. A new duplicate issue is unnecessary. After validating a fix against current upstream code, a targeted contribution or comment on the existing issue could be worthwhile.
Part 5 — Write-Up: Four Questions
1. What did testing tell me about how the project is built?
Mermaid handling is not confined to one function. The editor has a clipboard path, the dialog handles conversion and preview updates, and the auto-fix workflow tries alternative definitions after errors. Tests therefore need to check not only whether parsing succeeds, but also how the editor handles empty input, failed exports, oversized text, and unsuccessful repair attempts. These paths interact with UI state and external conversion behavior, which makes them more involved than simple utility functions.
2. What was the defect, how did I find it, and what was the smallest change that fixed it?
I reproduced an existing Excalidraw issue in which Mermaid line-break tags appeared literally in converted drawing labels. I wrote three regression cases for `<br>`, `<br/>`, and `<br />`, and all three failed with the expected label mismatch. The intended minimal correction is to normalize these tags to newline characters before element text is finalized. The actual code change and verified passing results will be documented with the Green commit.
3. Where did the AI assistant help, and where did it mislead me?
Codex helped inspect the code, identify characterization gaps, create tests, and capture the failing regression output. It also made a concrete test-fixture mistake: the initial paste-boundary test padded trailing whitespace, but clipboard handling trims that whitespace. The test therefore did not reach the intended size boundary. I corrected the fixture by moving padding inside the diagram and reran the tests. This showed why generated tests still need review: a test can look plausible while exercising the wrong input.
4. Which component would I least like to change without tests, and why?
I would be most cautious about changing Mermaid conversion. It transforms user-provided syntax into drawing elements and interacts with preview and error-handling behavior. A small label-conversion change can affect visible diagram content, while parser or export failures can leave the editor in an unexpected state. The characterization and regression tests give us a way to detect those changes before they reach users.
Part 6 — Two-Minute In-Class Demo
Show the `A7-Tests` commit and one characterization test, explaining its normal, boundary, and error assertions.
Show the `A7-Red` commit and `docs/a7-red-failure.log`; explain why all three line-break tests failed.
Show the `A7-Green` commit, the minimal normalization change, and the passing results.
Briefly show the `A7-Refactor` commit and before/after coverage reports.
Explain the AI fixture mistake involving clipboard whitespace trimming and how it was corrected.
Submission Evidence
Required item	Evidence or link
A7-Tests	9734ee4e2ad4c07a4d2cb073c4c8db35fa879cc1 — local commit, push required for public link
A7-Red	Add hash/link after separate failing-test commit
A7-Green	Add hash/link after minimal fix commit
A7-Refactor	Add hash/link after refactor commit
Coverage before	`docs/a7-coverage-before/`
Coverage after	`docs/a7-coverage-after/` after final run
Red failure evidence	`docs/a7-red-failure.log` (force-add if ignored)
Characterization evidence	`docs/a7-characterization-review.md`, `docs/a7-characterization-run.log`
Wiki page	`A7: Automated Testing` in the repository wiki
AI Use Log
Tools: ChatGPT and Codex.
How they helped: ChatGPT organized the assignment and wiki evidence. Codex inspected test coverage, ran the baseline suite, selected characterization gaps, wrote nine tests, ran TypeScript/lint checks, and reproduced the upstream Mermaid line-break issue with three failing regression assertions.
Specific error and correction: Codex initially used trailing whitespace to build a 100,000-character clipboard test fixture. Clipboard handling trimmed that whitespace, so the fixture did not test the intended boundary. The padding was moved inside the diagram, and the affected tests were rerun successfully.
Verification: The reported characterization run passed 30/30 tests, and the Red regression run failed all three intended cases. The baseline suite had a separate CJK font timeout. No passing Green or Refactor results are claimed without execution evidence.