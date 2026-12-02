---
name: heading-outline
description: "Exactly one h1, no skipped heading levels, and unique heading text. Use when editing headings, an outline, or a document structure."
license: MIT
---

# Heading outline

One h1. Do not skip from h1 to h3. Heading text is unique.

This is for People structuring a page for a screen reader. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

List the headings in order with levels 1 to 4.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "headings": [
    {
      "level": 1,
      "text": "Invoices"
    },
    {
      "level": 2,
      "text": "Totals"
    },
    {
      "level": 3,
      "text": "Lines"
    }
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

Show the outline.

Ask: Ship it, or change it?
