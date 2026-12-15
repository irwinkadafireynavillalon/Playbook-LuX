# Google Cloud / Vertex AI configuration

This repository uses the shared KDF Google Cloud configuration.

## Project inventory
- `exemplary-cave-zw2pc`
- `innate-portal-476114-k9`
- `kdf-studio`

Default region: `us-central1`

## Service-account identities
- `ais-gemini-key-2bf1f9cd46874a4@666903322934.iam.gserviceaccount.com`
- `lux@innate-portal-476114-k9.iam.gserviceaccount.com`
- `vertex-express@innate-portal-476114-k9.iam.gserviceaccount.com`
- `kdf-12@kdf-studio.iam.gserviceaccount.com`

Google account: `superluxmax@gmail.com`
Android application ID supplied: `com.aistudio.hyperao.qzvxrt`

## Runtime configuration
Set these as protected environment variables in the deployment/runtime environment. Do not place API key values or service-account private-key JSON in Git:
- `GOOGLE_CLOUD_PROJECT` (select the project actually used by this application)
- `GOOGLE_CLOUD_LOCATION=us-central1`
- `GOOGLE_API_KEY` (Google API key assigned to this app/API)
- `GEMINI_API_KEY` (only if the app calls the Gemini Developer API)
- `GOOGLE_APPLICATION_CREDENTIALS` (absolute path to the service-account JSON file, if using service-account authentication)

For local Termux use, store secrets in `~/.config/infinity/google-cloud.env` and the service-account JSON at the path referenced by `GOOGLE_APPLICATION_CREDENTIALS`; restrict file permissions to the owner.

## Important
The service-account email addresses above identify principals; they are not private-key credentials. The API key values and private JSON key material must be supplied through a protected secret store. Never commit them to this repository, even if the repository is later made private.
