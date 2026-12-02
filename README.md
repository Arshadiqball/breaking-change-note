# breaking-change-note

People shipping a change that breaks callers.

If it is breaking, the note says breaking and the migration is at least five words. If it is not, the note does not say breaking.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/breaking-change-note
```

Manual:

```bash
cp -r skills/breaking-change-note ~/.claude/skills/breaking-change-note
```

## Command

```bash
python skills/breaking-change-note/scripts/check.py check skills/breaking-change-note/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
