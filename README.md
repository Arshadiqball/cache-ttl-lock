# cache-ttl-lock

People copying a cache lifetime from the spec.

The TTL number is the one in the spec.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/cache-ttl-lock
```

Manual:

```bash
cp -r skills/cache-ttl-lock ~/.claude/skills/cache-ttl-lock
```

## Command

```bash
python skills/cache-ttl-lock/scripts/check.py check skills/cache-ttl-lock/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
