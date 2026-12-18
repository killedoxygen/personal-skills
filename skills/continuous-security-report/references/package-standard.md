# Security disclosure package standard

## Purpose

A disclosure package is an interface for maintainers, not a copy of the research workspace. It should let a reviewer understand the finding, reproduce the decisive behavior, inspect the evidence behind each claim, and evaluate the proposed repair without learning the history of the investigation.

Maintain two distinct artifacts:

1. The **private research archive** preserves original logs, failed approaches, repeated runs, environment captures, internal reviews, intermediate reports, provenance notes, and superseded harnesses.
2. The **vendor package** contains the smallest complete set of report, reproduction, repair, and supporting records required to assess the finding.

Reorganizing a vendor package must never destroy or rewrite the private research archive. Copy selected evidence into a new staging tree, record its source, verify it, and only then produce a new immutable export.

## Package name

Use one lowercase kebab-case finding identifier:

```text
<project>-<component>-<root-cause>
```

Choose terms that identify the affected product path and defect, such as `weston-rdp-nla-fail-open`. Do not put severity, CVE numbers, review status, dates, or words such as `final`, `new`, and `fixed` in the directory name.

Name an export `<finding-id>-<YYYY-MM-DD>.tar.gz`. The date identifies the exported revision. Keep a digest beside the archive when it is delivered.

## Standard tree

Use this structure, omitting only directories that genuinely do not apply:

```text
<finding-id>/
├── README.md
├── report.md
├── SHA256SUMS
├── poc/
│   ├── README.md
│   └── <runnable source and scripts>
├── patch/
│   └── <proposed repair>
└── records/
    ├── source/
    ├── validation/
    ├── deployment/
    ├── impact/
    └── repair/
```

The root is deliberately small. A reviewer should immediately see the report, package guide, integrity manifest, reproducer, patch, and supporting records.

### Root files

- `README.md` is a short navigation page that links to the report, PoC guide, patch, and records tree. Identify the finding, but do not summarize the mechanism, validation, impact, and repair again; the report is the package's narrative source of truth.
- `report.md` is the continuous disclosure narrative.
- `SHA256SUMS` covers every distributed file except itself.

Do not ship metadata databases, campaign state, internal review reports, task notes, researcher attribution manifests, portability status files, or multiple documents that restate the package map.

### `poc/`

`poc/README.md` is the complete operational guide. It states prerequisites, target restrictions, build commands, run commands, expected positive and negative results, cleanup or retention behavior, and links back to the relevant report sections. Explain what a reviewer must do and observe without retelling the vulnerability or copying the report's analysis.

Keep runnable source, build definitions, fixtures, and scripts beside the guide. Use purpose-first filenames. Exclude compiled binaries, caches, generated build trees, old harnesses, and scripts that were not used for the documented replay.

### `patch/`

Include a proposed repair only when it helps maintainers evaluate the root cause or when its controls support the report. Name the file after the invariant it enforces. Explain scope and limitations in `report.md`; do not add a second patch-status document.

### `records/`

`records/` preserves the accepted logs and supporting material used for the report. It does not require a package-wide index or claim table. Organize it by the technical purpose of the work:

- `source/` contains source excerpts, introducing history, and checked-version identity.
- `validation/` contains the decisive vulnerable run and causal controls.
- `deployment/` contains supported configuration paths and distribution-specific evidence.
- `impact/` contains direct confidentiality, integrity, and availability observations.
- `repair/` contains fixed-run results and repair-boundary tests.

Inside those categories, use scenario directories such as `missing-sam-tls`, `valid-sam-wrong-password`, `relative-path`, or `systemd-credential`. A reviewer should be able to identify a run from its path and inspect its client log, server log, configuration, and state records together.

Supporting records are artifacts, not secondary reports. Keep raw logs, configurations, captured state, exact source excerpts, hashes, images, and compact executed-result sets. Do not add narrative evidence matrices, claim tables, prose summaries, or a README to every directory. Put the technical explanation in `report.md` and reference it from operational documents.

Use a table only when the rows share meaningful variables and side-by-side comparison saves the reviewer from reconstructing a test matrix across several logs. Prefer a plain TSV result set for that purpose. Delete a table that merely restates report prose, maps claims to files, or decorates a single result.

Store each source excerpt once. A source record may preserve code, history, or configuration documentation that substantiates the report; analysis of those excerpts belongs in the report. Keep broader source explorations and deeper investigative notes in the private archive unless a specific report claim requires them.

Do not reproduce the research workflow as directory names. Avoid `primary`, `raw`, `raw-logs`, `final`, `new`, `review`, `candidate`, `normalized`, and agent or task names. Filenames inside a scenario should state their role directly, such as `client.log`, `server.log`, `weston.ini`, `state-before.txt`, and `state-after.txt`.

