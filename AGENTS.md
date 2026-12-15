# AGENTS.md

Guidance for AI coding agents working in this repository.

## Project Overview

**@stagetimerio/google-secrets** is a Node.js package that loads secrets from Google Cloud Secret Manager into environment variables, similar to how `dotenv` works. It's designed as a drop-in replacement for dotenv but using Google Cloud Secret Manager as the source.

The package supports both programmatic usage and command-line preloading via Node's `-r` flag, making it suitable for various deployment scenarios including cloud environments and local development.

## Architecture

### Build System (tsdown)
- **TypeScript source** in `src/` compiled via tsdown to dual output formats
- **CommonJS** `.cjs` files in `dist/`
- **ESM** `.mjs` files in `dist/`
- **Type definitions** `.d.mts` / `.d.cts` in `dist/`
- Configuration in `tsdown.config.ts`

### Core Components

#### Entry Points
- `src/index.ts` - Main programmatic API (`loadSecrets()` function)
- `src/load.ts` - Command-line loader using `-r` flag (spawns child process)
- `src/loader-child.ts` - Child process script that actually loads secrets

#### Key Classes/Modules
- `SecretManager` (`src/SecretManager.ts`) - Main class interfacing with Google Cloud Secret Manager API
- `config.ts` - Configuration management from environment variables and options
- `utils.ts` - File parsing, config discovery, and timeout utilities

### Child Process Architecture
The package uses a unique child process architecture for the `-r` flag usage:
1. `load.ts` spawns `loader-child.ts` using `spawnSync`
2. Child process loads secrets asynchronously and outputs JSON to stdout
3. Parent process parses the JSON output and sets environment variables
4. This approach is necessary because Node's `-r` requires synchronous loading

### Configuration Priority System
1. `GOOGLE_SECRETS_KEYS` environment variable (comma-separated)
2. `GOOGLE_SECRETS_KEYS_FILE` environment variable (path to JSON file)
3. Auto-discovered `google-secrets.config.json` (walks directory tree upward)
4. If none found, loads all available secrets from the Google Cloud project

### Secret Loading Features
- **Parallel loading** - All secrets loaded concurrently for performance
- **Environment preservation** - Won't override existing env vars by default
- **Project ID injection** - Automatically sets `GOOGLE_PROJECT_ID`
- **Timeout support** - Configurable timeout to prevent hanging
- **Debug logging** - Comprehensive logging for troubleshooting

## Essential Commands

### Development
```bash
# Build both CommonJS and ESM distributions
npm run build

# Type-check without emitting
npm run typecheck
```

### Testing & Quality
```bash
# Run unit tests
npm test

# IMPORTANT: Always run these after making changes
npm test && npm run typecheck
```

### Integration Testing (requires Google Cloud credentials)

Use a service account key to test against real Google Cloud Secret Manager:

```bash
export GOOGLE_APPLICATION_CREDENTIALS=/path/to/service-account-key.json

# Test programmatic API (CJS and ESM)
node -e "const { loadSecrets } = require('./dist/index.cjs'); loadSecrets().then(s => console.log('CJS OK:', Object.keys(s).length, 'secrets'))"
node --input-type=module -e "import { loadSecrets } from './dist/index.mjs'; const s = await loadSecrets(); console.log('ESM OK:', Object.keys(s).length, 'secrets')"

# Test -r / --import loader (child process architecture)
node -r ./dist/load.cjs -e 'console.log("CJS -r OK:", Boolean(process.env.GOOGLE_PROJECT_ID))'
node --import ./dist/load.mjs -e 'console.log("ESM --import OK:", Boolean(process.env.GOOGLE_PROJECT_ID))'

# Test with a google-secrets.config.json file (auto-discovery)
echo '["SECRET_NAME_1", "SECRET_NAME_2"]' > google-secrets.config.json
node -r ./dist/load.cjs -e 'console.log("Config file OK:", Boolean(process.env.SECRET_NAME_1))'
rm google-secrets.config.json
```

## Key Environment Variables

Configuration via environment variables (all optional):

| Variable | Description | Default |
|----------|-------------|---------|
| `GOOGLE_SECRETS_KEYS` | Comma-separated secret names | None |
| `GOOGLE_SECRETS_KEYS_FILE` | Path to JSON file with secret names | None |
| `GOOGLE_SECRETS_DEBUG` | Enable debug logging | `false` |
| `GOOGLE_SECRETS_TIMEOUT` | Timeout in milliseconds | `5000` |
| `GOOGLE_SECRETS_OVERRIDE_EXISTING` | Override existing env vars | `false` |
| `GOOGLE_SECRETS_PREFIX` | Prefix added to every env var name | None |
| `GOOGLE_SECRETS_AUTO_DISCOVER` | Search for config files | `true` |

## Usage Patterns

### Programmatic Usage
```javascript
import { loadSecrets } from '@stagetimerio/google-secrets'
await loadSecrets()
```

### Command-line Usage
```bash
# Auto-load all secrets
node -r @stagetimerio/google-secrets/load app.js

# With specific secrets
GOOGLE_SECRETS_KEYS=API_KEY,DB_PASSWORD node -r @stagetimerio/google-secrets/load app.js

# Combined with dotenv
node -r dotenv/config -r @stagetimerio/google-secrets/load app.js
```

### Configuration Files
```json
// google-secrets.config.json
["API_KEY", "DATABASE_PASSWORD"]

// Alternative format
{
  "secrets": ["API_KEY", "DATABASE_PASSWORD"] 
}
```

## Implementation Notes

### Google Cloud Integration
- Uses `@google-cloud/secret-manager` SDK
- Requires Google Cloud authentication (service account or default credentials)
- Automatically detects Google Cloud project ID
- Supports accessing latest version of secrets only

### Error Handling
- Graceful handling of missing secrets (logs error but continues)
- Timeout protection to prevent hanging in cloud environments
- Comprehensive error messages for troubleshooting

### Performance Considerations
- Parallel secret loading for better performance
- Child process isolation prevents blocking main application startup
- Configurable timeouts to handle slow network conditions

## Code Conventions

### TypeScript Style
- Strict TypeScript configuration with full type safety
- Interface-driven design with clear type definitions
- Async/await pattern throughout (no callbacks or promises chains)
- Comprehensive JSDoc comments on public APIs

### Module System
- ESM-first design with CommonJS compatibility
- tsdown produces `.mjs`/`.cjs` dual output with `.d.mts`/`.d.cts` type definitions
- Uses `import.meta.url` for path resolution (tsdown shims it in CJS output)

### Error Handling Pattern
- Try/catch blocks with specific error messages
- Logging before re-throwing errors
- Type-safe error handling (`error instanceof Error`)

## Dependencies

### Production
- `@google-cloud/secret-manager` - Google Cloud SDK

### Development
- `tsdown` - Build tool for dual CJS/ESM output
- `typescript` - TypeScript compiler (type-checking only, tsdown handles compilation)
- `vitest` - Test runner

## Releasing

Published to the public npm registry (`registry.npmjs.org`) **manually**. The `publish-github-registry.yml` workflow is a manual-only (`workflow_dispatch`) legacy publish to GitHub Packages; it is not part of the normal release.

```bash
npm version patch   # or minor / major
npm publish         # prepublishOnly runs typecheck, tests and build
git push --follow-tags
```

`publishConfig` in `package.json` pins the registry and public access, so a local `.npmrc` scope mapping can't redirect the publish.

## Public Repository

This repo and package are public. Never commit credentials, service account keys, project IDs or internal paths. Use placeholders such as `/path/to/service-account-key.json` in docs and examples.
