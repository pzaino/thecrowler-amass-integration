# CROWler × OWASP AMASS vertical — deployment contract

This directory holds the **vertical deliverables** for wiring an external
[OWASP AMASS](https://github.com/OWASP/Amass) system to a CROWler instance.
AMASS owns asset **discovery and inventory**; this CROWler instance owns
**browser collection, content extraction, technology detection, storage, and
collection events** for the assets AMASS hands it.

The deliverable is **configuration only**. No application source, schema,
migration, dependency, or product-specific namespace is added. The work is a
fully annotated `config.yaml` layered onto the upstream `config.default`, plus
this README and the sibling [`VALIDATION.md`](./VALIDATION.md) verification
record.

---

## Contents

| File | What it is |
| --- | --- |
| [`config.yaml`](./config.yaml) | A **complete copy of `config.default`** with the task's deployment overrides layered on top. Every section the engine/API/events understand is present; disabled-but-known capability is retained so the vertical does not silently lose functionality. |
| `README.md` | This deployment contract: topology, environment variables, auth bootstrap, security posture, recrawling semantics, and the documented source interfaces. |
| `VALIDATION.md` | The real PASS / FAIL / BLOCKED verification record (schema, value-level patterns, Go test suites, and the documented upstream inconsistencies this vertical corrects). |

---

## Responsibility split

```
   OWASP AMASS                     CROWler (this vertical)
   ----------------                ---------------------------------------
   domain/asset discovery   -->    submit a discovered asset as a Source
   inventory / de-dup        <--    read back status, identity, page results
   scoring / prioritisation            via the public + authenticated API
   (no browser, no crawl)             events signal "crawl_completed"
```

AMASS never touches the CROWler database, never drives a browser, and never
performs extraction. It is a **producer of sources** and a **consumer of
status/identity/completion**. The two systems meet at three points only:

1. **Submission** — AMASS (or an operator on its behalf) creates a Source.
2. **Identity / status** — AMASS resolves a source to its UID and polls status.
3. **Completion notification** — CROWler emits a `crawl_completed` event; AMASS
   observes it (polling or the Events WebSocket).

See **Source interfaces** below for the exact, real routes.

---

## The `config.yaml`

`config.yaml` is a full, verbatim copy of the repository's `config.default`
with the task's overrides applied as targeted block replacements. It is
intentionally *not* a minimal config: keeping every section present (and
disabled where the vertical does not use it) guarantees that enabling a
capability later is a one-line change rather than a re-discovery of the field.

Every value is annotated. Overrides are marked `VERTICAL OVERRIDE:` and
deployment-specific corrections are marked `DEPLOYMENT CORRECTION:` /
`IMPORTANT:`. All **secrets are `${ENV_VAR}` placeholders** resolved in-process
at load time by `cmn.InterpolateEnvVars` (`pkg/common/common.go`); an
undefined variable expands to the empty string. **No literal secret is
embedded anywhere in this file.**

### Topology the config assumes

* **One crawler engine** (single VDI cell).
* **One VDI** — a single Chrome WebDriver at `crowler-vdi-1:4444`.
* **One shared PostgreSQL** — either the in-compose service (`crowler-db`) or a
  host-side instance (`172.17.0.1`), selected by the `DOCKER_DB_HOST` env var.
* **General API** on `0.0.0.0:8080`, **Events API** on `0.0.0.0:8082`.
* No proxy, no sticky session profile, no second engine.

This is the minimal topology a single-cell AMASS hand-off needs. It preserves
the engine's source-claiming, worker sync, and recovery machinery; it does not
disable it.

---

## Environment variables

The config references four placeholders. **The operator must set all four in
the engine container's environment before start.** With a value unset, the
placeholder expands to `""`, which (for `hmac_secret` and `database.host`)
produces an unsafe or non-functional state — see **Auth bootstrap** and
**Host reconciliation** below.

| Placeholder | Consumed by | Meaning | If unset |
| --- | --- | --- | --- |
| `${DOCKER_DB_HOST}` | `database.host` | The Postgres host **as reachable from inside the engine container**. | `database.host` → `""`; the engine cannot connect and the config fails schema validation (`database.host` is required). |
| `${CROWLER_DB_USER}` | `database.user` | Postgres role. | Empty user; connection refused / auth failure. |
| `${CROWLER_DB_PASSWORD}` | `database.password` | Postgres password. | Empty password; connection refused / auth failure. |
| `${CROWLER_INTEGRATION_HMAC_SECRET}` | `api.auth.hmac_secret` **and** `events.auth.hmac_secret` | The HMAC secret used to sign/verify bearer tokens for **both** the General and Events APIs. | The engine falls back to the **literal secret `"change-me"`** — a hard-coded, well-known value. **Do not deploy with this unset.** |

> **Host reconciliation — read this first.** The engine builds its Postgres
> DSN from `database.host` *only* (`pkg/database/postgres_db.go`
> `buildConnectionString` → `c.Database.Host`). The environment variables
> `CROWLER_DB_HOST` and `POSTGRES_DB_HOST` are **not read by the engine Go
> code**. The operator's `.env` commonly carries `CROWLER_DB_HOST=crowler-db`
> and `POSTGRES_DB_HOST`; these are **vestigial** for the engine connection
> string. What matters is the value `${DOCKER_DB_HOST}` expands to:
>
> * **Co-located database (recommended for a single cell):** set
>   `DOCKER_DB_HOST=crowler-db` (the Compose service name reachable from inside
>   the engine container).
> * **Shared, host-side PostgreSQL:** set `DOCKER_DB_HOST=172.17.0.1` (the
>   host bridge IP the container reaches back to).
>
> The docs reference a `${POSTGRES_DB_HOST}` convention
> (`docs/configuration/config_yaml.md`); that convention diverges from the
> operator's actual `.env` (`DOCKER_DB_HOST`). This vertical standardises on
> `${DOCKER_DB_HOST}` to match the operator config and is documented here so
> the divergence is explicit. See `VALIDATION.md` (documented
> inconsistencies).

---

## Auth bootstrap

The vertical enables **local bearer-token authentication on both APIs**
(`api.auth.enabled: true`, `events.auth.enabled: true`, both `mode: local`).
Three things about the engine's local-auth design make naive enablement
insecure; each must be handled by the operator:

### 1. There is no auto-seeded user — seed the first user by SQL

The engine does **not** create an admin user on first boot. The first user
must be inserted directly into the `Users` table with an **argon2id** hash and
a row in `UserRoles` granting the `superadmin` role, *before* any authenticated
request. `POST /v1/auth/login` (`withPublicMiddlewares`, always public) then
issues a signed token for that user.

Example (adapt host/user/password; **never reuse the operator's literal
password in a committed file**):

```sql
-- 1. Generate an argon2id hash for the chosen password.
--    The Go helper is pkg/auth.HashPassword (argon2id: t=1, m=64MiB, p=4).
--    Insert the resulting "argon2id$<salt>$<sum>" string as pw_hash.
INSERT INTO Users (username, pw_hash, created_at)
VALUES ('amass_integrator', '<argon2id hash>', NOW());

-- 2. Grant the superadmin role so the token carries the '*' scope.
INSERT INTO UserRoles (user_id, role)
VALUES ((SELECT id FROM Users WHERE username = 'amass_integrator'), 'superadmin');
```

### 2. The empty `hmac_secret` falls back to the literal `"change-me"`

`pkg/auth/auth.go` `sign()` uses the literal string `"change-me"` whenever the
configured secret is empty. Because this file expresses the secret as a
placeholder, **a deployment that forgets to set
`CROWLER_INTEGRATION_HMAC_SECRET` will sign and verify tokens with a
well-known, publicly documented key.** The operator **must** set a long random
secret. (Both `api.auth.hmac_secret` and `events.auth.hmac_secret` resolve to
the same placeholder, so one variable secures both APIs.)

### 3. An empty `allowed_ips` means "allow all"

`api.allowed_ips: []` (and the equivalent in the Events config) is interpreted
by `CIDRFilterMiddleware` (`services/api/main.go:1204`) as **allow every IP
address**. Authentication is then the *only* access control. For this
deployment, **restrict the API at the network/ingress layer** (firewall,
reverse proxy, or Compose `ports`/`networks`) so only AMASS and the operator
can reach `8080`/`8082`. Add explicit CIDRs to `allowed_ips` only if you want
application-level filtering in addition to the network layer.

### 4. Unauthenticated surface — what is open even with auth enabled

With `api.auth.enabled: true`, the engine still leaves a set of routes
**public** (they use `withPublicMiddlewares`, which does **not** wrap
`auth.Middleware`):

* `/v1/auth/login` — must be public to obtain a token.
* `/v1/health`, `/v1/ready` — liveness/readiness.
* **All `/v1/timeseries/*`** — aggregate/observation query handlers.
* **All `/v1/search/*`** — including `source_uid_by_name`,
  `source_uid_by_url`, `source_status_by_uid`, `pages`, `collected_data`,
  `webobjects_by_source*`, `correlated_sources`.
* `/v1/source/status`, `/v1/source/statuses`, `/v1/source/statuses/filter` —
  source status reads.
* `/v1/config/vdis`, `/v1/config/vdis/{name}` — VDI config reads.
* `/v1/owner/*`, `/v1/category/*` — owner/category management.

By contrast, these routes **do** require a valid token when auth is enabled
(`withAuthenticatedPublicMiddlewares`, registered only when
`api.enable_console: true`, which this config sets):

* `/v1/source/add`, `/v1/source/remove`, `/v1/source/update`,
  `/v1/source/vacuum` — source mutations.
* `/v1/console/source/pages` — **source-wide current page results**
  (the source-interface read AMASS would use for content).
* `/v1/information_seed/*` — information-seed management.
* `/v1/console/crawl/approvals/*`, `/v1/console/mcp/mutations/*`,
  `/v1/console/source/ownership/verify` — approval/mutation/ownership console.

Because AMASS's identity/status/completion reads fall in the **public** set,
AMASS can resolve a source's UID and poll its status **without a token**.
Content retrieval via `/v1/console/source/pages` **does** require a token.

> **Events API note.** The Events API gates **all** of its routes — *including*
> `/v1/health` and `/v1/ready` — through `withAll` →
> `auth.Middleware(config.Events.Auth, …)` (`services/events/main.go:811`).
> With `events.auth.enabled: true`, even a readiness probe needs a valid Events
> token (or must hit the API's own `/v1/ready`, which is public). Plan your
> container healthchecks accordingly.

---

## Recrawling semantics

The vertical disables **automatic re-crawling of completed sources** while
preserving the engine's claiming, worker-sync, and recovery machinery:

| Field | Value | Effect |
| --- | --- | --- |
| `crawling_interval` | `""` (empty) | A source that finishes **successfully** is **not** scheduled for re-crawl. In fenced mode, `parseSourceCrawlConfigDuration("", 0) → 0`, so `RegularCrawling` is zero and the scheduler never re-claims a completed source (`cmd/thecrowler/main.go`). |
| `crawling_if_ok` | `""` (empty) | Same mechanism on the success path. |
| `crawling_if_error` | `"15 minutes"` | **Explicit** error-retry cadence. |

### The 15-minute error-retry fallback (documented, not changed)

There is a **legacy limitation** the operator must understand but that this
vertical does **not** attempt to remove (the task scope is to *document, not
change* it):

* **Fenced claim mode** (`retrieveFencedSources`, `cmd/thecrowler/main.go`):
  `LastErrorInterval: parseSourceCrawlConfigDuration(CrawlingIfError,
  sourceCrawlDefaultErrorInterval)` where
  `sourceCrawlDefaultErrorInterval = 15 * time.Minute`. When
  `crawling_if_error` is empty, the error-retry cadence **defaults to 15
  minutes**.
* **Legacy SQL path** (`update_sources` procedure,
  `pkg/database/db_migrations/postgresql-migration-v1.17.gui-crowler.sql:956`):
  `p_last_error := '15 minutes'` is hard-coded in the procedure body. An empty
  `crawling_if_error` therefore **cannot disable** the error-retry; it is
  always 15 minutes on that path.

Because of this, the config states `crawling_if_error: "15 minutes"`
**explicitly** rather than relying on the substitution — it is the same value
the engine would compute, but now self-documenting and immune to a future
change of the default. A source that **fails** its crawl will be retried every
15 minutes until it succeeds; only *successful* completion is made terminal by
the empty `crawling_interval` / `crawling_if_ok`.

---

## VDI

A **single Chrome** WebDriver cell:

```yaml
vdi:
  - type: chrome
    host: crowler-vdi-1      # compose service name, NOT localhost
    port: 4444
    name: crowler-vdi-1
```

* `host: crowler-vdi-1` is a **VERTICAL OVERRIDE** of the upstream `localhost`.
  The engine and the VDI run in **separate containers**, so `localhost` inside
  the engine container would reach the engine itself, not the VDI. The engine
  must reach the VDI by its Compose service name.
* `browser_setup_policy: on_session_start` (overriding upstream `always`) reuses
  the prepared WebDriver session across a source's pages and still runs
  page-specific preparation (UA refresh, URL blocking, cookies, XHR, warm-up).
  The single VDI is reused across a source, so one setup per live session is
  the right choice.
* No proxy and no sticky-session profile. The engine talks to
  `crowler-vdi-1:4444` directly.

---

## Optional features present-but-disabled

The following capabilities remain in the config in their **disabled** default so
the vertical is a drop-in superset, not a trimmed build. Enable each
independently if a later need arises:

* **Email crawling** (`email.enabled: false`) — source email provider/endpoint/
  mailbox/extraction; credentials via `auth.credential_ref`.
* **Information-seed discovery** (`information_seed.*`) — provider-driven
  candidate discovery. Present but no providers configured.
* **Network information** (`network_info.*`): `dns`, `whois`, `netlookup`,
  `geo`, and **Service Scout** — all `enabled: false`. Some are noisy; keep off
  for a bounded AMASS hand-off.
* **Independent HTTP/TLS discovery** — off.
* **External detection providers** — off.
* **Time-series metrics** — present with default schedules
  (`aggregation.schedule 5m`, `max_duration 1m`, `overlap 15m`, retention
  `1h`/`1m`); the API query endpoints exist but no external collector is wired.
* **Autonomous agents / MCP** (`agents`, `mcp`) — read-only MCP integration
  disabled by default; no servers, no mutation policy.
* **API plugins** — none registered.
* **Prometheus** (`prometheus.enabled: false`) — metrics endpoint off.
* **CORS / WebSocket on the API** — API CORS disabled; the API WebSocket
  (`/v1/ws`) is registered but not exposed by the topology.

Storage is **local** and real:

```yaml
image_storage:
  type: local
  path: "./data/images"
file_storage:
  type: local
  path: "./data/files"
```

Ensure the engine container has a writable mount for `./data`.

---

## Source interfaces (documented, not implemented)

The task asks to **document** the source-facing interfaces the AMASS side will
use, not to add new endpoints. These map to **existing, real routes**. No new
run ID, no direct database table access, no new event types.

| Interface | Route | Auth | Notes |
| --- | --- | --- | --- |
| **Submission** | `POST /v1/source/add` | **token** (`withAuthenticatedPublicMiddlewares`, requires `api.enable_console: true`) | Creates a Source. Body is an `AddSourceRequest` (see schema / `OpenAPI.json`). Returns `201` with the created source identity. This is how AMASS hands off a discovered asset. |
| **Identity retrieval** | `GET /v1/search/source_uid_by_name` , `GET /v1/search/source_uid_by_url` | **public** | Resolve a source name/URL to its UID. |
| **Status** | `GET /v1/source/status`, `GET /v1/source/statuses`, `GET /v1/source/statuses/filter`, and `GET /v1/search/source_status_by_uid` | **public** | Poll a source's current crawl state / batch status. |
| **Source-wide page results** | `GET /v1/console/source/pages` | **token** | Bounded, current (not point-in-time snapshot) page results for a source: URL/identity, timestamps, links, detected technologies. This is the content read AMASS would use. |
| **Completion notification** | `crawler.create_event_when_done: true` → emits `crawl_completed` (and `completed_batch_crawling`) | — | Observed via `GET /v1/event/status`, `GET /v1/event/list`, or the live `GET /v1/event/ws` WebSocket (all gated by `events.auth`). AMASS polls or subscribes; no webhook is added. |

**Completion flow:** when a source's crawl finishes,
`CreateCrawlCompletedEvent` (`pkg/crawler/crawler.go`) writes an event of
`Type: "crawl_completed"`; the fenced terminal outcome
`sourceCrawlTerminalCompletedOutcome` also maps to `crawl_completed`
(`pkg/database/source_crawl_handoff.go`). The Events API surfaces it. The
vertical keeps the engine's **automatic on-success event removal**
(`events.automatic_events_removal: "on_success"`) and preserves both
`crawl_completed` and `completed_batch_crawling`. AMASS should therefore
**act on a completion promptly** (poll shortly after submission, or subscribe
to the WebSocket) rather than assuming the event persists.

**Why these routes are the right seams:** submission and content retrieval
are authenticated (mutating / content-bearing), while identity and status are
public (read-only discovery). This lets AMASS poll cheaply without holding a
token, yet retrieve content through the authenticated console path. No new
vertical-specific namespace or table is introduced.

---

## Deployment-specific corrections vs upstream `config.default`

Two upstream defects are corrected in this vertical. Both are **deployment
corrections**, not semantic changes, and both should be fixed upstream:

1. **`rulesets_schema_path` — plural typo.** Upstream `config.default` (and the
   operator's `config.yaml`) spell the path
   `./schemas/crowler-rulesets-schema.json` (**plural**), which points at a file
   that **does not exist** on disk. The real file is the **singular**
   `./schemas/crowler-ruleset-schema.json` (confirmed present in `schemas/`).
   This vertical uses the singular path so ruleset validation actually loads a
   schema.

2. **`rulesets[].path` glob — YAML only, but the shipped ruleset is JSON.**
   Upstream's glob is `./rules/*.yaml`, but the only ruleset that ships in
   `./rules/` is `AcceptCookies-ruleset.json` (JSON). The loader
   (`pkg/ruleset/common.go` `BulkLoadRules`) accepts the extensions
   `yaml`/`json`/`yml`/`""`. This vertical widens the glob to
   `["./rules/*.json", "./rules/*.yaml"]` so the shipped JSON ruleset is
   discovered. Fuzzing/example/action rules are **intentionally not present** —
   they are not part of this vertical.

See `VALIDATION.md` for the full list of documented inconsistencies.

---

## How to deploy (single cell)

1. **Generate the Compose topology** (one engine, one VDI, PostgreSQL, API,
   Events):
   ```bash
   ./scripts/generate-docker-compose.sh -e=1 -v=1 --postgres=yes \
     --prometheus=no --no_jaeger
   ```
2. **Set the four environment variables** in `.env` (see **Environment
   variables**): `DOCKER_DB_HOST` (the host the engine reaches Postgres on),
   `CROWLER_DB_USER`, `CROWLER_DB_PASSWORD`, and a long random
   `CROWLER_INTEGRATION_HMAC_SECRET`.
3. **Copy this config into the engine build** as the engine's `config.yaml`
   (the engine reads `config.yaml`; this vertical's file is the source of
   truth — do not overwrite the operator's existing deployment `config.yaml`).
4. **Seed the first user** (see **Auth bootstrap §1**) before first boot, or
   the authenticated endpoints will have no identity to authenticate.
5. **Restrict `8080`/`8082` at the network layer** (see
   **Auth bootstrap §3**).
6. **Build and deploy**, then verify readiness:
   ```bash
   ./deploy.sh
   curl -fsS http://127.0.0.1:8080/v1/health     # public
   curl -fsS http://127.0.0.1:8080/v1/ready      # public
   ```
   Events health/ready are gated by `events.auth`; use a token or the API's
   own `/v1/ready`.

---

## Security checklist (operator)

* [ ] `CROWLER_INTEGRATION_HMAC_SECRET` is set to a long random value
      (never the `"change-me"` fallback).
* [ ] `DOCKER_DB_HOST` is set to a host reachable **from inside the engine
      container** (compose service name or host bridge IP), and the engine can
      reach Postgres with `CROWLER_DB_USER` / `CROWLER_DB_PASSWORD`.
* [ ] The first user is SQL-seeded with an argon2id hash + `superadmin` role.
* [ ] `8080`/`8082` are restricted at the network layer (empty `allowed_ips` =
      allow-all).
* [ ] The engine container has a writable mount for `./data` (local storage).
* [ ] AMASS polls/observes completion promptly (events are auto-removed
      `on_success`).
* [ ] No literal secret is committed; only `${ENV_VAR}` placeholders appear in
      `config.yaml`.
