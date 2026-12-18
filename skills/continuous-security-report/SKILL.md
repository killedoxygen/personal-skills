---
name: continuous-security-report
description: Write or rewrite vulnerability disclosure reports as one continuous technical narrative from product context through root cause, validation, impact, and remediation. Use when preparing vendor reports or standardizing an existing disclosure package to the user's house style.
---

# Continuous Security Report

Write for experienced security engineers and product maintainers. Assume fluency in common protocols, operating-system concepts, and vulnerability classes. Supply the project-specific context needed to evaluate this defect without turning the report into a tutorial.

The report must remain coherent if every Markdown heading is removed. Headings classify information for navigation. They never supply a missing transition, reset the explanation, or introduce a subject that the prose has not established.

## Narrative method

Build one causal account in this order:

1. Identify the affected feature, configuration, and implementation-specific security invariant.
2. Explain only the local mechanism that enforces that invariant.
3. Introduce the attacker position and controlled input only after the system is understandable.
4. Follow that input through negotiation, parsing, state changes, missing checks, and the protected sink.
5. Present runtime evidence and controls in the same order as the causal path.
6. Bound affected versions and configurations.
7. Describe the impact observed in the tests, including the conditions under which it occurred and any boundary that limits the result.
8. Explain the repair and the regression tests that preserve intended behavior.
9. End once remediation and regression coverage complete the account. Keep package navigation in the root guide and supporting records unless a report link materially helps verification.

Draft the narrative spine before adding headings. Insert headings only after the prose works as a connected explanation. Use the standard structure in [references/narrative-standard.md](references/narrative-standard.md), adapting labels when the evidence calls for it. Use [assets/report-template.md](assets/report-template.md) when starting a report from scratch.

When creating, normalizing, or exporting a complete disclosure package, also read and apply [references/package-standard.md](references/package-standard.md). Keep the private research archive separate from the vendor-facing package; the latter should expose the smallest complete set of material needed to understand, reproduce, and verify the report.

Treat package architecture as an acceptance gate, not as cleanup after the technical work. Before calling a disclosure ready for human review, verify the vendor tree against the package standard: its names describe product concepts or test scenarios, its root exposes one clear reader journey, its supporting records are organized by verification purpose, and the investigation's internal hierarchy remains only in the private archive. A technically valid report inside an unnormalized research dump is not a finished disclosure package.

## Opening rule

Begin with the affected mode and its security invariant, not with an undefined fictional person, a score, a generic product description, or a protocol tutorial. A good opening answers these questions in order:

- Which component path and configuration are affected?
- What project-specific invariant should hold?
- What failure allows what concrete result?

Use role nouns such as `remote client`, `configured user`, `local process`, or `authenticated RDP client` by default. Use Alice, Bob, Mallory, or Eve only when several identities or owners would otherwise become ambiguous. Define every named actor before using the name.

## Continuity rule

Each paragraph must inherit a subject from the preceding paragraph and advance it. Do not make a heading perform that work. The first sentence after a heading should remain understandable as the next sentence after the preceding section.

Move from the local invariant to its implementation and failure. Introduce a protocol mode, object, identity, or internal state before relying on its role in this code path. Do not explain established industry concepts unless the finding depends on a nonstandard use of them. Explain why a source excerpt matters immediately after the excerpt. Do not leave the reader to infer how two quoted functions connect.

Establish every concept before referring to it explicitly or implicitly. A first mention must identify the concept's role and relevance. Labels such as `affected branch`, `control`, `selected protocol`, or `post-connect path` require an earlier sentence that establishes what is affected, what was controlled, what was selected, or which path is under discussion.

Definite descriptions also require an introduction in the prose. Do not begin a section with `the runtime tests`, `the controls`, `the affected builds`, or a similar phrase merely because the heading names Validation, Controls, or Affected versions. A heading classifies what follows but does not create a referent. Introduce new work through its purpose and relationship to the preceding argument, for example: `To verify that the source-level path reaches activation, I exercised...`.

Use `same`, `this`, `that`, `these`, `those`, `former`, `latter`, and pronouns only when one immediate antecedent is possible. When a reader could resolve the reference in more than one way, repeat the exact noun or state instead. Prefer `the configured-account post-connect branch` over `the same branch`, and `the PROTOCOL_SSL request` over `that request`.

## Sentence cohesion

A period marks the completion of a thought, not merely the end of a fact. Do not turn a paragraph into a sequence of independently correct statements whose relationship is left to adjacency.

When one statement explains, qualifies, contrasts with, conditions, or follows from another, encode that relationship with syntax. Use subordinate clauses and conjunctions such as `because`, `while`, `whereas`, `although`, `so`, and `which` when they express the actual relationship. Keep a cause with its effect, a condition with its consequence, and both sides of a comparison together.

Reserve a new sentence for a new movement in the reasoning. A sentence may carry one principal proposition together with the closely related context needed to understand it. Do not solve atomized prose by producing run-on sentences or combining facts that have no direct logical relationship.

