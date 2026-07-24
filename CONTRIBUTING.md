# Contributing

## Prod vs. Staging Sets

This repo carries two parallel sets of collection/environment files — prod (customer-facing) and staging (internal testing):

| Set | Collection | Environment |
|-----|------------|--------------|
| Prod | `collections/Apiiro-REST-API.postman_collection.json` | `environments/Apiiro_Environment.postman_environment.json` |
| Staging | `collections/staging/Apiiro-REST-API-Staging.postman_collection.json` | `environments/staging/Apiiro_Staging_Environment.postman_environment.json` |

They must stay in sync request-for-request — the only intended differences are the collection/environment name, id, and default `baseUrl`. **Any time you update one set, mirror the same change in the other** (same endpoints, same new variables, same fixes), or the two will drift apart.

## Adding or Updating Endpoints

1. Export the updated collection from Postman as **Collection v2.1**
2. Replace `collections/Apiiro-REST-API.postman_collection.json` with the new export, then apply the same endpoint changes to `collections/staging/Apiiro-REST-API-Staging.postman_collection.json`
3. Update the endpoint count in `README.md` if it changed
4. If you added new environment variables, add them to both `environments/Apiiro_Environment.postman_environment.json` and `environments/staging/Apiiro_Staging_Environment.postman_environment.json` (with empty values, except `baseUrl` which stays environment-specific) and to the table in `README.md`

## Updating Documentation

- The plain-English API guide lives in `docs/API_GUIDE.md`
- Keep the endpoint reference table in `docs/API_GUIDE.md` in sync with the collection

## What Not to Commit

- Never commit a token or any credential — keep `apiToken` empty in the environment template
- Don't commit `environments/*_local.json` or `environments/*_personal.json` (covered by `.gitignore`)
