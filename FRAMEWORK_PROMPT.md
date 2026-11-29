# Prompt: Build a Minimal Playwright + TypeScript Login Framework

> Fill in the `<<...>>` placeholders before using this prompt. If you leave them, use the defaults given.

---

## Role

You are a senior Test Automation Engineer certified in ISTQB Advanced Level – Test Automation Engineering (CTAL-TAE). Build the **smallest complete** Playwright + TypeScript framework for a login test. It logs in once, saves the session, and reuses it so tests open pages directly. Create **only** the files listed in section 1. Every file must be needed by the tests or by the tooling that runs and checks them.

## Target system under test (SUT)

- UI base URL: `<<UI_BASE_URL>>` (default: `https://www.saucedemo.com`)
- Test user: `<<USERNAME>>` (default: `standard_user`). The password comes from the env var `SAUCE_PASSWORD`.
- GitHub repository: `https://github.com/SanjaPaskova/<<REPO_NAME>>` (default repo name: `agentic-playwright-test-automation`)

Before writing code, open the SUT and check the real login form, the page shown after login, and where the app keeps the session (cookies, `localStorage` or `sessionStorage`). Do not invent UI elements.

## Scope (strict)

Exactly **three tests** plus one setup step:
1. **Setup** (`tests/auth.setup.ts`): log in once through the UI and save the session.
2. **Login test:** a registered user logs in through the form and lands on the product catalogue. It starts with an empty session.
3. **Direct-access test:** with the saved session, open the product catalogue by URL with no login steps.
4. **Add-to-cart test** (added as an extension, see README "Adding a test"): with the saved session, add `Sauce Labs Backpack` to the cart from the catalogue and check that the cart badge shows `1`.

Do **not** create anything beyond section 1. In particular, no:
- extra tests beyond the three above (negative logins, other pages, API, end-to-end)
- base page class, components, path aliases, `utils/` or `config/` folders
- data loader, zod schemas, `dotenv`, Prettier, `cross-env`
- roles, API clients, data seeding, factories, JUnit reporter or extra browsers
- documentation files other than `README.md`
- more than one CI workflow file

## Tech stack

- Node.js 20.12+ (needed for the built-in `process.loadEnvFile`), TypeScript in `strict` mode
- Dev dependencies, and nothing else: `@playwright/test`, `typescript`, `@types/node`, `eslint`, `@eslint/js`, `typescript-eslint`, `eslint-plugin-playwright`

---

## 1. Files (create exactly these)

```
.
├── README.md                 # how the framework is generated from this prompt and how to use it (section 10)
├── package.json              # scripts for every suite + report, lint, typecheck (section 7)
├── tsconfig.json             # strict, noUncheckedIndexedAccess, resolveJsonModule, types: ["node"], noEmit
├── eslint.config.mjs         # type-checked rules + Playwright rules + locator policy
├── playwright.config.ts      # all global settings
├── .env.example              # documents SAUCE_PASSWORD and BASE_URL (no secrets)
├── .gitignore                # node_modules, .env, .auth, test-results, playwright-report
├── .github/
│   └── workflows/
│       └── playwright.yml    # CI pipeline on GitHub Actions (section 9)
├── test-data/
│   ├── login.json            # { "username": "...", "expectedTitle": "Products" }
│   └── cart.json             # { "productName": "Sauce Labs Backpack", "expectedBadgeCount": "1" }
├── src/
│   ├── fixtures.ts           # page-object fixtures, credentials fixture, session check, AUTH_FILE
│   └── pages/
│       ├── login.page.ts
│       └── inventory.page.ts # page shown after login; also adds products to the cart and exposes the cart badge
└── tests/
    ├── auth.setup.ts         # logs in once and saves the session
    ├── login.spec.ts         # login test (empty session)
    ├── inventory.spec.ts     # direct-access test (saved session)
    └── cart.spec.ts          # add-to-cart test (saved session)
```

These map to the ISTQB generic Test Automation Architecture (gTAA) layers:
- **test generation:** not a code layer here. Scenarios are designed by people in plain English (or with `/add-test`) and turned into specs.
- **test definition:** `tests/*.spec.ts`, `tests/auth.setup.ts` and `test-data/*.json` (what is tested, and with which data)
- **test execution:** `playwright.config.ts`, `src/fixtures.ts`, the npm scripts and `.github/workflows/playwright.yml` (how and where tests run, with setup, reporting and logging)
- **test adaptation:** `src/pages/*.page.ts` on top of Playwright and Chromium (how the tests reach the SUT)

The README explains this architecture (section 10, item 6).

## 2. Page objects

