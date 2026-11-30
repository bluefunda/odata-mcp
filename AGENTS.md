# AGENTS.md

Guidance for AI coding agents (and humans) working in this repository.

## What this is

`odata-mcp` is a Go [Model Context Protocol](https://modelcontextprotocol.io) server
that exposes any OData v2/v4 service to an MCP client (Claude Desktop, Claude Code,
Cursor, Windsurf, etc.) as a set of natural-language tools. At startup it parses EDMX
`$metadata` XML to discover EntitySets; at query time it matches a natural-language
question to an EntitySet (heuristics, then an optional Anthropic LLM fallback) and
fetches live data over HTTP.

Single Go module, single binary, **`package main`** for every `.go` file at the repo
root. The only sub-package is `internal/logger` (structured logging via zap). See
`doc.go` for the package-level godoc summary and `README.md` for user-facing docs.

## Build / test / lint commands

Always prefer the `Makefile` targets over ad hoc `go` invocations — they set
version ldflags and standard flags consistently.

```bash
make build   # go build -ldflags ... -o bin/odata-mcp .
make test    # go test ./... -v -race -count=1
make fmt     # gofmt -w . && goimports -w .
make lint    # golangci-lint run ./...
make tidy    # go mod tidy
make docker  # docker build -t odata-mcp:<version> .
```

Run a single test: `go test ./... -run TestName -v -race`.

Before considering a change done, run `make fmt lint test`. CI (`.github/workflows/ci.yml`)
reuses a shared `bluefunda/release-foundry` Go CI workflow — `go build`, `go vet`,
`golangci-lint`, and `go test ./... -race` all need to pass. `golangci-lint` config is in
`.golangci.yml` — note `errcheck` is intentionally relaxed for `defer x.Close()` calls.

Go version: 1.25 (see `go.mod`). Module path: `github.com/bluefunda/odata-mcp`.

### Manual smoke test

```bash
LOG_FORMAT=console ODATA_METADATA_PATH=/path/to/metadata.xml ./bin/odata-mcp
```

Or drive it like a real MCP client with the [MCP Inspector](https://github.com/modelcontextprotocol/inspector) CLI
(see `CONTRIBUTING.md` for exact invocation — flag ordering matters: the command to run
must come immediately after `--cli`).

## Repository structure

```
main.go              entry point: flags, logger init, Config, Initialize(), transport routing
config.go            Config struct + LoadConfig() (env vars, Vault overrides, API-key decoding)
doc.go               package-level godoc (user-facing summary, mirrors README)
handlers.go          Handlers struct: server state, store selection, service/entity indices
tools.go             query-odata-service tool + heuristic entity matching (matchEntity)
tools_discovery.go   list-metadata-files, list-available-services, query-service tools
entity_selection.go  SAP-aware entity key matching + selectEntity() (shared selection pipeline)
user_connection.go   per-user connections: cai-bff lookup, SSRF-safe HTTP client, gateway
                     catalog discovery, remoteStore (live $metadata), userCache, sessionServers
chart.go             generate-chart tool (Anthropic-driven chart spec suggestion)
resources.go         MCP resources: metadata.xml, metadata-info.json
metadata.go          EDMX XML parser (manual token-stream walk, namespace-local-name matching)
odataclient.go       HTTP OData client: auth headers, $filter builder, v2/v4 response normaliser
llm.go               Anthropic Messages API client for entity-selection fallback
store.go             MetadataStore interface (ListXMLFiles / GetXMLContent)
store_local.go       local filesystem store (single file or recursive directory of *.xml)
store_s3.go          S3-compatible object store (MinIO Go SDK) — AWS S3, MinIO, R2, GCS interop
cache.go             CacheStore interface + config-map helpers (configString/configBool)
cache_nats.go        NATS JetStream KV implementation of CacheStore
vault.go             SecretsProvider interface + HashiCorp Vault KV v2 implementation
internal/logger/     zap-based structured logging, WithTool() request-scoped logger
examples/            Claude Desktop, Cursor, Docker Compose configs (keep in sync with README)
*_test.go            table-driven unit tests next to the code they cover (package main)
```

`user_connection.go` (connection/session plumbing) and `tools_discovery.go` (the MCP
tools that expose it) are closely related — read both together when touching per-user
connections.

## Architecture notes

- **Metadata store selection** (`Handlers.buildStore` in `handlers.go`), in priority
  order: `NATS_URL` (cache-backed, fetches S3 config + OData creds from NATS JetStream
  KV) → `S3_ENDPOINT` (direct S3-compatible store) → `ODATA_METADATA_PATH` (local file
  or directory). Exactly one of `MetadataStore`'s two methods matters:
  `ListXMLFiles` / `GetXMLContent`; IDs are opaque strings owned by the store.
- **Service grouping**: all loaded EDMX files are grouped by resolved base URL into
  `ServiceInfo` (one `ODataClient` per base URL). An EntitySet name can be ambiguous
  across services — `entityServices` tracks every base URL defining a name; tools
  refuse to silently guess when there's more than one (`query-odata-service` returns an
  error pointing at `query-service` + `list-available-services`).
- **Base URL resolution**: prefer the store's own `BaseURLFor(id)` (implemented by
  `remoteStore` for per-user connections) over the EDMX `atom:link[@rel="self"]`, so a
  query can never go to a host other than the one the metadata came from. If an EDMX
  file has neither, `ODATA_SERVICE_BASE_URL` is used as a single-service fallback, or
  the file is skipped with a warning (not a fatal error).
