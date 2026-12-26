# Linked skill sources

For simple connection steps, see [`GETTING-STARTED.md`](GETTING-STARTED.md). The complete core writing specification lives in [`README.md`](README.md). [`SKILL.md`](SKILL.md) is the portable agent entry point; the original PDF source is preserved at [`docs/writing-skill-original.pdf`](docs/writing-skill-original.pdf). The upstream project also identifies the main skill as [`@writing-skill`](https://github.com/diddod321-dot/writing-skill/blob/main/%40writing-skill).

For agent discovery, see [`AGENTS.md`](AGENTS.md), [`CLAUDE.md`](CLAUDE.md), [`GEMINI.md`](GEMINI.md), [Copilot instructions](.github/copilot-instructions.md), or [`llms.txt`](llms.txt). Use the core skill first. Load a linked adapter only when its activation conditions match the request; adapters provide focused research or workflow support and do not override core writing instructions. The complete routing index is in [`sub-skills/README.md`](sub-skills/README.md).

## External repositories

| Upstream repository | Local adapter | Use |
| --- | --- | --- |
| [Ghostwriter-AI](https://github.com/Juggernaut7/Ghostwriter-AI) | [`ghostwriter-ai`](sub-skills/ghostwriter-ai/SKILL.md) | Structured drafting and text-transformation workflows |
| [unlazy](https://github.com/Leonxlnx/unlazy) | [`unlazy`](sub-skills/unlazy/SKILL.md) | Acceptance ledgers and evidence-based completion checks |
| [anti-slop](https://github.com/miqdadbadjuber/anti-slop) | [`anti-slop`](sub-skills/anti-slop/SKILL.md) | Specific, purposeful prose and quality review |
| [google-images-download](https://github.com/hardikvasa/google-images-download) | [`google-images-download`](sub-skills/google-images-download/SKILL.md) | Optional visual-reference research |
| [SpECTRE](https://github.com/sxs-collaboration/spectre) | [`spectre`](sub-skills/spectre/SKILL.md) | Specialist multiphysics and scientific-computing reference |
| [no-mistakes](https://github.com/kunchenguid/no-mistakes) | [`no-mistakes`](sub-skills/no-mistakes/SKILL.md) | Repository review and validation gates |
| [awesome-biomechanics](https://github.com/modenaxe/awesome-biomechanics) | [`awesome-biomechanics`](sub-skills/awesome-biomechanics/SKILL.md) | Biomechanics research discovery |
| [novelWriter](https://github.com/saga-soft/novelWriter) | [`novelwriter`](sub-skills/novelwriter/SKILL.md) | Long-form project and continuity organization |
| [Human Body Measurements using Computer Vision](https://github.com/farazBhatti/Human-Body-Measurements-using-Computer-Vision) | [`human-body-measurements`](sub-skills/human-body-measurements/SKILL.md) | Image-derived anthropometry research and limitations |
| [Image Multiple Angles 3D Camera](https://github.com/ShuaixinHuang/image-multiple-angles-3d-camera) | [`image-multiple-angles-3d-camera`](sub-skills/image-multiple-angles-3d-camera/SKILL.md) | Alternate-view exploration and camera continuity |
| [CKClaw](https://github.com/cimengror3/CKClaw) | [`ckclaw`](sub-skills/ckclaw/SKILL.md) | Bounded agent-security and threat-model reference |
| [GPT Image Realism Engine](https://github.com/Lortbyron/gpt-image-realism-engine) | [`gpt-image-realism-engine`](sub-skills/gpt-image-realism-engine/SKILL.md) | Photographic image-prompt craft |
| [Muse4AI](https://github.com/andrew-babo/muse4ai) | [`muse4ai`](sub-skills/muse4ai/SKILL.md) | Optional role, memory, and handoff patterns |
| [Letta Code](https://github.com/letta-ai/letta-code) | [`letta-code`](sub-skills/letta-code/SKILL.md) | Scoped skills and long-running project memory |

Each adapter records a reviewed upstream revision and license status. These are references, not vendored dependencies; check the adapter before reusing upstream code, data, or assets.
