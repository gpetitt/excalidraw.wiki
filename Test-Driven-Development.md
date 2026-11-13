
# A7: Automated Testing

**Course:** CSCI 360 – Software Architecture, Security, and Testing  
**Project:** Excalidraw  
**Repository:** https://github.com/gpetitt/excalidraw

## Part 1: Find the Gaps

I ran Excalidraw's existing test suite using Vitest with coverage enabled. My goal was to measure the starting coverage before adding any tests or modifying production code.

### Baseline Coverage

| Metric | Result |
| --- | --- |
| Line coverage | 66.45% |
| Branch coverage | 82.22% |
| Tests passed | 1,920 |
| Tests failed | 1 |
| Tests skipped | 47 |
| Tests marked todo | 1 |

**Coverage command:**

```powershell
yarn.cmd test:coverage --run --coverage.reportsDirectory=docs/a7-coverage-before --coverage.reportOnFailure
```

The baseline coverage report was saved in `docs/a7-coverage-before/`.

One existing test, `exportToSvg > with a CJK font`, timed out after 30 seconds. The coverage thresholds passed, but the overall command exited with code 1.

### Do I Trust These Numbers?

I trust these numbers as a measurement of code execution, but not as proof that the project is fully tested.

A test can execute a function without checking whether the result is correct. The coverage configuration also includes dependency and generated-code entries, so the percentages do not represent application code alone.

For this assignment, I focused on writing tests with meaningful assertions rather than simply increasing coverage.

## Part 2: Characterize What Exists

I selected three areas of Excalidraw that are important to Mermaid diagram conversion.

The purpose of characterization testing was to document how the existing code behaves before making changes.

I added nine characterization tests covering normal behavior, boundary conditions, and error handling.

### Component 1: Mermaid Conversion

**Production file:** `packages/excalidraw/components/TTDDialog/common.ts`

**Test file:** `packages/excalidraw/components/TTDDialog/common.characterization.test.ts`

This component converts Mermaid diagrams into Excalidraw elements.

I tested three behaviors:

1. **Normal:** A successful conversion replaces the existing preview.
2. **Boundary:** Empty input clears the preview without calling the parser.
3. **Error:** If exporting fails, the existing preview is preserved and an error is reported.

This component matters because users depend on the conversion process to turn Mermaid syntax into editable drawings.

### Component 2: Mermaid Clipboard Paste

**Test file:** `packages/excalidraw/tests/clipboard.test.tsx`

This component handles Mermaid content pasted into Excalidraw.

I tested three behaviors:

1. **Normal:** Plain-text paste bypasses Mermaid parsing.
2. **Boundary:** A Mermaid input containing exactly 100,000 characters can be converted.
3. **Error:** Oversized Mermaid input falls back to text instead of being converted.

This component matters because clipboard input comes from outside the application and must be handled consistently.

### Component 3: Mermaid Automatic Correction

**Production file:** `packages/excalidraw/components/TTDDialog/MermaidToExcalidraw.tsx`

**Test file:** `packages/excalidraw/components/TTDDialog/MermaidToExcalidraw.characterization.test.tsx`

This component helps users correct Mermaid diagrams that cannot be converted successfully.

I tested three behaviors:

1. **Normal:** The component offers the first valid correction and applies it when selected.
2. **Boundary:** The correction process stops expanding candidates at depth four.
3. **Error:** When all candidates fail, the correction option remains unavailable.

This component matters because automatic correction involves several possible outcomes, and changes to its logic could accidentally affect how users' diagrams are processed.

### Characterization Test Results

All 30 tests across the three selected test files passed, including the nine new characterization tests.

TypeScript and lint checks also passed.

No production code was changed during this phase.

**A7-Tests commit:**

`9734ee4e2ad4c07a4d2cb073c4c8db35fa879cc1`

Commit message:

`A7-Tests: Characterize Mermaid conversion components`

### Testing Challenge

One problem I encountered involved clipboard whitespace handling.

The first test fixture placed padding at the end of the Mermaid input. However, the clipboard handler automatically trims trailing whitespace, so the parser never received the intended boundary-sized input.

I corrected the fixture by moving the padding inside the diagram.

This was a problem with the test setup, not a production defect.

## Part 3: Red, Green, Refactor

### Defect: Mermaid Line Breaks Are Not Converted Correctly

I reproduced an existing Excalidraw bug documented in upstream issue #10952:

https://github.com/excalidraw/excalidraw/issues/10952

The problem occurs when Mermaid labels contain HTML-style line-break tags.

For example, a label containing:

```text
User Registration<br>Process
```

should be converted into a label displayed on two lines:

```text
User Registration
Process
```

Instead, Excalidraw leaves the literal `<br>` tag visible in the converted label.

### Red Phase: Reproducing the Bug

**Affected function:** `convertMermaidToExcalidraw`

**Production file:** `packages/excalidraw/components/TTDDialog/common.ts`

**Regression test file:** `packages/excalidraw/components/TTDDialog/common.regression.test.ts`

I added regression tests for three line-break formats:

- `<br>`
- `<br/>`
- `<br />`

The tests exercise element conversion using parser-produced data based on the upstream issue.

All three cases failed for the expected reason.

Example assertion failure:

```text
Expected:
User Registration
Process

Received:
User Registration<br>Process
```

Vitest exited with code 1 because of the three assertion failures.