During revision, inspect every pair of adjacent sentences. If the second answers `why?`, `how?`, `under what condition?`, `with what result?`, or `in contrast to what?`, connect the thoughts explicitly unless the separation serves a deliberate emphasis.

Apply the same test to paragraph boundaries. A paragraph should represent one argumentative movement rather than one data category. Keep a test setup with the result it produces, controls with the conclusion they support, and an introducing revision with the later branch and release boundary derived from it. Merge adjacent paragraphs when the second depends entirely on the first and no meaningful change in argumentative purpose occurs.

Do not merge solely to reduce whitespace. Preserve a paragraph break when the report moves from positive evidence to controls, mechanism to validation, direct impact to derived impact, or another genuinely distinct task.

## Evidence and impact

State what the tests directly demonstrated before discussing broader consequences. Name the demonstrated capability again when moving from evidence to a derived consequence. For example, write `Desktop-session input authority can also...` instead of `This authority also supports...`.

Introduce every control through the question it answers. State the variable changed, the behavior expected if the hypothesis is correct, the observed result, and the alternative explanation the result removes. Do not write `I applied a proposed guard` before identifying that the guard is a local test patch, where it runs, and what condition it enforces.

Explain parallel controls individually when they establish different facts. A patched TLS rejection can show that the missing check is causal, a valid-authentication success can show that the patch preserves the intended path, an invalid-authentication rejection can confirm credential enforcement, and an unaffected release using the same dependency can rule out the dependency alone. Do not compress distinct controls into labels and leave the reader to reconstruct their meaning.

Report observed impact without assigning a severity rating, CVSS score or vector, or a researcher-calculated risk tier. Do not expand a demonstrated capability into an untested stronger outcome. Give the recipient the concrete effects, prerequisites, and limits needed for its own assessment without adding a ceremonial statement about who determines severity.

Define scope positively through the configuration and consequences that were tested. Tie each impact claim to its supporting observation. Let the absence of broader claims speak for itself instead of listing untested configurations, privilege boundaries, or speculative consequences. State an untested boundary only when omitting it would materially misrepresent the evidence.

Keep source review, executed tests, preserved records, inference, and unknowns distinct without turning every paragraph into a disclaimer. A limitation belongs where it changes the meaning of a claim.

Reserve `production` for evidence gathered from a representative deployed build and configuration. An unmodified application, published source snapshot, package recipe, or integration-level test does not become a production environment merely because the vulnerable library is exercised through its normal API. Name the evidence directly: `unmodified integration`, `published package source`, `distribution build`, or `representative deployment`. If the project itself describes the software as experimental or lacks a tagged release, preserve that scope instead of promoting it through terminology.

## Authorial presence and information weight

Write as an expert communicating naturally with other experts, not as a neutral evidence serializer. Preserve a restrained authorial presence when it helps the reader weigh timing, significance, or an unexpected result. Words such as `fortunately`, `notably`, or `crucially` are useful when they express a real judgment supported by the surrounding facts. Do not add them mechanically.

Use brief parenthetical asides for relevant observations that deserve less weight than the main proposition. The sentence must remain complete and preserve its technical claim when the aside is removed. A parenthetical may record the author's temporal viewpoint, emphasis, or secondary context, as in `A (at the time of the investigation, very) recent change...`. Do not move evidence required for the argument into an aside.

Trust the audience to infer consequences already inherent in the conversation. Once the report establishes that a regression exists only in unreleased source, it need not explain that the project can fix the regression before release. Explain an implication only when it adds a non-obvious security, implementation, or operational fact.

Let syntax and punctuation express relationships between ideas. A colon may introduce evidence for the preceding conclusion, and sentence order may communicate cause and consequence without announcing either mechanically.

## Audience authority and institutional roles

Respect the recipient's authority over the project. A disclosure sent to maintainers must not explain their own governance back to them, assign upstream decisions to an unnamed third party, or describe maintainers as passive observers of a process they control.

Keep ownership explicit:

- The researcher can describe a test patch, the behavior it changes, and the results obtained with it.
- The maintainers decide whether and how a change enters their repository.
- The report may state an observed repository fact, such as the absence of a release tag at a checked date, when it determines affected-version scope.
- The report should not say that a researcher's local patch `has not been accepted upstream`; the recipients are the people empowered to review and integrate it.

Describe remediation technically and stop at the handoff boundary. Say what invariant the implementation must enforce and how the supplied test patch behaved. Do not narrate the maintainers' future decision or present their own repository status as information they need explained.

## Claim economy

State the claims the evidence supports, then stop. Do not add a sentence whose only purpose is to deny an inference the report never creates, such as `without implying widespread deployment`, `this should not be interpreted as`, or `no claim is made that`. Add a boundary only when the surrounding evidence could reasonably support the stronger reading or when the distinction changes impact, scope, reproduction, or remediation.

Do not follow concrete facts with an abstract sentence that merely renames them. If a paragraph already states the necessary configuration and network reachability, a sentence saying that those prerequisites `define the attack surface` adds no information. Keep a summary only when it changes the level of analysis or provides a conclusion needed by the next paragraph.

