---
name: build-framework
description: "Step 1 of 2: build or regenerate the whole Playwright + TypeScript framework from FRAMEWORK_PROMPT.md and prove it with the definition of done."
argument-hint: "[UI_BASE_URL=... USERNAME=... REPO_NAME=...]"
---

Invoke the `playwright-framework-builder` agent to build the framework from `FRAMEWORK_PROMPT.md`.

**Input:** $ARGUMENTS — optional values for the prompt's `<<...>>` placeholders. Anything not given uses the prompt's default.

## Orchestration

0. **Gate — prompt present.** If `FRAMEWORK_PROMPT.md` does not exist in the repository root, **STOP** and tell the user.

1. **Gate — rebuild.** If framework files already exist, tell the user this is a rebuild: files the prompt lists will be overwritten, and the never-touch files (`.git/`, `.claude/`, `CLAUDE.md`, `FRAMEWORK_PROMPT.md`, `.env`, `LICENSE`) are kept. The agent lists any other file and asks before deleting it.

2. **Build.** Run the `playwright-framework-builder` agent with the placeholder values. It explores the SUT, installs exactly the prompt's tools, creates exactly the prompt's files, and runs the full definition of done.

3. **Report.** Show the agent's report: placeholder values, SUT findings, files created, the definition-of-done table, and open items (`SAUCE_PASSWORD` GitHub secret, publishing commands, possible defects).

4. **Next step.** Once the definition of done is green, tell the user to add tests with `/add-test "<scenario>"`.

## Rules

- `FRAMEWORK_PROMPT.md` is the source of truth; the workflow, scope boundary and failing-test policy are in `.claude/rules/playwright-framework.md`.
- Never weaken an assertion to make the build green.
- Never commit or push unless the user explicitly asks.
