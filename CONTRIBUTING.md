# Contributing

## Adding or Updating Endpoints

1. Export the updated collection from Postman as **Collection v2.1**
2. Replace `collections/Apiiro-REST-API.postman_collection.json` with the new export
3. Update the endpoint count in `README.md` if it changed
4. If you added new environment variables, add them to `environments/Apiiro_Environment.postman_environment.json` (with empty values) and to the table in `README.md`

## Updating Documentation

- The plain-English API guide lives in `docs/API_GUIDE.md`
- Keep the endpoint reference table in `docs/API_GUIDE.md` in sync with the collection

## What Not to Commit

- Never commit a token or any credential — keep `apiToken` empty in the environment template
- Don't commit `environments/*_local.json` or `environments/*_personal.json` (covered by `.gitignore`)
