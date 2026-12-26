---
name: muse4ai
description: Apply optional patterns for named specialist roles, durable context, and explicit handoffs between skills.
source: https://github.com/andrew-babo/muse4ai
reviewed_revision: main@d3ff10effb40
license_status: MIT
---

# Muse4AI adapter

## Activate when

A task involves designing a repeatable multi-role writing workflow, continuity handoffs, or scoped specialist responsibilities.

## Apply

- Give each role one clear responsibility and define the information it receives and returns.
- Store durable project facts separately from temporary task context.
- Make handoffs explicit and reconcile conflicting notes against the project's canonical source.
- Use a role only when its work is needed; avoid adding agents for simple requests.

## Relationship to `@writing`

This can inform how specialist research and writing passes connect; the core skill remains the canonical writing instruction.

## Boundaries

This is an independent desktop application with account and platform requirements. Do not add its runtime, account integrations, MCP endpoints, or network services to the writing skill.