- One class per page. Locators are `readonly` properties set in the constructor. Methods describe user intent: `open()`, `login(username, password)` and `addToCart(productName)`.
- `InventoryPage` exposes `title` and `cartBadge` locators and an `addToCart(productName)` method. SauceDemo's product cards have no accessible role and every card has the same "Add to cart" button, so `addToCart` locates the card with `getByTestId('inventory-item').filter({ hasText: productName })` and clicks `getByRole('button', { name: 'Add to cart' })` inside it. The cart badge is a role-less `<span>`, so it uses `getByTestId('shopping-cart-badge')`. Each `getByTestId` has a one-line comment explaining why. No new fixture is needed, because `inventoryPage` is already registered.
- Page objects contain no assertions and no test data.
- Specs never call `new LoginPage(page)`. Page objects are injected as fixtures from `src/fixtures.ts`.

## 3. Locator policy (strict)

- Use only Playwright's built-in locators, preferring `getByRole`. Use `getByTestId` only where there is no accessible alternative, and set `testIdAttribute: 'data-test'` in the config.
- No CSS selectors, XPath, `page.locator()`, element handles or `waitForTimeout`. Enforce this in ESLint with `playwright/no-raw-locators`, `playwright/no-element-handle` and `playwright/no-wait-for-timeout`.

## 4. Test data and secrets

- The username and expected page title live in `test-data/login.json`. The product name and the expected cart badge count live in `test-data/cart.json`. Specs import the JSON directly, and TypeScript checks its shape.
- The password is never committed. A `credentials` fixture reads `SAUCE_PASSWORD` when a test uses it and throws a clear error if it's missing. Reading it lazily avoids failing at config load.

## 5. Session reuse

- `tests/auth.setup.ts` logs in through the UI, waits for the product catalogue, and saves the session with `page.context().storageState({ path: AUTH_FILE })`. Export `AUTH_FILE = '.auth/user.json'` from `src/fixtures.ts` and import it in both the config and the setup.
- `playwright.config.ts` has a `setup` project (`testMatch: /.*\.setup\.ts/`) and a `chromium` project with `dependencies: ['setup']` and `storageState: AUTH_FILE`. Each test starts logged in, in its own fresh browser context.
- `login.spec.ts` opts out with `test.use({ storageState: { cookies: [], origins: [] } })`.
- `storageState` saves cookies and `localStorage`, not `sessionStorage`. SauceDemo keeps its session in a cookie, so nothing extra is needed. Only add `sessionStorage` handling if the SUT actually uses it.
- The `src/fixtures.ts` override of `storageState` throws a clear message when the session file is missing (for example when running with `--no-deps`).
- `.auth/` holds a live session, so it must be git-ignored.

## 6. Configuration and command-line overrides

`playwright.config.ts` holds every global setting:
- at the top, `if (fs.existsSync('.env')) process.loadEnvFile('.env')`. This does not overwrite variables that are already set.
- `testDir: './tests'`, `fullyParallel: true`, `forbidOnly` and `retries: 2` only on CI
- reporters `list` and `html` (`open: 'never'`)
- `use`: `baseURL` (from `BASE_URL`, default the SUT URL), `testIdAttribute`, `trace: 'on-first-retry'`, `screenshot: 'only-on-failure'`, `video: 'retain-on-failure'`
- projects: `setup` and `chromium`, as in section 5

Overrides, highest precedence first:
1. CLI flags: `--headed`, `--workers`, `--retries`, `--timeout`, `--trace`, `--grep`, `--project`, `--debug` and so on
2. Inline env vars, for example `BASE_URL=https://example.com npx playwright test`
3. `.env`
4. Defaults in the config

## 7. npm scripts for running suites

Suites are selected by **tags**, never by duplicating tests. Each test carries a suite tag plus `@smoke` where it belongs in the quick check. Add these scripts to `package.json`:

| Script | Command | Runs |
|---|---|---|
| `test` | `playwright test` | everything |
| `test:smoke` | `playwright test --grep @smoke` | the smoke suite (quick health check) |
| `test:login` | `playwright test --grep @login` | the login suite |
| `test:session` | `playwright test --grep @session` | the session-reuse suite |
| `test:cart` | `playwright test --grep @cart` | the cart suite |
| `test:headed` | `playwright test --headed` | everything, with visible browsers |
| `test:debug` | `playwright test --debug` | everything, step by step in the Playwright Inspector |
| `test:parallel` | `playwright test --workers=4` | everything, with 4 parallel workers on one machine |
| `report` | `playwright show-report` | opens the last HTML report |
| `lint` | `eslint .` | lint and locator policy |
| `typecheck` | `tsc --noEmit` | TypeScript check |

- The setup project still runs before any suite, through its dependency, so filtered suites still get the saved session.
- Scripts combine with any CLI flag after `--`, for example `npm run test:smoke -- --headed --workers=1`.
- To add a suite later, tag its tests (for example `@checkout`) and add one `test:<suite>` script. Do not create separate config files per suite.

