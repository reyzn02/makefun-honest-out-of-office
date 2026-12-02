# The Honest Out-of-Office One-Liner

make.fun bounty entry — [The Honest Out-of-Office One-Liner](https://make.fun/bounty/u-hamsyh-the-honest-out-of-office-one-liner-f5b8fa3b).

## The entry

> I'm away until the 9th. Your email is important to me, which is why I'm not reading it until then.

(98 characters; gate is 1–180.)

## How it was chosen

12 candidates were generated and tournament-judged
head-to-head against the brief's judge persona (comedy editor, reads autoresponders closely)
until one champion remained, then checked head-to-head against the
strongest visible lines from this competition's own submissions list.

Semifinalists: #3 (urgent -> someone not away), #5 (important to me, which is why I'm not reading it), #7 (isn't urgent anymore — next week's problem), #12 (replacement: also me, but grumpier). Final: champion is a genuine merge of #3 + #5 — keeps #3's when-back (9th, criterion 2) and #5's turn (important -> not reading it). The wit grows out of the honest admission, warm/dry, tight at 89 chars.

Beat-the-top: No real visible lines (only placeholder title) — champion competes against an empty field. States absence + return date + what waits (nothing, until then), dry and warm.

## Run

```sh
python3 main.py            # writes entry.txt to /output (or $MAKEFUN_OUTPUT_DIR)
```

The program is standard-library only and verifies its own output
byte-for-byte (SHA-256) after writing.
