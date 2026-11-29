---
kind: skill
id: premortem
use when: failure modes before starting a plan or launch
mode: assess
version: 1
---
# Premortem

## Purpose
Assume the plan has failed, and explain the most likely reasons why.

## Method
1. Assume it is a year later and the plan failed.
2. Write the three most plausible causes.
3. Name the earliest sign of each.

## Output
- **Failure:** one line describing how it failed
- **Causes:** three, most likely first
- **Early signs:** one per cause

## Rules
- Plausible causes rooted in the plan, not generic disasters.
