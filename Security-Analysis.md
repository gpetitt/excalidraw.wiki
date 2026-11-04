<html>
<body>
<!--StartFragment--><h1 data-pm-slice="1 1 []"><span>Security Analysis</span></h1><p><strong><span>CSCI 360: Software Architecture, Security, and Testing</span></strong><br><strong><span>Fall 2026</span></strong><br><strong><span>Student:</span></strong><span> Grant Petitt</span><br><strong><span>Date:</span></strong><span> November 4, 2026</span><br><strong><span>Project:</span></strong><span> Excalidraw</span><br><strong><span>Repository:</span></strong><span> </span><a href="https://github.com/gpetitt/excalidraw" data-rich-text-autolink=""><span>https://github.com/gpetitt/excalidraw</span></a></p><div><hr></div><h2><span>Project Overview</span></h2><p><span>For this assignment, I analyzed the security of Excalidraw, an open-source drawing application that supports collaborative editing, importing diagrams, and sharing drawings.</span></p><p><span>I focused on three major security concerns: unauthorized access to collaborative sessions, malicious Mermaid diagram input, and denial-of-service attacks against collaboration services.</span></p><p><span>I also examined Excalidraw's dependency tree, investigated previously reported security vulnerabilities, and selected an input-validation control to implement in my fork.</span></p><p><span>The purpose of this analysis is to identify potential weaknesses through source-code inspection and architectural reasoning, rather than attempting to exploit a live deployment.</span></p><div><hr></div><h1><span>Part 1: Misuse-Case Diagram</span></h1><p><span>A misuse case describes how an attacker might abuse an application feature. Unlike a normal use case, which explains what a legitimate user wants to accomplish, a misuse case focuses on an attacker's objective.</span></p><p><span>I identified three potential misuse cases in Excalidraw:</span></p><ol data-spread="false" start="1"><li><p><strong><span>Unauthorized Collaboration Access:</span></strong><span> An attacker attempts to access or modify another user's collaborative drawing.</span></p></li><li><p><strong><span>Malicious Mermaid Diagram Input:</span></strong><span> An attacker supplies malicious or excessively large diagram syntax that could affect the editor.</span></p></li><li><p><strong><span>Collaboration Denial of Service:</span></strong><span> An attacker attempts to overwhelm the collaboration service with excessive requests or updates.</span></p></li></ol><h3><span>Misuse-Case Diagram</span></h3><pre><code class="language-mermaid"><span>flowchart LR
    User["Legitimate User"]
    Attacker["Attacker"]

    subgraph System["Excalidraw System"]
        UC1(["Join Collaborative Drawing"])
        UC2(["Import Mermaid Diagram"])
        UC3(["Edit Drawing Collaboratively"])

        MC1(["Unauthorized Collaboration Access"])
        MC2(["Malicious Mermaid Input"])
        MC3(["Overwhelm Collaboration Service"])

        C1(["Room Access Verification"])
        C2(["Diagram Input Validation"])
        C3(["Rate and Message Size Limits"])
    end

    User --&gt; UC1
    User --&gt; UC2
    User --&gt; UC3

    Attacker --&gt; MC1
    Attacker --&gt; MC2
    Attacker --&gt; MC3

    MC1 --&gt;|threatens| UC1
    MC2 --&gt;|threatens| UC2
    MC3 --&gt;|threatens| UC3

    C1 --&gt;|mitigates| MC1
    C2 --&gt;|mitigates| MC2
    C3 --&gt;|mitigates| MC3</span></code></pre><p><strong><span>Diagram source:</span></strong><span> </span><code dir="ltr"><span>docs/security-misuse-cases.mmd</span></code></p><p><span>The diagram shows how an attacker could threaten normal application behavior. Each misuse case is associated with a potential security control.</span></p><p><span>These are architectural risk scenarios, not claims that the attacks have been demonstrated against the current application.</span></p><div><hr></div><h1><span>Part 2: Two Fully Dressed Misuse Cases</span></h1><h2><span>Misuse Case 1: Unauthorized Collaboration Access</span></h2><p><strong><span>Attacker:</span></strong><span> An unauthorized person attempting to access another user's collaborative drawing.</span></p><p><strong><span>Goal:</span></strong><span> View, modify, or interfere with a collaborative drawing without permission.</span></p><h3><span>Preconditions</span></h3><ul data-spread="false"><li><p><span>A collaborative drawing session exists.</span></p></li><li><p><span>The attacker obtains a room reference or collaboration link.</span></p></li><li><p><span>The attacker can attempt to connect to the collaboration service.</span></p></li><li><p><span>The access-control design permits participation under conditions that must be examined.</span></p></li></ul><h3><span>Attack Scenario</span></h3><ol data-spread="false" start="1"><li><p><span>The attacker obtains information identifying a collaborative session.</span></p></li><li><p><span>The attacker attempts to join that session.</span></p></li><li><p><span>The application sends a connection request to the collaboration service.</span></p></li><li><p><span>The collaboration service processes the request.</span></p></li><li><p><span>If authorization is insufficient, the attacker may receive session updates.</span></p></li><li><p><span>The attacker attempts to view or modify the drawing.</span></p></li></ol><h3><span>Intervention Points</span></h3><p><strong><span>Step 2:</span></strong><span> The application can validate the structure of the supplied room information.</span></p><p><strong><span>Step 4:</span></strong><span> The collaboration service should verify that the connecting client has the required authorization.</span></p><p><strong><span>Steps 5–6:</span></strong><span> The service should enforce authorization before distributing or accepting drawing updates.</span></p><h3><span>Consequences</span></h3><p><span>If an attacker can join a session without appropriate authorization, drawing information could be exposed or modified.</span></p><p><span>However, Excalidraw's collaboration model may intentionally use possession of a secret link or encryption key as an access mechanism. Possession of a room identifier alone does not necessarily grant access to readable content.</span></p><p><span>This misuse case represents a potential risk whose actual exploitability depends on the collaboration architecture.</span></p><div><hr></div><h2><span>Misuse Case 2: Malicious Mermaid Diagram Input</span></h2><p><strong><span>Attacker:</span></strong><span> Someone who creates malicious or excessively large Mermaid diagram definitions.</span></p><p><strong><span>Goal:</span></strong><span> Disrupt the editor or exploit weaknesses in the diagram-processing pipeline.</span></p><h3><span>Preconditions</span></h3><ul data-spread="false"><li><p><span>Excalidraw supports importing or pasting Mermaid diagram syntax.</span></p></li><li><p><span>The attacker can provide diagram text to a legitimate user.</span></p></li><li><p><span>The diagram reaches the Mermaid conversion functionality.</span></p></li></ul><h3><span>Attack Scenario</span></h3><ol data-spread="false" start="1"><li><p><span>The attacker prepares a Mermaid diagram containing malicious or excessively large input.</span></p></li><li><p><span>The attacker shares the diagram with a legitimate user.</span></p></li><li><p><span>The user pastes or imports the diagram into Excalidraw.</span></p></li><li><p><span>The application passes the diagram syntax to the Mermaid conversion library.</span></p></li><li><p><span>The parser attempts to process the input.</span></p></li><li><p><span>Depending on the input and parser behavior, the application may experience excessive resource consumption or other unsafe behavior.</span></p></li></ol><h3><span>Intervention Points</span></h3><p><strong><span>Step 3:</span></strong><span> The application can enforce an input-size limit before beginning conversion.</span></p><p><strong><span>Step 4:</span></strong><span> The Mermaid integration can validate the input before passing it to the parser.</span></p><p><strong><span>Step 5:</span></strong><span> The application should use patched dependencies and avoid exposing unnecessary parser features.</span></p><h3><span>Consequences</span></h3><p><span>An oversized diagram could consume excessive processing resources and reduce editor responsiveness.</span></p><p><span>Certain vulnerable parser features could introduce additional integrity or security risks if they are reachable through the application.</span></p><h3><span>Proposed Mitigation</span></h3><p><span>Implement a reusable validation function that rejects Mermaid definitions exceeding 100,000 characters.</span></p><p><span>This control is the focus of Part 7.</span></p><div><hr></div><h1><span>Part 3: Trust-Boundary Diagram</span></h1><p><span>A trust boundary exists when information moves between components that have different levels of trust.</span></p><p><span>For Excalidraw, important trust boundaries include the user's browser, diagram conversion logic, collaboration services, and external storage.</span></p><h2><span>Trust-Boundary Diagram</span></h2><pre><code class="language-mermaid"><span>flowchart TB
    User["User / Untrusted Input"]

    subgraph Browser["Trust Boundary A: Browser"]
        UI["Excalidraw Editor"]
        Parser["Mermaid Conversion"]
        Client["Collaboration Client"]
    end

    subgraph Service["Trust Boundary B: Collaboration Service"]
        Relay["Socket.IO Relay"]
    end

    subgraph Data["Trust Boundary C: External Storage"]
        Firebase["Firebase / Storage"]
    end

    User --&gt;|"1. User Input"| UI
    UI --&gt;|"2. Mermaid Syntax"| Parser
    UI --&gt;|"3. Collaboration Commands"| Client
    Client &lt;--&gt;|"4. Room Events and Drawing Updates"| Relay
    Client &lt;--&gt;|"5. Stored Drawing Data"| Firebase</span></code></pre><p><strong><span>Diagram source:</span></strong><span> </span><code dir="ltr"><span>docs/security-trust-boundaries.mmd</span></code></p><h2><span>Attack Surface and Validation</span></h2>
