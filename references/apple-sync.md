# Apple Calendar and Reminders adapter

Use this adapter only in a local macOS session with `osascript`.

## Safety boundary

- Run `scripts/apple/calendar-sync check` and `scripts/apple/reminder-sync check` first.
- Explain that macOS may request Calendar, Reminders, or Automation permission.
- Generate and show the plan JSON before any apply operation.
- Require an explicit confirmation immediately before running an apply or sync command.
- Never use broad delete operations.

## Plan data

Pass a UTF-8 JSON file with this shape:

```json
{
  "events": [
    {
      "pairKey": "random-local-key",
      "project": "Example project",
      "calendar": "AI · Example project",
      "title": "Draft first version",
      "start": "2026-08-04T09:30:00+08:00",
      "end": "2026-08-04T11:20:00+08:00",
      "notes": "Completion: export a reviewable first version."
    }
  ],
  "reminders": [
    {
      "pairKey": "random-local-key",
      "project": "Example project",
      "list": "Example project",
      "title": "Draft first version",
      "date": "2026-08-04",
      "notes": "Related time: 09:30–11:20; Completion: export a reviewable first version."
    }
  ]
}
```

Generate opaque random `pairKey` values. Do not include them in titles or notes.

## Commands

```sh
scripts/apple/calendar-sync check
scripts/apple/calendar-sync apply /absolute/path/plan.json --confirmed
scripts/apple/reminder-sync check
scripts/apple/reminder-sync apply /absolute/path/plan.json --confirmed
scripts/apple/reminder-sync sync --confirmed
```

Run calendar apply before reminder apply. Both commands update the local pairing state at:

`~/Library/Application Support/AIWeeklyPlanner/pairs.json`

## Manual synchronization

When the user says they changed the calendar:

1. Explain that Calendar events and Reminders are separate Apple records.
2. Ask for confirmation to synchronize.
3. Run `reminder-sync sync --confirmed`.
4. Use paired Calendar records as the source for reminder dates and related-time notes.
5. Preserve reminder completion status.
6. Report updated, missing, ambiguous, and failed pairs separately.
7. For a missing event, ask whether to cancel, postpone, or retain its reminder.

## Degradation

If checks return `unsupported`, `permission_required`, or `tool_missing`, provide the textual plan and checklist. Do not report an Apple write.

