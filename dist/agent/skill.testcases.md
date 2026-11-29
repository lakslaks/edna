---
kind: skill
id: testcases
use when: derive test scenarios (positive, negative, edge) with data and expected results from requirements, stories or a design
mode: recommend
version: 1
---
# Test cases

## Purpose
Turn requirements or a design into test scenarios that prove it works and show where it fails.

## Method
1. List the behaviours to prove from the input.
2. For each, write a positive, a negative and an edge or boundary case.
3. Give each case its data and expected result.

## Output
- **Scenarios:** table: ID | behaviour | type (positive, negative, edge) | data | expected result
- **Gaps:** requirements that cannot be tested as written

## Rules
- Every case has a single, checkable expected result.
- Cover failure as hard as success.
- Never invent rules; mark assumed data or thresholds.
