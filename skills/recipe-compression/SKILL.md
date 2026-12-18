---
name: recipe-compression
description: Compress workspaces into practically lossless, agent-readable collections of recipes, pointers, receipts and irreducible material. Use when reducing storage while preserving the ability to recover, reproduce and continue existing work.
---

# Recipe compression

Find the smallest practically lossless representation of a workspace. Minimize storage while preserving the information necessary to reconstruct, understand, verify and continue its useful work. Byte loss is acceptable wherever it causes no practical information loss.

Read and understand the material before deciding how to represent it. Preserve discoveries, reasoning, decisions, unsuccessful approaches, limitations, unfinished work and their relationships.

- A recipe describes how to reconstruct something. Include the exact inputs, revisions, dependencies, configuration, commands and expected results needed to recover it.
- A pointer identifies where something already exists and how to retrieve it unambiguously. Prefer durable locations and immutable identities. Reuse shared material across recipes and workspaces.
- A receipt records what actually happened. Preserve the relevant conditions, actions, observations, results and supporting evidence. A recipe can reproduce an experiment. Its receipt preserves the historical observation even if the experiment cannot be repeated.

Exploit repetition, regularity, derivability and existing external resources. Represent generated data through its generating rules, repeated structures through their common form and variations, and recoverable material through recipes and pointers. Apply this recursively to the representations themselves.

Optimize for agent comprehension. Human readability, grammatical completeness and visual presentation are optional. Omit articles, redundant wording and formatting wherever meaning remains unambiguous. An agent must be able to understand the representation without guessing.

Retain raw material only to the extent that further compression would sacrifice useful information or make recovery impractical. Changing formats, serializing data or embedding entire artifacts in Markdown does not by itself constitute compression.

Before removing anything, consider what would become impossible to recover, establish or continue if the original disappeared. Resolve pointers, check consequential recipes where practical and preserve unresolved material. Remove superseded bulk within the authorized scope.
