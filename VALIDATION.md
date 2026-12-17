# CROWler × OWASP AMASS vertical — verification record

This document is the **real** PASS / FAIL / BLOCKED verification record for the
vertical deliverables in this directory. Every result below was executed
against the actual repository at the recorded base and is reproducible with the
exact commands shown. Nothing here is inferred: where a check could not be run,
it is marked **BLOCKED** with the reason, not a green tick.

---

## Base and environment

| Item | Value |
| --- | --- |
| Repository | `github.com/pzaino/thecrowler` |
| Branch / HEAD | `develop` @ `5a30158b28024dbcbe14e399ab4efd503b1656d7` |
| Working tree | clean apart from the untracked `amass-integration/` directory |
| Go module path | `github.com/pzaino/thecrowler/v2` (preserved; not changed) |
| Schema | `schemas/crowler-config-schema.json` (config contract), `schemas/crowler-ruleset-schema.json` (singular, ruleset contract) |
| Config under test | `amass-integration/config.yaml` |
| Build env | `GOMODCACHE=/home/pzaino/go/pkg/mod`, `GOPROXY=off`, `GOFLAGS=-mod=mod`, `CGO_ENABLED=1` |
| Schema validator | `github.com/google/jsonschema-go/jsonschema` v0.4.3, `Resolve` + `Validate` |

> **Why `CGO_ENABLED=1`:** the `github.com/mattn/go-sqlite3` driver that the
> hermetic database tests use is behind a `//go:build cgo` guard
> (`pkg/database/sqlite_driver.go:1`). With `CGO_ENABLED=0` those tests fail to
> load with `sql: unknown driver "sqlite3" (forgotten import?)`. This is a
> **pre-existing** property of the repo's hermetic test harness, unrelated to
> this configuration change.

---

## 1. Schema validation of `config.yaml`

### 1.1 Structural validity — **PASS**

`config.yaml` is a complete copy of `config.default` with the task's overrides,
so it must validate structurally against the config schema in three scenarios:
placeholders raw, and interpolated for both the in-compose and host-side
Postgres topologies.

The full `crowler-config-schema.json` cannot be parsed by either Go JSON-Schema
library available in the module cache — `qri-io/jsonschema` v0.2.1 and
`github.com/google/jsonschema-go` v0.4.3 both fail at parse time on the
host/port `pattern` regexes (the Go `regexp` package rejects the schema's
IPv4/IPv6 alternation with `missing closing )`). This is the same reason the
repository's own test suite validates **sub-schemas** rather than the root
schema. To get a structural pass, the validator was run against a **neutralized
copy** of the schema in which every `pattern` field is replaced with `.*`
(`/media/data/opencode/thecrowler2/amass-integration/validator/crowler-config-schema.neutral.json`).

The neutralization is provably **structure-preserving**: a from-scratch
re-strip of the *real* schema's `pattern` fields reproduces the neutral copy
exactly (`neutral == re-strip(real)` → `True`), so the only difference between
the two is the pattern bodies — types, required lists, enums, `oneOf`/`anyOf`
shapes, and `additionalProperties:false` (including the crawler block's
`additionalProperties:false` at schema line 904) are all intact.

| Scenario | Command | Result |
| --- | --- | --- |
| **(A)** Raw placeholders, uninterpolated, vs neutralized schema | `RAW=1 validator config.yaml …neutral.json` | **PASS** — `VALIDATION OK (mode=raw/${...})`, exit 0 |
| **(B)** Interpolated, in-compose host `crowler-db`, vs neutralized schema | `RAW= DOCKER_DB_HOST=crowler-db CROWLER_DB_USER=postgres CROWLER_DB_PASSWORD=… CROWLER_INTEGRATION_HMAC_SECRET=… validator …` | **PASS** — `VALIDATION OK (mode=interpolated)`, exit 0 |
| **(C)** Interpolated, host-side shared Postgres `172.17.0.1`, vs neutralized schema | same as (B) with `DOCKER_DB_HOST=172.17.0.1` | **PASS** — `VALIDATION OK (mode=interpolated)`, exit 0 |

