# Changelog

Every milestone on the [roadmap](docs/roadmap.md) is a release. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the
project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html): the
public API is the HTTP API under `/api/v1` and the webhook payloads.

## [1.1.5] - 2026-12-11

Maintenance: dependencies are brought up to date within their current major
versions and are updated by hand from now on. No migration and no change to the
API or the webhook payloads.

### Changed

- Dependabot no longer opens version-update pull requests: `.github/dependabot.yml`
  is removed. Dependabot alerts and the weekly `composer audit` run report a
  vulnerable version, and the update is made by hand (ADR-0022, "Updating
  dependencies" in `CONTRIBUTING.md`).
- The CI workflow can be started by hand (`workflow_dispatch`), so a commit on
  `main` whose push started no run can still get the green run a release needs.
- All Composer packages are updated within the constraints in `composer.json`,
  among them Laravel 13.46, Filament 4.17, Octane 2.27, Horizon 5.52, Symfony
  8.2, Guzzle 8.7, OpenTelemetry API 1.13, Larastan 3.16 and Rector 2.9.

### Security

- `composer audit --locked` reports no advisories. The update fixes the
  advisories published since 1.1.4 in `laravel/framework` (two of them high:
  CVE-2026-142610 and CVE-2026-142612, resource exhaustion through numeric
  validation and crafted JSON bodies), `filament/*`, `symfony/http-kernel`
  (high, CVE-2026-133743), `symfony/mailer`, `symfony/routing`,
  `symfony/html-sanitizer`, `guzzlehttp/guzzle`, `league/commonmark`,
  `league/csv` and `nesbot/carbon`.

## [1.1.4] - 2026-11-05

Maintenance: the relay survives a database outage, one alert gap is closed,
a security update, and a cheaper release pipeline. No migration and no change
to the API or the webhook payloads.

### Changed

- A `v*` tag no longer re-runs the whole pipeline: a release workflow checks
  that the commit passed CI on `main` and adds the version tags to that image.
- Workflows run on `ubuntu-24.04` instead of `ubuntu-latest`.
- `composer audit` no longer fails a pull request on a new advisory. It runs
  every Monday in `dependency-audit.yml` and shows as a warning in the pull
  request pipeline (ADR-0021).

### Fixed

- `outbox:relay` no longer exits when PostgreSQL cannot be reached. It waits
  between passes, doubling the wait from 500 ms up to 30 s
  (`OUTBOX_BACKOFF_INITIAL_MILLISECONDS`, `OUTBOX_BACKOFF_MAX_MILLISECONDS`),
  and publishes what accumulated once the database is back. Other failures
  still end the process, and `--once` still fails on an outage.
- `GaugesMissing` also fires when the overdue-drafts gauge is absent. A gauge
  source that cannot be read is skipped by the observer, and until now nothing
  noticed that `InvoiceDraftStuck` had lost its data.

### Security

- `symfony/mime` is locked at 8.1.10, which fixes CVE-2026-45070 (header
  injection through non-token characters in MIME parameter names).
- The Symfony components `http-foundation`, `http-kernel`, `routing`,
  `html-sanitizer`, `config`, `filesystem` and `yaml` are locked at 8.1.11,
  which fixes the advisories published on 2026-11-04 (among them
  CVE-2026-118514 and CVE-2026-118516).

## [1.1.3] - 2026-10-25

Fixes from a review of 1.1.1. One migration; no change to the webhook
payloads. A few requests that used to answer `500` or `202` are now refused,
and a project is limited to ten webhook endpoints.

### Fixed
- A webhook receiver that answered with bytes that are not valid UTF-8 made
  recording the attempt fail, and the same delivery was sent again every
  minute without end. The answer is stored with the invalid bytes replaced.
- An event whose properties, meter code or customer reference held a control
  character such as `\u0000` was accepted with `202` and could never be
  written; it ended in the dead-letter stream with no rejection recorded. It is
  now answered `422`.
- An `Idempotency-Key` longer than 255 characters, or not UTF-8, was answered
  `500`; it is now `400` (`idempotency-key-too-long`,
  `idempotency-key-malformed`).
- A PostgreSQL outage of about five minutes moved every pending usage event to
  the dead-letter stream. While the database does not answer, the consumer
  reads nothing, and a pass the database dropped out of does not count as a
  delivery. `usage:consume` waits between passes, 0.5 s doubling to 30 s,
  while PostgreSQL or Redis cannot be reached, and exits with a failure when
  its last pass failed.
- One project could hold every other project's webhooks back: by registering
  many endpoints, by a backlog older than everyone else's, or by a receiver
  that answered slowly.

### Changed
- A project has at most ten webhook endpoints, disabled ones included; an
  eleventh is answered `422 rule-violated`. Endpoints a project already has
  above the limit stay.
- `webhooks:dispatch` takes the projects in turns and at most 50 due
  deliveries of one endpoint per run (`WEBHOOKS_DISPATCH_PER_ENDPOINT`,
  `--per-endpoint`). One endpoint's backlog drains at up to 300 a minute.
- An answer that takes five seconds or longer counts against the endpoint's
  circuit breaker, whatever its status; the delivery itself still succeeds
  (`WEBHOOKS_BREAKER_SLOW_MS`, 0 turns it off).
- Webhook metrics carry a `project` label next to `endpoint`.
- The docs say what a quantity sent as a JSON number keeps: it is read as a
  float, to 14 significant digits. A string stays exact.

### Added
- `usage_dead_letters_total{reason}`, and `UsageDeadLettersGrowing` fires on
  it as well as on the dead-letter stream's growth.
- `invoices_drafts_overdue` and the alert `InvoiceDraftStuck`: a draft older
  than the grace window is a finalization that failed.
- The README and the assumptions list the limits that stay: amounts beyond
  64-bit minor units, no rate limit before authentication, and DNS lookups not
  bounded by a webhook delivery's lease.

### Upgrading from 1.1.2
Run `php artisan migrate`: it adds the trigger that limits webhook endpoints.
New settings, all optional: `USAGE_CONSUMER_BACKOFF_INITIAL_MS` (500),
`USAGE_CONSUMER_BACKOFF_MAX_MS` (30000), `WEBHOOKS_DISPATCH_PER_ENDPOINT` (50)
and `WEBHOOKS_BREAKER_SLOW_MS` (5000).

## [1.1.2] - 2026-10-22

No change to the API, the webhook payloads or the schema; no upgrade steps
beyond pulling the new image.

### Security
- The image is built on PHP 8.4.27, which fixes two critical remote code
  execution flaws in the PHP core (CVE-2026-109618 and CVE-2026-109619).
  Images of 1.1.1 and earlier run an affected PHP and should be replaced.
- PHP's session upload progress tracking is turned off in the image's
  `php.ini`; the application does not use it.

### Changed
- The image build always pulls the base image, so a cached base layer cannot
  keep an older PHP.

## [1.1.1] - 2026-10-04

No change to the API, the webhook payloads or the schema.

### Security
- A request that authenticated with a key at the moment it was revoked could
  undo the revocation: recording the key's last use wrote back the whole row
  as it had read it. That write now changes only the last-use time.

### Fixed
- A demo sign-up stored its password hashed twice, so the new account could
  not sign in again once its first session ended. Accounts created before
  this release keep the wrong hash; signing up again gives a working one.

### Changed
- Code comments across every module are shorter: they keep the reason a
  reader cannot see in the code and the ADR that records it, and drop the
  rest.
- The account commands and the `UserAccounts` port name the password
  `plainPassword`, which is what they carry; the repository hashes it.
- The README opens with what the system is for and a worked example.

### Removed
- The `.gitkeep` placeholders left from the project skeleton, and the two
  empty `Application/Contract` directories of Invoicing and Webhooks; the
  architecture notes now say what those modules publish instead.

## [1.1.0] - 2026-10-01

### Upgrading from 1.0.0
Ingestion moves to the new `redis-usage` service, which starts empty.
1. Stop sending usage and wait for the backlog to drain:
   `usage_stream_pending` at 0, or `curl localhost:8080/health/ready`.
   Entries left in the old stream are not read again.
2. Upgrade and start: `make up`.
3. Optionally, carry the deduplication keys over with their TTLs, so that a
   resend within the next seven days is still recognised:
   ```sh
   docker compose exec redis sh -c "redis-cli -n 2 --scan --pattern 'usage:dedup:*' | xargs -n 500 sh -c 'redis-cli -n 2 migrate redis-usage 6379 \"\" 2 5000 COPY KEYS \"\$@\"' _"
   ```
   Without it, the window starts again at the upgrade; the database's key still
   stops an exact resend.

### Added
- Gauges `usage_redis_memory_used_bytes` and `usage_redis_memory_limit_bytes`,
  and the alert `UsageRedisMemoryHigh` above 80%, with a runbook section.

### Changed
- The audit log keeps one hash chain per organization, and appending locks
  only that chain, so one tenant's audited write no longer waits for another's
  transaction. Entries from before form the platform chain and verify as
  written; `audit:verify` checks every chain and names the one that broke
  ([ADR-0020](docs/adr/0020-audit-chains-per-organization.md)). Migration
  `2026_10_01_000001_keep_audit_chains_per_organization`.
- The ingestion stream and its deduplication keys live in a Redis of their
  own, `redis-usage`, with a memory limit (`REDIS_USAGE_MAXMEMORY`, 1 GB by
  default). Running out of room now stops ingestion and nothing else, until
  an operator raises the limit. Sizing is in
  [ADR-0002](docs/adr/0002-partitioning-and-deduplication.md).
- A usage Redis at its memory limit is answered like a deep backlog: `503`
  with `Retry-After`, instead of a `500`.

### Fixed
- A first start no longer corrupts `APP_KEY`. Every service used to seed the
  shared `.env` at the same moment, and the interleaved writes left a key no
  cipher accepts, so the app exited on boot. `make install` now writes the key
  once before any container starts; on a bare `docker compose up` only the
  `app` service writes it and the others wait.
- A usage event whose quantity is too large to store (10^14 or more) is
  refused with a `422` naming the event. It used to be accepted with a `202`,
  then failed the write of every event of its tenant read with it, and all of
  them reached the dead-letter stream together.
- When the database refuses a tenant's write for its data, the consumer
  writes the batch in halves until only the event that causes it is left
  pending; its neighbours are written and acknowledged in the same pass
  ([ADR-0003](docs/adr/0003-redis-streams-ingestion.md)).
- A batch's rejections are recorded once its write commits, so a failed write
  that is retried no longer records them once per attempt.
- The consumer looks an unknown meter code or customer reference up once per
  batch. A miss used to be looked up again for every event that named it, so
  a client sending a misconfigured code cost one query per event.

### Security
- The webhook guard accepts IPv6 only from global unicast `2000::/3`, minus
  `2001::/23`, `2001:db8::/32`, `2002::/16` and `3fff::/20`. It used to refuse
  a list of ranges, which let 6to4, Teredo, local-use NAT64 and
  IPv4-compatible addresses through to the IPv4 host they carry.
- Webhook deliveries never go through a proxy named in the environment. A
  proxy resolves the host itself, so the address the guard checked and pinned
  would not have been the one reached.
- The application image applies Debian's security updates when it is built,
  instead of waiting for the upstream FrankenPHP image to be rebuilt; the
  first to arrive this way is the pcre2 fix for CVE-2026-103111.

## [1.0.0] - 2026-09-30

Release polish: the repository as a reviewer meets it.

### Added
- `usage:dead-letters` and `usage:dead-letters:replay`: list what the consumer
  set aside and move it back to the stream in one transaction; replaying twice
  writes once ([ADR-0003](docs/adr/0003-redis-streams-ingestion.md)).
- Scheduled maintenance the decisions promised: `idempotency:purge` hourly,
  `outbox:prune` daily, `audit:verify` daily
  ([ADR-0005](docs/adr/0005-transactional-outbox-inbox.md),
  [ADR-0006](docs/adr/0006-api-idempotency.md),
  [ADR-0014](docs/adr/0014-audit-log-hash-chain.md)).
- A recorded walkthrough of the admin panel and screenshots in the README.
- Query plans captured on the `heavy` profile with other tenants alongside, and
  the release benchmark on the same dataset: ingestion p99 38.6 ms at 22
  million events, plus a first `mixed` run
  ([query plans](docs/query-plans.md), [benchmarks](docs/benchmarks.md)).
- Runbook procedures for every dead-letter reason and for rotating an API key.
- This changelog.

### Changed
- The production image is built on a runtime stage with no compiler, headers,
  Composer or git; pull requests scan it with Trivy before it reaches `main`.
- Tenants in one consumer read are written independently: one tenant's failed
  write no longer holds back or dead-letters the others.
- The ADRs, README and docs were checked against the code and describe the
  finished system.

### Fixed
- Signing in to the panel through its form stored the user's UUID cast to an
  integer, and every page after it failed. The auth provider pointed at the
  framework's skeleton user model.
- An idempotency key never expired: a claim ignored the 24-hour window and
  nothing purged old records.
- Events of a project deleted while they waited in the stream failed the whole
  read on a foreign key; they are now dead-lettered as `project_gone`.
- Caddy could not write its state as the image's non-root user.
- `sim:seed --profile=heavy` ran out of memory on its last stage: the live day
  was built whole before it was sent. It is sent as it is generated.
- A concurrency test compared results in the order processes finished.
- `.env.example` named three ingestion settings nothing read.
- `league/commonmark` upgraded to 2.10.3, past GHSA-3q6v-r5mr-hxv8 (quadratic
  time on crafted GitHub Flavored Markdown) and GHSA-97jj-33gv-5xf9
  (`DisallowedRawHtml` bypass).

### Removed
- The framework skeleton's user model, factory and seeder.

## [0.9.0] - 2026-09-22

M8 — observability.

### Added
- Traces across every asynchronous hop: HTTP → Redis stream → consumer batch
  (linked to the requests it wrote) → outbox → queue → webhook receiver
  ([ADR-0012](docs/adr/0012-trace-context-propagation.md)).
- Metrics exported through OpenTelemetry to the collector, gauges read in one
  process ([ADR-0019](docs/adr/0019-metrics-through-opentelemetry.md)); four
  Grafana dashboards for ingestion, processing, delivery and billing.
- Prometheus alert rules with `promtool` tests, delivered by Alertmanager to
  Mailpit.
- `GET /health/live` and `GET /health/ready`, used by the compose healthchecks.

### Fixed
- The ingestion p99 of 570 ms: a telemetry export ran inside the request. It is
  37 ms now ([benchmarks](docs/benchmarks.md)).
- Telemetry providers rebuilt on every Octane request.
- Counters invisible to `rate()` until a series' second sample.
- Anonymous Grafana viewers turned away from Explore, where the traces are.

## [0.8.0] - 2026-09-11

M7 — simulation, seed profiles and chaos.

### Added
- `sim:seed` with `small`, `demo` and `heavy` profiles and a bulk history
  stage; `sim:traffic`, `sim:chaos` with five scenarios, `sim:time-travel`
  ([ADR-0016](docs/adr/0016-demo-mode-and-seed-profiles.md)).
- `make demo`: the stack, a seeded showcase, a read-only viewer login and live
  traffic in one command; self-service demo tenants that reset from the panel
  and are purged when idle.
- A live-load dashboard in Grafana.

### Fixed
- Tracing switched on everywhere by an `env()` boolean.
- An overlap lock that held for a day after a scheduler restart.
- The simulation client resending throttled usage before `Retry-After`.
- A deadlock when a webhook endpoint was removed during a delivery.

## [0.7.0] - 2026-08-26

M6 — webhooks.

### Added
- Signed webhooks with secret rotation, retries with backoff and jitter, a
  circuit breaker per endpoint, a dead-letter state with replay, and an SSRF
  guard with DNS-rebinding protection
  ([ADR-0011](docs/adr/0011-webhook-delivery.md)).
- `subscription.created` and `subscription.canceled` events next to the
  invoice events; the management API and panel screens for endpoints and
  deliveries.

### Fixed
- The integration event dispatcher ran handlers for only one message per worker.

## [0.6.0] - 2026-08-19

M5 — invoicing and ledger.

### Added
- `billing:close-periods`, invoices built from aggregates with a grace window
  and late lines, finalization with gapless numbering
  ([ADR-0010](docs/adr/0010-period-close-and-invoice-numbering.md)).
- An append-only double-entry ledger enforced by the database
  ([ADR-0008](docs/adr/0008-double-entry-ledger.md)); a fake payment gateway
  behind a port; credit notes, voids and PDFs.
- Invoice screens that show how each line was computed.

## [0.5.0] - 2026-07-25

M4 — billing catalog and subscriptions.

### Added
- Meters, plans with published versions and prices, customers, subscriptions
  with phases, and period arithmetic with month-end clamping.
- A pure-domain pricing calculator for flat, per-unit, graduated and volume
  pricing ([ADR-0007](docs/adr/0007-money-and-decimals.md)).
- The management API and panel screens for the catalog.

## [0.4.0] - 2026-07-15

M3 — usage ingestion.

### Added
- `POST /usage/events` into a Redis stream, a consumer daemon writing to
  partitioned PostgreSQL with aggregates in the same transaction
  ([ADR-0002](docs/adr/0002-partitioning-and-deduplication.md),
  [ADR-0003](docs/adr/0003-redis-streams-ingestion.md),
  [ADR-0004](docs/adr/0004-aggregation-exactly-once-effect.md)).
- Deduplication, backpressure, rejections, reconciliation, partition management.
- The first k6 baseline and captured query plans.

## [0.3.0] - 2026-06-26

M2 — tenancy and the admin shell.

### Added
- Organizations, projects, hashed and scoped API keys, rate limiting
  ([ADR-0013](docs/adr/0013-multi-tenancy.md)).
- The Filament panel with members, roles and demo sign-up
  ([ADR-0015](docs/adr/0015-admin-ui-filament.md),
  [ADR-0017](docs/adr/0017-admin-authentication.md)).

## [0.2.0] - 2026-06-12

M1 — shared kernel.

### Added
- Clock, money and decimals, UUIDv7, the transactional outbox and inbox,
  idempotency keys, a hash-chained audit log, problem+json errors
  ([ADR-0005](docs/adr/0005-transactional-outbox-inbox.md),
  [ADR-0006](docs/adr/0006-api-idempotency.md),
  [ADR-0014](docs/adr/0014-audit-log-hash-chain.md)).
- Design principles held by architecture tests: every abstraction earns its
  place ([ADR-0018](docs/adr/0018-design-principles.md)).

## [0.1.0] - 2026-06-05

M0 — foundation.

### Added
- Laravel with Octane on FrankenPHP, PostgreSQL behind PgBouncer, Redis, docker
  compose, a Makefile, and CI with every quality gate
  ([ADR-0001](docs/adr/0001-modular-monolith.md),
  [ADR-0009](docs/adr/0009-clock-injection.md)).
