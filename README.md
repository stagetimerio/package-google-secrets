# @stagetimerio/google-secrets

[![npm](https://img.shields.io/npm/v/@stagetimerio/google-secrets)](https://www.npmjs.com/package/@stagetimerio/google-secrets)

Load secrets from [Google Cloud Secret Manager](https://cloud.google.com/security/secret-manager) into `process.env`, the same way [`dotenv`](https://github.com/motdotla/dotenv) loads a `.env` file.

Instead of keeping API keys and passwords in `.env` files on every machine, you store them once in Secret Manager. Your app reads them at startup and uses them as normal environment variables. Your app code does not change.

```bash
node -r @stagetimerio/google-secrets/load app.js
```

```js
// app.js
console.log(process.env.DATABASE_PASSWORD) // value from Secret Manager
```

## Features

- **Drop-in for dotenv**: preload with `-r` / `--import`, or call `loadSecrets()` from code.
- **Works with dotenv**: existing env vars are kept by default, so local `.env` values win.
- **Load all or some**: load every secret in the project, or only the ones you list.
- **Parallel and bounded**: secrets are fetched concurrently, with a timeout so startup can't hang.
- **Sets `GOOGLE_PROJECT_ID`**: the detected Google Cloud project ID is always exported.
- **ESM and CommonJS**, with TypeScript types.

## Requirements

- Node.js 24 or newer
- A Google Cloud project with the Secret Manager API enabled
- Google Cloud credentials (see [Authentication](#authentication))

## Installation

```bash
npm install @stagetimerio/google-secrets
```

## Quick start

1. Create a secret in your project:

   ```bash
   echo -n "s3cr3t" | gcloud secrets create DATABASE_PASSWORD --data-file=-
   ```

2. Authenticate locally:

   ```bash
   gcloud auth application-default login
   ```

3. Run your app with the loader:

   ```bash
   node -r @stagetimerio/google-secrets/load app.js
   ```

`process.env.DATABASE_PASSWORD` is now `"s3cr3t"`. The secret name becomes the environment variable name, and the latest version of each secret is used.

## Usage

### Preload from the command line

This is the easiest option. Secrets are loaded before any of your code runs.

```bash
# CommonJS
node -r @stagetimerio/google-secrets/load app.js

# ES modules
node --import @stagetimerio/google-secrets/load app.js

# Together with dotenv: .env loads first, and its values win
node -r dotenv/config -r @stagetimerio/google-secrets/load app.js
```

Use it in `package.json` scripts the same way:

```json
{
  "scripts": {
    "start": "node -r @stagetimerio/google-secrets/load server.js",
    "dev": "nodemon -r dotenv/config -r @stagetimerio/google-secrets/load server.js"
  }
}
```

The preloader is configured with [environment variables](#configuration-reference):

```bash
# Load only specific secrets
GOOGLE_SECRETS_KEYS=API_KEY,DATABASE_PASSWORD node -r @stagetimerio/google-secrets/load app.js

# Prefix every variable: API_KEY becomes VITE_API_KEY
GOOGLE_SECRETS_PREFIX=VITE_ node -r @stagetimerio/google-secrets/load app.js

# Show what is being loaded
GOOGLE_SECRETS_DEBUG=true node -r @stagetimerio/google-secrets/load app.js
```

> Node's `-r` flag can't wait for async work, so the preloader fetches secrets in a short-lived child process and blocks until it is done. If loading fails, an error is logged and your app still starts.

### Load from code

```js
import { loadSecrets } from '@stagetimerio/google-secrets'
// or: const { loadSecrets } = require('@stagetimerio/google-secrets')

await loadSecrets()

// Or with options
const secrets = await loadSecrets({
  secretKeys: ['API_KEY', 'DATABASE_URL'],
  prefix: 'VITE_',
})

console.log(process.env.VITE_API_KEY)
console.log(secrets.GOOGLE_PROJECT_ID)
```

`loadSecrets()` sets the values on `process.env` and also returns them as an object. Unlike the preloader, it throws if loading fails.

## Choosing which secrets to load

The first match wins:

1. `secretKeys` option, or the `GOOGLE_SECRETS_KEYS` env var (comma-separated)
2. `secretKeysFile` option, or the `GOOGLE_SECRETS_KEYS_FILE` env var (path to a JSON file)
3. A `google-secrets.config.json` file in the current directory or any parent directory
4. Otherwise, **every secret in the project** is loaded

Loading every secret is convenient for small projects. For anything shared, list your secrets explicitly so your app only gets what it needs.

### Config file

Put a `google-secrets.config.json` next to your `package.json`:

```json
["API_KEY", "DATABASE_PASSWORD", "JWT_SECRET"]
```

Or use the object form to set more options:

```json
{
  "secrets": ["API_KEY", "DATABASE_PASSWORD", "JWT_SECRET"],
  "prefix": "VITE_",
  "overrideExisting": true
}
```

The file only lists secret **names**. It holds no secret values, so it is safe to commit.

## Configuration reference

| Option (code)        | Env var                            | Config file        | Default | Description |
| -------------------- | ---------------------------------- | ------------------ | ------- | ----------- |
| `secretKeys`         | `GOOGLE_SECRETS_KEYS`              | `secrets`          | all     | Secret names to load |
| `secretKeysFile`     | `GOOGLE_SECRETS_KEYS_FILE`         | –                  | –       | Path to a JSON file with secret names |
| `prefix`             | `GOOGLE_SECRETS_PREFIX`            | `prefix`           | –       | Prefix added to every variable name |
| `overrideExisting`   | `GOOGLE_SECRETS_OVERRIDE_EXISTING` | `overrideExisting` | `false` | Replace env vars that are already set |
| `timeout`            | `GOOGLE_SECRETS_TIMEOUT`           | –                  | `5000`  | Max time to load secrets, in ms |
| `autoDiscoverConfig` | `GOOGLE_SECRETS_AUTO_DISCOVER`     | –                  | `true`  | Look for `google-secrets.config.json` |
| `debug`              | `GOOGLE_SECRETS_DEBUG`             | –                  | `false` | Log what is happening |

Precedence: code options > env vars > config file > defaults.

## Authentication

Credentials are found by Google's standard [Application Default Credentials](https://cloud.google.com/docs/authentication/application-default-credentials). The project ID comes from those credentials.

- **Local development**: run `gcloud auth application-default login`, or set `GOOGLE_APPLICATION_CREDENTIALS` to the path of a service account key file.
- **Google Cloud** (Cloud Run, Cloud Functions, GKE, Compute Engine): it works automatically with the attached service account.
- **Elsewhere** (other clouds, CI): set `GOOGLE_APPLICATION_CREDENTIALS`, or use [workload identity federation](https://cloud.google.com/iam/docs/workload-identity-federation).

### Permissions

The identity needs:

- `roles/secretmanager.secretAccessor`, to read secret values
- `secretmanager.secrets.list` (for example `roles/secretmanager.viewer`), only if you load all secrets without listing them

## FAQ

**Does it replace dotenv?**
It can, but it works best alongside it. Keep local overrides in `.env` and shared secrets in Secret Manager. Load dotenv first and its values are kept.

**Which secret version is used?**
Always `latest`.

**What happens if a secret is missing?**
The error is logged and the other secrets still load.

**Does it work in the browser?**
No. It is for Node.js only.

## License

[ISC](./LICENSE)
