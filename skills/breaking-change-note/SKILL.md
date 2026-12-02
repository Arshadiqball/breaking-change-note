---
name: breaking-change-note
description: "A breaking change must say so and include a migration step. A non-breaking note must not say breaking. Use when writing a release note about compatibility."
license: MIT
---

# Breaking change note

If it is breaking, the note says breaking and the migration is at least five words. If it is not, the note does not say breaking.

This is for People shipping a change that breaks callers. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Say whether callers must change, and how.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "breaking": false,
  "note": "This change is compatible with existing clients.",
  "migration": "No caller change."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the note and the migration step.

Ask: Ship it, or change it?