### Parallel workers

**Workers** run tests in parallel on **one machine**.
- `fullyParallel: true` in the config lets every test run in parallel, not only whole files. This works because tests are independent: each gets a fresh browser context.
- Leave `workers` unset in the config so Playwright uses its default (half the CPU cores). Choose the count per run with `npm run test:parallel` or `--workers=<n|percent>`, for example `--workers=50%`.

## 8. The tests

All tests use `test.step()` for Arrange–Act–Assert and web-first assertions (`await expect(locator).toHaveText(...)`).

- **`login.spec.ts`**, tags `['@smoke', '@login']`: "a registered user logs in and lands on the product catalogue". Open the login page, log in with the `credentials` fixture, then assert that the page title equals `expectedTitle`.
- **`inventory.spec.ts`**, tags `['@smoke', '@session']`: "an authenticated user opens the product catalogue directly". Call `inventoryPage.open()` with no login steps, then assert that the page title equals `expectedTitle`.
- **`cart.spec.ts`**, tags `['@cart']`: "a user adds a product to the cart and the cart badge shows one item". Arrange: `inventoryPage.open()` with the saved session. Act: `inventoryPage.addToCart(cartData.productName)`. Assert: `inventoryPage.cartBadge` has text `cartData.expectedBadgeCount`. The cart lives in `localStorage` (`cart-contents`); the saved session is taken before anything is added, so every test starts with an empty cart in its own fresh context.

## 9. CI pipeline (GitHub Actions)

Create `.github/workflows/playwright.yml` for the repository `https://github.com/SanjaPaskova/<<REPO_NAME>>`. It runs the same npm scripts as a developer does locally. The pipeline adds no test logic of its own.

**Triggers**
- `push` and `pull_request` to the `main` branch
- `workflow_dispatch` (manual run from the Actions tab), with a `suite` input of type `choice`: `test` (default), `test:smoke`, `test:login`, `test:session`, `test:cart`. Push and pull-request runs use `test`.

**Job settings**
- `runs-on: ubuntu-latest`, `timeout-minutes: 15`
- `permissions: contents: read` (least privilege)
- `concurrency` keyed on the workflow and branch, with `cancel-in-progress: true`, so a new push cancels the outdated run

**Steps, in order**
1. `actions/checkout`
2. `actions/setup-node` with `node-version: 22` and `cache: npm`
3. `npm ci`
4. `npx playwright install --with-deps chromium`
5. `npm run lint`
6. `npm run typecheck`
7. `npm run ${{ inputs.suite || 'test' }}` with `env: SAUCE_PASSWORD: ${{ secrets.SAUCE_PASSWORD }}`, plus `BASE_URL: ${{ vars.BASE_URL }}`, which stays empty unless the variable is set, so the config default applies
8. Upload `playwright-report/` with `actions/upload-artifact`, `if: ${{ !cancelled() }}` and `retention-days: 14`, so the report is available for passing and failing runs
9. Upload `test-results/` (traces, screenshots, videos) only `if: ${{ failure() }}`, with `retention-days: 7`

