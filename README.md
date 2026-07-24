# Apiiro REST API — Postman Collection

A Postman collection covering the **Apiiro REST API** with Bearer token authentication pre-configured.

Built for Solutions Architects, security engineers, and anyone integrating with the Apiiro platform.

---

## Repository Structure

```
apiiro-api-postman-collection/
├── README.md
├── CONTRIBUTING.md
├── LICENSE
├── .gitignore
├── collections/                              # Postman Collection v2.1 files
│   ├── Apiiro-REST-API.postman_collection.json          # Prod (app.apiiro.com) — for customer handoff
│   └── staging/
│       └── Apiiro-REST-API-Staging.postman_collection.json  # Staging (app-staging.apiiro.com) — internal use
├── environments/                             # Postman Environment templates
│   ├── Apiiro_Environment.postman_environment.json          # Prod
│   └── staging/
│       └── Apiiro_Staging_Environment.postman_environment.json  # Staging
└── docs/                                     # Additional documentation
    └── API_GUIDE.md
```

---

## Prod vs. Staging

There are two parallel sets of collection/environment files:

| Set | Base URL | Intended audience |
|-----|----------|--------------------|
| **Prod** (`collections/Apiiro-REST-API.postman_collection.json`) | `https://app.apiiro.com` | Customer handoff — this is the set to share externally. |
| **Staging** (`collections/staging/Apiiro-REST-API-Staging.postman_collection.json`) | `https://app-staging.apiiro.com` | Internal — colleagues testing against the staging environment. |

Both sets have identical requests/folders; only the collection name, id, and default `baseUrl` differ. Import whichever pair (collection + matching environment) fits what you're doing — don't mix a prod collection with the staging environment or vice versa.

---

## Quick Start

### 1. Generate an Apiiro Access Token

1. Log in to the Apiiro UI
2. Go to **Settings > Access permissions > Access tokens**
3. Click **Create token**, choose **Access token**, give it a name, and set an expiry (30 days or 1 year)
4. Choose permissions:
   - **Global Read/Write** for full API access
   - **Global Read only** to restrict to `GET` calls
   - **Specific** for granular per-category permissions (Risks, Inventory, User management, Build scan, Integrations)
5. Copy the token immediately — it is only shown once

### 2. Import into Postman

1. Open **Postman**
2. Click **Import** (top-left)
3. Import the file from `collections/`
4. Import the file from `environments/`

### 3. Configure the Environment

1. In Postman, select **Apiiro API Environment** from the environment dropdown (top-right)
2. Click the **eye icon** to edit variables
3. Set the required values:

| Variable | Value | Notes |
|----------|-------|-------|
| `baseUrl` | `https://app.apiiro.com` | Or your on-prem URL |
| `apiToken` | Your Apiiro access token | Set type to **secret** |

4. Click **Save**

### 4. Send Your First Request

1. Open the **All** folder > **List risks V2**
2. Ensure the environment is selected
3. Click **Send**

Authentication is pre-configured at the collection level — no per-request setup needed.

---

## Collections Overview

| Category | Endpoints | Description |
|----------|:---------:|-------------|
| **All** | 8 | Generic risk list/get/update across all categories (V1 + V2). Start here. |
| **OSS** | 8 | Open-source/SCA risks — list, get, update status, update level, stats |
| **SAST** | 8 | Static analysis risks — list, get, update status, update level, stats |
| **Secrets** | 10 | Secrets risks — V1/V2/V3 list, get, update; stats by repo/app/group |
| **Manual Assessments** | 5 | Manual assessment risks and stats |
| **Inventory** | 5 | Inventory items, secret validity overrides, SBOM export (CycloneDX/SPDX) |
| **Repositories** | 7 | List (V1/V2), get, monitor/unmonitor repos and branches |
| **SCM Repositories** | 9 | List, search by tag, monitor/unmonitor, tag management |
| **Applications** | 8 | CRUD for application profiles, tag management |
| **Application Groups** | 5 | CRUD for application groups |
| **Application Profiles** | 2 | List and get application profiles |
| **Organizational Teams** | 8 | CRUD for teams, tag management |
| **Roles** | 7 | CRUD for roles, assign/unassign groups, update permissions |
| **User Groups** | 7 | CRUD for user groups, assign/unassign users |
| **Users** | 2 | List and get users |
| **Connectors** | 3 | List, get, and update connector tokens |
| **Build Scan** | 3 | Trigger a build scan, get results (V1/V2) |
| **Diff Scan** | 3 | Trigger a diff scan, confirm upload, get results |
| **Pull Request Diff Scan** | 3 | PR-scoped diff scans |
| **Pull Requests** | 2 | List pull requests and stats by repository |
| **CI/CD** | 2 | Report build and deployment indications |
| **Findings** | 1 | Upload SAST/SCA findings from an external tool |
| **Foreign Reports** | 1 | Upload security findings from an external tool |
| **Foreign Entities** | 2 | List and manually match foreign entities |
| **Upload Findings** | 1 | Upload findings from an external tool |
| **General Findings** | 2 | Add/replace or delete general findings per system |
| **Managed Semgrep** | 3 | Update/upload Semgrep rules, get configuration |
| **Engagements** | 5 | CRUD for engagements |
| **Risk Lifecycle** | 2 | List and get risk lifecycle data |
| **Project Coverage** | 1 | Scanning tool coverage per project |
| **Repository Coverage** | 2 | Scanning tool coverage per repository, list providers |
| **Audit Logs** | 1 | List audit logs |
| **ApiiroQL Query** | 1 | Execute flexible ApiiroQL queries |

