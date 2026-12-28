# Org API — Postman test suite

API tests for a small HR "Organization API" (employees, departments, roles), written in **Postman** and run headless with **Newman** in **GitHub Actions**.

Built while taking the Pluralsight course *Quality Engineering: API Testing with Postman* (Nate Taylor). The API under test comes from the [course repository](https://github.com/taylonr/quality-engineering-api-testing-with-postman); the collection, environments, CI pipeline and bug reports are my own work.

## What is covered

| Folder | Requests | What is checked |
|---|---|---|
| Employees | 7 | status codes, response time, required fields, requested-id match, validation errors (invalid role, empty name, non-manager as manager), 404 for missing id |
| Departments | 3 | JSON schema, duplicate name rejected, empty name (known bug) |
| Roles | 2 | business rule `minimumSalary < maximumSalary`, duplicate title rejected |
| Employee lifecycle (chained) | 5 | create → read → update → delete → 404, data passed between requests via collection variables, unique test data from a pre-request script |

**17 requests · 34 assertions · 3 skipped (known bugs) · 2 environments (QA, PROD)**

## Bugs found

| ID | Request | Expected | Actual |
|---|---|---|---|
| BUG-1 | `POST /employees` with non-existent `managerId` | `400` + JSON error | `500` + HTML error page. `validateManagerIsValid()` in `index.js` reads `manager.roleId` when `manager` is `undefined` |
| BUG-2 | same as BUG-1 | no internals in error responses | full stack trace with absolute server file paths is returned to the client (information disclosure) |
| BUG-3 | `POST /departments` with `{"name": ""}` | `400` (employees reject an empty name) | `201`, a department with an empty name is created |

Each bug has a test written with `pm.test.skip(...)`: the run stays green, the report shows the test as *skipped* with the bug reference, and switching `skip` off is the regression check after a fix.

## Run locally

```bash
npm ci
npm run start:qa      # API with QA data on :3001
npm run start:dev     # API with PROD data on :3000 (second terminal)
npm run test:api      # runs the collection on QA, then on PROD
```

HTML reports are written to `reports/qa-report.html` and `reports/prod-report.html`.

The API stores data in `org-db*.json`, so the lifecycle and empty-name requests change it. `npm run db:reset` restores the seed data (restart the servers afterwards).

## CI

`.github/workflows/main.yml` runs on every push and pull request:

1. starts both API instances (QA `:3001`, PROD `:3000`)
2. runs the collection with Newman against each environment
3. uploads both HTML reports as the `newman-reports` artifact

No Postman account or API key is needed: the collection and environments are versioned in `postman/` as JSON.

## Structure

```
postman/
├─ org-api.postman_collection.json   collection (export, format v2.1)
├─ qa.postman_environment.json       baseUrl = http://localhost:3001
└─ prod.postman_environment.json     baseUrl = http://localhost:3000
.github/workflows/main.yml           Newman in GitHub Actions
index.js, org-db*.json               API under test (from the course)
NOTES.md / NOTES.en.md               course notes (RU / EN with interview answers)
```
