![API tests](https://github.com/pihovkin/my-practice-tests/actions/workflows/newman.yml/badge.svg)

# QA Practice: Playwright UI + Postman API tests

Personal QA practice project: UI tests in Playwright + TypeScript, API tests in Postman, CI on GitHub Actions.

![CI](https://github.com/pihovkin/my-practice-tests/actions/workflows/playwright.yml/badge.svg)

## Stack

- [Playwright](https://playwright.dev/) — test framework
- TypeScript
- Node.js v24+
- GitHub Actions — CI/CD

## Test Coverage

### UI Tests (`the-internet.herokuapp.com`)

| File                        | What's tested                                          |
| --------------------------- | ------------------------------------------------------ |
| `login.spec.ts`             | Login, wrong credentials, logout, checkboxes, dropdown |
| `drag-and-drop.spec.ts`     | Drag and drop interaction                              |
| `file-upload.spec.ts`       | File upload via input                                  |
| `javascript-alerts.spec.ts` | JS Alert, Confirm (accept/dismiss), Prompt             |
| `hovers.spec.ts`            | Hover on elements, loop through figures                |
| `dynamic-loading.spec.ts`   | Waiting for hidden/dynamic elements (Example 1 & 2)    |
| `tables.spec.ts`            | Row count, text search, filter by cell value           |
| `login-pom.spec.ts`         | Login, failed login, logout via Page Object Model      |

### API Tests (`jsonplaceholder.typicode.com`)

| File          | What's tested                                               |
| ------------- | ----------------------------------------------------------- |
| `api.spec.ts` | GET, POST, PUT, PATCH, DELETE, query params, custom headers |

## Run Tests

```bash
# Install dependencies
npm ci

# Install browsers
npx playwright install

# Run all tests
npx playwright test

# Run specific file
npx playwright test login.spec.ts

# Run in headed mode (see the browser)
npx playwright test --headed

# Open HTML report
npx playwright show-report
```

## CI/CD

Tests run automatically on every push and pull request to `main` via GitHub Actions.
HTML report is uploaded as an artifact and kept for 30 days.

## Project Structure

```
my-practice-tests/
├── pages/
│   └── LoginPage.ts
├── tests/
│   ├── login.spec.ts
│   ├── login-pom.spec.ts
│   ├── api.spec.ts
│   ├── drag-and-drop.spec.ts
│   ├── file-upload.spec.ts
│   ├── javascript-alerts.spec.ts
│   ├── hovers.spec.ts
│   ├── dynamic-loading.spec.ts
│   └── tables.spec.ts
├── playwright.config.ts
└── .github/
    └── workflows/
        └── playwright.yml
```