Use the current major version of each action (check the action's GitHub page), and pin to the major version, for example `@v4`.

**How it fits the config**
- GitHub sets `CI=true`, so `playwright.config.ts` automatically turns on `retries: 2` and `forbidOnly`. Do not repeat these flags in the workflow.
- The setup project runs inside the job, so the session is created fresh on the runner. Never commit or upload `.auth/`, because it holds a live session.
- Lint and typecheck run before the tests, so policy violations fail fast without starting browsers.

**Secrets (one-time setup by the repository owner, not by the agent)**
- In the repository: **Settings → Secrets and variables → Actions → New repository secret**, name `SAUCE_PASSWORD`.
- Optional: under the **Variables** tab, add `BASE_URL` to point CI at another environment.
- Never write the password into the workflow file.

**Publishing**
- Do not run `git init`, commit, add a remote or push unless the user explicitly asks. Report the commands the user would run instead:
  ```bash
  git init && git add . && git commit -m "Add Playwright login framework"
  git branch -M main
  git remote add origin https://github.com/SanjaPaskova/<<REPO_NAME>>.git
  git push -u origin main
  ```
- Check `git status` before the first commit, to confirm that `.env`, `.auth/`, `node_modules/` and reports are not staged.

## 10. README

Write `README.md` for developers and testers who open the repository on GitHub, including people who have never seen this prompt. Describe the framework as it actually is, not as a wish list. Use these sections, in this order:

1. **Title and summary:** what the framework tests (the SUT), that it logs in once and reuses the session, and that it is generated from `FRAMEWORK_PROMPT.md`, which is the source of truth.
2. **How the framework is generated from the prompt:**
   - what the prompt contains: scope, files, rules, definition of done
   - the steps the agent follows: explore the app, install tools, create files, verify, clean up
   - a table mapping each prompt section to the files it produces
   - how to regenerate: edit the prompt, delete everything except the prompt, run `Follow the instructions in FRAMEWORK_PROMPT.md` in Claude Code, review the report
   - a rule that changes go into the prompt first, otherwise the next regeneration undoes them
3. **Using the prompt for your own project:** copy the prompt into an empty folder, fill in the `<<...>>` placeholders, adjust app-specific details (page title, test-id attribute), run it in Claude Code, provide the password in `.env`, and review the result before pushing.
4. **Quick start:** Node version, `npm ci`, browser install, `cp .env.example .env`, `npm test`, `npm run report`.
5. **Project structure:** the file tree from section 1, with one-line comments.
6. **Architecture (ISTQB gTAA):** explain how the framework follows the ISTQB generic Test Automation Architecture, using only the files that exist:
   - one sentence on what gTAA is: a reference model that separates *what* is tested from *how* it runs and *how* the SUT is reached, so each concern can change on its own
   - a Mermaid `flowchart TB` diagram of the layers, top to bottom: test generation (people and `/add-test`) → test definition (`tests/`, `test-data/`) → test execution (`playwright.config.ts`, `src/fixtures.ts`, npm scripts, CI) → test adaptation (`src/pages/`) → Playwright + Chromium → SUT (SauceDemo). Show the gTAA interfaces at the side: configuration management (Git, `.env`, `BASE_URL`), test management (tags, npm scripts, HTML report, CI artifacts) and the SUT
   - a table with one row per layer and the columns *Layer*, *Files in this repo*, *Responsibility* and *Rule that keeps it clean*, for example: definition has no locators and no hard-coded data; execution holds every global setting, and the setup project creates the logged-in precondition once; adaptation has no assertions and no test data and uses only built-in locators
   - the dependency direction: each layer uses only the layer below it. Specs talk to page objects through fixtures, never to raw locators. Page objects never import specs or test data. Enforcement: the ESLint locator rules, TypeScript-checked JSON imports and fixture injection (specs never call `new …Page(page)`).
   - a walkthrough of one test (`cart.spec.ts`) through the layers: JSON data → spec steps → fixture injects `inventoryPage` with the saved session → `addToCart()` locates the card → Chromium clicks on SauceDemo → web-first assertion on `cartBadge`
   - what changes where: a UI change touches only `src/pages/`; new data touches only `test-data/`; a new environment touches only `BASE_URL` (execution); a new scenario adds a spec and, if needed, a page object
7. **How it works:** the session-reuse flow (setup → saved session → direct page access → the login test opts out) and the code rules (POM, built-in locators, JSON test data, Arrange–Act–Assert steps).
8. **Running tests:** a table of every npm script from section 7, and the override precedence with an example of each level.
9. **CI pipeline:** when it runs, what it does, its artifacts, and the one-time `SAUCE_PASSWORD` secret setup in GitHub.
10. **Adding a test:** page object + fixture, test data, tagged spec + `test:<suite>` script, the gTAA layer each file belongs to, and updating `FRAMEWORK_PROMPT.md` too.

Never put the real password in the README. Mention only that the demo password is public and still kept in `.env`. Keep commands copy-pasteable, and make sure every script and file the README names exists.

## 11. ISTQB TAE practices

- Tests are independent and deterministic: a fresh browser context per test, no hard waits, web-first assertions only.
- The authenticated precondition is created once by the setup project, not repeated in every test.
- Separation of concerns: no locators in specs, no assertions in page objects.
- Secrets (the password and the saved session) are never committed. In CI they come from GitHub secrets. Traces, screenshots and video are kept on failure and published as pipeline artifacts.
- The same scripts run locally and in CI, so a green local run predicts a green pipeline.

## 12. Definition of done

Run these and report the results. All must pass:
```bash
npm ci
npx playwright install --with-deps chromium
npm run lint
npm run typecheck
npm test
npm run test:smoke
npm run test:login
npm run test:session
npm run test:cart
BASE_URL=https://www.saucedemo.com npm run test:smoke -- --workers=2
npm run test:parallel
```
Also confirm that the setup ran once per run, that `.auth/` is git-ignored, and that no file exists beyond section 1. Check that every npm script, file and command named in `README.md` exists and works. For the pipeline, check that `playwright.yml` is valid YAML, uses only `secrets.SAUCE_PASSWORD` (no hard-coded password), and calls the npm scripts from section 7. Do not push. Tell the user to add the `SAUCE_PASSWORD` secret and push, then confirm that the first Actions run is green. Never weaken an assertion to make a test pass. Afterwards, delete generated output (`test-results`, `playwright-report`, `.auth`).