**Total: 137 endpoints** across all Apiiro REST APIs.

---

## Authentication

All requests use **Bearer token** authentication configured at the collection level. Every request in the collection inherits it automatically.

**Authorization header format:**
```
Authorization: Bearer <your-token>
```

No per-request auth setup is needed. See [`docs/API_GUIDE.md`](docs/API_GUIDE.md) for full details on token creation and permissions.

---

## Base URL

| Deployment | Base URL |
|-----------|----------|
| **SaaS** | `https://app.apiiro.com` |
| **On-prem** | `https://<your-domain-or-ip>:<port>` |

Set `baseUrl` in the Postman environment — all requests reference it via `{{baseUrl}}`.

---

## Environment Variables Reference

| Variable | Required | Description |
|----------|:--------:|-------------|
| `baseUrl` | Yes | API base URL (SaaS or on-prem) |
| `apiToken` | Yes | Apiiro access token |
| `repositoryKey` | No | Repository key for repo-scoped requests |
| `applicationKey` | No | Application key for app-scoped requests |
| `applicationGroupKey` | No | Application group key |
| `teamKey` | No | Organizational team key |
| `riskKey` | No | Risk key/ID for risk-level operations |
| `buildId` | No | Build ID for build scan results |
| `diffScanId` | No | Diff scan ID for scan result polling |
| `connectorId` | No | Connector ID for connector operations |
| `engagementKey` | No | Engagement key |
| `roleKey` | No | Role key |
| `groupKey` | No | User group key |
| `userId` | No | User ID |
| `secretSha` | No | Secret SHA for secret validity operations |

---

## Tips for SAs

> Everything below (demo flow, filters, pagination, variable-capture script, troubleshooting) applies the same way whether you're on the prod set or the [staging set](#prod-vs-staging) — just make sure the matching environment is selected.

### Demo Workflow

A typical Apiiro demo flow:

1. **List risks V2** (`All`) — Show the full risk portfolio; filter by `RiskLevel=Critical`
2. **List repositories V2** (`Repositories`) — Show the monitored repo inventory
3. **List OSS risks V2** (`OSS`) — Drill into SCA/open-source vulnerabilities
4. **List SAST risks V2** (`SAST`) — Show static analysis findings
5. **List Secrets risks V3** (`Secrets`) — Highlight secrets in code
6. **Export SBOM** (`Inventory`) — Export a CycloneDX or SPDX bill of materials
7. **Execute ApiiroQL** (`ApiiroQL Query`) — Show flexible programmatic querying
8. **Trigger build scan** (`Build Scan`) — Demonstrate pipeline integration

### Filtering Risks

Risk list endpoints support a bracket filter syntax. Common filters:

```
filters[RiskLevel]=Critical
filters[RiskLevel]=High
filters[RiskStatus]=Open
filters[RiskCategory]=Secrets
filters[RiskInsight]=InternetExposed
filters[RiskInsight]=KnownExploit
filters[DiscoveredOn][0]=2024-01-01&filters[DiscoveredOn][1]=2024-12-31
```

Repeated values for the same filter OR together; different filter names AND together.

### Pagination

- **V1 endpoints:** use `skip` + `pageSize` (offset style)
- **V2/V3 endpoints:** use `next` cursor from the response (cursor style); leave `next` empty on the first call

Use V2/V3 endpoints for new integrations — V1 is deprecated for risks.

### Setting Variables from Responses

After running a list request, auto-capture a key for follow-on requests via the Tests tab:

```javascript
const response = pm.response.json();
if (response.items && response.items.length) {
    pm.environment.set('repositoryKey', response.items[0].key);
}
```

---

## Troubleshooting

### "401 Unauthorized"

- Verify `apiToken` is set in the active environment
- Confirm the token hasn't expired (tokens last 30 days or 1 year depending on creation settings)
- Check that you selected **Apiiro API Environment** in the top-right dropdown

### "403 Forbidden"

- Your token may have insufficient permissions for the endpoint
- Read-only tokens cannot call `POST`, `PUT`, or `DELETE` endpoints
- Specific-permission tokens may not cover the category you're calling

### "404 Not Found"

- Verify the path parameter (key/ID) is correct — use the corresponding list endpoint to find the right key
- Some sub-resource paths differ from the OpenAPI spec; see [`docs/API_GUIDE.md`](docs/API_GUIDE.md) for known quirks

---

## Apiiro API Documentation

| Resource | Link |
|----------|------|
| REST API Reference | https://docs.apiiro.com/api |
| OpenAPI Spec | https://docs.apiiro.com/openapi.yaml |
| Filtering Reference | https://docs.apiiro.com/apiiro-api/filtering |
| Webhook Workflows | https://docs.apiiro.com/apiiro-api/webhook-workflows |

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on adding endpoints or updating the collection.

---

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

This collection is community-maintained and not officially supported by Apiiro. Refer to the [official Apiiro documentation](https://docs.apiiro.com) for authoritative API specifications.
