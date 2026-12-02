---
name: coding
description: Writing code — the shortest, most maintainable path to finishing a task well, with minimal tech debt
---

## 1. Assess scope
Stick to the files and behavior the task actually requires. If you spot an unrelated bug while working, don't fix it inline — open a GitHub issue (linked to a Jira ticket, per the usual workflow) so it can be picked up separately, and keep going on the task at hand.

## 2. Test-driven development
Before writing code, decide what test(s) would prove it works — unit, integration, or e2e — and write them first.
- Django/DRF code: follow the `django-testing` skill.
- Other codebases: use the project's existing test conventions (check CLAUDE.md / README for the test command and where tests live).

## 3. Write the code
Keep changes small and reviewable — a sprawling diff is hard to review and hard to maintain. Avoid:
- Unnecessary comments ("AI slop") — code should read clearly to humans and agents without narration.
- Overengineering — no abstractions, helpers, or flags the task doesn't need.
- Spaghetti — if a change is getting tangled, stop and split it up rather than pushing through.

## 4. Run the tests
Dry-run the change, then run the actual test suite (not just the new test) to confirm nothing else broke. Fix failures before calling the task done.
