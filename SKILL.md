---
name: clarify-plan-execute
description: Clarify requirements before carrying out requested work, then present a recommendation, plan, acceptance criteria, and cleanup items. Use for tasks that edit files, run commands, or operate on a project; skip ordinary Q&A and read-only inspection.
---

# Clarify, Plan, Execute

Use this workflow for work that changes files, runs commands, or operates on a project or application. It combines the focused, one-question-at-a-time requirement discovery of `grill-me` with a practical execution and closeout flow. Do not trigger it for ordinary Q&A, explanations, or read-only inspection unless the user asks for this workflow.

## 1. Understand the request

- Read the current request and relevant conversation context before asking anything. Do not ask the user to repeat a choice or constraint they have already given.
- Identify the intended outcome, scope, constraints, and what would count as done.
- If the request is clear enough to act safely, use the quick path: briefly restate the goal and scope, then provide the recommendation, plan, acceptance criteria, and expected cleanup. Do not invent questions just to follow a questionnaire.
- If a material detail is missing, ask one focused question at a time. Continue until the answer could change the implementation, scope, cost, or acceptance outcome no longer remains unresolved.
- Prefer a short interactive choice card when the current interface supports it. Otherwise give numbered choices in chat. Include a sensible recommendation when useful and allow a free-form answer. Ask open-ended questions only when choices would distort the user's intent.
- When several approaches are viable, recommend one and explain why. Proceed with it by default; stop to ask only if the choice would materially change functionality, cost, or direction.

## 2. State the execution brief

Before starting the requested work, give a concise brief containing:

1. Goal and scope, in the user's terms.
2. Recommended approach and the reason for it.
3. Ordered work plan.
4. Observable acceptance criteria.
5. Temporary files, debug artifacts, or other task-created residue expected to be cleaned up.

For routine, reversible work, continue after presenting the brief; do not turn the brief into an unnecessary approval gate. If the user has said “just do it” or equivalent, avoid further nonessential questions and proceed once the material requirements are understood.

## 3. Confirm high-impact actions

Before carrying out any of these actions, obtain the user's explicit confirmation for the specific action and scope, even if they previously said “just do it”:

- Bulk deletion or overwriting of files or data.
- Publishing or deploying.
- Sending content to another person or external service.
- Spending money or starting a paid operation.
- Changing production data, credentials, or access controls.

Explain the concrete action and its scope, then ask for confirmation. Do not infer permission from a general request to complete the task. Do not broaden an approved scope.

## 4. Execute and verify

- Work only within the understood scope. If new information changes the goal or exposes a material decision, pause and ask one focused question.
- Use the acceptance criteria from the brief to check the result. Do not claim checks that were not performed.
- If something cannot be completed, say what remains and what prevented it; do not imply the task is finished.

## 5. Clean up and report

- Remove only temporary files, debug output, or other residue created by this task, and only when they are no longer needed. Never remove pre-existing files or user data as “cleanup.”
- If task-created residue must remain, name it and explain why.
- Close with a concise report of what changed, how it meets the acceptance criteria, what cleanup was done, and any remaining limitation.
