# Apiiro REST API — Plain-English Guide

A getting-started guide for the Apiiro REST API, written for someone new to the platform. It pairs with the prod Postman collection (`collections/Apiiro-REST-API.postman_collection.json`), which already contains all 137 endpoints organized into folders.

Source: the official Apiiro docs at https://docs.apiiro.com/api (and the OpenAPI spec at https://docs.apiiro.com/openapi.yaml).

> Everything in this guide — auth, request organization, versioning, pagination, filtering, error codes, the path quirk in §9 — applies identically to the staging collection/environment in `collections/staging/` and `environments/staging/`. Only the collection name and `baseUrl` differ; swap in the staging pair if that's what you have imported and follow along the same way.

---

## 1. What this API is for

Apiiro is an Application Security Posture Management (ASPM) platform. It connects to your source code, pipelines, and security scanners, builds an inventory of everything in your code (APIs, secrets, open-source packages, data models, etc.), and surfaces **risks** across all of it.

The REST API is how you get that data out of Apiiro programmatically and push data in. In practice you'll use it to:

- Pull lists of **risks** (secrets, open-source/SCA, SAST, API security, etc.) into a SIEM, ticketing system, or report.
- Read your **inventory** — repositories, applications, teams, SBOMs.
- Manage **governance objects** — applications, teams, roles, users, connectors.
- Feed Apiiro data from **external scanners and pipelines** (upload findings, trigger scans, report builds/deployments).

If you've used the Veracode API before, the mental model is similar: authenticate with a token, call REST endpoints, get JSON back, page through large result sets, and filter to narrow things down. The main differences from Veracode are described in section 8.

---

## 2. The base URL

Every request goes to a base URL, then the endpoint path:

```
https://app.apiiro.com  +  /rest-api/v1/risks
```

- **SaaS (most common):** `https://app.apiiro.com`
- **On-prem:** `https://<your-domain-or-ip>:<port>` (for example `https://apiiro.mycompany.com:8443`)

In the Postman collection this is the `{{baseUrl}}` variable, so you only set it once.

---

## 3. Authentication (do this first)

Apiiro uses **bearer token** authentication. Every request must include this header:

```
Authorization: Bearer <your-token>
```

To create a token:

1. In the Apiiro UI, go to **Settings > Access permissions > Access tokens**.
2. Click **Create token**, choose **Access token**, give it a name, and pick an expiry (30 days or 1 year).
3. Choose permissions:
   - **Global** = access to all APIs. Pick **Read/Write** for full access or **Read only** to restrict to `GET` calls.
   - **Specific** = granular per-category permissions (Risks, Inventory management, User management, Build scan, Integrations).
4. Optionally set a **Scope** to limit which assets the token can see.
5. Save, then **copy the token immediately** — once you navigate away from the page you can't see it again.

**In Postman:** the collection has bearer auth set at the collection level, so every request inherits it automatically. You only need to paste your token into the `apiToken` collection variable once (Collection > Variables tab). Never hard-code the token into individual requests, and don't commit it anywhere.

---

## 4. How the requests are organized

The API is grouped into categories (these become the folders in the Postman collection). The big ones:

- **All / OSS / SAST / Secrets / Manual Assessments** — the risk endpoints. `List risks` is the workhorse: it returns detected risks, and you filter it down to what you care about. There's a generic `risks` set plus per-category variants (`risks/oss`, `risks/sast`, `risks/secrets`).
- **Inventory** — what Apiiro found in your code: list inventory items, manage secret-validity overrides, and export an **SBOM** (software bill of materials).
- **Repositories / SCM Repositories / Applications / Application Groups / Application Profiles / Organizational Teams** — the things risks are attached to. You list them, create/update them, and start/stop monitoring repositories.
- **Roles / User Groups / Users** — access control (who can do what in Apiiro).
- **Connectors** — the integrations Apiiro uses to reach your tools.
- **Build Scan / Diff Scan / Pull Request Diff Scan / CI/CD** — trigger scans and report builds/deployments from your pipeline.
- **Findings / Foreign Reports / Foreign Entities / General Findings / Upload Findings / Managed Semgrep** — push findings from external tools into Apiiro and manage matching.
- **Coverage (Project / Repository)** — which scanning tools cover which repos/projects.
- **Audit Logs / Risk Lifecycle / Engagements / ApiiroQL Query** — supporting data and the flexible ApiiroQL query endpoint.

