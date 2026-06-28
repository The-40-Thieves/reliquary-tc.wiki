# Security and ACL

obsidian-tc is **safe by default**. Five mechanisms guard every tool call — auth, ACL, the read-only kill switch, HITL confirmation, and idempotency + rate limiting — evaluated in the Auth, ACL, and Policy layers of the dispatch pipeline (see **[[Architecture]]**). Full design: [`docs/G2.4-security.md`](https://github.com/The-40-Thieves/obsidian-tc/blob/main/docs/G2.4-security.md).

## Authentication

Two modes in v1.0: `none` and `jwt` (HS256, scopes in claims). OAuth/DCR is not in v1.0. A bad signature, expired token, or missing claim returns `acl_denied` — the server does **not** distinguish a bad token from no access, to avoid information leak.

**Fail-closed interlock:** the config is refused at load when `transports.http.enabled && auth.mode === "none"` and the bind host is non-loopback. An unauthenticated server can never serve a routable host.

## Scopes and ACL

Scopes are op-on-path: `read:vault`, `write:vault/02-projects/**`, `delete:vault/...`, `execute:<plugin>`, `admin`. The **ACL layer** parses each tool's declarative annotation (e.g. `acl: write on path`), resolves the resource against the vault's `readPaths` / `writePaths` / `deletePaths` globs, and matches it against the caller's scopes. `rules` are last-match-wins. The `inspect_acl` admin tool tests any `(vault, path, op, scopes)` tuple.

The scope check fires in the **ACL layer only** — never scattered across the 103 tool impls — so adding a scope class is a single parser change.

## Kill switch

Global `acl.readOnly: true` short-circuits every write/delete to a `read_only_mode` error before dispatch. The fastest way to make a server safe.

## Human-in-the-loop (HITL)

Destructive or large operations require confirmation. A tripped tool returns an `elicit_required` error carrying an `elicit_token`; the client re-invokes the **same tool** with that token to proceed. Tokens are **single-use, 5-minute TTL, bound to `(tool_name, args_hash)`** — a token cannot authorize a different tool or different args, and replay returns `token_already_consumed`.

This is a custom token pattern, **not** MCP's native `elicitation` capability, so it works with any MCP client.

### Default thresholds (per-vault tunable)

| Condition | Default |
|---|---|
| `delete_attachment` with references | required if `reference_count > 0` |
| Bulk create / set-property | required if `count > 50` |
| Canvas node removal | required if removing `> 10` nodes |
| `move_attachment` references | required if `reference_count > 10` |
| `ocr_bulk` file count | required if `> 20` |
| Cross-folder copy / move | required when crossing a top-level folder boundary |
| Task `done → todo` flip | required if it was done `> 7` days ago |
| `write_note` overwrite | required when overwriting a non-empty existing file |
| `reset_vault_cache` | always required |

Humans can raise thresholds for lower friction; agent sandboxes can lower them for tighter safety.

## Idempotency

Write tools accept an `idempotency_key`. A replay within the TTL (`idempotencyTtlSeconds`, default 24h) returns the cached result and skips re-execution — safe retries for flaky networks and agent loops.

## Rate limiting

Each tool has a class — `read`, `write`, or `bulk` — enforced by a per-vault token bucket plus a max-concurrent-writes-per-vault cap. A trip returns `rate_limit` with `retry_after_ms`.

## Error taxonomy (selected)

| Error | Meaning | Retryable |
|---|---|---|
| `acl_denied` | Path outside allowed scope, or bad/expired token | no |
| `read_only_mode` | Kill switch active | no |
| `elicit_required` | HITL confirmation needed (see `details.elicit_token`) | yes, after elicit |
| `concurrent_modification` | File changed between read and write | yes, with re-read |
| `rate_limit` | Throttle hit | yes, after `retry_after_ms` |
| `plugin_missing` / `plugin_unreachable` | Bridge dependency absent / endpoint failed | no / yes |
| `bulk_partial` | Per-item failures (see `details.results[]`) | partial |

## Reporting security issues

Do **not** file security issues as public GitHub Issues. Follow [`SECURITY.md`](https://github.com/The-40-Thieves/obsidian-tc/blob/main/SECURITY.md).
