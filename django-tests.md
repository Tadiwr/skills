---
name: django-tests
description: Use when writing, fixing or reviewing automated tests in a Django or Django REST Framework project, including adding tests to a PR or reproducing a bug with a failing test.
---

# Django tests

Simplicity is king. Write the fewest, clearest tests that would catch a real bug. You can always add more later; you can't easily delete a slow, brittle suite.

## 0. Look before you write
Before writing anything, read what the repo already does:
- `pytest.ini` / `pyproject.toml` / `setup.cfg` for pytest settings and markers
- `conftest.py` files for existing fixtures (API clients, logged-in users, etc.)
- existing `factories.py` files
- one or two existing test files near the code you're changing

Reuse existing fixtures and factories. Match the repo's file layout and naming. Only add a new fixture or factory when nothing suitable exists. If the repo uses tools other than the defaults below, use the repo's tools.

## 1. Pick the right kind of test
Default to the cheapest test that proves the behaviour.
- **Unit tests**: pure functions, helpers, calculations, parsers. No database if you can avoid it. Fast and plentiful is fine here.
- **Integration tests**: API endpoints, views, serializers, permissions, model methods that touch the database. This is where most of our tests should live. Test through the API client where possible, since that's what real users hit.
- **End-to-end flows**: a complete user journey across several endpoints (e.g. sign up → create team → make a pick). Write very few of these, only for the critical paths.

## 2. Test behaviour, not implementation
Assert on what a caller can observe: the response status and body, rows created or changed in the database, emails or tasks queued, errors raised.

Don't assert on private helpers, internal call order, or how many times an internal function was called. Someone should be able to refactor the code and have the tests still pass if the behaviour is the same.

Mock only at the edges of our system: third-party HTTP APIs, payment providers, push notification services, the clock. Never mock our own models or functions to make a test pass.

## 3. Don't write too many tests
Every test costs CI time and maintenance. For a typical change aim for:
- the happy path
- the one or two edge cases most likely to break (empty input, boundary values, wrong user)
- a permission check if the endpoint is protected (unauthenticated and wrong-user cases)

Don't write tests for Django or DRF itself (e.g. that a required field is required, that `CharField` has a max length). Don't write one test per field. Use `pytest.mark.parametrize` instead of copy-pasting near-identical tests.

For a bug fix: write the failing test first, confirm it fails for the right reason, then fix the code.

## 4. Keep tests clear
- One behaviour per test. Name it after that behaviour: `test_locked_team_cannot_change_captain`, not `test_team_3`.
- Arrange / act / assert, in that order, separated by a blank line.
- Use pytest fixtures for setup and dependency injection; use factory_boy for test data. Only set the fields the test actually cares about, and let the factory fill the rest.
- Use `freezegun` (or the repo's equivalent) for anything time-dependent instead of relying on the real clock.
- If you need lots of comments to explain a test, the test is too complex. Simplify it.

## 5. Tools
Use the testing tools already in the repo. If there are none, prefer:
- pytest + pytest-django
- factory_boy

Don't add a new testing dependency without saying so in the PR description.

## 6. Running tests
- Run tests locally against the Docker database and Redis. Never point tests at QA or production databases.
- Run the specific test file first, then the full suite before opening the PR.
- Tests must pass on their own and in any order; don't rely on data left behind by another test.
- Don't say tests pass unless you actually ran them. If you couldn't run them, say so plainly.

## 7. When you finish
In your summary, list which tests you added and what behaviour each one protects, in one line each. Mention anything you chose not to test and why.
