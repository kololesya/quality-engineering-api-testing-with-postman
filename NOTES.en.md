# Notes: Quality Engineering — API Testing with Postman

Pluralsight course by Nate Taylor, 3 modules, ~47 min. Scenario: you join Globomantics as a QA engineer and test its HR API (employees / departments / roles). Notes are checked against the transcript; **"In this repo"** blocks describe hands-on work beyond the lectures. Russian version: [NOTES.md](NOTES.md).

---

## Module 1. Testing Isolated Requests

### The course's testing pyramid

```
          API tests        ← top: fewest, most expensive
      ─────────────────
      Integration tests    logic + real database
   ───────────────────────
         Unit tests        base: many, cheap
```

API tests are more expensive than unit tests to **write** (they cover call → code → database → response) and to **run** (all code between client and server executes). They are valuable because every client of a shared API depends on consistent behavior.

> The classic pyramid (Cohn) has UI/E2E on top and API/service tests in the middle; the course has no UI layer, so API sits on top.

### Anatomy of a request

**Verb**, **URL**, **headers**, **body**, **response**. Body is almost always *raw*. POST requests send `Content-Type: application/json`.

### SOAP

XML **Envelope** → **Body** → operation with parameters; the response mirrors it (`...Response` → `...Result`). Requires `Content-Type: application/soap+xml; charset=utf-8`, usually sent with POST.

### Environments and variables

- Typical differences between environments: **host URL** and **authentication**.
- Create `Development` with `baseurl` = `http://localhost:3000`, **Duplicate** it into `QA` with `:3001`, use `{{baseurl}}/employees`, switch the environment in the top-right dropdown.
- Variable types: **default** and **secret**. Values: **initial** (exported / shared) and **current** (local only).

> **In this repo:** `QA` (`:3001`) and `PROD` (`:3000`) with `baseUrl`. Only initial/shared values are exported, so a current-only value is empty in Newman/CI.

---

## Module 2. Testing Collections of Requests

### Organizing collections

| Pattern | Contents | Purpose |
|---|---|---|
| **Endpoints** | a folder per endpoint | documentation, every endpoint has a request |
| **Key flows** | rare or critical scenarios (new department → new role → employee) | test the flow before and after the UI exists |
| **By test type** | smoke, performance, regression | different run frequency |

### First test

**Scripts → Post-response** runs after the server responds.

```js
pm.test("Status code is 201", () => {
    pm.expect(pm.response.code).to.eql(201);
});
```

`pm` is the global Postman object; `pm.test(name, fn)` shows `name` in **Test Results**; `pm.expect` is the assertion. A negative case (missing `name` → 400) shows a red status but a green test: the test checks the expectation, not whether the request "succeeded".

### Collection variables and flow control

Regression for a fixed bug: **PATCH an employee with a non-existent role → 400**, independent of environment data.

```
1. GET   {{baseurl}}/employees?name=TestEmployee   post-response: set / unset testEmployeeId
2. POST  {{baseurl}}/employees                     pre-request: skip if testEmployeeId exists
                                                   post-response: set testEmployeeId
3. PATCH {{baseurl}}/employees/{{testEmployeeId}}  roleId 99 → expect 400
```

```js
// pre-request: skip creation when the test employee already exists
if (pm.collectionVariables.get("testEmployeeId")) {
    pm.execution.skipRequest();
}
```

- Query params go in the URL or the **Params** table (kept in sync).
- Script errors (`TypeError: Cannot read properties of undefined`) show in the **Console**.
- An unresolved variable is highlighted **red** in the URL.
- Collection Runner: **Run** → Advanced settings → **Keep variable values**.
- Collection-level scripts run for every request, e.g. logging `pm.execution.location`.

> **In this repo:** Employees / Departments / Roles folders follow the Endpoints pattern; **Employee lifecycle (chained)** does POST → GET → PATCH → DELETE → 404 with `pm.collectionVariables.set` and a `Date.now()` unique name. Not yet added: the course's PATCH-with-invalid-role regression.

### Assertion rules (from practice)

1. Assert the reason, not only the status: every validation error is a 400.
2. Assert you got what you asked for; variables are strings, so `Number(...)`.
3. `include.keys` over `have.keys` (optional `managerId`).
4. Assert an array is non-empty before `forEach`.
5. Boundary values: `""` beats a missing field.
6. The test name must match the assertion.
7. Known bug → `pm.test.skip` with a bug ID.
8. `eql` = deep equality, `equal` = `===`.

---

## Module 3. Automating Test Runs

