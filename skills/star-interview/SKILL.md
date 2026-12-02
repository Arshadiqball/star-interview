---
name: star-interview
description: "Requires a Situation, Task, Action, and Result, and rejects a number that is not in the notes. Use when drafting a STAR interview answer or a behavioral story."
license: MIT
---

# STAR interview answer

The answer has all four labels. Every number comes from the notes.

This is for People answering a behavioral interview question. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the question and the notes from the real project. Draft the four labels from those notes.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "question": "Tell me about a time you fixed a broken report.",
  "notes": "The report was 2 days late. I cut it to 1 day.",
  "answer": "Situation: The weekly report was 2 days late. Task: Own the fix. Action: I rebuilt the query. Result: The report shipped in 1 day."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the four labels and the question they answer.

Ask: Ship it, or change it?
