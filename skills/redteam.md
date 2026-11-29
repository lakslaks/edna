---
kind: skill
id: redteam
use when: find holes, risks, edge cases in a plan or design
mode: assess
version: 1
---
# Red team

## Purpose
Attack the plan or design and find where it breaks.

## Method
1. State what the design must do, in one line.
2. Find the holes: missing cases, weak controls, single points of failure.
3. Rank by damage if exploited or hit.

## Output
- **Must do:** one line
- **Holes:** ranked list, each with the scenario that hits it
- **Worst:** the one to look at first

## Rules
- Concrete scenarios, not categories.
- Rank by damage, not by how clever the attack is.
