# Configuration

obsidian-tc is configured by a single **JSON** file, loaded from an explicit path via the `OBSIDIAN_TC_CONFIG` environment variable or the CLI config-path argument. There is no XDG / `%APPDATA%` auto-discovery in v1.0. Secrets stay off disk via environment variables.

The schema is `ServerConfigSchema`, exported from `@the-40-thieves/obsidian-tc-shared` (`packages/shared/src/config.schema.ts`).

## Minimal config

```json
{
  "vaults": [
    { "id": "primary", "path": "/Users/me/vault", "restApiKey": "<local-rest-api-key>" }
  ]
}
```

One vault, default `none` auth (loopback only), Ollama embeddings. That is enough to serve.

## Top-level fields

| Field | Type / default | Purpose |
|---|---|---|
| `cacheDir` | string, `.obsidian-tc` | Where per-vault SQLite caches, traces, and spools live |
| `vaults` | array, min 1 | Vault registry (see below) |
| `auth` | object | `none` or `jwt` (no OAuth in v1.0) |
| `acl` | object | **Global** access-control block (not per-vault) |
| `embeddings` | object | Provider, model, dimensions |
| `transports` | object | `stdio` (default on) and `http` |
| `governor` | `{ maxResponseBytes: 1_000_000 }` | Response size ceiling |
| `throttle` | object | Per-class rate tiers + max concurrent writes/vault |
| `observability` | object | `otel` / `prometheus` / `morgiana` / `retention` |
| `plur` | object (optional) | Global plur read-proxy endpoint |
| `idempotencyTtlSeconds` | int, `86400` | Idempotency key lifetime |
| `elicitTtlSeconds` | int, `300` | HITL elicit-token lifetime |

## Vault entry (`vaults[]`)

```json
{
  "id": "primary",
  "name": "My Vault",
  "path": "/Users/me/vault",
  "restApiUrl": "http://127.0.0.1:27124",
  "restApiKey": "<key from Local REST API plugin>",
  "bridges": { "timeoutMs": 5000 },
  "plugins": { "forceEnabled": ["dataview"], "probeSkip": false }
}
```

## Auth

```json
"auth": {
  "mode": "jwt",
  "jwtSecret": "<>= 32 chars, prefer OBSIDIAN_TC_JWT_SECRET env>",
  "tokenTtlSeconds": 86400
}
```

`mode` is `none | jwt`. A **fail-closed interlock** refuses to start when `transports.http.enabled && auth.mode === "none"` and the host is non-loopback — the server never serves an unauthenticated routable host. Full model in **[[Security and ACL]]**.

## ACL (global)

```json
"acl": {
  "readOnly": false,
  "defaultScopes": ["read:vault"],
  "rules": [{ "glob": "02-projects/**", "scopes": ["read:vault", "write:vault"] }],
  "writePaths": ["02-projects/**", "01-daily/**"],
  "deletePaths": []
}
```

`readOnly: true` is the **kill switch** — it short-circuits every write/delete to a `read_only_mode` error. `rules` are last-match-wins. Omitting `readPaths` / `writePaths` / `deletePaths` leaves that op kind unrestricted.

## Embeddings

```json
"embeddings": {
  "provider": "ollama",
  "model": "nomic-embed-text",
  "dimensions": 768,
  "baseUrl": "http://127.0.0.1:11434"
}
```

Providers: `ollama | openai | voyage | cohere`. Each vault can use a different provider; a local-Ollama vault and a cloud-Voyage vault coexist cleanly.

## Transports

```json
"transports": {
  "stdio": true,
  "http": { "enabled": true, "host": "127.0.0.1", "port": 8765 }
}
```

## Environment variables

| Variable | Purpose |
|---|---|
| `OBSIDIAN_TC_CONFIG` | Path to the JSON config |
| `OBSIDIAN_TC_DEFAULT_VAULT` | Default vault id when several are configured |
| `OBSIDIAN_TC_JWT_SECRET` | JWT signing secret (keeps it off disk) |
| `OBSIDIAN_TC_PLUR_ENDPOINT` / `OBSIDIAN_TC_PLUR_TOKEN` | plur read-proxy endpoint + token |
| `OBSIDIAN_TC_FORCE_JS_FALLBACK=1` | Force the pure-JS native fallback |

## Multi-vault

Adding or removing a vault requires a server restart (config edit + restart). `reload_vault` re-reads an existing vault's config and applies non-destructive changes live; destructive changes (`path`, embeddings provider/model, `cacheDir`) emit a `vault_config_dirty` event and need an explicit `reset_vault_cache`. Per-vault isolation (separate SQLite DB, traces, embeddings, ACL) is detailed in **[[Architecture]]**.