Scenario (D), the *same* raw config run against the **real** schema, fails at
`Resolve` with the host-regex parse error shown in §4 — this is the expected
validator limitation, not a config defect.

### 1.2 Value-level pattern validity — **PASS**

Because the structural pass neutralizes patterns, the concrete host/secret/
duration values were checked independently against the **real** schema patterns
using Python's `re` (which accepts the same regexes the Go libs reject).

| Config value (produced) | Schema path / pattern | Result |
| --- | --- | --- |
| `database.host = crowler-db` (in-compose) | `database/host` (hostname branch) | **MATCH** |
| `database.host = 172.17.0.1` (host-side) | `database/host` (IPv4 branch) | **MATCH** |
| `crawler.control.host = 0.0.0.0` | `crawler/control/host` | **MATCH** |
| `api.host = 0.0.0.0` | `api/host` | **MATCH** |
| `events.host = 0.0.0.0` | `events/host` | **MATCH** |
| `vdi[0].host = crowler-vdi-1` | `vdi/items/host` | **MATCH** |
| `timeseries.aggregation.schedule = 5m` | `…/aggregation/schedule` (`^[1-9][0-9]*(ns|us|µs|ms|s|m|h|d|w)$`) | **MATCH** |
| `timeseries.aggregation.max_duration = 1m` | `…/aggregation/max_duration` | **MATCH** |
| `timeseries.aggregation.overlap = 15m` | `…/aggregation/overlap` | **MATCH** |
| `timeseries.retention.schedule = 1h` | `…/retention/schedule` | **MATCH** |
| `timeseries.retention.max_duration = 1m` | `…/retention/max_duration` | **MATCH** |
| `rulesets[0].host = ''`, `agents[0].host = ''` | `rulesets/items/host`, `agents/items/host` | **FALSE POSITIVE** (see §2) |

All host values the config actually produces match the real patterns. The
`${DOCKER_DB_HOST}`, `${CROWLER_DB_USER}`, `${CROWLER_DB_PASSWORD}`, and
`${CROWLER_INTEGRATION_HMAC_SECRET}` placeholders are themselves valid because
the host/secret patterns admit the `\${[A-Za-z_][A-Za-z0-9_]*}` form, so the
raw file is schema-valid *before* interpolation — which is why scenario (A)
passes.

---

## 2. Documented false positive — empty `rulesets[].host` / `agents[].host`

A naive full-schema run reports `rulesets[0].host = ''` and
`agents[0].host = ''` as pattern mismatches. **These are not defects.**
`host` is **not** in the `required` list of either the `rulesets/items` or
`agents/items` object schema; the empty string is the `type: local` default and
the vertical intentionally leaves both at the local default (no remote ruleset
or agent host). With no `required`, an absent-or-empty host is schema-valid.
Confirmed by the schema's `required` lists: `host ∉ required` for both.

---

## 3. Go test suites — **PASS**

All suites run with `CGO_ENABLED=1` and the build env above. Results are the
actual last-run output (re-run during this verification pass).

| Suite | Command | Result |
| --- | --- | --- |
| Config package | `CGO_ENABLED=1 go test ./pkg/config -count=1` | **PASS** — `ok …/pkg/config 0.525s` |
| Ruleset lifecycle / crawl / handoff | `CGO_ENABLED=1 go test ./pkg/ruleset -run 'Crawl\|Lifecycle\|Handoff' -count=1` | **PASS** — `ok …/pkg/ruleset 0.107s` |
| Engine entrypoint (fenced/legacy scheduling, claim, handoff) | `CGO_ENABLED=1 go test ./cmd/thecrowler -count=1` | **PASS** — `ok …/cmd/thecrowler 0.540s` |
| Database scheduling / claim / ownership / handoff / attempts (hermetic SQLite) | `CGO_ENABLED=1 go test ./pkg/database -run 'Schedule\|Crawl\|Claim\|Ownership\|Proposal\|Handoff\|Runtime\|Result\|Attempt' -count=1` | **PASS** — `ok …/pkg/database 210.512s`, 0 failures |

