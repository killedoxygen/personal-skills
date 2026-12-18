# Continuous security disclosure narrative standard

## Purpose

A disclosure report should read like a careful technical explanation, not a collection of independently written sections. The reader is an experienced security engineer or product maintainer, but does not have the author's investigation state. By the end, the reader should understand the implementation-specific security boundary, vulnerable path, evidence, scope, consequences, and repair without reconstructing relationships between disconnected paragraphs.

Starting from zero means starting from zero knowledge of this investigation. It does not mean starting from zero knowledge of TLS, RDP, memory safety, or Linux. Introduce the local invariants, state transitions, and source relationships that cannot be assumed. Treat established technical concepts as shared vocabulary unless this implementation uses them unusually.

Headings make the finished report searchable. They do not carry the argument. Removing them should leave a coherent document.

## Standard information architecture

Use these categories unless the finding genuinely needs a different classification:

1. `Overview`
2. `System and security model`
3. `Vulnerability`
4. `Validation`
5. `Affected versions`
6. `Impact`
7. `Reproduction`
8. `Remediation`

The section labels classify information. They do not prescribe abrupt openings. The prose before and after every heading must still connect.

## Narrative coverage

### Overview

Start with the affected component path, configuration, and invariant. Follow those facts with the failure and concrete result in the opening paragraph. Give enough local context to orient someone who has not followed the investigation, but omit general product and protocol instruction.

Weak:

> Mallory can connect to Alice's server and bypass authentication.

The reader does not know who either person is, what authentication mode applies, or which invariant is broken.

Strong:

> KRDP configured-account mode requires client authentication before `RdpConnection::onPostConnect()` accepts the connection. A recent negotiation change creates a second connection path that does not perform the configured-account check, while the configured-account handler still assumes authentication has completed. A remote client can therefore reach desktop activation with an incorrect password.

The second example assumes the reader understands RDP and TLS. It supplies the KRDP-specific mode, expected authentication path, incorrect state transition, and result.

### System and security model

Explain only the project-specific background needed for the failure. Define the affected operating mode, identities, state, callbacks, and relevant configuration choices. State defaults and opt-in conditions accurately. End by identifying the invariant the implementation must preserve. Do not teach common protocols or vulnerability concepts.

### Vulnerability

Continue from that invariant. Trace one controlled input through the complete path:

`entry point -> protocol or parser decision -> stored state -> missing or incorrect check -> protected sink`

Introduce each function or component when it enters the path. After every excerpt, state what it establishes and why the next step follows. Do not jump from configuration code to impact without explaining the dependency behavior between them.

### Validation

Describe the test topology before the result. Present successful runs, then controls that eliminate alternative explanations. Match counts to retained evidence. Explain what each control rules out. Keep excluded or failed harness runs only when they clarify reliability or prevent a misleading count.

Introduce a control by stating its purpose and changed variable before its label. A phrase such as `proposed protocol guard` is insufficient until the report explains that it is a local test patch, identifies where the patch runs, and states which protocol condition it enforces. For every control, give the reader the complete chain:

`question -> changed variable -> expected behavior -> observed result -> excluded explanation`

When controls answer different questions, explain them separately before drawing the combined conclusion. Keep test-count accounting, such as an excluded run caused by environment collision, distinct from the causal analysis.

### Affected versions

Tell the release history after the reader understands the defect. Separate the introducing change, checked branch head, released affected versions, unaffected controls, fixes, and unknown distributor snapshots. Prefer releases over hashes. Use full hashes when the issue exists only on unreleased branches.

### Impact

Describe the confidentiality, integrity, or availability effects observed in the tests, together with the prerequisites and limits that determine what those observations mean. Do not assign a severity label, CVSS score or vector, or a researcher-calculated risk tier. Do not claim an untested stronger consequence from an observed authority. Deployment prevalence and feature defaults may help define the tested scope, but the recipient determines severity.

### Reproduction

State exactly what the package supplies and what the tester must provide. Distinguish an executed harness from a wrapper derived later from the command. Give safe relative commands, expected comparisons, cleanup, and target restrictions.

### Remediation

Explain the missing invariant in positive terms. Say what the implementation must verify, where it must verify it, and which valid workflows must continue working. Identify proposed patches as proposals. End with regression cases that cover the vulnerable entry point and nearby valid cases.

## Paragraph construction

Every paragraph should do four things when applicable:

1. Carry forward an established subject.
2. Add one meaningful fact or inference.
3. Explain why that fact changes the security decision.
4. Prepare the next step without announcing it mechanically.

Avoid openings that reset the document:

- `The vulnerability is...`
- `It is important to note...`
- `Mallory can...` before Mallory is defined
- `In this section...`
- `As mentioned above...`
- `This finding demonstrates...`

Use explicit connections instead:

- `Because configured-account mode depends on SAM-backed NLA, enabling PROTOCOL_SSL creates a negotiation path that never checks the configured credentials.`
- `FreeRDP records the selected protocol before KRDP runs onPostConnect(), giving KRDP the state required to reject PROTOCOL_SSL.`

## Referential integrity

Introduce a concept before naming a property, relationship, or category that depends on it. `Affected branch` is meaningful only after the defect and branch scope are established. `The same callback` is meaningful only after one callback has been identified and no competing callback has entered the paragraph.

Treat relational words and pronouns as references that require a unique target. Audit `same`, `this`, `that`, `these`, `those`, `former`, `latter`, `it`, and `they`. Repeat the precise noun when a reference could point to more than one branch, mode, request, run, patch, function, or state.

A heading does not introduce a definite noun phrase. `The runtime tests exercised...` is invalid as the opening of Validation when no tests have been introduced in the preceding prose. Introduce the work and its purpose instead:

> To verify that the source-level path reaches desktop activation, I exercised `PROTOCOL_SSL` through activation in a disposable session.

Do not front-load source identifiers merely to make an overview sound technical. Establish the project-specific invariant and failure first. Introduce protocol constants, functions, branches, and revisions when the narrative reaches their role.

## Sentence cohesion

Do not rely on adjacency to communicate a logical relationship. When two statements form a cause and effect, condition and consequence, explanation and conclusion, or comparison and contrast, connect them in the grammar of the sentence.

Weak:

> Configured-account mode writes the credentials to a temporary SAM database. `PROTOCOL_HYBRID` completes NLA. `PROTOCOL_SSL` reaches TLS without checking the credentials.

Strong:

> Configured-account mode writes the credentials to a temporary SAM database. `PROTOCOL_HYBRID` satisfies the authentication invariant by completing the SAM-backed NLA path, whereas `PROTOCOL_SSL` reaches TLS without checking those credentials.

The stronger form does not contain more evidence. It tells the reader how the facts relate. Use a period when the current thought is complete, then begin a new sentence only when the reasoning moves forward.

Sentence cohesion does not mean maximizing sentence length. Keep one principal proposition and its dependent facts together, but separate facts that perform different argumentative work. The desired rhythm alternates developed thoughts with shorter sentences used for deliberate emphasis.

Paragraphs follow the same principle at a larger scale. Validation normally needs one paragraph for the positive reproduction and another for controls, not separate paragraphs for topology, positive results, control results, and the conclusion drawn from those controls. Version scope can remain one paragraph when the introducing change, checked branch head, unaffected release, and release boundary form one continuous historical argument.

Merge adjacent paragraphs when the second completes the first paragraph's work. Retain the break when the report changes its analytical task, even if both paragraphs discuss the same finding.

## Authorial presence and information hierarchy

The report may express the author's informed judgment about timing, salience, or an unexpected result. A restrained word such as `fortunately` can tell the reader how the author weighs a fact without adding an explanation the context already supplies. Authorial presence should sharpen the account, not decorate it.

Parentheses create a subordinate narrative layer. Use them for an observation that is relevant but less important than the containing sentence. Removing the parenthetical must leave a complete sentence with the same central technical claim. The aside may preserve the author's temporal perspective or emphasis, for example:

> A (at the time of the investigation, very) recent negotiation change created a second connection path.

The phrase `at the time of the investigation` keeps the observation accurate for future readers. The word `very` records the author's secondary observation without making recency carry the argument.

Do not make every implication explicit. Expert readers can infer ordinary consequences from an established fact. Additional explanation is justified only when it supplies information that is not already inherent in the context.

Use punctuation and sentence structure to show evidentiary relationships. A colon can introduce the source history supporting a version-scope conclusion. This is often more natural than adding a sentence that announces the relationship.

## Claim economy

Do not defend the report against a claim it never makes. Once a paragraph states the configuration and reachability required for exploitation, it does not need to add that the prerequisites say nothing about deployment prevalence. Such a sentence introduces a hypothetical misunderstanding and then answers it, making the report sound defensive and mechanically complete.

Weak:

> KRDP must be enabled, configured-account mode must be active, and the listener must be reachable. Together, those prerequisites define the attack surface without implying how common exposed installations are.

Strong:

> Exploitation requires an enabled configured-account server and network reachability to its listener.

The stronger version states the supported claim and stops. Include a limitation only when omitting it would leave a plausible stronger claim in the report, confuse observed and inferred impact, or misrepresent the supplied evidence.

Also remove abstract closing sentences that merely categorize the paragraph's facts. Phrases such as `these conditions define the attack surface`, `this demonstrates the vulnerability`, or `the preceding results establish the issue` add nothing when the concrete facts already perform that work.

Delete procedural tautologies. If the report introduces a file as a local test patch, `The patch is a local proposal and has not been accepted upstream` adds no technical information.

The sentence also assigns the wrong role to its audience. Maintainers receiving the disclosure control whether a change enters their repository. Telling them that a researcher's patch has not been accepted `upstream` treats their own decision as though it belonged to an external authority and reduces them to observers. Describe what the patch changes and how it behaved under test, then leave adoption to the recipients.