TypeScript and lint checks passed.

The failure output was saved to `docs/a7-red-failure.log`, and the reproduction details were documented in `docs/a7-red-review.md`.

This is a genuine Red-phase result because the tests demonstrate incorrect behavior in the existing code before any fix was applied.

### Green Phase: Smallest Fix

The intended correction is to convert supported Mermaid HTML-style line-break tags into newline characters before the resulting labels are used as Excalidraw text.

The implementation must preserve ordinary text, avoid unsafe HTML rendering, and make the existing regression tests pass without modifying their assertions.

### Refactor Phase: Improving the Structure

The refactor should improve the structure of the corrected conversion logic without changing its behavior.

The same regression and characterization tests must continue to pass without changes.

## Part 4: What the Code Told Me

### Testability Findings

**1. Mermaid conversion depends on multiple processing steps.**

The conversion process involves Mermaid parsing, Excalidraw element conversion, and preview or export handling.

This makes it harder to determine which step caused a failure.

The relevant GRASP principle is **Low Coupling**. Separating responsibilities and testing each processing stage independently would make failures easier to isolate.

**2. Clipboard behavior can change test inputs.**

The clipboard handler trims trailing whitespace before processing the input.

This means a test must account for input normalization to reach the intended boundary condition.

This relates to **Protected Variations** because tests should account for transformations at the boundary between external input and internal processing.

**3. Automatic correction has several decision paths.**

The correction component evaluates candidate diagrams and limits how far it searches.

Testing this behavior requires checking successful candidates, failed candidates, and the search-depth boundary.

This relates to **High Cohesion**. Keeping candidate evaluation and user-interface behavior clearly separated would make the logic easier to test.

### Coverage Comparison

The starting coverage was:

- Line coverage: 66.45%
- Branch coverage: 82.22%

The final coverage report should use the same configuration as the baseline so the two results can be compared fairly.

A higher percentage alone would not prove the tests are better. The important question is whether the new tests detect meaningful errors.

### Should the Defect Be Reported Upstream?

The defect is already documented in Excalidraw issue #10952.

Because the issue exists upstream, I would avoid submitting a duplicate report. Instead, the regression test and fix could potentially contribute to the existing issue after verifying that the behavior still affects the current upstream version.

## Part 5: Reflection

### What Did Testing Tell Me About the Project?

Testing showed me that Excalidraw has several layers of processing behind features that appear simple to the user.

For example, converting a Mermaid diagram involves parsing the source, creating Excalidraw elements, and updating the editor.

A problem in one layer can affect the final drawing even when the other layers work correctly.

### What Was the Defect, and How Did I Find It?

The defect involved Mermaid line-break tags appearing as literal text after conversion.

I found it by investigating an existing upstream issue and writing regression tests for three supported-looking line-break formats.

The tests demonstrated that the resulting labels contained the original tags rather than newline characters.

The intended smallest fix is to normalize those line-break tags during conversion without changing unrelated behavior.

### Where Did AI Help, and Where Did It Mislead Me?

I used Codex to inspect the test configuration, identify coverage gaps, generate characterization tests, and reproduce the Mermaid line-break defect.

One mistake involved the clipboard boundary test.

Codex initially placed padding at the end of the input without accounting for the clipboard handler trimming trailing whitespace. As a result, the fixture did not actually test the intended input length.

After identifying the problem, the test fixture was corrected by moving the padding inside the Mermaid diagram.

This showed me why AI-generated tests still need to be reviewed. A test can pass while failing to exercise the condition it was supposed to check.

### Which Component Would I Least Like to Change Without Tests?

I would be most concerned about changing Mermaid conversion.

It accepts user-provided syntax and turns it into Excalidraw elements, so a small change could affect many types of diagrams.

The line-break defect demonstrates how even a formatting detail can produce incorrect output.

Regression tests help ensure that fixing one conversion problem does not break other diagram behavior.

## Testing Evolution

| Stage | Evidence |
| --- | --- |
| Baseline | 66.45% line coverage; 82.22% branch coverage |
| Characterization | Nine new tests; all 30 tests in the selected files passed |
| Red | Three regression cases failed for the expected reason |
| Green | Verify the fix against the unchanged regression tests |
| Refactor | Verify unchanged behavior after structural improvements |
| Final coverage | Compare against the baseline using the same coverage configuration |

## AI Use Log

| Task | AI assistance | Human verification |
| --- | --- | --- |
| Coverage setup | Codex inspected Vitest configuration and ran coverage | Reviewed coverage percentages and existing timeout |
| Characterization tests | Codex identified gaps and generated tests | Reviewed the three selected components and test results |
| Boundary testing | Codex created an initial clipboard test fixture | Identified whitespace trimming and corrected the fixture |
| Defect reproduction | Codex investigated issue #10952 and created regression tests | Confirmed three expected assertion failures were reported |
| Wiki documentation | ChatGPT organized the results into a GitHub Wiki page | Checked that claims matched the reported test evidence |

## In-Class Demonstration

For the two-minute demonstration, I will:

1. Show the baseline coverage report.
2. Open one characterization test and explain its normal, boundary, and error cases.
3. Show the Red regression test and its failure output.
4. Compare the Red and Green commits to demonstrate the fix.
5. Explain the clipboard test-fixture mistake and what it taught me about reviewing AI-generated tests.

## Repository

https://github.com/gpetitt/excalidraw