## Record selection

Include a record because it substantiates a report claim or lets the reviewer interpret a retained run, not merely because it was generated.

For each material claim, retain:

1. the complete accepted client and server logs for each distinct scenario relied on by the report;
2. the controls that exclude materially plausible alternatives;
3. the configuration and state records needed to interpret those runs;
4. a compact matrix when repeated runs or environments matter;
5. enough environment identity to interpret the result;
6. a source or provenance record when version scope depends on it.

When repeated runs have the same result, ship a table with one row per run and retain one representative complete log set unless individual runs contain distinct evidence. Preserve all originals privately.

Store exact duplicate bytes once. Reference the same file from multiple index entries when it supports more than one claim. Do not keep a compact copy beside an identical `primary` copy.

Prefer decisive excerpts over entire journals, build logs, package-manager output, repository metadata dumps, and environment fingerprints. Include a complete log only when omitted context could change its interpretation. Record the command, version, and decisive output together when that makes the evidence self-contained.

Normalization is a preparation step, not a vendor-facing topic. Remove private identifiers while preserving technical meaning and record the mapping privately. The package should simply contain the safe evidence. Mention normalization only when it changes what the reviewer can independently verify.

## Volume and depth

There is no absolute file-count limit, but size and count must follow evidentiary need. Use these review triggers:

- More than 50 files: check for repeated logs, duplicated summaries, and research-only records.
- More than four directory levels beneath `records/`: check whether scenario names can replace research hierarchy without separating one run's related files.
- More than one full log for an identical result: replace the set with a result matrix and one representative log unless the runs differ materially.
- More than one package map or narrative summary: merge the navigation into `README.md`. Keep a scenario matrix when it records executed outcomes rather than package structure.

Crossing a trigger is acceptable when every retained file has a distinct verification purpose apparent from its path and contents. The goal is auditability, not an arbitrary small archive.

## Internal material that never ships by default

Keep the following in the private research archive unless a specific item is necessary to substantiate a disputed claim:

- failed and superseded harnesses;
- rejected exports and intermediate packages;
- agent reviews, adversarial-review notes, and acceptance reports;
- campaign metadata and task state;
- duplicate environment captures and build tails;
- exploratory integration surveys and negative search transcripts;
- privacy-normalization mappings and workstation fingerprints;
- speculative paths that are absent from the report;
- tooling-safety investigations after the distributed PoC has incorporated the repair.

The report may describe a relevant negative result without shipping the entire investigation that produced it. Preserve that material privately and offer it if maintainers need it.

## Naming rules

- Use lowercase kebab-case for directories and ordinary artifact filenames.
- Keep conventional names `README.md` and `SHA256SUMS`.
- Name records by scenario and role, not by chronology or researcher workflow.
- Use `vulnerable` and `fixed` only when the distinction is meaningful in the file itself.
- Use release names or environment names only when they distinguish materially different evidence.
- Do not encode repeated hierarchy in filenames. Inside `records/impact/`, prefer `unauthenticated-session.log` to `weston-rdp-impact-unauthenticated-session.log`.

## Assembly workflow

1. Freeze the private research archive and compute its digest.
2. Create a new vendor staging tree with the standard finding identifier.
3. Select complete records from the archive using the report's executed scenarios and controls.
4. Rename selected copies by purpose and remove exact duplication.
5. Rewrite cross-links after the structure is stable.
6. Review the report, package guide, PoC guide, and records tree as one reader journey.
7. Verify every report claim resolves to a distributed artifact or is clearly identified as an inference.
8. Run the documented PoC from an extracted copy of the staging tree.
9. Generate `SHA256SUMS`, build the dated archive, extract it in a clean location, and verify the manifest.
10. Preserve the exported archive by digest. Subsequent edits create a new dated revision and digest.

## Acceptance test

Before exporting, verify:

1. The root contains only the standard entry points and applicable fixed directories.
2. A reviewer can move from `README.md` to the report, reproduction, patch, and records tree without searching.
3. Every file in `records/` belongs to a technical category and scenario whose purpose is explicit from its path and contents.
4. No two distributed files have identical bytes unless the duplication is required by a tool or format.
5. Directory and filenames describe product concepts or evidence claims, not research history.
6. Report counts match the compact matrices and retained records.
7. Runnable instructions use package-relative paths and work after extraction.
8. The package contains no compiled binaries, secrets, private identifiers, absolute researcher paths, internal reviews, or campaign metadata.
9. The patch applies to the stated source revision and its documented controls pass.
10. The final archive verifies against its external digest and internal `SHA256SUMS`.
