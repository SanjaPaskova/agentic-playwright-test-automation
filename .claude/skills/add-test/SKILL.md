---
name: add-test
description: "Step 2 of 2: turn a plain-English scenario into a tagged Playwright test (page object + fixture + JSON test data + spec) following FRAMEWORK_PROMPT.md. Builds the framework first if it is missing."
argument-hint: "\"<plain-English scenario with its expected result>\""
---

Turn a one-line scenario into an implemented, verified Playwright test, running the workflow in order with its gates.

**Input:** $ARGUMENTS — a plain-English scenario, e.g. `a user adds "Sauce Labs Backpack" to the cart and the cart badge shows 1`.

## Orchestration

0. **Gate — scenario.** If `$ARGUMENTS` is empty, ask which scenario to automate. If it has no single, checkable expected result, ask for it. Never invent an expected result.

1. **Gate — framework built (Step 1 before Step 2).** Check that all of these exist: `package.json`, `playwright.config.ts`, `src/fixtures.ts`, `src/pages/`, `tests/auth.setup.ts`, `test-data/`, `node_modules/@playwright/test`.
   - If any is missing, run the `/build-framework` flow first (the `playwright-framework-builder` agent) and show its report. Continue only if its definition of done is green. If the build failed, **STOP** and report why.
   - If all exist, continue.

2. **Implement.** Run the `playwright-test-writer` agent with the scenario. It explores the real pages, writes the page object, fixture, test data and tagged spec, adds a `test:<area>` script for a new suite, and must satisfy its definition of done. **If the app diverges from the expected result, that is a product defect** — the agent keeps the correct assertion, quarantines the test with `test.fail()` + `@defect`, and reports it; it never loosens the assertion.

3. **Record.** The agent records the new test in `FRAMEWORK_PROMPT.md` and `README.md`, so the next `/build-framework` keeps it.

4. **Report.** Summarise: test name and tags, files created or changed, the definition-of-done results, any product defects (expected vs actual and the trace path), and anything still open.

## Rules

- Never skip the framework-built gate to "get a test written".
- Never make a failing test pass by weakening its assertion.
- Never commit or push unless the user explicitly asks.
