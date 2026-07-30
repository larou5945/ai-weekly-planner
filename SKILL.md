---
name: ai-weekly-planner
description: Turn a natural-language task dump into a project-based weekly schedule, checkable to-do list, daily adjustments, and weekly review. Use when the user asks to plan a week or day, arrange tasks, create or update calendar events and reminders, synchronize reminders after manually changing a calendar, review completed work, or prepare next week's plan.
---

# AI Weekly Planner

Create a workable plan before creating a busy calendar. Keep planning available on every platform and treat Apple Calendar and Reminders as an optional local-Mac adapter.

## Route the request

1. For first use or changed preferences, read [references/onboarding.md](references/onboarding.md).
2. For weekly or daily planning, read [references/planning-rules.md](references/planning-rules.md).
3. For reviews, read [references/weekly-review.md](references/weekly-review.md).
4. For Apple Calendar or Reminders operations, read [references/apple-sync.md](references/apple-sync.md) and use the bundled scripts.
5. If skills or local scripts are unavailable, use [references/prompt-only.md](references/prompt-only.md).

## Run the planning workflow

1. Accept an unstructured task dump. Do not require the user to fill a form.
2. Read available calendar events and unfinished to-dos when the host provides those capabilities.
3. Identify fixed events, deadlines, project, status, expected result, and dependencies.
4. Ask only for missing information that would materially change the plan.
5. Split vague work into time blocks with observable completion criteria.
6. Group work by project. Do not impose a fixed limit on the number of projects.
7. Apply the user's configured capacity, meals, rest, exercise, and optional daily-focus setting.
8. Present a draft containing time blocks, to-dos, completion criteria, and intentionally unscheduled items.
9. Obtain explicit confirmation before creating, changing, or deleting external data.
10. After writing, verify counts and dates. Report actual results and any failures.

## Maintain the plan

- Treat the calendar as the source of truth for when work happens.
- Treat reminders as the source of truth for whether work is complete.
- Never alter a reminder's completion state while synchronizing dates or notes.
- When the user says they changed the calendar, synchronize only after confirmation.
- Keep calendar/reminder pairing identifiers in local state. Never place them in visible titles or notes.
- Ask before handling a deleted event as cancelled, postponed, or retained.
- Leave freed time empty when work finishes early unless the user asks to refill it.

## Degrade safely

- On a local Mac with permission, offer Apple Calendar and Reminders synchronization.
- On other systems or without local execution, return a textual schedule and Markdown checklist.
- If a tool, permission, or script is unavailable, state what was not written. Never claim success based only on a generated draft.

