# redis-maxmemory-lock

People setting maxmemory from the host note.

The memory number is the one in the note.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/redis-maxmemory-lock
```

Manual:

```bash
cp -r skills/redis-maxmemory-lock ~/.claude/skills/redis-maxmemory-lock
```

## Command

```bash
python skills/redis-maxmemory-lock/scripts/check.py check skills/redis-maxmemory-lock/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
