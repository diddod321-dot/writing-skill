---
name: image-multiple-angles-3d-camera
description: Explore alternate camera viewpoints while preserving a scene's geometry and visual continuity.
source: https://github.com/ShuaixinHuang/image-multiple-angles-3d-camera
reviewed_revision: main@5f169ddb9655
license_status: MIT
---

# Multi-angle 3D camera adapter

## Activate when

A task needs camera-angle alternatives, a visual shot plan, or continuity checks across several views of one setting.

## Apply

- Lock subject positions, room geometry, lighting, and scale anchors before proposing a new view.
- Change camera position to reveal new action or spatial information rather than repeat the same moment.
- Track which foreground objects occlude which subjects after each viewpoint change.
- Treat generated alternate views as proposals and compare them to the established scene reference.

## Relationship to `@writing`

Use this viewpoint-planning method to support the core skill's camera grammar; keep story scale and continuity fixed across views.

## Boundaries

The upstream application uses a particular model backend whose angle control may not generalize. No app, model, or generated image is required for text-only work.
