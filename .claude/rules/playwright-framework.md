---
paths:
  - "src/**"
  - "tests/**"
  - "test-data/**"
  - "playwright.config.ts"
  - "eslint.config.mjs"
  - "package.json"
  - ".github/workflows/**"
  - "FRAMEWORK_PROMPT.md"
---

# Playwright Framework Conventions

> Shared contract for the agents in `.claude/agents/`. Agents must read this file explicitly —
> do not assume it is loaded. Locator / page-object / spec Do-Don't detail lives in the agent
> files that need it (`playwright-test-writer`).

## Precedence — read this first

`FRAMEWORK_PROMPT.md` in the repository root is the **single source of truth** for scope, file
list, tech stack, conventions, CI and the definition of done.

| Source                    | Role                                                                                 |
| ------------------------- | ------------------------------------------------------------------------------------ |
| `FRAMEWORK_PROMPT.md`     | Specification. Wins over everything below.                                           |
| this file                 | Workflow order, scope boundary, failing-test policy shared by all agents.             |
| `.claude/agents/*.md`     | How each agent does its step.                                                        |
| `README.md`               | Generated from the prompt for humans. Never the source of a rule.                    |

If this file and `FRAMEWORK_PROMPT.md` disagree, the prompt is correct. Changes to the framework
go into the prompt **first**, otherwise the next `/build-framework` undoes them.

## Workflow order

| Step | Command                    | Agent                           | Output                                                             |
| ---- | -------------------------- | ------------------------------- | ------------------------------------------------------------------ |
| 1    | `/build-framework [values]` | `playwright-framework-builder`  | The whole framework, exactly as `FRAMEWORK_PROMPT.md` section 1 lists, definition of done green. |
| 2    | `/add-test "<scenario>"`    | `playwright-test-writer`        | Page object / fixture / test data / tagged spec, recorded back in `FRAMEWORK_PROMPT.md`. |

Step 2 never runs on an unbuilt framework. The framework counts as **built** when all of these
exist: `package.json`, `playwright.config.ts`, `src/fixtures.ts`, `src/pages/`,
`tests/auth.setup.ts`, `test-data/`, `node_modules/@playwright/test`.

## Scope boundary

- **Never touch:** `.git/`, `.claude/`, `CLAUDE.md`, `FRAMEWORK_PROMPT.md` (except the test
  writer recording a new test), `.env`, `LICENSE`.
- These files are agent/repository configuration, **not** framework files: they are exempt from
  the prompt's "no file beyond section 1" check and must never be deleted on a rebuild.
- Never commit, push, add a remote or `git init` unless the user explicitly asks.
- Never write a real password into any file. `SAUCE_PASSWORD` comes from `.env` locally and from
  the `SAUCE_PASSWORD` GitHub secret in CI. `.auth/` holds a live session and is never committed.
- No new dependencies beyond the prompt's tech stack. If a change truly needs one, stop and report.

## Exploring the application

Never invent UI elements. Before writing a page object, open the real SUT with a throwaway
Playwright script in a temporary directory **outside** the repo (never committed) and record:
accessible roles/names, `data-test` attributes, URLs, page titles, and where state lives
(cookies, `localStorage`, `sessionStorage`). Delete the script afterwards.

## Handling a failing test

Classify the cause before changing anything — never make a test green by weakening it:

1. **Test bug** (wrong locator, wrong wait, wrong navigation, stale test data) — fix the page
   object / spec / data and re-run.
2. **Flake** — fails only under parallel load: re-run with `--workers=1` before classifying it as
   anything else.
3. **Environmental** (missing `SAUCE_PASSWORD`, SUT down, missing `.auth/` because of `--no-deps`)
   — stop and report with the command output. Do not fabricate results.
4. **Product defect** — the app diverges from the expected result the user asked for. Keep the
   assertion encoding the **correct** result, quarantine the test with `test.fail()` and the tag
   `@defect` (so it goes red again once the defect is fixed), and report expected vs actual with
   the trace/screenshot path.

## Definition of done (shared)

```bash
npm run lint
npm run typecheck
npm test
```

All green (or a reported, quarantined `@defect`). Then delete generated output
(`test-results/`, `playwright-report/`, `.auth/`). Each agent adds its own extra checks.
