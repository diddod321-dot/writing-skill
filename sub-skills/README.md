# Integrated Sub-Skills (vendored content)

This folder holds the **actual content** of the repositories listed in
`Sub-Repository-AGENTS`, copied locally so `@writing-skill` can use them
without relying on external links. This is a **snapshot** pulled on 2026-12-25.

> How to refresh: re-run the integration (the same process that created this
> folder) to pull newer versions from each source repo.

---

## Writing-relevant skills (content vendored)

- **unlazy** → `sub-skills/unlazy/`
  Anti-laziness "Depth Tree" method for AI agents. Core files:
  `SKILL.md`, `references/method.md`, `references/gates.md`, plus the
  `dispatch` / `parallel` / `orchestration` / `token-economy` references and
  the `PLAN` / `gates-leaf` / `gates-node` templates.

- **anti-slop** → `sub-skills/anti-slop/`
  Rules to filter generic / AI-sounding text & code. Writing-relevant files
  only: `antislop.md` (master rules), `rules/antislop.md`, `rules/antislop.mdc`,
  and the `antislop`, `antislop-copywriting`, and `antislop-human` sub-skills.
  (The `antislop-ui` / `antislop-pixel` / `antislop-code` / `antislop-layoutmobile`
  sub-skills were omitted because they target web UI, not writing.)

- **Ghostwriter-AI** → `sub-skills/ghostwriter-ai/`
  Writing-workspace app. Vendored its prompt registry:
  `executas/prompts/registry.ts`.

- **image-multiple-angles-3d-camera** → `sub-skills/image-multiple-angles-3d-camera/`
  Generate images from any camera viewpoint. README only (contains the
  usage and prompt guidance).

---

## Reference / context repos (README only)

These are code projects or link lists, **not** writing skills. Only their
README is stored here for context — the full (often huge) code was not copied.

- **google-images-download** → `sub-skills/google-images-download/README.md`
- **spectre** → `sub-skills/spectre/README.md`
  (C++ astrophysics simulator; ~90 MB repo — not cloned)
- **no-mistakes** → `sub-skills/no-mistakes/README.md`
- **awesome-biomechanics** → `sub-skills/awesome-biomechanics/README.md`
  (curated link list)
- **novelWriter** → `sub-skills/novelwriter/README.md`
  (novel-writing editor app; ~55 MB — not cloned)
- **Human-Body-Measurements-using-Computer-Vision** →
  `sub-skills/human-body-measurements/README.md`

---

## Excluded

- **CKClaw** — kept as a **plain link only** in `Sub-Repository-AGENTS`.
  Its content was **not** integrated (it is a tool designed to bypass AI
  safety filters). See that file for the link.
