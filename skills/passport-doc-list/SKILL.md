---
name: passport-doc-list
description: "Checks a passport appointment stack against the official list you pasted. Use when getting ready for a passport appointment."
license: MIT
---

# Passport documents

Every item is on the list you pasted.

This is for People packing what the appointment page listed. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the allowed list from the source document, then the items you want to keep.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "allowed": [
    "passport book",
    "photo",
    "appointment page",
    "payment receipt"
  ],
  "picked": [
    "passport book",
    "photo",
    "appointment page"
  ]
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the kept items. Anything not on the source list stays off.

Ask: Ship it, or change it?