Repository-status facts remain appropriate when they establish scope, such as whether a release tag existed at a checked date. The distinction is between reporting evidence relevant to the vulnerability and explaining the recipients' own governance to them.

Replace evaluative labels with facts. `Narrowest complete fix`, `source-compatible patch`, `independent baseline`, and `equivalent result` require definitions that usually add less value than saying exactly what the code or test did.

Avoid narrating package organization inside the technical argument. Validation should state observations and controls, while Reproduction should state what the researcher must run or provide. The root guide and records tree provide package navigation.

## Unprompted contrast

Do not create an alternative merely to reject it. Openings such as `The package supports a focused comparison rather than a complete isolated environment` sound artificial because no preceding claim established that a complete environment was expected.

Weak:

> The package supports a focused comparison rather than a complete isolated environment. It does not build KRDP, start Plasma, or collect frames.

Strong:

> `poc/run.sh` reconstructs the TLS-only client request used during testing. To execute the comparison, provide an affected KRDP build, a disposable Plasma session, and server-side instrumentation.

The stronger form describes the supplied capability and external requirements directly. Retain contrast only when both branches matter to the technical reasoning, such as TLS versus NLA or an observed result versus a calculated consequence.

## Purposeful repetition across sections

Some facts must return because sections perform different analytical work. The overview states the result at low resolution. Vulnerability traces the implementation. Validation expands the result into topology, observations, and controls. Affected versions supplies provenance. Impact interprets the demonstrated authority. Reproduction tells another researcher what result to expect.

The return should be explicit and additive:

- `The three runs summarized in the overview...` introduces the detailed records behind an established result.
- `As established in System and security model...` applies an earlier invariant to a source excerpt.
- `The unreleased-only scope stated in the overview comes from...` moves from a conclusion to its source history.

Avoid generic callbacks such as `as mentioned above`, which acknowledge repetition without explaining its purpose. If a repeated passage adds no evidence, mechanism, provenance, interpretation, or reproduction guidance, remove it.

## Evidence language

Prefer the exact observation:

- `Three runs reached Activated and Streaming.`
- `The captured frame contained the expected checker pattern.`
- `The guard rejected TLS before activation and delivered no keys.`

Avoid vague labels such as `strong evidence`, `the witness`, `proven chain`, or `high confidence` when the actual result can be stated directly.

## Impact language

Preferred form:

> In the tested configured-account mode, a remote client reached desktop activation with an incorrect password. The captured session showed the expected screen content and accepted the client's input. The run required an enabled listener and did not exercise other server configurations.

Report the observed effects and material conditions without adding a severity estimate or an explanation of the recipient's scoring role.

## Acceptance test

Before accepting a report:

1. Read it once with the headings ignored.
2. Check that every project-specific term or state is introduced before it carries argumentative weight, while common security vocabulary remains concise.
3. Check that each source excerpt connects directly to the preceding and following prose.
4. Check that the runtime evidence follows the same causal path as the source explanation.
5. Check that every count matches a distributed or clearly identified retained record.
6. Check that every impact statement is grounded in an observed result and that no severity estimate or untested stronger outcome has entered the report.
7. Check that the final section completes verification rather than repeating the opening.
8. Remove any paragraph whose only job is to sound formal.
9. Resolve every relational word and pronoun to one immediate antecedent. Replace ambiguous shorthand with the exact noun or state.
10. Remove explanations of implications that are already inherent in the surrounding expert conversation.
11. Check that every parenthetical is genuinely subordinate and that the containing sentence remains complete without it.
12. Inspect adjacent sentences for unstated causal, conditional, explanatory, or contrastive relationships that should be expressed in their syntax.
13. Check that periods mark completed thoughts rather than mechanically separating related facts.
14. Delete defensive sentences that reject claims the report never makes.
15. Delete abstract summaries that merely rename the concrete facts immediately before them.
16. Check every definite opening phrase against the preceding prose. A heading alone cannot introduce `the tests`, `the controls`, or another specific group.
17. For every claim repeated across sections, identify the new work it performs and add a precise callback when the return is not self-explanatory.
18. Check whether adjacent paragraphs perform one continuous argumentative task and merge them when the break serves only formatting.
19. Check that every control identifies its purpose, changed variable, expected behavior, observed result, and the alternative explanation it removes.
20. Audit contrastive phrases and negative capability lists. Remove any alternative introduced only so the sentence can reject it.
21. Delete procedural status statements whose content is already inherent in a local artifact or the surrounding facts.
22. Replace vague quality adjectives and superlatives with the concrete property they claim.
23. Move package inventory out of the technical narrative unless artifact availability changes the strength of a claim.
24. Check that every statement assigns decisions and authority to the correct party, especially when discussing patches, upstream status, disclosure handling, or release ownership.