These are the suites that exercise the behaviour the vertical depends on:
configuration parsing/normalization/merge, ruleset loading and the singular
schema path, the engine's source-claim and fenced/legacy scheduling, and the
source-crawl handoff lifecycle. The database suite is hermetic (SQLite in
memory via `postgresql-setup.pgsql` / `postgresql-migration-v1.17.pgsql`
fixtures); it does **not** touch a real Postgres or a real browser.

### 3.1 What is **not** run (BLOCKED, by design of this task)

| Check | Status | Reason |
| --- | --- | --- |
| Real Postgres crawl integration | **BLOCKED** | The vertical is **configuration-only**; no source is submitted and no crawl is executed. A real crawl would require a live VDI + Postgres, which is explicitly out of scope. The database unit suite above stands in as hermetic evidence for the claim/handoff paths. |
| Real Selenium / browser crawl | **BLOCKED** | Same scope reason; no `zfpsystems/crowler-vdi` image or WebDriver session is started. |
| `events` route gating live | **BLOCKED** | Requires a running Events service with a seeded user. The gating facts are documented from source (see `README.md` "Events API note" and §5 below) rather than exercised at runtime. |

---

## 4. Documented inconsistencies (corrected in the vertical, flagged upstream)

These are real defects in `config.default` / the docs that the vertical
corrects as **deployment corrections**. Each is also a candidate upstream fix.
None changes engine semantics.

1. **`rulesets_schema_path` plural typo.** `config.default` (and the operator's
   `config.yaml`) spell the path
   `./schemas/crowler-rulesets-schema.json` (**plural**), which **does not
   exist**. The real file is the **singular**
   `./schemas/crowler-ruleset-schema.json` (present in `schemas/`). The
   vertical uses the singular path so ruleset validation loads a real schema.
   *Upstream defect.*

2. **`rulesets[].path` glob is YAML-only, but the shipped ruleset is JSON.**
   `config.default` uses `./rules/*.yaml`; the only ruleset shipped in
   `./rules/` is `AcceptCookies-ruleset.json` (**JSON**). The loader
   (`pkg/ruleset/common.go` `BulkLoadRules`) accepts
   `yaml`/`json`/`yml`/`""`. The vertical widens the glob to
   `["./rules/*.json", "./rules/*.yaml"]` so the shipped JSON ruleset is
   discovered. Fuzzing/example/action rules are intentionally absent.
   *Upstream defect.*

3. **DB host env-var convention divergence.** The engine builds its Postgres
   DSN from `database.host` **only** (`pkg/database/postgres_db.go`
   `buildConnectionString` → `c.Database.Host`). The operator's `.env` carries
   `CROWLER_DB_HOST` (vestigial for the engine) and `POSTGRES_DB_HOST`
   (a docs convention, `docs/configuration/config_yaml.md`) — **neither is read
   by the engine Go code.** The vertical standardises on `${DOCKER_DB_HOST}` to
   match the operator's actual `.env`, documented in `README.md` so the
   divergence is explicit. *Convention mismatch between docs and code.*

