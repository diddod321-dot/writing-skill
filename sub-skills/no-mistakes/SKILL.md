---
name: no-mistakes
description: Apply a deliberate review, test, documentation, and lint gate before repository changes are considered ready.
source: https://github.com/kunchenguid/no-mistakes
reviewed_revision: main@598ecdb41f2d
license_status: MIT
---

# No Mistakes adapter

## Activate when

Maintaining this repository, editing its skill documents, or preparing a change that needs review and validation.

## Apply

- Review the diff for scope, accuracy, links, and consistency with the core skill.
- Run the smallest relevant checks and inspect their results.
- Keep fixes limited to the requested change; document unresolved checks accurately.
- Require human approval for changes that alter intended meaning or workflow.

## Relationship to `@writing`

This adapter governs repository-maintenance quality, not story generation.

## Boundaries

Do not run its `git push` workflow, open pull requests, install its agent tooling, or grant it repository permissions unless a separate request explicitly asks for that operation.
