---
name: google-images-download
description: Support optional visual-reference research for a writing or image-prompt task.
source: https://github.com/hardikvasa/google-images-download
reviewed_revision: master@9057dad76ce4
license_status: MIT
---

# Google Images Download adapter

## Activate when

The user requests visual references, research images, or a reference board for a scene, location, object, clothing, or camera composition.

## Apply

- Prefer search and inspection over downloading; record the original creator, source URL, and any usage/license information for each reference.
- Use reference images to check visible attributes such as room layout, garment construction, or camera placement, not to infer unsupported private facts.
- Keep reference metadata with the research notes so a later prompt can distinguish evidence from invention.

## Relationship to `@writing`

Use references to ground setting and visual composition; the core skill governs the written scene and its continuity.

## Boundaries

This is a Selenium/Chrome image-downloader project, not a required writing dependency. Do not install or execute the downloader as part of ordinary writing; search-engine indexing is not permission to reuse an image.
