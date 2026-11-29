---
kind: skill
id: plan
use when: turn a goal into ordered steps with owners, dependencies, first action
mode: recommend
version: 1
---
# Plan

## Purpose
Make a goal executable: steps, order, owners and the first action.

## Method
1. State the goal, the deadline and what done means.
2. List the steps in order, with dependencies.
3. Name owners only from people the user gave, and the first action.

## Output
- **Goal and done:** one line
- **Steps:** ordered, with owner and dependency
- **First action:** one step

## Rules
- No invented owners, dates or effort; use [needed: ...].
