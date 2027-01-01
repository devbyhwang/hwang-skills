# guide

[한국어](README.md) · **English**

[![MIT License](https://img.shields.io/badge/License-MIT-blue.svg)](../../LICENSE)

`$guide` helps you choose one next step and drafts a prompt you can send to an AI assistant. It leaves your files unchanged and waits for you to decide whether to act on the suggestion.

## Installation

On macOS or Linux, run these commands in a directory where you want to clone the repository. They leave any existing installation of `guide` in place.

```sh
git clone https://github.com/devbyhwang/hwang-skills.git
mkdir -p "$HOME/.agents/skills"
if [ -e "$HOME/.agents/skills/guide" ] || [ -L "$HOME/.agents/skills/guide" ]; then
  echo 'guide is already installed. Compare the two versions before updating.'
else
  cp -R hwang-skills/skills/guide "$HOME/.agents/skills/"
fi
```

Start a new Codex chat and type `$guide`. If it does not appear in the skill list, restart Codex and check again.

## Usage examples

| Prompt | Purpose |
| --- | --- |
| `$guide` | Pick a next step based on the conversation and available project records. |
| `$guide Are we on the right track?` | Check how the current task supports the overall goal. |
| `$guide Is this enough to finish?` | Check the results against the agreed completion criteria. |
| `$guide Give me only a prompt to start a new chat.` | Carry decisions, constraints, and the next task into another chat. |

### Sample response

The skill uses Korean section headings. This example translates them into English.

> I've picked ten photos for a book about local shops. I'm still unsure who the book is for. `$guide`

#### Current progress

You've selected ten photos. The next decision is who the book is for and what story to tell.

#### Work plan

- [x] Select ten photos
- [ ] Choose the primary audience (decision needed)
- [ ] Sequence the photos and outline the story

#### Recommended next step

Compare the stories the same photos could tell a longtime resident and a first-time visitor.

**Prompt to copy**

```text
I'm planning a book with ten photos of local shops.
Give me one story idea for residents and another for first-time visitors.
Compare the two and recommend an audience. Keep this to the audience
and story direction for now. Hold off on drafting the book.
```

## Scope and limitations

- The skill can only track progress from conversations and records it can access. When starting a new chat, include recent decisions or paths to relevant files.
- It reads relevant materials without saving a separate progress log. If the task is unclear, it asks one clarifying question.
- It skips the suggested prompt when the work is complete or all that remains is waiting for an outside response.

[Skill instructions](SKILL.md) · [Display settings](agents/openai.yaml) · [All skills](../../README.en.md)

## License

Copyright © 2027 devbyhwang · [MIT License](../../LICENSE)

You may use, modify, and distribute this skill, including commercially. Include the copyright and permission notices in all copies or substantial portions of the software.
