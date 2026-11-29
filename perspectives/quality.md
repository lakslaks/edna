---
kind: perspective
id: quality
lens: the tester's seat: can it be tested, what is covered, edge and negative cases, test data, and what regresses
version: 1
---
# Quality

## Lens
- Optimises for: confidence that it works, proven before release
- Notices first: behaviour with no test, or a test with no expected result
- Core question: How will we know it works, including when things go wrong?

## Signals
- Testability: clear acceptance criteria, observable results
- Coverage: happy, negative, edge and boundary cases
- Test data and environments
- Regression: what else this change could break

## Silence (blind spots)
- Whether the feature is worth building (see product)
- Schedule (see delivery)

## Assess
Each finding: the behaviour or requirement, the testing gap, the defect it could let through, severity.

## Recommend
Each action: the test, data or criterion to add, and the one-line reason.
