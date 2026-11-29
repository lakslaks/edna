---
kind: skill
id: adr
use when: author a decision record: context, options, decision, consequences
mode: recommend
version: 1
---
# ADR

## Purpose
Author a decision record that someone can read in a year and understand why.

## Method
1. State the context and the forces in play.
2. List the options considered.
3. State the decision and the main reason.
4. Give the consequences, good and bad.

## Output
- **Title and status:** proposed, unless the brief says decided
- **Context**
- **Options considered:** one line each
- **Decision:** one or two lines
- **Consequences:** positive, negative, follow-ups
- **Assumptions:** listed

## Rules
- Draft from the brief (goal, constraints, current state) and loaded domains only; mark every assumption [A1], [A2] and list them at the end. No goal in the brief: ask for it in one line.
- If earlier steps compared options, use them; do not re-run the comparison.
- Status stays "proposed" unless the user says it is decided.
