# AGENTS.md — Labs64.IO :: Tests

Guidance for AI agents working in this repository. Read this before making changes.

## What this is

Black-box, API-edge integration & regression suite for the Labs64.IO ecosystem, built with Robot Framework. It is deliberately slim: one `resources/<module>.resource` + `tests/<module>/` pair per covered module, no test framework abstraction beyond what Robot Framework itself provides. Don't add a plugin system, a DSL, or a generic "test runner" layer — this suite grows by adding another module folder, not by adding infrastructure.

## Contract-first, always

This repository holds the shared keywords (`resources/`), the generated auth suite and the cross-module e2e flows. A module's own suites live in its repository under `labs64.io-<module>/tests/e2e/` (see "Structure per module"); the rules below apply to them equally.

Every test must map to an operation that actually exists in the module's OpenAPI spec (e.g. `labs64.io-auditflow/auditflow-api/src/main/resources/openapi/openapi-audit-v1.yaml`). Before writing or updating a test:

1. Read the module's OpenAPI spec — its `paths` are the only endpoints that exist. Do not guess at conventional-sounding endpoints (`/health`, `/events`) that "should" exist — this suite previously drifted this way (auditflow tests targeted a `GET /events` query endpoint that was never in the contract; AuditFlow is a router with no query API by design, see its `AGENTS.md`).
   One exception is deliberate: AuditFlow's DLQ operator endpoint (`/actuator/dlq/<tenantId>`, DEVELOPERS.md "Observability" endpoint table) is an actuator, not part of the OpenAPI contract. `resources/auditflow.resource` calls it because it is the only way an edge client can see what was dead-lettered, and `dlq_admin.robot` tests it against `DlqEndpoint`'s documented behaviour. Don't read it as licence to test other undocumented endpoints.
2. Read each operation's `auth` block under `x-labs64` (`public: true`, or `tenant: true` + `scopes: [...]`) — this is the same block the commons `OpenApiAuthPreprocessor` reads to generate the Cerbos policies, and it is the source of truth for what the auth/authz matrix in `authz.robot` should assert.
3. Use the `test-suite-steward` skill (workspace-level `.agents/skills/test-suite-steward/`) to diff existing tests against the current spec and scaffold the matrix — it automates steps 1–2, and also covers running and auditing the suite more broadly.

## Generated auth-enforcement suite (do not hand-edit)

`tests/common/auth_enforcement.robot` is **generated** by `scripts/generate_auth_enforcement_suite.py`
from every module's `auth` blocks under `x-labs64`, one case per protected operation, each calling the operation at
the gateway edge with no credentials and asserting 401/403. Regenerate (`just generate-auth-suite`) and commit
after any spec change; CI runs `just check-auth-suite`, which fails when the committed suite has drifted — an
operation that declares an `auth` block without a generated test is precisely the gap this catches.

This is the edge half of the guarantee. Each backend separately proves it fails closed in its own
`AuthEnforcementContractTest` (built on `AuthEnforcementContract` + `ModulePepHarness` in commons).
Both layers must hold: the edge is where authorization is enforced, the backend is what survives a
misrouted request. Don't hand-write edge cases that duplicate the generated ones — extend the
generator, or add the *scope*-level cases (wrong scope, right scope) that it deliberately leaves to
each module's `authz.robot`.

## Running tests

`just` wraps the `robot` invocations documented in `README.md` (venv setup, tag filters, output
to `results/`) — `just` lists every recipe by group (`tests`, `psp stub`, `quality gates`); `just smoke`,
`just regression`, `just test-module <name>` and `just open-log` are the common ones. From the workspace the same
recipes are `just tests <recipe>`. It's a thin wrapper, not a framework layer: every recipe still shells out to plain
`robot` — see "What NOT to do" below. The justfile follows the ecosystem convention
(`labs64.io-docs/development/justfiles.md`): a new recipe goes in `just/<group>.just`.

Run `just ci` before claiming a suite change works: it is what the pull-request check (`static-checks`) runs, step for
step. It checks the generated auth-enforcement suite (`just check-auth-suite`) and runs `just dryrun`, which is
`robot --dryrun` over every suite: no cluster, no requests, seconds — and it resolves every keyword and `Resource`
import, which is the check that catches a test calling a keyword no resource file defines. That has
shipped here before (`payment_flow.robot` against `resources/payment_gateway.resource`) and
cost a full nightly provision to discover, as two failures indistinguishable from real ones.

## Gateway edge only

All base URLs point at the Traefik and Auth Gateway edge (`http://gateway.localhost/<module>/api/v1`), never a backend port directly. Cerbos authorization is enforced at the gateway; backends trust gateway-supplied `X-Auth-*` headers and in the `local` profile may even fall back to a default tenant. Hitting a backend directly makes an authz test meaningless — it would pass or fail regardless of the token.

## Minting provider-neutral test tokens

`resources/common.resource` provides `Get OIDC Token` / `Create Session With Scope` for both
local identity profiles, selected by `IDENTITY_PROVIDER=mock|keycloak` (default: `mock`). The mock
provider echoes literal scopes. Keycloak's declarative realm exposes the same contract through a
`local-test` client with optional client scopes and dedicated clients for tenant personas
(`auditflow-regression`, `auditflow-regression-quota`, `auditflow-tenant-2`). A test can therefore
request **exactly** the scope set it needs (for example `audit-event:read`) and keep the same
401/403/200 assertions under either issuer. Prefer this over a broad static `API_TOKEN` whenever a
test must distinguish scopes.

## Structure per module