The full per-endpoint table is in section 9.

---

## 5. Versioning: v1, v2, v3

Some endpoints exist in multiple versions (you'll see `/rest-api/v1/...`, `/rest-api/v2/...`, `/rest-api/v3/...`). The important one to know:

- **`GET /rest-api/v1/risks` is deprecated.** For new work, use **`GET /rest-api/v2/risks`**.
- The two use the **same filter names**, but **pagination differs** — v1 uses `skip`, v2 uses `next` (see section 6).
- Apiiro's own examples still show v1 paths to stay aligned with older integrations; just swap the version in the path when you move to v2/v3.

When both versions exist, prefer the highest version number unless you have a reason not to.

---

## 6. Pagination (getting all the results)

List endpoints return results in pages. There are two styles, depending on the endpoint:

**Offset style (v1):** use `skip` and `pageSize`.

```
GET /rest-api/v1/risks?pageSize=100&skip=0     <- first 100
GET /rest-api/v1/risks?pageSize=100&skip=100   <- next 100
```

**Cursor style (v2/v3):** use `next`. Leave `next` empty on the first call, then take the `next` value from the response and pass it back to get the following page. Repeat until there's no `next`.

```
GET /rest-api/v2/risks?pageSize=100                  <- first page
GET /rest-api/v2/risks?pageSize=100&next=<token>     <- subsequent pages
```

Tip: keep `pageSize` reasonable (e.g. 100) and loop until you stop getting a cursor / get fewer than `pageSize` results.

---

## 7. Filtering (narrowing results)

This is the part worth learning well, because the risk endpoints return a lot. Filters use a bracket syntax in the query string:

```
filters[FilterName]=Value
```

Rules:
- **One parameter per value.** To pass several values for the same filter, repeat it.
- You can combine many different filters in one request (they AND together; repeated values of the same filter OR together).

Examples (straight from the docs):

```
# High OR Critical secrets risks
/rest-api/v1/risks?filters[RiskLevel]=High&filters[RiskLevel]=Critical&filters[RiskCategory]=Secrets

# Risks that are either missing authorization OR in a public repo
/rest-api/v1/risks?filters[RiskInsight]=MissingAuthorization&filters[RiskInsight]=PublicRepository

# Date range (indexed [0] = from, [1] = to)
/rest-api/v1/risks?filters[DiscoveredOn][0]=2024-01-01&filters[DiscoveredOn][1]=2024-06-30
```

Common filters you'll reach for on the risk endpoints: `RiskLevel` (Critical/High/Medium/Low/Informational), `RiskStatus` (Open/Accepted/Ignored), `RiskCategory` (Secrets, OSS, SAST, etc.), `RiskInsight` (prioritization tags like `MissingAuthorization`, `KnownExploit`, `InternetExposed`), `RepositoryID`, `ApplicationID`, `TeamID`, `Provider`, `DiscoveredOn`, and `DueDate`.

One thing that trips people up: `RepositoryID`, `ApplicationID`, and `TeamID` expect the **key** from the corresponding list endpoint (List SCM repositories / List applications / List teams), not a name. List those first to find the keys.

The complete filter catalog (including all secrets, OSS, and repository-specific filters and every `RiskInsight` value) is on the docs page: https://docs.apiiro.com/apiiro-api/filtering

---

## 8. Errors (you already know HTTP codes)

Apiiro returns standard HTTP status codes (200, 404, etc.). On a handled error it also returns a JSON body with a message and an Apiiro-specific `errorCode`:

```json
{ "message": "Name already exists", "errorCode": 1001 }
```

Apiiro error codes:

| Code | Meaning |
|---|---|
| 0 | Success |
| 1000 | Name is required |
| 1001 | Name already exists |
| 1002 | Limit exceeded |
| 1003 | Not found |
| 1005 | Operation is only available for premium paid customers |
| 2000 | Module-based application cannot include other assets |
| 2001 | Module-based application should include at least one module |
| 2002 | Module-based application cannot have nesting modules |
| 2003 | Application contains an empty module |
| 2004 | Must select at least one repository/project or a repository group |
| 2005 | Application contains an empty repository |
| 2006 | Application contains an empty project |
| 2007 | Application contains an empty point of contact |

Coming from Veracode: instead of Veracode's per-call status responses, you read the HTTP status plus this `errorCode`/`message` pair.

---

## 9. A quirk to be aware of (and what the collection does about it)

Apiiro's OpenAPI spec lists several sub-resource operations under the **same base path** rather than giving them distinct paths. For example, under `/rest-api/v1/risks` the spec defines *list risks*, *get a single risk by ID*, *change a risk's status*, and *change a risk's level* — but only the list operation actually has no path parameter; the other three each take a `key` (the risk ID).

Because the spec doesn't spell out the full sub-paths, the Postman collection **appends the path parameter to the URL** (e.g. `GET {{baseUrl}}/rest-api/v1/risks/:key`) so every request is usable out of the box. If a get-by-id / status-change / monitor-type call returns a 404, double-check the exact sub-path against the live reference at https://docs.apiiro.com/api — the resource ID is correct, only the surrounding path segment may differ slightly. The list, create, filter, pagination, SBOM, and upload endpoints are unaffected.

---

## 10. Webhooks (the other direction)

Separately from the REST API, Apiiro can **push** data to you via webhooks — useful for feeding a SIEM or custom dashboard in near real-time. You set these up as **Workflows** in the Apiiro UI (not via these REST endpoints): Workflows > create a workflow, define the Given/When conditions, then in the Then section choose **Send a webhook** and provide your URL (and an Authorization header value if your receiver needs one). Apiiro then sends a `POST` with a JSON payload (headers include `X-Apiiro-Event` identifying the event type) every time the workflow triggers. Full schema and examples: https://docs.apiiro.com/apiiro-api/webhook-workflows

---

## 11. Quick start in Postman

1. Import `Apiiro-REST-API.postman_collection.json` (Postman > Import). Testing against staging instead? Import `collections/staging/Apiiro-REST-API-Staging.postman_collection.json` and its matching environment in `environments/staging/` — same steps from here on.
2. Open the collection > **Variables** tab. Paste your token into `apiToken`. Confirm `baseUrl` (default `https://app.apiiro.com` for prod, `https://app-staging.apiiro.com` for staging, or your on-prem URL).
3. Open **OSS > List OSS Security risks V2** (or **All > List risks V2**) and hit **Send**. You should get JSON back.
4. Add a filter: in the request's Params tab, enable `filters` and try `filters[RiskLevel]=Critical` (or edit the raw URL). Re-send.
5. For large result sets, use `pageSize` and follow `next` (v2/v3) or increment `skip` (v1).

That's everything you need to start exploring. The table below lists every endpoint.

## Complete endpoint reference

All paths are relative to `{{baseUrl}}` (default `https://app.apiiro.com`). `:param` segments are path variables. A ✎ in the Body column means the request sends a JSON body.


### All  

| Method | Path | What it does | Query params | Body |
|---|---|---|---|---|
| `GET` | `/rest-api/v1/risks` | List risks V1 | filters, skip, pageSize | — |
| `GET` | `/rest-api/v1/risks/:key` | Get risk based on risk ID | — | — |
| `PUT` | `/rest-api/v1/risks/:key` | Change the status of a risk | — | ✎ |
| `PUT` | `/rest-api/v1/risks/:key` | Change risk level between low to critical | — | ✎ |
| `GET` | `/rest-api/v1/risks/stats/repositories` | List risk statistics by repository | skip, pageSize | — |
| `GET` | `/rest-api/v1/risks/stats/applications` | List risk statistics by application | skip, pageSize | — |
| `GET` | `/rest-api/v1/risks/stats/applicationGroups` | List risk statistics by application group | skip, pageSize | — |
| `GET` | `/rest-api/v2/risks` | List risks V2 | filters, next, pageSize | — |

### ApiiroQL Query  

| Method | Path | What it does | Query params | Body |
|---|---|---|---|---|
| `POST` | `/rest-api/v1/apiiroql/query` | Execute ApiiroQL queries | — | ✎ |

### Application Groups  

| Method | Path | What it does | Query params | Body |
|---|---|---|---|---|
| `GET` | `/rest-api/v1/applicationGroups` | List application groups | filters, next, pageSize | — |
| `POST` | `/rest-api/v1/applicationGroups` | Create an application group | — | ✎ |
| `GET` | `/rest-api/v1/applicationGroups/:key` | Get application group by key | — | — |
| `PUT` | `/rest-api/v1/applicationGroups/:key` | Update application group | — | ✎ |
| `DELETE` | `/rest-api/v1/applicationGroups/:key` | Delete application group | — | — |

### Application Profiles  

| Method | Path | What it does | Query params | Body |
|---|---|---|---|---|
| `GET` | `/rest-api/v1/applications/profiles` | List application profiles | filters, next, pageSize | — |
| `GET` | `/rest-api/v1/applications/profiles/:key` | Get application profile by key | — | — |

### Applications  

| Method | Path | What it does | Query params | Body |
|---|---|---|---|---|
| `GET` | `/rest-api/v1/applications` | List applications | skip, pageSize | — |
| `POST` | `/rest-api/v1/applications` | Create application | — | ✎ |
| `GET` | `/rest-api/v1/applications/:key` | Get application by key | — | — |
| `PUT` | `/rest-api/v1/applications/:key` | Update application | — | ✎ |
| `DELETE` | `/rest-api/v1/applications/:key` | Delete application | — | — |
| `GET` | `/rest-api/v1/applications/:key` | List application tags | — | — |
| `POST` | `/rest-api/v1/applications/:key` | Add tag to application | — | ✎ |
| `DELETE` | `/rest-api/v1/applications/:key/:tagName` | Remove tag from application | — | — |

### Audit Logs  

| Method | Path | What it does | Query params | Body |
|---|---|---|---|---|
| `GET` | `/rest-api/v1/auditLogs` | List audit logs | filters, search, next, pageSize | — |

### Build Scan  

| Method | Path | What it does | Query params | Body |
|---|---|---|---|---|
| `POST` | `/rest-api/v1/buildScan/builds` | Trigger a build scan | — | ✎ |
| `GET` | `/rest-api/v1/buildScan/builds/:buildId` | Get build scan result V1 | — | — |
| `GET` | `/rest-api/v1/buildScan/builds/:buildId` | Get build scan result V2 | — | — |

### CI/CD  

| Method | Path | What it does | Query params | Body |
|---|---|---|---|---|
| `POST` | `/rest-api/v1/cicd/builds` | Creates a build indication | — | ✎ |
| `POST` | `/rest-api/v1/cicd/deployments` | Creates a deployment indication | — | ✎ |

### Connectors  

| Method | Path | What it does | Query params | Body |
|---|---|---|---|---|
| `GET` | `/rest-api/v1/connectors` | List connectors | next, pageSize | — |
| `GET` | `/rest-api/v1/connectors/:id` | Get connector by ID | — | — |
| `PUT` | `/rest-api/v1/connectors/:id` | Update connector token | — | ✎ |

### Diff Scan  

| Method | Path | What it does | Query params | Body |
|---|---|---|---|---|
| `POST` | `/rest-api/v1/diffScans` | Trigger a diff scan | — | ✎ |
| `PUT` | `/rest-api/v1/diffScans/:diffScanId` | Confirms completion of finding upload process | — | — |
| `GET` | `/rest-api/v1/diffScans/:diffScanRequestId` | Get diff scan result V2 | — | — |

### Engagements  

| Method | Path | What it does | Query params | Body |
|---|---|---|---|---|
| `GET` | `/rest-api/v1/engagements` | List engagements | filters, next, pageSize | — |
| `POST` | `/rest-api/v1/engagements` | Create an engagement | — | ✎ |
| `GET` | `/rest-api/v1/engagements/:key` | Get engagement by key | — | — |
| `PUT` | `/rest-api/v1/engagements/:key` | Update an engagement | — | ✎ |
| `DELETE` | `/rest-api/v1/engagements/:key` | Delete an engagement | — | — |

### Findings  

| Method | Path | What it does | Query params | Body |
|---|---|---|---|---|
| `POST` | `/rest-api/v1/findings/report` | Upload SAST/SCA findings from an external tool | — | ✎ |

### Foreign Entities  

| Method | Path | What it does | Query params | Body |
|---|---|---|---|---|
| `GET` | `/rest-api/v1/findings/report/:provider` | List manually matched foreign entities | pageSize, skip | — |
| `POST` | `/rest-api/v1/foreignEntities/match` | Manually match foreign entities to monitored repositories | — | ✎ |

### Foreign Reports  

| Method | Path | What it does | Query params | Body |
|---|---|---|---|---|
| `POST` | `/rest-api/v1/foreignReports` | Upload security findings from an external tool | — | ✎ |

### General Findings  

| Method | Path | What it does | Query params | Body |
|---|---|---|---|---|
| `POST` | `/rest-api/v1/generalFindings/update` | Add or replace general findings for a single system | — | ✎ |
| `POST` | `/rest-api/v1/generalFindings/delete` | Delete general findings for a single system | — | ✎ |

### Inventory  

| Method | Path | What it does | Query params | Body |
|---|---|---|---|---|
| `GET` | `/rest-api/v1/inventory` | List inventory items | filters, next, pageSize | — |
| `POST` | `/rest-api/v1/inventory/:secretSha` | Upsert secret validity | — | ✎ |
| `DELETE` | `/rest-api/v1/inventory/:secretSha` | Dismiss secret validity override | — | — |
| `GET` | `/rest-api/v1/inventory/:secretSha` | Get secret validity override | — | — |
| `GET` | `/rest-api/v1/inventory/sbom` | Export SBOM | scopeType*, scopeKey*, format, version, excludeVulnerabilities, excludeDevDeps, excludeNotUsedInCode, excludeInternal, excludeTransitive, redactVendorIdentity, sbomVersionVisibility | — |

### Managed Semgrep  

| Method | Path | What it does | Query params | Body |
|---|---|---|---|---|
| `POST` | `/rest-api/v1/semgrepConfiguration/rules-git-snapshot` | Update managed Semgrep rules from a Git repository | url, providerRepositoryKey | — |
| `POST` | `/rest-api/v1/semgrepConfiguration/rules-tar-snapshot` | Upload managed Semgrep rules from a TAR archive | — | ✎ |
| `GET` | `/rest-api/v1/semgrepConfiguration/semgrep-configuration` | Get managed Semgrep configuration | — | — |

### Manual Assessments  

| Method | Path | What it does | Query params | Body |
|---|---|---|---|---|
| `GET` | `/rest-api/v1/risks/manualAssessments/stats/repositories` | List risk statistics by repository | skip, pageSize | — |
| `GET` | `/rest-api/v1/risks/manualAssessments/stats/applications` | List risk statistics by application | skip, pageSize | — |
| `GET` | `/rest-api/v1/risks/manualAssessments/stats/applicationGroups` | List risk statistics by application group | skip, pageSize | — |
| `GET` | `/rest-api/v1/risks/manualAssessments` | List Manual Assessment risks | filters, next, pageSize | — |
| `GET` | `/rest-api/v1/risks/manualAssessments/:key` | Get Manual Assessment risk based on risk ID | — | — |

### Organizational Teams  

| Method | Path | What it does | Query params | Body |
|---|---|---|---|---|
| `GET` | `/rest-api/v1/teams` | List organizational teams | skip, pageSize | — |
| `POST` | `/rest-api/v1/teams` | Create organizational team | — | ✎ |
| `GET` | `/rest-api/v1/teams/:key` | Get organizational team by key | — | — |
| `PUT` | `/rest-api/v1/teams/:key` | Update organizational team | — | ✎ |
| `DELETE` | `/rest-api/v1/teams/:key` | Delete organizational team | — | — |
| `GET` | `/rest-api/v1/teams/:key` | List organizational team tags | — | — |
| `POST` | `/rest-api/v1/teams/:key` | Add tag to organizational team | — | ✎ |
| `DELETE` | `/rest-api/v1/teams/:key/:tagName` | Remove tag from an organizational team | — | — |

### OSS  

| Method | Path | What it does | Query params | Body |
|---|---|---|---|---|
| `GET` | `/rest-api/v1/risks/oss` | List OSS Security risks V1 | filters, skip, pageSize | — |
| `GET` | `/rest-api/v1/risks/oss/:key` | Get risk based on risk ID | — | — |
| `PUT` | `/rest-api/v1/risks/oss/:key` | Change the status of a risk | — | ✎ |
| `PUT` | `/rest-api/v1/risks/oss/:key` | Change risk level between low to critical | — | ✎ |
| `GET` | `/rest-api/v1/risks/oss/stats/repositories` | List risk statistics by repository | skip, pageSize | — |
| `GET` | `/rest-api/v1/risks/oss/stats/applications` | List risk statistics by application | skip, pageSize | — |
| `GET` | `/rest-api/v1/risks/oss/stats/applicationGroups` | List risk statistics by application group | skip, pageSize | — |
| `GET` | `/rest-api/v2/risks/oss` | List OSS Security risks V2 | filters, next, pageSize | — |

### Project Coverage  

| Method | Path | What it does | Query params | Body |
|---|---|---|---|---|
| `GET` | `/rest-api/v1/coverage/projects` | Scanning tool project coverage | filters, skip, pageSize | — |

### Pull Request Diff Scan  

| Method | Path | What it does | Query params | Body |
|---|---|---|---|---|
| `POST` | `/rest-api/v1/pullRequestScans` | Trigger a diff scan | — | ✎ |
| `PUT` | `/rest-api/v1/pullRequestScans/:diffScanId` | Confirms completion of finding upload process | — | — |
| `GET` | `/rest-api/v1/pullRequestScans/:diffScanRequestId` | Get diff scan result V2 | — | — |

### Pull Requests  

| Method | Path | What it does | Query params | Body |
|---|---|---|---|---|
| `GET` | `/rest-api/v1/pullRequests` | List pull requests | filters, lookBackDays, skip, pageSize | — |
| `GET` | `/rest-api/v1/pullRequests/stats/repositories` | List statistics by repository | filters, lookBackDays, skip, pageSize | — |

### Repositories  

| Method | Path | What it does | Query params | Body |
|---|---|---|---|---|
| `GET` | `/rest-api/v1/repositories` | List repositories V1 | filters, skip, pageSize | — |
| `PUT` | `/rest-api/v1/repositories/:key` | Monitor repository | — | — |
| `PUT` | `/rest-api/v1/repositories/:key` | Unmonitor repository | — | — |
| `PUT` | `/rest-api/v1/repositories/:key` | Monitor repository branch | — | ✎ |
| `PUT` | `/rest-api/v1/repositories/:key` | Unmonitor repository branch | — | ✎ |
| `GET` | `/rest-api/v1/repositories/:key` | Get a repository based on repository ID | — | — |
| `GET` | `/rest-api/v2/repositories` | List repositories V2 | filters, next, pageSize | — |

### Repository Coverage  

| Method | Path | What it does | Query params | Body |
|---|---|---|---|---|
| `GET` | `/rest-api/v1/coverage/repositories` | Scanning tool repository coverage | filters, skip, pageSize | — |
| `GET` | `/rest-api/v1/coverage/repositories/providers` | Repository coverage providers | — | — |

### Risk Lifecycle  

| Method | Path | What it does | Query params | Body |
|---|---|---|---|---|
| `GET` | `/rest-api/v1/risk-lifecycle` | List all risks from lifecycle data | filters, next, pageSize | — |
| `GET` | `/rest-api/v1/risk-lifecycle/:key` | Get risk lifecycle data by risk ID | — | — |

### Roles  

| Method | Path | What it does | Query params | Body |
|---|---|---|---|---|
| `GET` | `/rest-api/v1/roles` | List roles | skip, pageSize | — |
| `POST` | `/rest-api/v1/roles` | Create role | — | ✎ |
| `GET` | `/rest-api/v1/roles/:key` | Get role by key | — | — |
| `DELETE` | `/rest-api/v1/roles/:key` | Delete role by key | — | — |
| `PUT` | `/rest-api/v1/roles/:key` | Assign group to role | — | ✎ |
| `PUT` | `/rest-api/v1/roles/:key` | Unassign group from role | — | ✎ |
| `PUT` | `/rest-api/v1/roles/:key` | Update Role permission | — | ✎ |

### SAST  

| Method | Path | What it does | Query params | Body |
|---|---|---|---|---|
| `GET` | `/rest-api/v1/risks/sast` | List SAST Security risks V1 | filters, skip, pageSize | — |
| `GET` | `/rest-api/v1/risks/sast/:key` | Get risk based on risk ID | — | — |
| `PUT` | `/rest-api/v1/risks/sast/:key` | Change the status of a risk | — | ✎ |
| `PUT` | `/rest-api/v1/risks/sast/:key` | Change risk level between low to critical | — | ✎ |
| `GET` | `/rest-api/v1/risks/sast/stats/repositories` | List risk statistics by repository | skip, pageSize | — |
| `GET` | `/rest-api/v1/risks/sast/stats/applications` | List risk statistics by application | skip, pageSize | — |
| `GET` | `/rest-api/v1/risks/sast/stats/applicationGroups` | List risk statistics by application group | skip, pageSize | — |
| `GET` | `/rest-api/v2/risks/sast` | List SAST Security risks V2 | filters, next, pageSize | — |

### SCM Repositories  

| Method | Path | What it does | Query params | Body |
|---|---|---|---|---|
| `GET` | `/rest-api/v1/ScmRepositories` | List SCM repositories | filters, skip, pageSize | — |
| `GET` | `/rest-api/v1/ScmRepositories/searchByTag` | Search SCM repositories by tags | filters*, skip, pageSize | — |
| `PUT` | `/rest-api/v1/ScmRepositories/searchByTag/:scmRepositoryKey` | Monitor SCM repository | — | — |
| `PUT` | `/rest-api/v1/ScmRepositories/searchByTag/:scmRepositoryKey` | Unmonitor SCM repository | — | — |
| `PUT` | `/rest-api/v1/ScmRepositories/searchByTag/:scmRepositoryKey` | Monitor SCM repository branch | — | ✎ |
| `PUT` | `/rest-api/v1/ScmRepositories/searchByTag/:scmRepositoryKey` | Unmonitor SCM repository branch | — | ✎ |
| `POST` | `/rest-api/v1/ScmRepositories/searchByTag/:scmRepositoryKey` | Add tag to SCM repository | — | ✎ |
| `GET` | `/rest-api/v1/ScmRepositories/searchByTag/:scmRepositoryKey` | List SCM repository tags | — | — |
| `DELETE` | `/rest-api/v1/ScmRepositories/searchByTag/:scmRepositoryKey/:tagName` | Remove tag from SCM repository | — | — |

### Secrets  

| Method | Path | What it does | Query params | Body |
|---|---|---|---|---|
| `GET` | `/rest-api/v1/risks/secrets` | List Secrets risks V1 | filters, skip, pageSize | — |
| `GET` | `/rest-api/v1/risks/secrets/:key` | Get risk based on risk ID | — | — |
| `GET` | `/rest-api/v1/risks/secrets/stats/repositories` | List risk statistics by repository | skip, pageSize | — |
| `GET` | `/rest-api/v1/risks/secrets/stats/applications` | List risk statistics by application | skip, pageSize | — |
| `GET` | `/rest-api/v1/risks/secrets/stats/applicationGroups` | List risk statistics by application group | skip, pageSize | — |
| `GET` | `/rest-api/v2/risks/secrets` | List Secrets risks V2 | filters, skip, pageSize | — |
| `GET` | `/rest-api/v2/risks/secrets/:key` | Get risk based on risk ID | — | — |
| `PUT` | `/rest-api/v2/risks/secrets/:key` | Change the status of a risk | — | ✎ |
| `PUT` | `/rest-api/v2/risks/secrets/:key` | Change risk level between low to critical | — | ✎ |
| `GET` | `/rest-api/v3/risks/secrets` | List Secrets risks V3 | filters, next, pageSize | — |

### Upload Findings  

| Method | Path | What it does | Query params | Body |
|---|---|---|---|---|
| `POST` | `/rest-api/v1/uploadFindings` | Upload security findings from an external tool | — | ✎ |

### User Groups  

| Method | Path | What it does | Query params | Body |
|---|---|---|---|---|
| `GET` | `/rest-api/v1/roleGroups` | List groups | skip, pageSize | — |
| `POST` | `/rest-api/v1/roleGroups` | Create user group | — | ✎ |
| `GET` | `/rest-api/v1/roleGroups/:key` | Get group by key | — | — |
| `PUT` | `/rest-api/v1/roleGroups/:key` | Update group | — | ✎ |
| `DELETE` | `/rest-api/v1/roleGroups/:key` | Delete group | — | — |
| `PUT` | `/rest-api/v1/roleGroups/:key` | Assign user to group | — | ✎ |
| `PUT` | `/rest-api/v1/roleGroups/:key/:userId` | Unassign user from group | — | — |

### Users  

| Method | Path | What it does | Query params | Body |
|---|---|---|---|---|
| `GET` | `/rest-api/v1/roleUsers` | List users | skip, pageSize | — |
| `GET` | `/rest-api/v1/roleUsers/:userId` | Get user by key | — | — |


_`*` marks a required query parameter._