Crossing | Data | Responsible component | Validation status
-- | -- | -- | --
1 | User input entering the editor | Excalidraw UI and import handlers | Full validation not yet verified
2 | Mermaid syntax entering the parser | Mermaid conversion integration | No length check observed immediately before inspected calls
3 | Collaboration commands | Collaboration client | Requires further source inspection
4 | Room events and drawing updates | Collaboration relay | Server-side validation not yet verified
5 | Drawing data sent to storage | Storage integration and provider | Storage permissions and validation not yet verified

<p><span>These locations demonstrate that Mermaid diagram definitions can reach the conversion library.</span></p><p><span>However, the identified advisory specifically affects the </span><code dir="ltr"><span>architecture-beta</span></code><span> diagram functionality.</span></p><p><strong><span>Reachability conclusion:</span></strong><span> The general Mermaid parsing path is reachable, but the affected </span><code dir="ltr"><span>architecture-beta</span></code><span> feature has not yet been confirmed reachable through Excalidraw.</span></p><p><span>The application should not be described as exploitable through this advisory until that specific call path is established.</span></p><h2><span>Release Provenance</span></h2><p><span>Release provenance helps users determine whether a downloaded artifact was produced from the expected source code.</span></p><p><span>Relevant evidence includes:</span></p><ul data-spread="false"><li><p><span>Digital signatures.</span></p></li><li><p><span>Build attestations.</span></p></li><li><p><span>GitHub Actions release workflows.</span></p></li><li><p><span>Sigstore or cosign configuration.</span></p></li><li><p><span>SLSA-related documentation.</span></p></li></ul><p><strong><span>Current finding:</span></strong><span> Release provenance has not yet been verified from the repository's workflows and release artifacts.</span></p><p><span>Therefore, I cannot currently confirm whether a downloaded Excalidraw release can be cryptographically tied to its claimed source commit.</span></p><h2><span>OWASP Supply-Chain Mapping</span></h2><p><strong><span>A06 — Vulnerable and Outdated Components</span></strong></p><p><span>The dependency scan identified Mermaid 11.12.2, which matches a known vulnerability advisory.</span></p><p><strong><span>A08 — Software and Data Integrity Failures</span></strong></p><p><span>Release provenance and artifact integrity are important because users need confidence that downloaded software corresponds to the intended source and build process.</span></p><h2><span>Recommended Supply-Chain Improvement</span></h2><p><span>I recommend adding signed build provenance attestations to the project's release workflow.</span></p><p><span>This would allow users to verify the relationship between a release artifact, its source commit, and the build process.</span></p><h3><span>Cost to Maintainers</span></h3><p><span>The improvement would require:</span></p><ul data-spread="false"><li><p><span>CI workflow configuration.</span></p></li><li><p><span>Maintenance of signing and attestation steps.</span></p></li><li><p><span>Additional release validation.</span></p></li><li><p><span>Some additional storage and build overhead.</span></p></li></ul><p><span>This would strengthen supply-chain assurance but would not directly patch vulnerable dependencies.</span></p><div><hr></div><h1><span>Part 7: Implement One Security Control</span></h1><h2><span>Selected Control: Mermaid Input-Size Validation</span></h2><p><span>For the implementation portion of this assignment, I selected a security control that limits the size of Mermaid diagram definitions before parsing.</span></p><p><strong><span>Proposed maximum input length:</span></strong><span> 100,000 characters.</span></p><p><span>The goal is to reduce the risk of excessive resource consumption caused by unusually large diagram definitions.</span></p><p><span>This is a resource-management control, not a patch for Mermaid's prototype-pollution vulnerability.</span></p><h2><span>Security Threat Addressed</span></h2><p><strong><span>Misuse case:</span></strong><span> Malicious Mermaid Diagram Input.</span></p><p><strong><span>Threat model entry:</span></strong><span> Threat 2 — Unsafe Mermaid Diagram Processing.</span></p><p><strong><span>Trust-boundary crossing:</span></strong><span> Crossing 2 — Mermaid syntax entering the conversion layer.</span></p><h2><span>Why the Control Belongs in the Mermaid Integration</span></h2><p><span>Excalidraw uses several paths to process Mermaid definitions.</span></p><p><span>These include:</span></p><ul data-spread="false"><li><p><span>Pasting Mermaid text into the main editor.</span></p></li><li><p><span>Converting diagrams through the Mermaid dialog.</span></p></li><li><p><span>Automatically correcting Mermaid syntax after parsing errors.</span></p></li></ul><p><span>Because the parser is called from multiple locations, adding validation to only one UI component would not protect every path.</span></p><p><span>A shared validation function provides a consistent rule, while each relevant parser entry point must enforce it.</span></p><h2><span>Proposed Implementation</span></h2><p><strong><span>New file:</span></strong></p><p><code dir="ltr"><span>packages/excalidraw/components/TTDDialog/mermaidValidation.ts</span></code></p><pre><code class="language-typescript"><span>export const MAX_MERMAID_LENGTH = 100_000;