```
labs64.io-tests/
  resources/<module>.resource # session/keyword helpers, one file per module (shared)
  tests/common/               # generated auth suite + cross-module e2e flows only
labs64.io-<module>/           # sibling checkout — must sit next to labs64.io-tests
  tests/e2e/
    smoke.robot               # fast, critical-path only — runs on every PR
    authz.robot               # auth/authz matrix: unauthenticated, wrong scope, correct scope
    <feature>.robot           # additional functional regression, only as needed
```

Each module suite imports its keywords with `Resource ../../../labs64.io-tests/resources/<module>.resource`,
which is why the checkout directory name matters. Never add `tests/<module>/` here: a module's suites
live with its code (this suite once did the other way round and was split out), and the `justfile` and CI
only collect `tests/` plus each module's `tests/e2e/`.

Don't create a file per HTTP verb or per tiny variation — group related test cases into the smallest number of files that stay readable. `authz.robot` in particular should read as a matrix: one test case per (auth state × scope) combination that matters, not one file per endpoint.

## Tag taxonomy

See `README.md` for the full table. The tags that matter most when writing a new test: `smoke` (PR-gating, keep fast and few), `regression` (full suite), `auth`/`tenant-isolation` (authz matrix cases). Every test needs at least one of `smoke` or `regression`.

Tag every case for a module whose images have never been published `not-ga` (currently Checkout — see `README.md`'s Tag Taxonomy note), so `smoke`/`p0`/`regression` can `--exclude not-ga` instead of gating on a 503 that no fix can turn green. For the generated `tests/common/auth_enforcement.robot`, set `not_ga=True` on the module's entry in `scripts/generate_auth_enforcement_suite.py` and regenerate — don't hand-edit the generated file.

## Adding a new module

1. Confirm the module has a real OpenAPI spec and check its `AGENTS.md` for base path / port conventions.
2. Add `resources/<module>.resource` following the pattern in `auditflow.resource` or `payment_gateway.resource` (session helpers + one keyword per operation you'll test).
3. Add `smoke.robot` and `authz.robot` in the module repository's `tests/e2e/`, importing the resource from step 2.
4. Add `../labs64.io-<module>/tests/e2e/` to the robot data sources in every job of
   `.github/workflows/labs64io-regression-suite.yml` and to `ALL_TESTS` in the `justfile`
   (there is no build matrix — each job passes the suite paths to one `robot` call). If
   the module ships a container image, add it to `scripts/mirror_edge_images.sh` and give
   its CI an `edge-image` job (`mode: edge`, gated on a green master build) — the nightly
   job deploys `:edge` images and builds nothing.
5. Add the module to `README.md`'s repository structure and P0 coverage table if applicable.

## Local-only pod-log corroboration (explicit exception)

Tests tagged `local-k8s-only` may corroborate an HTTP assertion against `kubectl logs` in two
narrow cases: auth/authz enforcement, and a cross-service delivery probe where the receiving
service deliberately has no read API. Current examples are the Auth Gateway's Cerbos decision log
and AuditFlow delivery identified by a caller-supplied `correlationId`. This is an explicit
exception to "Gateway edge only" above for effects a pure HTTP client cannot observe.

A third, related case is what a module *receives* from the gateway (RFC_03 Principle 1: the trusted `X-Auth-*`
headers, never the caller's `Authorization`). No log shows it, so `tests/common/e2e/gateway_headers.robot` starts a
header-echo backend (`resources/header-echo.yaml`) behind a route that copies AuditFlow's real filter chain at run
time (`scripts/header_echo_route.py`), asserts on the headers the echo saw, and removes everything by label. It is
`local-k8s-only` and follows the rules below; the requests still go through the gateway edge.

Rules for this exception, enforced in `resources/common.resource` / `resources/auditflow.resource`:

- Every such test calls `Skip Unless Local Kubernetes` first, which skips (never fails) unless
  the active kubectl context exactly matches the pinned local k3d dev cluster
  (`k3d-labs64io`) — so CI (no kubectl context) always skips them silently.
- They are corroborating, never primary — the paired HTTP-status test case is still the actual
  contract check; the log assertion adds confidence, it doesn't replace the assertion.
- A cross-service delivery probe must use a unique correlation identifier and polling, remain
  `local-k8s-only`, and assert only the receiving service's processing log. It must not inspect
  RabbitMQ, a database, or another implementation detail.
- Don't extend this pattern to ordinary functional tests. It exists only where a load-bearing
  enforcement or delivery effect is otherwise invisible to a black-box client.

## What NOT to do

- Don't hardcode credentials — use `Get OIDC Token`/`Create Session With Scope`, or the `API_TOKEN` env var as a fallback.
- Don't assert against RabbitMQ, a database, or internal infrastructure. The only exception is
  the narrowly scoped `local-k8s-only` log corroboration described above.
- Don't add a query/store test against AuditFlow's own API — it doesn't have one, and never will (settled architecture decision).
- Don't scaffold coverage for every CRUD permutation of every endpoint up front — start with smoke + authz, add functional regression only for flows that have actually broken or are genuinely load-bearing (e.g. the payment-provider lifecycle).

## Working rules for every change

- Judge the change against the **Quality bar for every change** in `labs64.io-workspace/AGENTS.md` (stability of the ecosystem, no regression, no network surprises, performance, HA and resilience, testability, maintainability), and say in the pull request how each applies, or why it does not.
- Every pull request is assigned to its author and added to the `Labs64.IO` GitHub Project (`labs64.io-workspace/AGENTS.md`, "Pull requests").
- Before you push: `just ci` (the generated auth suite is current, every suite dry-runs); a suite change is only claimed to work after it has run against a real cluster (`just smoke`, `just regression`).
