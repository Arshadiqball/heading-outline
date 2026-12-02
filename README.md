# heading-outline

People structuring a page for a screen reader.

One h1. Do not skip from h1 to h3. Heading text is unique.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/heading-outline
```

Manual:

```bash
cp -r skills/heading-outline ~/.claude/skills/heading-outline
```

## Command

```bash
python skills/heading-outline/scripts/check.py check skills/heading-outline/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
