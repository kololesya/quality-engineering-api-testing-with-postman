# Notes: Quality Engineering — API Testing with Postman

Pluralsight course by Nate Taylor, 3 modules, ~47 min. Notes are based on the hands-on work in this repo. Russian version: [NOTES.md](NOTES.md).

---

## Module 1. Testing Isolated Requests

### API tests in the testing pyramid

```
        UI / E2E        few, slow, brittle
      ─────────────
     API / integration  ← here: fast, stable, cover business logic
   ───────────────────
        Unit            many, fastest
```

### Request vs script

| | Request | Script |
|---|---|---|
| What | method + URL + headers + body | JavaScript in the **Scripts** tab |
| REST Assured analogy | `given()...when().post()` | `then().statusCode(...)` |
| Without it | nothing to check | a human reads the response = manual testing |

A request without assertions is reported as "executed" by Runner/Newman even when it returns 500.

### Pre-request vs post-response

| Tab | Runs | Used for |
|---|---|---|
| **Before request** | before sending | test data setup: unique names, tokens, dates |
| **After response** (formerly "Tests") | after the response | assertions, saving response data to variables |

### Syntax cheat sheet

| Check | Code |
|---|---|
| status | `pm.response.to.have.status(200)` |
| response time | `pm.expect(pm.response.responseTime).to.be.below(500)` |
| equality | `pm.expect(body.id).to.eql(2)` |
| type | `pm.expect(body.name).to.be.a("string")` |
| keys present | `pm.expect(obj).to.include.keys("id", "name")` |
| empty | `pm.expect(body).to.be.empty` |
| schema | `pm.response.to.have.jsonSchema(schema)` |
| raw text | `pm.response.text()` |

### Rules of a good assertion

1. Status alone is not enough: assert the *reason* (error message), every validation error is a 400.
2. Assert you got what you asked for: `body.id` equals the requested id.
3. Don't hardcode what lives in a variable; variables are strings, so convert: `Number(pm.collectionVariables.get("employeeId"))`.
4. `include.keys` over `have.keys`: optional fields (`managerId`) break an exact key match.
5. Assert the array is not empty before `forEach`, or `[]` passes with zero checks.
6. Boundary values: `""` is a stronger negative case than a missing field.
7. Test name must match the assertion: the report shows only the name.
8. `eql` = deep equality, `equal` = `===`.

### Known bugs: `pm.test.skip`

The test exists, the bug is documented, CI stays green, the report shows it as *skipped*. Removing `.skip` after the fix turns it into a regression test.

### Variables and environments

Scope precedence (weakest → strongest): **global → collection → environment → data → local**.
Only the *initial / shared* value is exported; the local *current* value is not, so it is empty in Newman/CI.
One collection + `{{baseUrl}}` per environment = the same tests on QA and PROD.

---

## Module 2. Testing Collections of Requests

- A collection runs requests **in order**; Collection Runner / Newman reports passed, failed and skipped assertions.
- **Chaining**: `pm.collectionVariables.set("createdEmployeeId", pm.response.json().id)` in one request, `{{createdEmployeeId}}` in the next.
- **Unique test data** from a pre-request script: `` `Test Employee ${Date.now()}` ``, so re-runs never collide.
- **CRUD lifecycle**: POST 201 → GET 200 → PATCH 200 → DELETE 200 → GET 404. The test cleans up after itself, so it is repeatable (idempotent).

| | Isolated | Chained |
|---|---|---|
| Order | irrelevant | matters |
| One failure | affects nothing else | breaks the next steps |
| Data | seed data | created by the test |
| Strength | stable, easy to debug | covers a real user flow |

---

## Module 3. Automating Test Runs

| | Newman | Postman CLI |
|---|---|---|
| Install | `npm i newman` | installer script from Postman |
| Collection source | JSON file in the repo | Postman cloud by ID + API key |
| Reports | reporters: `cli`, `junit`, `htmlextra` | Postman cloud |

CI pipeline here: `npm ci` → start API in the background and wait for it → `newman` per environment → upload HTML reports with `if: always()`. A failed assertion gives a non-zero exit code, so the job fails.

Mutating tests never run against real production: only read-only smoke checks there.

---

## Interview answers

**Why test at the API level instead of the UI?**
> API tests are faster and less brittle than UI tests, and they verify business logic directly, without depending on layout or a browser. They sit in the middle of the testing pyramid: more of them than E2E tests, fewer than unit tests. In this project the whole suite of 17 requests runs in about 300 ms.

**What is the difference between a request and a test in Postman?**
> A request alone is a manual check: someone has to read the response. Post-response scripts with `pm.test` and `pm.expect` turn it into an automated test. Without assertions, Newman reports a request as executed even if it returned 500.

**Pre-request vs post-response scripts?**
> Pre-request scripts prepare data before the call, for example a unique name or an auth token. Post-response scripts hold the assertions and can extract values from the response into variables for the next request.

**How do you verify a response beyond the status code?**
> I check the status, then the reason: for a 400, the exact error message, because every validation error returns 400. I also check that the returned entity is the one I requested, the required fields and types, a JSON schema for collections, business rules like min salary below max salary, and response time.

**How do Postman variables work?**
> There are scopes: global, collection, environment, data and local; the narrower one wins. I keep the base URL in environments, so the same collection runs on QA and PROD. One pitfall: only the initial or shared value is exported, the local current value is not, so a variable can be empty in CI.

**How do you pass data between requests?**
> The create request saves the new id with `pm.collectionVariables.set`, and the following requests use it as `{{createdEmployeeId}}`. I generate unique test data in a pre-request script so re-runs don't collide, and the chain ends with DELETE plus a 404 check, so the test cleans up after itself.

**How do you run Postman tests in CI?**
> With Newman. The collection and environments are exported as JSON and versioned in the repo, so CI needs no Postman account or API key. GitHub Actions starts the API, runs Newman for each environment and uploads the HTML reports as an artifact, even when the run fails. A failed assertion returns a non-zero exit code and fails the build.

**What do you do with a known bug in an automated suite?**
> I write the test that describes the correct behavior and mark it `pm.test.skip` with the bug ID. The suite stays green and the bug is visible in the report. When the fix lands, removing `.skip` turns it into a regression test.

**Tell me about a bug you found.**
> Creating an employee with a non-existent manager ID returned 500 instead of 400. The validation looked up the manager and read its role without checking that the manager exists, so it threw a TypeError. The response was an HTML page with the full stack trace, including absolute server file paths, which is also an information disclosure issue. I found a third one in departments: an empty name was accepted with 201, while employees reject it.

**Would you run this suite against production?**
> Not the mutating part. POST, PATCH and DELETE belong to dev and QA; on production only read-only smoke checks. Here "PROD" is a local stand on port 3000, so the full run is safe.
