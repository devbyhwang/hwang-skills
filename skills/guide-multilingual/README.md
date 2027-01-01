# Guide · Multilingual

[![MIT License](https://img.shields.io/badge/License-MIT-blue.svg)](../../LICENSE)

Get a progress summary, a checklist and one recommended next action in your language. When AI can help, the response includes a prompt to copy. The skill gives guidance only and leaves your files unchanged.

This optional skill has its own command. The [original Korean guide](../guide/README.en.md) keeps its fixed Korean headings. You can install both.

## Installation

On macOS or Linux, run these commands from a directory where you want to clone the repository. If you already have an up-to-date clone, run only the second block from its parent directory.

```sh
git clone https://github.com/devbyhwang/hwang-skills.git
```

```sh
dest="$HOME/.agents/skills/guide-multilingual"
if [ -e "$dest" ] || [ -L "$dest" ]; then
  echo 'Already installed. Compare versions before updating.'
else
  mkdir -p "$HOME/.agents/skills" && cp -R hwang-skills/skills/guide-multilingual "$dest"
fi
```

Start a new Codex chat and type `$guide-multilingual`. Restart Codex if the skill is missing.

## Usage examples

| Message | Expected response |
| --- | --- |
| `$guide-multilingual What should I do next?` | English |
| `$guide-multilingual 다음에는 뭘 하면 좋을까?` | 한국어 |
| `$guide-multilingual 次に何をすればいい？` | 日本語 |
| `$guide-multilingual ¿Qué falta por revisar?` | Español |
| `$guide-multilingual Answer in French. What should I do next?` | Français |

An explicit language request takes priority, followed by the language of the current request, then the most recent clear user language. With no language cues, the default is English. Headings, status labels and prompts follow the same rule. Language quality depends on the model.

## Response format

The default response uses three sections in this order.

| English | 한국어 |
| --- | --- |
| Current Progress | 현재 진행 상황 |
| Next Steps | 앞으로의 진행 순서 |
| Recommended Next Action | 지금 추천하는 작업 |

For a prompt alone, try `$guide-multilingual Give me only a handoff prompt for a new chat.` If no task can be identified, the skill asks one question. It does not save a separate progress log.

[Instructions](SKILL.md) · [All skills](../../README.en.md) · [한국어 목록](../../README.md)