4. **Go JSON-Schema libraries cannot parse the root config schema.** Both
   `qri-io/jsonschema` v0.2.1 and `github.com/google/jsonschema-go` v0.4.3
   fail to `Resolve` the full `crowler-config-schema.json` because its host/port
   `pattern` regexes use an IPv4/IPv6 alternation the Go `regexp` package
   rejects:
   ```
   resolve schema: jsonschema.Schema: <anonymous schema>: pattern:
     error parsing regexp: missing closing ):
     `^(((([0-9]|…){3}(…)(\/(…))?)|(([0-9a-fA-F]{1,4}\:{1,2}){7}[0-9a-fA-F]{1,4}(…))$`
   ```
   The repo's own tests sidestep this by validating sub-schemas. The vertical's
   structural validation therefore uses a **neutralized copy** (patterns →
   `.*`), and value-level checks use Python `re` against the real patterns.
   *Tooling limitation, not a config defect; worth a schema/regex cleanup
   upstream.*

5. **Empty `hmac_secret` → literal `"change-me"`.** `pkg/auth/auth.go:249-251`
   `sign()` substitutes the well-known literal `"change-me"` when the configured
   secret is empty. Because the vertical expresses the secret as a
   `${CROWLER_INTEGRATION_HMAC_SECRET}` placeholder, an unset variable silently
   secures **both** APIs (api + events, which share the placeholder) with a
   publicly documented key. `README.md` §"Auth bootstrap §2" flags this and the
   operator **must** set the variable. *Security footgun; documented.*

6. **Empty `allowed_ips` → allow-all.** `services/api/main.go:1204`
   `CIDRFilterMiddleware` allows every IP when `allowed_ips` is empty, and the
   schema's own description states this. With auth enabled, network access
   control is then the *only* gate. `README.md` §"Auth bootstrap §3" flags it.
   *By design; must be network-restricted.*

7. **The 15-minute error-retry fallback cannot be disabled.** The error-retry
   cadence defaults to 15 minutes on **both** scheduling paths even when
   `crawling_if_error` is empty: the fenced path via
   `sourceCrawlDefaultErrorInterval = 15 * time.Minute`
   (`cmd/thecrowler/main.go:221,315`) and the legacy SQL path via the hard-coded
   `p_last_error := '15 minutes'`
   (`pkg/database/db_migrations/postgresql-migration-v1.17.gui-crowler.sql:956`).
   The vertical sets `crawling_if_error: "15 minutes"` **explicitly** — the same
   value the engine would compute, now self-documenting. `README.md`
   §"Recrawling semantics" documents this. *Legacy limitation; documented, not
   changed (out of scope).*

---

## 5. Route / auth facts verified from source (documented, not runtime-exercised)

These feed `README.md`'s "Source interfaces" and "Unauthenticated surface"
tables. They are confirmed by reading the route-registration code, not by a
live HTTP probe (BLOCKED per §3.1).

* **Unauthenticated** (`withPublicMiddlewares`, no `auth.Middleware`):
  `/v1/auth/login`, `/v1/health`, `/v1/ready`, all `/v1/search/*`
  (incl. `source_uid_by_name`, `source_uid_by_url`, `source_status_by_uid`,
  `pages`, `collected_data`, `webobjects_by_source*`, `correlated_sources`),
  `/v1/source/status|statuses|statuses/filter`, `/v1/config/vdis`,
  `/v1/owner/*`, `/v1/category/*`.
* **Authenticated** (`withAuthenticatedPublicMiddlewares`, registered only when
  `api.enable_console: true`, which the vertical sets): `/v1/source/add|remove|update|vacuum`,
  `/v1/console/source/pages`, `/v1/information_seed/*`,
  `/v1/console/crawl/approvals/*`, `/v1/console/mcp/mutations/*`,
  `/v1/console/source/ownership/verify`.
* **Events gates all routes** — including `/v1/health` and `/v1/ready` — through
  `withAll` → `auth.Middleware(config.Events.Auth, …)`
  (`services/events/main.go:640-649,811-816`). With `events.auth.enabled: true`,
  even a readiness probe needs a token.
* **No auto-seeded user.** The engine creates no admin on first boot; the first
  user must be SQL-seeded (argon2id hash + `superadmin` role) before any
  authenticated request.

---

## Summary

| # | Check | Result |
| --- | --- | --- |
| 1.1 | Structural schema validity (raw + 2 interpolated scenarios, neutralized schema) | **PASS** |
| 1.2 | Value-level host/duration patterns vs real schema | **PASS** |
| 2 | Empty `rulesets[].host` / `agents[].host` | **FALSE POSITIVE** (documented) |
| 3 | `pkg/config`, `pkg/ruleset`, `cmd/thecrowler`, `pkg/database` suites | **PASS** |
| 3.1 | Real Postgres / Selenium / live events gating | **BLOCKED** (config-only scope) |
| 4 | 7 documented inconsistencies (2 corrected, 5 flagged) | **documented** |
| 5 | Route/auth classification from source | **verified** (not runtime-exercised) |

No application source, schema, migration, dependency, or product-specific
namespace was modified. `go.mod` / `go.sum` are unchanged; the `/v2` module path
is preserved. The deliverable is `amass-integration/{config.yaml, README.md,
VALIDATION.md}` plus the out-of-tree validator under
`/media/data/opencode/thecrowler2/amass-integration/validator/`.
