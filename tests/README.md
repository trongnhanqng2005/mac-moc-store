# E2E tests

Run these commands from the repository root with Node.js 20.6 or newer
(`--env-file` support). On a fresh checkout, install the root dependencies
with `npm ci`, then run `npm run test:e2e:install` if the project browser cache
needs Chromium.

Start the local app with isolated test data before running application tests.
The default URL is `http://127.0.0.1:8000`. Set `E2E_BASE_URL` only when the
local test app uses a different URL.

```powershell
npm run test:e2e
```

The npm scripts load `tests/playwright.env` before Playwright starts, so browser
installation and test runs share `.playwright-browsers/`. Playwright writes test
artifacts to `.artifacts/playwright/test-results/`. To generate an HTML report
under `.artifacts/playwright/report/`, run
`npm run test:e2e -- --reporter=html`.

No application tests are included until there are real routes and test data to
exercise.
