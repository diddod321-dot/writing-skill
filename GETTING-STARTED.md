# Getting Started: Use This Writing Skill with an AI

You do not need to install anything or run commands. The AI just needs to be able to read this repository.

## The easiest way

If your AI app can connect to GitHub:

1. Connect your GitHub account in that app.
2. Give it access to `diddod321-dot/writing-skill`. Reading access is enough to use the skill; the AI does not need permission to change the repository.
3. Start a chat and paste the prompt below.

The exact connection steps depend on the AI app. Connecting GitHub does not always mean the AI has read every file, so the prompt asks it to confirm what it can access.

## If your AI cannot connect to GitHub

Paste this repository link into the chat:

<https://github.com/diddod321-dot/writing-skill>

If the AI cannot open links, attach these files instead:

- `SKILL.md`
- `README.md`
- `sub-skills/README.md`
- The adapter files under `sub-skills/` that fit your request

You can attach the whole repository as a ZIP if that is easier. You do not need to include or install the original PDF to use the writing instructions.

## Copy and paste this prompt

> Use the writing skill at https://github.com/diddod321-dot/writing-skill. Read `SKILL.md`, the complete `README.md`, and `sub-skills/README.md`. Choose the sub-skill adapters that fit my request and keep the core instructions intact. First tell me whether you could read those files and which adapters apply. Then do this: **[write your request here]**

If the AI says it cannot read the files, use the upload option above. Do not assume it has access just because you pasted a link.

## GPT or ChatGPT

If your ChatGPT account offers a GitHub connection, connect it and allow access to this repository. In a new chat, paste the prompt above. If it cannot find the files, paste the repository link or attach the files listed above.

## Gemini

If you use Gemini CLI in a project folder, `GEMINI.md` points it to the full instructions. Regular Gemini chat may not read that file automatically; paste the repository link and the prompt above, or attach the files if Gemini cannot open the link.

## Muse

If your Muse setup lets you add project instructions or skills, give it this repository link and add `SKILL.md` as the entry point. Then use the prompt above. If your Muse setup cannot open GitHub links, attach `SKILL.md`, `README.md`, and the matching adapter files.

## Other AI assistants

Use the same prompt. Assistants that recognize `SKILL.md`, `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `llms.txt`, or GitHub repository instructions may find the guide automatically; when unsure, paste the link and ask the assistant to confirm which files it read.

## What the linked sub-skills do

There are 14 adapters for writing workflows, prose quality, visual research, camera planning, biomechanics, project continuity, agent workflows, and related topics. The index at [`sub-skills/README.md`](sub-skills/README.md) says when each one applies. The main writing instructions in [`README.md`](README.md) remain the source of truth.

## Useful links

- [Repository](https://github.com/diddod321-dot/writing-skill)
- [Agent entry point](SKILL.md)
- [Complete writing instructions](README.md)
- [Sub-skill index](sub-skills/README.md)
- [All upstream sources](LINKS.md)
