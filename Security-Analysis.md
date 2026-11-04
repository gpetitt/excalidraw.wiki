# Security Analysis

**CSCI 360 — Software Architecture, Security, and Testing | Fall 2026**  
**Project:** [Excalidraw](https://github.com/gpetitt/excalidraw)  
**Date:** November 4, 2026  
**Status:** Draft — implementation evidence and remaining verification are pending

## Project overview

Excalidraw is an open-source drawing application with collaboration and Mermaid diagram conversion. This analysis examines unauthorized collaboration access, unsafe Mermaid input, and collaboration-service availability. Potential risks are distinguished from verified vulnerabilities.

## Part 1 — Misuse-case diagram

The three misuse cases are unauthorized collaboration access, malicious Mermaid diagram input, and overwhelming the collaboration service. The diagram below labels the threatened use cases and proposed mitigations. The mitigation nodes are recommendations, not proof that a control currently exists.

```mermaid
flowchart LR
    User[Legitimate User]
    Attacker[Attacker]
    subgraph System[Excalidraw System]
        UC1[Join Collaborative Drawing]
        UC2[Import Mermaid Diagram]
        UC3[Edit Drawing Collaboratively]
        MC1[Unauthorized Collaboration Access]
        MC2[Malicious Mermaid Input]
        MC3[Overwhelm Collaboration Service]
        C1[Room Access Verification]
        C2[Diagram Input Validation]
        C3[Rate and Message Size Limits]
    end
    User --> UC1
    User --> UC2
    User --> UC3
    Attacker --> MC1
    Attacker --> MC2
    Attacker --> MC3
    MC1 -->|threatens| UC1
    MC2 -->|threatens| UC2
    MC3 -->|threatens| UC3
    C1 -->|mitigates| MC1
    C2 -->|mitigates| MC2
    C3 -->|mitigates| MC3
```

**Diagram source to commit:** `docs/security-misuse-cases.mmd`.

## Part 2 — Fully dressed misuse cases

### Misuse case A: Unauthorized collaboration access

**Attacker:** A person who should not access a collaborative drawing.  
**Goal:** View or modify drawing content without permission.  
**Preconditions:** A session exists; the attacker has some session reference; the attacker can attempt a connection.

**Scenario:**

1. The attacker obtains a collaboration reference or link.
2. The attacker attempts to join the room.
3. The client sends a request to the collaboration service.
4. The service decides whether to accept the connection and distribute updates.
5. If authorization is insufficient, the attacker may receive updates or submit changes.

**Interventions:** Validate the room reference at step 2; enforce server-side access conditions at steps 3–4; reject unauthorized updates at step 5.

**Consequence:** Potential information disclosure or drawing tampering. **Qualification:** A secret link or encryption key may be an intentional access mechanism. A room ID alone does not establish access to readable content, and exploitability has not been demonstrated.

### Misuse case B: Malicious Mermaid diagram input

**Attacker:** A person supplying malicious or excessively large Mermaid text.  
**Goal:** Disrupt editor availability or trigger unsafe parser behavior.  
**Preconditions:** Mermaid import or paste is available; the attacker can supply diagram text that a user processes.

**Scenario:**

1. The attacker prepares an oversized or malicious Mermaid definition.
2. The attacker shares it with a user.
3. The user pastes or imports the definition.
4. Excalidraw passes the text to Mermaid conversion.
5. The parser processes the definition and may consume excessive resources or encounter a vulnerable feature.

**Interventions:** Check input length at steps 3–4; maintain patched parser dependencies at step 5.

**Consequence:** Potential editor slowdown or failure. Additional effects depend on the specific reachable parser behavior.

## Part 3 — Trust-boundary diagram and validation

```mermaid
flowchart TB
    User[User and Untrusted Input]
    subgraph Browser[Boundary A - Browser]
        UI[Excalidraw Editor]
        Parser[Mermaid Conversion]
        Client[Collaboration Client]
    end
    subgraph Service[Boundary B - Collaboration Service]
        Relay[Socket.IO Relay]
    end
    subgraph Storage[Boundary C - External Storage]
        Data[Storage Service]
    end
    User -->|1 User Input| UI
    UI -->|2 Mermaid Definition| Parser
    UI -->|3 Collaboration Commands| Client
    Client <-->|4 Room Events and Updates| Relay
    Client <-->|5 Drawing Data| Data
```

**Diagram source to commit:** `docs/security-trust-boundaries.mmd`.

| Crossing | Data | Responsible component | Finding |
|---|---|---|---|
| 1 | User input | Editor/import handlers | Full validation not verified |
| 2 | Mermaid definition | Mermaid integration | No size check visible immediately before inspected parser calls |
| 3 | Collaboration commands | Collaboration client | Validation requires inspection |
| 4 | Room events and updates | Relay/service | Server-side authorization and limits require inspection |
| 5 | Drawing data | Storage integration/provider | Storage rules require inspection |

**Candidate misplaced trust:** Crossing 2 accepts user-provided text for a third-party parser. A shared input-size limit at the integration boundary would avoid relying solely on parser behavior for resource control. This is not evidence of an exploitable vulnerability.

**Observed parser call sites** (approximate line numbers from the inspected checkout):

- `packages/excalidraw/components/App.tsx:4580`
- `packages/excalidraw/components/TTDDialog/common.ts:78` and `:87` (including retry)
- `packages/excalidraw/components/TTDDialog/MermaidToExcalidraw.tsx:176` (auto-fix)

A repository-wide inspection is still needed to establish whether other entry points or earlier validation exist.

## Part 4 — Threat model

| Threat | Asset | STRIDE | Likelihood / impact | OWASP mapping | Architectural mitigation |
|---|---|---|---|---|---|
| Unauthorized collaboration access | Drawing confidentiality/integrity | Information Disclosure, Tampering | Medium / High, provisional | A01 Broken Access Control, if checks are inadequate | Verify access conditions at relay; do not trust client claims alone |
| Unsafe Mermaid processing | Editor availability/integrity | Denial of Service, Tampering | Medium / Medium, provisional | A03 Injection for reachable injection; A04 Insecure Design for resource limits | Validate before parsing; update vulnerable dependencies |
| Excessive collaboration traffic | Relay availability | Denial of Service | Medium / Medium, provisional | A04 Insecure Design, if limits are absent | Enforce server-side message-size limits, rate limits, and event validation |

These likelihood and impact ratings are reasoned estimates, not penetration-test results.

## Part 5 — Two reported and fixed security bugs

### Bug 1: Stored XSS through web embeds

**Public advisory:** [GHSA-m64q-4jqh-f72f](https://github.com/excalidraw/excalidraw/security/advisories/GHSA-m64q-4jqh-f72f) (CVE-2024-32472).  
**Reported:** April 2024.  
**Affected/fixed releases:** Consult the linked advisory for the precise version ranges; patched releases were reported as 0.16.4 and 0.17.6.

**Problem:** Embedded web content could be used for stored cross-site scripting.  
**Architectural root cause:** Untrusted HTML crossed into an iframe rendering context with insufficiently constrained `srcdoc`/attribute handling and sandbox privileges.  
**Fix:** More restrictive parsing and construction of embedded content, stronger sanitization, and tighter `allow-same-origin` behavior.  
**Fix type:** Primarily structural, because it changes how the rendering boundary handles untrusted content; other HTML-rendering features still require scrutiny.  
**OWASP:** A03 Injection.

### Bug 2: XSS through Mermaid conversion

**Public advisory:** [GHSA-39h7-pwv7-rc3x](https://github.com/excalidraw/excalidraw/security/advisories/GHSA-39h7-pwv7-rc3x) (related CVE-2025-54881).  
**Reported:** April 2026.  
**Affected/fixed releases:** Excalidraw 0.18.0 / 0.18.1, as previously reported; confirm exact ranges against the advisory before submission.

**Problem:** Malicious Mermaid sequence-diagram labels could reach an unsafe rendering path and cause cross-site scripting when a user pasted malicious diagram text.  
**Architectural root cause:** Untrusted Mermaid text was processed through a vulnerable third-party rendering dependency.  
**Fix:** Upgrade of the Mermaid conversion dependency to a patched version (reported as 2.2.2).  
**Fix type:** Primarily a dependency-level patch, not a full redesign of the input boundary.  
**OWASP:** A03 Injection and A06 Vulnerable and Outdated Components.

**Takeaway:** Both incidents show that input-handling security depends on the application boundary *and* the rendering dependencies behind it.

## Part 6 — Software supply chain

### SBOM and dependency counts

**Tool:** Syft 1.54.1. **Output:** CycloneDX JSON at `docs/sbom.json`.

```powershell
syft dir:. --exclude "**/node_modules/**" -o cyclonedx-json=docs/sbom.json
```

| Measure | Count |
|---|---:|
| Unique directly declared dependency names (including development/optional) | 107 |
| Total cataloged packages in SBOM | 1,604 |

These are repository-level counts; the SBOM includes transitive and workspace packages, not just production dependencies.

### OSV Scanner results

```powershell
osv-scanner scan source -r .
osv-scanner scan source -r . --format json --output-file docs/osv-results.json
```

| Severity | Advisory matches |
|---|---:|
| Critical | 20 |
| High | 233 |
| Medium | 232 |
| Low | 51 |
| Unknown | 9 |
| **Total** | **545** |

The scan reported **142 affected package entries** and **538 potentially fixable findings**. These are advisory matches, not confirmed exploitable paths.

### Selected vulnerable dependency: Mermaid

**Package/version:** `mermaid` 11.12.2 (root lockfile).  
**Advisory:** [GHSA-3rrr-jr9j-h3q3](https://osv.dev/GHSA-3rrr-jr9j-h3q3).  
**Issue:** Prototype pollution (CWE-1321) involving `architecture-beta`.  
**Affected range:** `>=11.5.0 <11.16.1`. **Patched:** 11.16.1.

**CIA impact:** Integrity is the clearest concern because inherited object properties may be altered; availability could be affected if unexpected values disrupt execution. A direct confidentiality effect has not been established.

**Reachability:** Excalidraw's general Mermaid conversion calls are confirmed, but it has **not** been verified that the affected `architecture-beta` feature is reachable. Therefore this advisory must not be presented as a proven exploit in Excalidraw.

**OWASP A06:** The lockfile version matches a known vulnerable range.  
**OWASP A08:** Release integrity should be assessed through build provenance and artifact attestations; their existence has not yet been verified.

**Recommended improvement:** Generate signed release provenance attestations tied to the source commit and CI workflow. **Maintainer cost:** CI configuration, permissions, maintenance, and release validation. This does not replace dependency patching.

## Part 7 — Implement a security control

**Control:** Reject Mermaid input longer than **100,000 JavaScript string characters** before parsing.  
**Threat:** Resource exhaustion from oversized diagrams.  
**Misuse case:** Malicious Mermaid input.  
**Trust boundary:** Crossing 2, from editor input to conversion/parser.

**Status: Proposed, not yet verified as implemented.** Do not mark this section complete until the local repository has been edited and tests/build have run.

### Proposed shared validator

**New file:** `packages/excalidraw/components/TTDDialog/mermaidValidation.ts`

```typescript
export const MAX_MERMAID_LENGTH = 100_000;

export const validateMermaidInput = (input: string): void => {
  if (input.length > MAX_MERMAID_LENGTH) {
    throw new Error(
      `Mermaid diagram exceeds the maximum of ${MAX_MERMAID_LENGTH} characters.`,
    );
  }
};
```

### Before: inspected shared conversion code

**File:** `packages/excalidraw/components/TTDDialog/common.ts` (approx. line 78).

```typescript
let ret;
try {
  const api = await mermaidToExcalidrawLib.api;

  try {
    ret = await api.parseMermaidToExcalidraw(mermaidDefinition);
```

### After: proposed change, not yet applied

```typescript
let ret;
try {
  validateMermaidInput(mermaidDefinition);
  const api = await mermaidToExcalidrawLib.api;

  try {
    ret = await api.parseMermaidToExcalidraw(mermaidDefinition);
```

Also validate the paste path in `App.tsx` and auto-fix candidate parsing in `MermaidToExcalidraw.tsx`. Confirm other direct parsing paths and preserve existing error handling. A validator-only unit test is not enough to prove every entry point blocks oversized inputs.

**Tests required:** Normal Mermaid text accepted; exactly 100,000 characters accepted; 100,001 rejected; parser never invoked for oversized input through relevant entry points. Run existing tests, TypeScript checks, and the project build.

| Evidence | Result |
|---|---|
| Validator and integration changes | Pending |
| New unit/integration tests | Pending |
| Existing tests | Pending |
| TypeScript check | Pending |
| Build | Pending |
| Final changed line numbers and commit URL | Pending |

**Required code commit:** `A5-Fix: Limit Mermaid input size in diagram conversion` (only after review).

**Limitations:** A size limit is not a fix for Mermaid prototype pollution or XSS, does not prevent costly processing of smaller inputs, and protects only paths where it is enforced.

## Part 8 — Two-minute presentation notes

For my security analysis, I looked at Excalidraw's collaboration features and Mermaid diagram conversion. One misuse case is malicious Mermaid input. It matters because user-supplied diagram text crosses into a third-party parser.

I generated a CycloneDX SBOM with Syft and found 107 unique directly declared dependency names and 1,604 cataloged packages. OSV Scanner reported 545 advisory matches across the scanned repository. One was Mermaid 11.12.2, which falls in the affected range of a prototype-pollution advisory. I confirmed Mermaid conversion call sites, but not that the specific vulnerable `architecture-beta` feature is reachable.

For my security control, I chose to limit Mermaid definitions to 100,000 characters before parsing. This addresses one resource-exhaustion risk at the conversion boundary. It does not fix the dependency advisory or guarantee that smaller inputs are safe.

**Before presenting:** Replace the proposed implementation discussion with the actual tested change and show the code diff from the final commit.

## Submission and verification checklist

- [x] Draft misuse-case and trust-boundary diagrams
- [x] Draft two fully dressed misuse cases
- [x] Draft three STRIDE/OWASP threat entries
- [x] Identify two publicly reported security bugs and their fixes
- [x] Generate SBOM and vulnerability scan results
- [ ] Confirm advisory details and release provenance against primary sources
- [ ] Verify Mermaid `architecture-beta` reachability
- [ ] Implement, test, and commit the Part 7 control
- [ ] Add exact after-code line numbers and commit link
- [ ] Commit both `.mmd` files and `docs/sbom.json` under `/docs`
- [ ] Commit documentation: `A5: Add security analysis and misuse cases`
- [ ] Publish wiki page, complete AI Use Log, and submit wiki URL

## AI Use Log

**Tool:** ChatGPT (and Codex if used later).  
**Use:** Organizing requirements, drafting diagrams, threat modeling, interpreting supplied scan results, and planning the validation control.  
**Student verification:** SBOM and OSV scans were run locally; parser call sites were identified in the checkout.  
**Outstanding verification:** Advisory details, feature reachability, release provenance, and implementation/test evidence.  
**Implementation disclosure:** Update this log with any Codex-generated edits and the actual test results after completing Part 7.

## Conclusion

The main risks identified involve collaboration access, real-time service availability, and processing Mermaid input from untrusted sources. The Mermaid integration is a practical location for a narrowly scoped resource-control improvement. The supply-chain findings also demonstrate why dependency updates and verifiable releases matter. Remaining claims must be verified before this draft is submitted as final work.
