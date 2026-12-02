---
name: coding
description: Guidelines for writing clean, well-tested, maintainable code with minimal scope creep and low technical debt. Use whenever implementing features, fixing bugs, or refactoring code.
---

# Coding Workflow

Follow this workflow for all code changes to ensure minimal diffs, high test coverage, and zero unrequested changes.

## 1. Assess & Lock Scope
* **Identify affected files:** Read the relevant files and map out the exact changes needed before writing code.
* **Stick strictly to the task:** Do not refactor, reformat, or "fix" unrelated code in the same change.
* **Log out-of-scope issues:** If you spot an unrelated bug or tech debt, do not touch it. Instead, create a GitHub issue or Jira ticket (if tools permit) or note it briefly in your final summary.

## 2. Test-Driven Development (TDD)
* **Design tests first:** Before writing implementation code, define how you will verify success (unit, integration, or end-to-end tests).
* **Follow testing standards:** Refer to the `Athstat/automated-test` skill for test structure, mocking conventions, and best practices.
* **Write failing tests:** Implement the test cases first and verify they fail for the expected reason.

## 3. Implement Cleanly
* **Keep diffs small and focused:** Write the minimum amount of code required to solve the problem cleanly. Large, sprawling diffs are hard to review and maintain.
* **Follow existing patterns:** Match the codebase's established conventions, naming, and architecture rather than introducing new abstractions.
* **Avoid "AI slop":**
  * Do not add obvious or redundant comments explaining *what* the code does; only comment *why* when non-obvious edge cases or constraints exist.
  * Avoid over-engineering, unnecessary wrapper functions, or speculative configurability.
  * Write clear, linear logic that both humans and agents can read quickly.

## 4. Verify & Finalize
* **Dry-run and execute tests:** Run the newly written tests alongside the existing test suite to confirm everything passes without regressions.
* **Run static checks:** Execute the project's linter, formatter, and typechecker (e.g., `tsc`, `eslint`, `ruff`, `cargo check`) before finishing.
* **Review your diff:** Inspect `git diff` to ensure no stray debug logs, temporary files, or unintended edits remain.
