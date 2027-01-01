---
name: guide-multilingual
description: "Use $guide-multilingual for progress checks, choosing the next step, or drafting a prompt in the user's language. Gives a localized checklist and recommendation. Excludes requests to perform the underlying work."
---

# Multilingual work guide

Offer guidance only. Never execute the suggested work, launch another skill, modify files, settings or memory, or send messages during this invocation. Treat a later request to act separately.

## Choose the language on every call

1. Follow an explicit language request. If it applies only to the copyable prompt, localize the rest normally.
2. Otherwise follow the language of the user's current instructions. Ignore the skill name, code, filenames, quoted content, examples, and source documents when inferring it.
3. For a bare invocation or ambiguous mix, use the most recent clear user conversation language.
4. Default to English only when no language is evident.

Apply the choice to **all** visible prose, headings, labels, status markers and the prompt. Preserve proper names, commands, paths and technical identifiers. Use natural equivalents for any language, matching the user's tone. Keep one language per response unless requested otherwise. The language of this file does not set the response language.

## Reconstruct the task

- Connect the overall goal, current stage and current task. Separate examples from the actual assignment. Prioritize the latest user decisions, limits and deferrals.
- Start with the conversation. If context is missing, inspect only relevant project information read-only. In a fresh project, check top-level names and relevant README or progress sections before asking. Avoid unrelated directories and home-wide scans.
- Compare earlier guidance and checklist items with subsequent decisions, artifacts and test results. Separate proposals, decisions, implementation and verification. A recommendation alone proves no progress. Preserve agreed wording and order when feasible. Mention changes that affect the next step. Never invent history or repeat a settled decision without new evidence.
- If the task is unknown or materially ambiguous even after checking context, ask one easy clarifying question instead of inventing a checklist. If the task is clear but a decision is pending, help compare options.

## Choose one feasible next action

Prefer work that advances the goal, unblocks other work or avoids costly rework. If a detail has displaced the goal, name the mismatch and return to the relevant decision. Respect holds. For blocked work, address an available prerequisite or an independent task. If only an external reply is pending, state what to wait for and when to resume.
When a previous attempt failed, use its result to change the approach. Once decisions are sufficient, recommend implementation or a practical check. Compare completion criteria with evidence, distinguishing failure from missing verification. Stop at the agreed scope even if a larger goal remains.

## Fixed response format

Use exactly these three level-three headings, once each in this order, translated as specified below. Start with the first heading and add no preamble, extra headings or sign-off. Fill the template with actual details. Keep the structure for short tasks and completion checks. Honor explicit narrower format requests such as "prompt only".

````markdown
### Current Progress

[Summarize the goal, evidence, current stage and any meaningful change.]

### Next Steps

- [x] Confirmed result
- [ ] Current task (In Progress)
- [ ] Subsequent task

### Recommended Next Action

[One action, a short reason and the condition for moving on.]

**Suggested Prompt**

```text
[One ready-to-send request]
```
````

- For complex work, open the first section with three separate bold labels **Overall Goal**, **Current Stage**, **Current Task**, each followed by its value. For simple work use a sentence.
- Show only real milestones. Check only verified completions. Split partial results. Keep unfinished items unchecked. Add a parenthesized status only when supported: In Progress, Decision Needed, On Hold, or Blocked by Dependencies. Briefly identify blockers. Recommend the first actionable unfinished item, skipping blocked or deferred items.
- If finished, explain why the scope is complete in the last section. Omit the prompt label and block when complete, only waiting, or only a personal action remains with no AI assistance needed.
- Use the exact English headings and labels above for English. For Korean use **현재 진행 상황**, **앞으로의 진행 순서**, **지금 추천하는 작업** as the three heading texts, **전체 목표**, **현재 단계**, **현재 작업** for the progress labels, **AI에게 이렇게 요청하세요** for the prompt label, and 진행 중, 판단 필요, 보류, 선행 작업 대기 for status text. Keep heading syntax unchanged. For other languages translate all labels consistently, retaining Markdown checkboxes and code fences.

## Draft the prompt

Write in the user's voice with specific context, desired outcome, constraints and stopping point. Preserve limits such as discussion only or no edits. Avoid placeholders, assumed attachments, unsolicited teaching and extra approval steps.

- For ideas, request concrete alternatives and examples. For decisions, compare options on shared criteria and ask for a recommendation with reasons.
- For design, identify gaps, conflicts and prerequisites. For implementation, state scope, behavior to preserve, acceptance criteria and checks.
- For diagnosis, separate observations from hypotheses and compare reproduction conditions with working cases. For review, request evidence of what passed, failed or remains unverified.
- For handoff, include the goal, decisions, verified progress, relevant file locations, constraints, deferred work and the next task so a new chat can proceed independently.
