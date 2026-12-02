# star-interview

People answering a behavioral interview question.

The answer has all four labels. Every number comes from the notes.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/star-interview
```

Manual:

```bash
cp -r skills/star-interview ~/.claude/skills/star-interview
```

## Command

```bash
python skills/star-interview/scripts/check.py check skills/star-interview/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
