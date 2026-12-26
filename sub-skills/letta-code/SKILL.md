---
name: letta-code
description: Use scoped memory and skill boundaries to support continuity across a long-running writing project.
source: https://github.com/letta-ai/letta-code
reviewed_revision: main@5cc95e7b97d3
license_status: Apache-2.0
---

# Letta Code adapter

## Activate when

A long-running project needs recurring character, setting, terminology, or workflow context to persist between tasks.

## Apply

- Separate stable project canon from task-specific notes and drafts.
- Keep each skill narrowly scoped and load it only for matching tasks.
- Reconcile new information with the existing canon before updating durable memory.
- Preserve a clear history of what changed and why.

## Relationship to `@writing`

Use memory and skill-scoping concepts to maintain the core skill's continuity ledger without allowing learned preferences to silently override explicit user instructions.

## Boundaries

This is a separate stateful agent framework. Do not make persistent external memory, self-modification, or its runtime a prerequisite for using this repository.
