# Metered — usage-based billing platform

[![CI](https://github.com/yarosavromachenko/Metered/actions/workflows/ci.yml/badge.svg)](https://github.com/yarosavromachenko/Metered/actions/workflows/ci.yml)
![PHP](https://img.shields.io/badge/PHP-8.4-777BB4)
![Laravel](https://img.shields.io/badge/Laravel-13-FF2D20)
![License](https://img.shields.io/badge/license-MIT-green)

A SaaS that charges by use — API calls, gigabytes, seats — needs a system
behind its pricing page: one that takes in every usage event the product
reports, adds them up per customer, applies the customer's plan, issues the
invoice when the period ends, and tells the company's other systems what
happened. Metered is that system: the backend shape of Stripe Billing, Lago or
Orb, built as a Laravel modular monolith.

For example, a customer on a plan that charges the first 1,000 API calls at
€0.10 and the rest at €0.08 makes 1,500 calls in October. Metered records each
call, and when the period closes it issues an invoice for €140.00 whose line
shows how it was reached:

```
up to 1000: 1000 × 0.1 EUR = 100
over 1000: 500 × 0.08 EUR = 40
total 140.00 EUR, rounded once
```

> **Status: 1.1 — every milestone on the [roadmap](docs/roadmap.md) is done.**
> Usage ingestion through Redis Streams into partitioned PostgreSQL, four
> pricing models, invoices with gapless numbering and an append-only
> double-entry ledger, signed webhooks with retries, a circuit breaker and an
> SSRF guard, a Filament admin panel scoped per tenant, a simulator that keeps
> the demo under live load, and traces, metrics and alerts for all of it.

It exists as a portfolio project with two jobs: **be readable** (a reviewer
understands the architecture in ten minutes) and **be runnable** (`make demo`
gives that reviewer a working admin panel with a system under live load).

![Signing in to the showcase, then the dashboard, usage events, an invoice with its working, webhook deliveries and the live-load dashboard in Grafana](docs/images/admin/walkthrough.gif)

---

## Quick start

```bash
git clone https://github.com/yarosavromachenko/Metered.git metered
cd metered
make demo
```

Docker and Docker Compose are the only requirements — PHP, PostgreSQL and Redis
all run in containers. `make demo` installs dependencies, starts the stack,
seeds a showcase organization — 120 customers, all four pricing models, about
two million usage events over 90 days, invoices paid, late and voided — and
starts a traffic generator, so the dashboards move. It takes a few minutes the
first time. If something on the machine already holds a port, set `APP_PORT`
(or `GRAFANA_PORT`, `WEBHOOK_RECEIVER_PORT`, `MAILPIT_WEB_PORT`) in `.env`.

| What | Where |
|---|---|
| Admin panel | <http://localhost:8080/admin> — sign in as `demo@metered.test` / `metered-demo` to look around the showcase (read-only), or **sign up**: you get a tenant of your own, seeded in seconds, that you can break and reset |
| API | <http://localhost:8080/api/v1> — a key is issued in the panel under API keys |
| Grafana | <http://localhost:3000> — dashboards for ingestion, processing, delivery and billing, the live load, and traces from Tempo under Explore |
| Prometheus | <http://localhost:9090> — the metrics behind the dashboards and the alert rules' state |
| Alertmanager | <http://localhost:9093> — firing alerts; they arrive as email in Mailpit |
| Horizon | <http://localhost:8080/horizon> — queue throughput, failed jobs, retries |
| Mailpit | <http://localhost:8025> — every message the application sends, caught locally |
| Webhook receiver | <http://localhost:8089> — a stand-in for a tenant's system: what the webhooks delivered, and whether each signature checks out |

| | |
|---|---|
| ![Invoice with the working behind each line](docs/images/admin/invoice.png) | ![Webhook deliveries to the demo receiver's five behaviours](docs/images/admin/webhook-deliveries.png) |
| ![The panel's dashboard](docs/images/admin/dashboard.png) | ![Grafana live-load dashboard](docs/images/admin/grafana-live.png) |

`make demo-reset` deletes every demo tenant and seeds the showcase again.
`make up` starts the stack without demo data, and `make check` runs every gate
CI runs.

Everything runs on the machine in front of you: nothing is hosted, no message
leaves the host, and the only account you create is in your own copy.
`make help` lists every other entrypoint.

## What it does

- **Ingests** usage events at high rate: authenticate → validate shape → `XADD`
  to a Redis Stream → `202 Accepted`. The hot path never touches the database.
- **Aggregates** them exactly-once-in-effect: a consumer daemon batch-inserts
  into a partitioned table with `ON CONFLICT DO NOTHING RETURNING`, and updates
  pre-aggregates in the same transaction using only the rows that were actually
  inserted.
- **Prices** usage with four models — flat fee, per unit, graduated, volume —
  in a pure domain calculator with no framework and no `float`.
- **Closes billing periods** on the subscription's anchor date (with month-end
  clamping: 31 Jan → 28 Feb), issues invoices with gapless numbering, and books
  double-entry ledger transactions that can only be appended.
- **Delivers webhooks** with HMAC signatures, secret rotation, exponential
  backoff with jitter, a circuit breaker per endpoint, a dead-letter queue with
  replay, and an SSRF guard.
- **Explains itself**: OpenTelemetry traces carry across every asynchronous
  hop — a request's trace follows the outbox, the queue and the webhook to the
  receiver, and each consumer batch links back to the requests it wrote.
  Metrics feed four Grafana dashboards and alert rules tested with `promtool`.

## Architecture

Modular monolith, four layers per module, dependency rules enforced in CI by
Deptrac and Pest Arch. From the outside:

```mermaid
flowchart LR
    Dev["Tenant's backend"] -->|usage events, REST| M[Metered]
    Ops["Operator"] -->|admin panel| M
    M -->|signed webhooks| Dev
    M -->|traces, metrics| O["Grafana stack"]
```

And inside, the path of a usage event:

```mermaid
flowchart TD
    C[API client / sim:traffic / k6] -->|POST /api/v1/usage/events| API[Octane API]
    API -->|XADD pipeline| RS[("Redis Stream<br/>redis-usage")]
    API -->|202 Accepted| C
    RS -->|XREADGROUP batch| W[usage:consume daemon]
    W -->|bulk INSERT ON CONFLICT + aggregates, one tx| PG[(PostgreSQL, partitioned)]
    SCH[Scheduler] --> BJ[billing:close-periods]
    BJ -->|invoice + ledger + outbox, one tx| PG
    PG -->|outbox:relay SKIP LOCKED| Q[Horizon]
    Q --> WH[Webhook delivery]
    WH -->|HTTPS + HMAC| CE[Customer endpoint]
    ADM[Filament admin] -->|read models| PG
    ADM -->|commands| BJ
```

```
src/
├── Shared/       Clock, Money, UUIDv7, Outbox, Inbox, Idempotency, Audit, Tracing
├── Tenancy/      Organizations, projects, API keys, scopes, rate limiting
├── Usage/        Ingestion, stream consumer, partitions, aggregation, reconcile
├── Billing/      Meters, plans, prices, customers, subscriptions, pricing calculator
├── Invoicing/    Period close, invoices, ledger, credit notes, payments, PDF
├── Webhooks/     Endpoints, signing, delivery, retries, DLQ, circuit breaker
├── Admin/        Filament panel shell, cross-module dashboards
└── Simulation/   Dev-only: seeding, traffic, chaos, time travel
```

Full detail: [`docs/architecture.md`](docs/architecture.md). Every non-obvious
decision has an ADR in [`docs/adr/`](docs/adr/).

## What is interesting to read first

These three are the ones worth ten minutes:

1. `src/Billing/Domain/Pricing/` — the pricing calculator. Pure domain, table-driven
   tests on every tier boundary, no framework in sight.
2. `src/Usage/Infrastructure/Stream/` — the consumer daemon: consumer groups,
   `XPENDING` + `XCLAIM` for stuck messages, dead-letter stream, graceful SIGTERM shutdown.
3. `src/Shared/Infrastructure/Outbox/` — transactional outbox with
   `SELECT ... FOR UPDATE SKIP LOCKED` relay and the inbox that makes consumers
   idempotent.

Also worth a look: [`tests/Concurrency/`](tests/Concurrency), where the
claims about races are settled by real parallel processes rather than by
assertion, and [`tests/Architecture/`](tests/Architecture) with the two Deptrac
configurations beside it.

## Quality gates

`make check` runs exactly what CI runs:

| Gate | Tool |
|---|---|
| Style | Pint (`per` preset), Rector dry-run |
| Static analysis | Larastan level `max`, **no baseline** |
| Architecture | Deptrac (layers + module boundaries), Pest Arch |
| Tests | Pest: unit, feature, integration (real PostgreSQL/Redis), concurrency (`spatie/fork`), time-travel (`MockClock`), contract |
| Coverage | ≥ 85% on `src/`, ≥ 90% on `Domain` |
| Mutation | Pest's mutation testing on the five `Domain` layers: score ≥ 85 |
| Alerts | `promtool` config check and rule unit tests, `amtool` config check (`make alerts-test`) |
| Security | Trivy (filesystem + image); `composer audit` weekly and as a warning on pull requests ([ADR-0021](docs/adr/0021-advisory-audit-schedule.md)); updates by hand, no Dependabot version updates ([ADR-0022](docs/adr/0022-manual-dependency-updates.md)) |

Thresholds are never lowered to make a build pass — see
[`docs/engineering-guidelines.md`](docs/engineering-guidelines.md).

## Trade-offs and what is deliberately not here

- `202 Accepted` means "durably in Redis", not "in PostgreSQL". With
  `appendfsync everysec` a Redis crash can lose up to ~1s of events. Kafka and
  direct database writes were considered — ADR-0003.
- Event deduplication is guaranteed within a TTL window (Redis) plus an exact
  `(project_id, event_id, occurred_at)` match in PostgreSQL. A duplicate sent
  with a different `occurred_at` is not caught by the database — ADR-0002.
- No real payment provider: `FakePaymentGateway` behind a port.
- No usage-threshold webhook. Five events are delivered — subscriptions starting
  and ending, invoices finalized, paid and voided; thresholds per customer and
  meter were cut as the roadmap allows (assumptions, 32).
- No proration. A plan change takes effect at the end of the current period, so
  every period is billed on one version; an immediate change with prorated fees
  was M5's stretch goal and the first thing the roadmap cuts.
- No prepaid credit and no write-offs: the ledger has receivables, revenue and
  cash, and an invoice is paid or voided by a credit note (assumptions 27–28).
- Usage that reaches a subscription's final period after its last invoice is
  kept and reconciled, but not billed: there is no next invoice to carry it
  (assumptions, 26).
- No tax calculation, no currency conversion, no dunning, no SSO.
- No log aggregation. Logs are JSON on stdout, each line stamped with its
  `trace_id` and `span_id`, read with `docker compose logs`; Loki would be one
  more service in a stack that already runs sixteen.
- The demo is local only. There is no hosted instance to abuse or to pay for.
- No Kubernetes manifests. The demo is `docker compose`, and manifests nothing
  runs in CI would drift from it unseen. The image is ready for an
  orchestrator: separate liveness and readiness endpoints, a non-root user and a
  `HEALTHCHECK`.
- No PostgreSQL row-level security. Tenant isolation is row scoping in the
  repositories, the panel's session scope, and composite foreign keys in the
  schema — RLS was a stretch goal for defence in depth and did not land — ADR-0013.
- Admin members are read-only: roles are enforced everywhere, but there is no
  screen to invite somebody or change their role.
- Inbox rows are never pruned. Published outbox rows go after a week and
  idempotency records after a day, but an inbox row may only go once no copy of
  its message can be delivered again, and nothing tracks that — ADR-0005.
- No password reset. There is no mail infrastructure behind one, and the demo
  sign-up says so on the form.
- Amounts are stored as 64-bit integers of minor units. A period whose total
  would pass about 9.2 × 10^18 of them cannot be invoiced, and the
  subscription's later periods wait behind it (assumptions, 55).
- Authentication is not rate limited. The per-key limit applies once a key is
  known; a well-formed token with an unknown prefix costs one indexed lookup in
  PostgreSQL, and misses are not cached (assumptions, 56).
- A webhook attempt's DNS lookup is not bounded by the delivery's lease. Only a
  resolver whose three nameservers all time out outlasts the 60 seconds, and
  then a second worker may send the same delivery — at least once, as
  receivers already expect (assumptions, 57).

## Documentation

| | |
|---|---|
| [`docs/architecture.md`](docs/architecture.md) | C4 context and container diagrams, data flows, layering |
| [`docs/engineering-guidelines.md`](docs/engineering-guidelines.md) | The rules this codebase is held to, and how CI enforces them |
| [`docs/domain.md`](docs/domain.md) | Glossary, invariants, state machines |
| [`docs/adr/`](docs/adr/) | Architecture decision records |
| [`docs/api.md`](docs/api.md) | API surface + generated OpenAPI |
| [`docs/admin-ui.md`](docs/admin-ui.md) | Filament panel structure and boundaries |
| [`docs/demo.md`](docs/demo.md) | How the demo dataset and demo mode work |
| [`docs/webhooks.md`](docs/webhooks.md) | Signature format, retries, verification examples |
| [`docs/testing.md`](docs/testing.md) | Test strategy and how to run each level |
| [`docs/benchmarks.md`](docs/benchmarks.md) | Method and measured numbers |
| [`docs/observability.md`](docs/observability.md) | Metrics, traces, dashboards |
| [`docs/runbook.md`](docs/runbook.md) | Operational procedures |
| [`docs/roadmap.md`](docs/roadmap.md) | Milestone status |
| [`CHANGELOG.md`](CHANGELOG.md) | What each release added, changed and fixed |

## License

MIT — see [`LICENSE`](LICENSE).