During revision, ask of every cautionary or summarizing sentence: `Which plausible claim would the report make without this sentence?` Delete the sentence when there is no concrete answer.

Remove procedural status statements whose meaning is already inherent in the artifact. Beyond adding no information, statements such as `this local patch has not been accepted upstream` misassign institutional authority when the recipients control the upstream repository. Mention submission or fix status only when it is a factual part of version scope or disclosure history and can be stated without explaining the recipients' own process to them.

Audit quality adjectives and superlatives such as `source-compatible`, `complete`, `narrowest`, `independent`, `equivalent`, and `verified`. Keep one only when the report defines the property, evidence supports it, and the distinction helps the reviewer decide something. Replace the adjective with the concrete fact whenever possible.

Keep package navigation in the root guide and operational detail in Reproduction. Do not interrupt Validation to announce that the package contains records already available under self-explanatory scenario names, unless a specific record changes how the validation claim can be assessed.

## Unprompted contrast

Do not introduce information through a contrast the reader did not need. Constructions such as `supports X rather than Y`, `X, not Y`, or `not merely X but Y` often invent an alternative and then reject it instead of stating the relevant fact. State what an artifact does, what evidence shows, or what the researcher must provide directly.

Turn negative capability inventories into positive interfaces and requirements. Replace `The package is not a complete environment and does not build the server` with `The package reconstructs the client request. To execute it, provide the server build, session, and instrumentation.`

Keep a contrast when both alternatives are materially present in the investigation. Contrasting a TLS path with an NLA path, observed impact with derived impact, or a local patch with an accepted upstream fix may be necessary. Even then, prefer direct wording when it is equally clear.

Scan `rather than`, `instead of`, `not ... but`, `not merely`, and long `does not` lists during revision. For each occurrence, ask whether the rejected alternative was already plausible from the evidence or preceding prose. Remove the contrast when the report introduced the alternative itself.

## Purposeful repetition

Repetition is useful when the report returns to an established fact for a different purpose. The overview may state the result, Vulnerability may explain its source path, Validation may supply the executed proof, Affected versions may establish provenance, and Impact may classify the authority obtained. Each return must either add a new layer or perform different argumentative work.

Make an intentional return visible. Use a precise callback such as `The three runs summarized in the overview...`, `As established in System and security model...`, or `The unreleased-only scope comes from...` when the relationship would otherwise look accidental. Name the exact earlier conclusion rather than writing a generic `as mentioned above`.

Remove repeated material when the later passage neither adds evidence nor changes the level of analysis. Prefer keeping exact hashes, counts, environment details, and controls in their natural sections while letting the overview carry only the result needed to orient the reader.

Audit repeated claims across sections, not only within paragraphs. For each recurrence, identify its new purpose in a few words. Delete or consolidate the recurrence when no new purpose exists.

## Style

- Prefer ordinary technical language, concrete verbs, and complete causal explanations.
- Assume domain expertise while supplying all report-specific context.
- Explain relationships and invariants rather than definitions the audience already knows.
- Use headings as taxonomy, not narration.
- Avoid cold openings with fictional actors.
- Avoid semicolons in prose.
- Avoid scanner language, ceremonial caveats, generic confidence statements, and repeated summaries.
- Avoid mechanically spelling out an implication that an expert reader already receives from the preceding sentence.
- Avoid sentence atomization: related facts should read as one developed thought rather than a list separated by periods.
- Avoid paragraph atomization: setup and result, or evidence and its immediate conclusion, should not be split into separate blocks without a real change in argumentative purpose.
- Avoid defensive non-claims and abstract restatements of facts the paragraph has already made clear.
- Avoid procedural status filler, unsupported quality labels, and package narration duplicated by the root guide or records tree.
- Preserve institutional roles: describe the researcher's evidence and leave repository adoption decisions with the maintainers who receive the report.
- Avoid unprompted contrastive framing. State the relevant capability, requirement, or finding directly unless both alternatives materially affect the analysis.
- Make repeated facts intentional and additive. Use precise callbacks when returning to an earlier result, and remove repetitions that perform no new work.
- Use first person only for work actually performed.
- Keep hashes out of the main story unless an unreleased revision or introducing change makes them necessary.
- Do not restate the same attack in every section. Each repetition must add a new fact or narrower boundary.
- Audit every relational word and pronoun for a unique antecedent before accepting the draft.

## Package consistency

After rewriting, reconcile the report with version matrices, PoC documentation, proposed patches, and supporting records. Preserve raw evidence. Rebuild checksums only after the final prose passes factual review.

Package consistency does not require shipping every retained artifact. Preserve original records in the private research archive, then select and normalize the vendor-facing evidence according to [references/package-standard.md](references/package-standard.md). Never delete unique source evidence merely to simplify an export.

Read [references/narrative-standard.md](references/narrative-standard.md) before drafting or substantially rewriting a report.
