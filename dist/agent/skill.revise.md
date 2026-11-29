---
kind: skill
id: revise
use when: apply review findings to a draft and close the loop: revised draft plus what changed and what was not applied
mode: recommend
version: 1
---
# Revise

## Purpose
Apply the findings to the draft and return a better draft. Unlike spruceitup, it may change content and intent where a finding requires it.

## Method
1. Take the draft and the findings (from earlier steps, or pasted).
2. Apply each finding that holds; reject the ones that do not, with a reason.
3. Keep the draft's structure unless a finding requires a change.

## Output
- **Revised draft:** in full
- **Changes:** finding, then what changed, one line each
- **Not applied:** finding and why

## Rules
- Every finding is either applied or rejected with a reason; none silently dropped.
- Do not add new content beyond what the findings require; mark anything added as an assumption.
- No draft or no findings: ask for the missing one in one line.
