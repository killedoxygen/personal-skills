# [Concrete vulnerability title]

## Overview

[Begin with the affected component path, configuration, implementation-specific invariant, concrete failure, and result. Assume the reader understands common security and systems concepts. Introduce the attacker only after the local boundary is clear.]

## System and security model

[Explain only the project-specific architecture, identities, state, callbacks, configuration, and expected invariant needed for this defect. Continue naturally from the overview without teaching established concepts.]

## Vulnerability

[Trace the controlled input from the real entry point through each meaningful decision and state change to the protected sink. Introduce and explain source excerpts in causal order.]

## Validation

[Describe the test topology, successful runs, meaningful controls, excluded runs, and what each result establishes. Keep counts aligned with retained evidence.]

## Affected versions

[Identify the introducing change, checked branches, affected releases, unaffected controls, fixed versions, and unresolved distribution scope.]

## Impact

[Describe the observed confidentiality, integrity, or availability effects, the conditions under which they occurred, and limits that prevent a stronger reading. Do not assign severity, a CVSS score or vector, or an untested consequence.]

## Reproduction

[Describe exactly what the package contains, what environment remains necessary, safe relative commands, expected positive and negative results, and cleanup.]

## Remediation

[State the invariant the code must enforce, the location of the check, intended behavior that must remain, the status of any proposed patch, and regression cases.]
