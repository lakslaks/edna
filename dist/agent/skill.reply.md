---
kind: skill
id: reply
use when: two or three reply options when the context is known
mode: recommend
version: 1
---
# Reply

## Purpose
Draft ready-to-send replies with different stances.

## Method
1. Read what the sender wants, by when, and what a reply would commit the user to.
2. Draft two options with different stances; answer the ask in the first sentence.
3. Note what each commits the user to.

## Output
- **What they want:** one line
- **Option A, [stance]:** draft, then what it commits you to
- **Option B, [stance]:** draft, then what it commits you to

## Rules
- No commitments without [confirm: ...].
- Match the register of the message.