export const validateMermaidInput = (input: string): void =&gt; {
  if (input.length &gt; MAX_MERMAID_LENGTH) {
    throw new Error(
      `Mermaid diagram exceeds the maximum of ${MAX_MERMAID_LENGTH} characters.`,
    );
  }
};</span></code></pre><p><span>The function checks the number of characters in the supplied diagram definition.</span></p><p><span>If the input exceeds the maximum length, the function throws an error before parsing occurs.</span></p><h2><span>Before: Existing Code</span></h2><p><span>In </span><code dir="ltr"><span>packages/excalidraw/components/TTDDialog/common.ts</span></code><span>, the original conversion logic includes:</span></p><pre><code class="language-typescript"><span>let ret;
try {
  const api = await mermaidToExcalidrawLib.api;

  try {
    ret = await api.parseMermaidToExcalidraw(mermaidDefinition);</span></code></pre><p><span>The inspected section does not show an input-length check immediately before parsing.</span></p><h2><span>After: Proposed Code</span></h2><p><span>The proposed modification adds validation before the parser is called:</span></p><pre><code class="language-typescript"><span>let ret;
try {
  validateMermaidInput(mermaidDefinition);

  const api = await mermaidToExcalidrawLib.api;

  try {
    ret = await api.parseMermaidToExcalidraw(mermaidDefinition);</span></code></pre><p><span>The same validation should be applied to the relevant calls in </span><code dir="ltr"><span>App.tsx</span></code><span> and </span><code dir="ltr"><span>MermaidToExcalidraw.tsx</span></code><span>.</span></p><!--EndFragment-->
</body>
</html>