# Prompt Builder

A skill for Codex and other AI agents that turns a rough idea, or a weak prompt, into one you can paste into an AI tool.

It covers chat assistants (ChatGPT, Claude, Gemini), agents that take actions (Codex, Claude Code, Cursor), and image, video, voice, and music tools.

## Install

```bash
npx skills add jdaaduch/prompt-builder
```

Or copy `skills/prompt-builder` into `~/.agents/skills/`.

## Use

In Codex, type `$prompt-builder` followed by your idea:

```text
$prompt-builder a prompt for ChatGPT to make a study guide for my calculus exam
```

You get one prompt to copy, the blanks to fill in, and any assumptions it made.

## What's inside

| File | Purpose |
|---|---|
| [SKILL.md](skills/prompt-builder/SKILL.md) | The main steps |
| [text-models.md](skills/prompt-builder/references/text-models.md) | Chat assistants and API models |
| [agents.md](skills/prompt-builder/references/agents.md) | Coding, app-building, and browser agents |
| [media.md](skills/prompt-builder/references/media.md) | Image, video, voice, and music tools |

Model advice was last checked on 26 December 2026.

## Credit

Adapted from [prompt-master](https://github.com/nidhinjs/prompt-master) by Nidhin Joseph Nelson, under the MIT license.