- **Entity selection pipeline** (`selectEntity` in `entity_selection.go`): explicit
  `entity` input → exact/case-insensitive name match → SAP-prefix-aware key match
  (`A_BusinessPartner` ↔ "business partners") → `tools.go`'s heuristic substring/plural
  match → Anthropic LLM fallback (only if `ANTHROPIC_API_KEY` set) → error listing
  available entities so the calling model can retry with `entity` set.
- **Tool errors are adversarial-proofed**: every tool-level error string is wrapped
  with `toolError()` (`tools.go`), appending an instruction telling the model not to
  fabricate or substitute data from another source when a query fails. Don't bypass
  this wrapper when adding new tool error paths.
- **Per-user connections** (SSE mode only, `user_connection.go`): when
  `CAI_BFF_INTERNAL_URL` is set, each session with an `X-BF-User-Id` header gets its own
  `Handlers` built from that user's OData connection (fetched from cai-bff), instead of
  the shared store. Security-sensitive details to preserve when editing this path:
  - `serviceURL()` refuses a full-URL service that isn't on the same host as the
    connection — the user's password must only ever go to the host they connected.
  - `userHTTPClient()` never follows redirects and, unless `ODATA_ALLOW_PRIVATE_HOSTS=true`,
    refuses loopback/private/link-local/CGNAT addresses at dial time (`publicOnlyDialer`,
    checked on resolved IP, not hostname, to stop DNS-rebinding bypasses).
  - A user with no connection, or one that fails to load, gets a `Handlers` whose tools
    always return an explanatory error (`errorHandlers`) — it must never fall back to the
    shared metadata store.
  - Loaded connections are cached per-user for `userCacheTTL` (10 min); the cache key
    hashes the whole connection (host, client, username, password, services) so a
    changed password or service list invalidates it.
- **MCP tools/resources are registered post-`Initialize()`** so the
  `query-odata-service` description can embed the live list of discovered EntitySets.
  If you add a tool whose description should reflect server state, follow this pattern
  (register in `buildServer()`, after `Initialize()`).
- Code comments frequently say "mirrors X.py ..." — this is a Go port of an earlier
  Python implementation; those comments document intentional behavioural parity, not
  dead references. Don't delete them without checking whether the behaviour still needs
  to match.

## Conventions

- **No sub-packages** besides `internal/logger`. Everything else is `package main`. Do
  not introduce new sub-packages without discussion (see `CONTRIBUTING.md`).
- **No new external dependencies** without discussion — keep `go.mod` lean.
- Every file starts with the Apache 2.0 copyright/license header (copy from an existing
  file, e.g. `config.go`).
- Format with `gofmt`/`goimports` (`make fmt`) and keep `golangci-lint` clean
  (`make lint`) before committing.
- New `MetadataStore` implementations: `store_<name>.go`, compile-time check
  `var _ MetadataStore = (*myStore)(nil)`, constructor `newMyStore(...)`, wire into
  `buildStore` in `handlers.go`, document new env vars in `config.go` and `README.md`.
- New `CacheStore` implementations: `cache_<name>.go`, same compile-time-check pattern.
- Tool/resource handler functions are named `Handle<ToolName>` on `*Handlers` and follow
  the go-sdk MCP signature `(ctx, *mcp.CallToolRequest, Input) (*mcp.CallToolResult, Output, error)`.
  Register them in a `register*Tools`/`registerResources` function, not inline in `main.go`.
- Tests are table-driven Go tests living next to the code (`foo.go` → `foo_test.go`),
  package `main`. `TestMain` in `handlers_test.go` initialises a quiet console logger —
  new test files in this package rely on that already running.
- Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/)
  (`feat`, `fix`, `perf`, `docs`, `test`, `refactor`, `ci`, `chore`) — see
  `CONTRIBUTING.md` for the full policy and the PR checklist.

## Gotchas

- `errNoMetadataStore` from `Handlers.Initialize()` is **not always fatal** — if
  per-user connections are enabled (`CAIBFFInternalURL != ""`), a server with no shared
  store still starts and serves sessions purely from per-user connections (see
  `main.go`). Don't make this unconditionally fatal.
- Env var reads are split between `getEnv(key, default)` (falls back to a default) and
  direct `os.Getenv(key)` (no default, empty-string zero value) in `config.go` — match
  the existing pattern for the variable you're adding.
- `ANTHROPIC_API_KEY` may arrive URL-encoded (legacy client behaviour); `config.go`
  auto-detects and decodes it. Don't remove `decodeAPIKey`.
- EDMX parsing is namespace-agnostic by design (`attrVal` matches on local attribute
  name only) — don't "fix" this to be namespace-strict; SAP and non-SAP EDMX files use
  different/absent prefixes for the same attributes.
- Documentation duplication: `doc.go`, `README.md`, and `CONTRIBUTING.md` describe the
  same configuration surface from different angles. When adding/changing an env var or
  tool, update all three (plus `examples/` configs if relevant).
- SSE mode is the only mode where per-user connections and the `/health` endpoint exist;
  stdio mode is single-tenant (one shared `Handlers` for the whole process).
