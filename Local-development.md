# Local development

Install Node.js 22.16 or newer, then run from the repository root:

```sh
npm run setup
npm run dev
```

Setup installs the pinned dependencies and creates/migrates `.nimbus/studio.sqlite`. Start serves Studio at `http://127.0.0.1:5173` and the local API at `http://127.0.0.1:4317`, in one process. No external database installation, cloud account or `.env` is required. Installation needs the package registry; normal startup uses installed dependencies.

For alternate ports, use `node tools/local/start.mjs --port 5180 --api-port 4318`. On Windows, npm argument forwarding should use `npm.cmd run dev -- --port 5180 --api-port 4318`. Stop the launcher with Ctrl+C.

## Data ownership

**The current editor still autosaves to browser IndexedDB.** M0 adds the real SQLite repository and API; M3 will migrate and wire the editor. A SQLite file does not mean an existing browser project has been copied into it. Export browser project JSON before clearing browser data.

Stop Nimbus before copying the entire `.nimbus` directory for backup. SQLite's live `-wal` and `-shm` sidecars matter; copying only a live main file is unsafe. Never delete the database as a repair shortcut. Unsupported newer schemas are rejected, not silently downgraded.

The service binds only to loopback and rejects hostile Host/Origin requests. It is not an authenticated multi-tenant server and must not be exposed publicly. Vite denies database/private files even through static paths.

## Checks

```sh
npm run test:local
npm run test:install
npm exec --yes --package=pnpm@12.3.4 --call "pnpm check"
```

The installation check uses a separate source snapshot, real dependencies, real SQLite and an actual launcher. It tests same-origin save, natural shutdown and reopen under CI-mode lifecycle behavior. Node 22.16 prints experimental SQLite/type-stripping notices; these are terminal notices, not browser warnings.
