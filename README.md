# SEIL Regression Suite

API-level regression tests for the SEIL (FlowBrand) MVP.
Covers Milestone 1 (Auth), Milestone 2 (Onboarding & Funnel Generation), and Milestone 3 (Funnel Execution & Returning Users).

---

## Prerequisites

- [Node.js](https://nodejs.org/) v18 or higher
- npm (comes with Node.js)

---

## Setup

### 1. Clone the repository and navigate to this folder

```bash
git clone https://github.com/TestWithWenko/seil_regression.git
cd seil_regression
```

### 2. Install dependencies

```bash
npm install
```

This installs Newman and the HTML reporter.

### 3. Fill in the environment file

Open `seil_environment.json` and add the correct values for your staging environment:

| Key | What to put here |
|---|---|
| `base_url` | `https://api.staging.flowbrand.hng14.com/api` |
| `test_email` | Email of a pre-seeded, **verified** test user |
| `test_password` | Password for that test user |
| `test_email_unverified` | Email of a user who has **not** completed OTP verification |
| `test_email_wrong_user` | Email of a **second** verified user (different from test_email) |
| `wrong_user_token` | JWT token for the second user — log in manually and paste it here |

> **Do not commit real credentials.** Add `seil_environment.json` to `.gitignore` and use a `.env.example` file with blank values for the repository.

### 4. Create the reports folder

```bash
mkdir reports
```

---

## Running the Suite

### Run everything (full regression)

```bash
npm test
```

Runs all 9 folders in order. Outputs results to the terminal and saves a JSON report to `reports/results.json`.

### Run with an HTML report (recommended for sharing)

```bash
npm run test:html
```

Opens `reports/report.html` in a browser for a visual pass/fail summary with request details.

---

## Running a Specific Folder

Use one of the pre-configured scripts below. Each one automatically includes Setup and Auth first so the token is always available.

| Command | What it runs |
|---|---|
| `npm run test:e2e` | Folder 1 only — the full end-to-end chain (Login → Stage 2 unlocked) |
| `npm run test:auth` | Setup + Folder 2 — login and token refresh only |
| `npm run test:onboarding` | Setup + Auth + Folder 3 — wizard steps and session management |
| `npm run test:funnel` | Setup + Auth + Onboarding + Folder 4 — generation, polling, dashboard |
| `npm run test:stages` | Setup + Auth + Onboarding + Funnel + Folders 5 & 6 — task completion and stage unlock |
| `npm run test:negative` | Setup + Auth + Folder 7 — all error and security cases |

### Running a single folder manually with Newman directly

You can also run any folder by name using the `--folder` flag:

```bash
npx newman run seil_regression_collection.json -e seil_environment.json --folder "1. End-to-End Flow"
```

```bash
npx newman run seil_regression_collection.json -e seil_environment.json --folder "7. Negative & Edge Cases"
```

> **Important:** If you run Folders 3–8 in isolation without running Auth first, requests will fail with 401 because there is no token in the environment. Always include Setup and Auth when running mid-suite folders on their own.

---

## Folder Order & Dependencies

```
0. Setup & Environment Check   — no dependencies
1. End-to-End Flow             — self-contained (logs in internally)
2. Auth                        — depends on: Setup (env vars)
3. Onboarding                  — depends on: Auth (accessToken)
4. Funnel Generation           — depends on: Onboarding (session_id)
5. Stage Execution             — depends on: Funnel Generation (funnel_id, stage1_id)
6. Stage Unlock Validation     — depends on: Stage Execution (stage complete)
7. Negative & Edge Cases       — depends on: Auth (accessToken), Funnel (funnel_id)
8. Teardown                    — depends on: Auth (refreshToken)
```

---

## ⚠️ Known Issue — Token Variable Names

The collection currently uses two different names for the same token:

- The **E2E folder** sets `accessToken` and `refreshToken`
- The **Auth folder** sets `access_token` and `refresh_token`
- **Folders 3–8** read `access_token` in their Authorization headers

**Until this is fixed**, running the full suite in one go (`npm test`) will cause Folders 3–8 to fail with 401 if they are run after Folder 1 only. The recommended workaround is to run `npm run test:auth` before any mid-suite folder, which sets `access_token` correctly.

**To fix permanently:** In Postman, open the collection and use Find & Replace (`Ctrl+H`) to replace all `{{access_token}}` in headers with `{{accessToken}}`, then standardise all `pm.environment.set("access_token", ...)` calls to `pm.environment.set("accessToken", ...)`. Export the updated collection and replace the file in this repo.

---

## Environment Variables Reference

| Variable | Set by | Used by |
|---|---|---|
| `base_url` | You (env file) | All requests |
| `test_email` | You (env file) | Login requests |
| `test_password` | You (env file) | Login requests |
| `test_email_unverified` | You (env file) | NEG-02 |
| `test_email_wrong_user` | You (env file) | NEG-04 setup |
| `wrong_user_token` | You (env file, manually) | NEG-04 |
| `accessToken` | E2E login test script | E2E folder requests |
| `access_token` | Auth login test script | Folders 3–8 requests |
| `refreshToken` | E2E login test script | E2E refresh requests |
| `refresh_token` | Auth login test script | Teardown |
| `user_id` | Login test script | Reference |
| `session_id` | Onboarding start script | Wizard step requests |
| `funnel_id` | Generate test script | Stage and task requests |
| `stage1_id` | Fetch funnel test script | Stage execution requests |
| `stage2_id` | Fetch funnel test script | Unlock validation |
| `task1_id` | Fetch stage test script | PATCH task requests |
| `task2_id` | Fetch stage test script | PATCH task requests |
| `task3_id` | Fetch stage test script | PATCH task requests |

---

## File Structure

```
seil-regression-suite/
├── seil_regression_collection.json   # Postman collection (all requests and scripts)
├── seil_environment.json             # Environment variables (fill in credentials)
├── package.json                      # npm scripts and dependencies
├── README.md                         # This file
└── reports/                          # Auto-generated after test runs
    ├── results.json                  # JSON output from npm test
    └── report.html                   # HTML output from npm run test:html
```

---

## Troubleshooting

**All requests returning 401**
The token is not being set. Run `npm run test:auth` first to confirm the login request works and the token is saved, then run the folder you need.

**"access_token must be set" pre-request error**
You are running a folder that depends on Auth without running Auth first. Use the npm scripts (e.g. `npm run test:onboarding`) which include Auth automatically.

**E2E flow passing but Onboarding folder failing**
This is the token variable mismatch described above. Run `npm run test:auth` to get `access_token` set, then run `npm run test:onboarding`.

**Generation status still "generating" after E2E-08**
The AI generation is async and may take longer than expected. Re-run E2E-08 manually from Postman or add `--delay-request 5000` to the Newman command to add a 5-second gap between requests.

**NEG-04 blocked**
`wrong_user_token` is empty. Log into staging as a second test user, copy the JWT from the login response, and paste it into `seil_environment.json` under `wrong_user_token`.