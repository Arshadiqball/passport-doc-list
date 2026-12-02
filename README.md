# passport-doc-list

People packing what the appointment page listed.

Every item is on the list you pasted.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/passport-doc-list
```

Manual:

```bash
cp -r skills/passport-doc-list ~/.claude/skills/passport-doc-list
```

## Command

```bash
python skills/passport-doc-list/scripts/check.py check skills/passport-doc-list/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