| | Postman CLI | Newman |
|---|---|---|
| Source | closed | open source |
| Results | sent to Postman (collection **Runs** tab) | local reporters: `cli`, `junit`, `htmlextra` |
| Auth | `postman login` with an API key | none |
| Collection | cloud ID | JSON file |
| Extra | API definitions checked against security policies | — |

```bash
postman login
postman collection run <collectionId> -e <environmentId>
postman collection run <collectionId> --env-var "baseurl=http://localhost:3000"
```

Useful flags: `--bail`, `--timeout-request <ms>`, `--verbose`.

**CI/CD:** collection → **Run** → **Automate runs via CLI** → **Configure CI/CD** → pick GitHub Actions → copy YAML (install CLI → login with `secrets.POSTMAN_API_KEY` → run). `-i <folderId>` runs one folder. `localhost` is unreachable from cloud CI. A missing secret fails the **login** step, not the test step.

> **In this repo:** Newman over versioned JSON; CI starts the API itself on `:3000` and `:3001`, so no account, no secrets and no localhost problem. HTML reports are uploaded as an artifact.

### Testing strategies: the tip of the pyramid is a pyramid

| Collection | Contents | When |
|---|---|---|
| **Full regression** | every request with tests | on deploy to staging/prod, or nightly |
| **Smoke** | most common requests (list, create, update employee) | every build / push |
| **Performance** | response-time assertions | daily or weekly |

---

## Interview answers

**Where do API tests sit in the testing pyramid?**
> Above unit and integration tests: there are fewer of them because they are more expensive to write and to run, since each one exercises the whole path from the call through the code and the database back to the response. In the classic pyramid UI tests are on top and API tests in the middle. Either way, API tests verify business logic much faster and less brittly than UI tests.

**What does a request consist of? How is SOAP different?**
> Verb, URL, headers, body and the response. For REST I usually send JSON with `Content-Type: application/json`. SOAP is an XML envelope with a body that names the operation, sent with POST, and it needs `Content-Type: application/soap+xml; charset=utf-8`; otherwise the server can't parse it.

**How do you run the same tests on several environments?**
> Postman environments. The base URL, and usually auth, differ between environments, so I keep them as variables, write `{{baseUrl}}/employees`, and switch the environment. One pitfall: only the initial or shared value is exported; the local current value isn't, so it is empty in CI.

**Pre-request vs post-response scripts?**
> Pre-request runs before the call: test data setup, tokens, and flow control, for example `pm.execution.skipRequest()` when the data already exists. Post-response runs after it: assertions and saving values from the response into collection variables for the next request.

**How do you make a test independent of environment data?**
> Don't hardcode ids. Look the record up first, for example `GET /employees?name=TestEmployee`, save its id to a collection variable, create the record in a pre-request step if it's missing, and only then run the actual check. For negative data, like a non-existent role, fetch the valid roles first and pick an id that isn't in the list.

**How do you verify a response beyond the status code?**
> I assert the error message, because every validation error is a 400; that the returned entity is the one I asked for; required fields and types; a JSON schema; business rules like min salary below max salary; and response time.

**Postman CLI or Newman? How do you put Postman tests in CI?**
> The Postman CLI sends results back to Postman and runs collections by cloud ID, which needs an API key stored as a CI secret, never in the pipeline file. Newman is open source and runs exported JSON, so no account is needed. In my project I used Newman: the collection is versioned in the repo, GitHub Actions starts the API, runs it against QA and PROD and uploads HTML reports. A failed assertion returns a non-zero exit code and fails the build.

**Smoke vs regression vs performance?**
> Smoke covers the most common requests and runs on every build. Full regression covers everything and runs on deploys to higher environments or nightly. Performance focuses on response times and runs daily or weekly. Separate collections let each run on its own schedule.

**What do you do with a known bug in an automated suite?**
> I write the test for the correct behavior and mark it `pm.test.skip` with the bug ID. The suite stays green, the bug is visible in the report, and removing `.skip` after the fix turns it into a regression test.

**Tell me about a bug you found.**
> Creating an employee with a non-existent manager ID returned 500 instead of 400. The validation read the manager's role without checking that the manager exists, so it threw a TypeError, and the response was an HTML page with the full stack trace and absolute server paths, which is also information disclosure. I also found that departments accept an empty name with 201, while employees reject it.

**Would you run this suite against production?**
> Not the mutating part. POST, PATCH and DELETE belong to dev and QA; on production I'd run only read-only smoke checks. Here "PROD" is a local stand on port 3000, so the full run is safe.
