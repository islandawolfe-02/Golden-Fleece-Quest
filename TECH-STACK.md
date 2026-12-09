# Tech stack

The main technologies used in Golden Fleece Quest, grouped by layer, with the version where it is pinned and why it was chosen. This is the 2026-12-10 documentation snapshot; package manifests, lockfiles and image recipes in the implementation repositories are authoritative. For how the pieces fit together see [ARCHITECTURE.md](ARCHITECTURE.md); for the decisions behind them see [ADR.md](ADR.md).

The three repositories are `Golden-Fleece-Quest-Web` (browser app and edge proxy), `Golden-Fleece-Quest-Services` (backend services, model, collector) and `Golden-Fleece-GitOps` (deployment). The game is deployed with GitOps to a local minikube cluster on an arm64 MacBook.

## Principles behind the choices

- **Exact pinning.** Every package is pinned to an exact version (no ranges), and lockfiles are committed. Container images are referenced by digest and CI actions by commit SHA.
- **No package without a recorded decision.** A new dependency needs a written decision record explaining the alternatives, the cost and the security posture (see [ADR.md](ADR.md)).
- **Vulnerability scans are a gate.** `dotnet list package --vulnerable --include-transitive` for NuGet, `npm audit` for npm and an image scan for containers. Scan results are tied to their run date and resolved inventories; the recorded passing runs are linked from [PROJECT-STATUS.md](PROJECT-STATUS.md).
- **Small memory footprint.** The cluster runs in about 4.5 GB, so every pod must justify its RAM: unprivileged NGINX, SQLite instead of a database server, tight limits on the log shippers.
- **No new dependency for encryption.** The payload encryption uses the browser's built-in Web Crypto API and .NET's built-in `System.Security.Cryptography`.
- **Dev tools stay out of the product.** Test, mutation and migration tools are never part of a runtime package or an image.

## Frontend

| Technology | Version | Where used | Why chosen |
|---|---|---|---|
| React / react-dom | 19.3.1 | Game UI | Mainstream component model, easy to test and explain |
| TypeScript | 6.0.3 | All frontend code | Static types catch contract drift against the API |
| @tanstack/react-query | 5.108.4 | Server state, retries, cache | Handles loading, error and refetch states without hand-written plumbing |
| motion | 14.14.0 | Phase and morph transitions | Smooth, interruptible animation with reduced-motion support |
| canvas-confetti | 1.9.4 | Win celebration | Tiny, dependency-free effect on its own canvas |
| Vite | 8.4.0 | Dev server and production build | Fast builds, simple static output for NGINX |
| @vitejs/plugin-react | 6.3.0 | Vite React support | Official plugin |
| Tailwind CSS (+ @tailwindcss/vite) | 4.3.5 | Styling and design tokens | Consistent tokens, no runtime CSS cost |
| ESLint | 10.16.0 | Lint | Style gate in CI |
| @eslint/js | 10.0.1 | Lint base rules | Official rule set |
| typescript-eslint | 8.74.0 | Lint for TypeScript | Type-aware rules |
| eslint-plugin-react-hooks | 7.1.1 | Lint | Catches hook misuse |

## Edge

| Technology | Version | Where used | Why chosen |
|---|---|---|---|
| NGINX (unprivileged image), image named `harbour` | digest-pinned image | Serves the static build, routes `/api`, terminates TLS, rate and size limits, request id | One small, well-understood edge; runs as a non-root user |
| TLS with an mkcert certificate | n/a | Browser to harbour | A locally trusted certificate, created by hand and stored as a Kubernetes Secret, never in Git |
| Web Crypto (browser) | built in | Payload encryption on `/api` routes | Defence in depth beyond TLS, with no dependency |

## Backend services

| Technology | Version | Where used | Why chosen |
|---|---|---|---|
| .NET | 10 (`net10.0`) | `game-api`, `session-store`, `hint` | Strong typing, fast minimal APIs, first-class testing |
| ASP.NET Core minimal APIs | 10 | HTTP endpoints | Small, readable endpoint definitions |
| Microsoft.Extensions.Http.Resilience | 10.11.1 | Timeouts, retries with jitter, circuit breaker on outbound calls | A maintained package instead of hand-written retry code |
| Microsoft.AspNetCore.OpenApi | 10.0.12 | OpenAPI document per service | Generated contract, checked by a contract test |
| OpenTelemetry.Extensions.Hosting | 1.19.0 | Tracing and request-id propagation (W3C `traceparent`) | Vendor-neutral tracing |

The three C# services: `game-api` (rules and sessions API), `session-store` (persistence) and `hint` (the adapter in front of the simulated model).

## Data

| Technology | Version | Where used | Why chosen |
|---|---|---|---|
| SQLite | via EF Core provider | Session storage on a persistent volume | No database server to run; fits the memory budget |
| Microsoft.EntityFrameworkCore.Sqlite | 10.0.12 | Data access | Typed access with explicit migrations |
| Microsoft.EntityFrameworkCore.Design | 10.0.12 | Migration authoring (dev only) | Required by the migration tooling |
| dotnet-ef | 10.0.12 | Generates migrations (dev tool) | Correct migration, designer and snapshot files |

The current migrations are additive. Older-image compatibility is checked for the chosen rollback candidate rather than assumed for every historical version.

## Simulated model and collector

| Technology | Version | Where used | Why chosen |
|---|---|---|---|
| Node.js | runtime of the `model` image | Simulated external hint provider (success, validation-failure and timeout modes) | Lets the hint path be tested against a realistic, controllable dependency |
| Python | runtime of the `collector` image | Collector that records telemetry spans for the traced request | Small, readable collector in its own container |
| NGINX egress gateway | digest-pinned image | Only route from `hint` to the model, with a read timeout below the model's deadline | Single audited exit point for outbound traffic |

## Platform

| Technology | Version | Where used | Why chosen |
|---|---|---|---|
| Kubernetes (minikube) | local cluster | Runs every pod on an arm64 MacBook | Real orchestration on a single machine |
| Calico | CNI | Enforces NetworkPolicy (default deny, explicit allow flows) | minikube's default network does not enforce policies |
| Kustomize | 5.8.3 | `base/` plus `overlays/mac/` | Plain YAML with small overlays, no template language |
| kubeconform | 0.8.0 | Schema validation of rendered manifests | Catches malformed manifests before Argo CD sees them |
| Argo CD (app-of-apps) | pinned install | Root application creates one child per component, with sync waves | Pull-based GitOps: Git is the single source of truth |
| Argo CD Image Updater | patched 1.5.1, digest-pinned | Watches six configured `release` images and writes to `image-updates` | Owner opens the PR; reviewed merge to `main` permits deployment |
| GitHub Container Registry (GHCR) | n/a | Public image packages used by this demo | Integrated with Actions; package visibility and billing settings remain account-specific |
| Multi-architecture images | linux/amd64 and linux/arm64 | Managed application and platform images | Manifests and scans cover both architectures; Minikube runs arm64 and native Grafana CI validates amd64 |

## Maintained platform images

The GitOps repository also contains [platform-image recipes and verification notes](https://github.com/islandawolfe-02/Golden-Fleece-GitOps/blob/2899f03da93e5198b2b775b997e8e24c924d9577/images/README.md). NGINX 1.30.8 and Image Updater 1.5.1 retain pinned upstream application binaries while Alpine packages are updated. Fluent Bit 5.2.1 is rebuilt with the features used by the two shippers. Grafana 13.3.2+gfq.1 rebuilds the server with the OpenFGA dependency update and includes a checksum-verified, signed Loki datasource plugin. These are maintained project builds, not unmodified upstream images.

Both architecture scans and scoped runtime controls are recorded in the GitOps repo. A rebuilt image is a new candidate and needs new scans and runtime checks; an earlier result does not clear it. CI uses the HIGH/CRITICAL vulnerability and secret gates without disabling them to accept these candidates. Scanner inventory and runtime coverage limits remain documented with the recipes.

## Observability

| Technology | Version | Where used | Why chosen |
|---|---|---|---|
| OpenTelemetry | 1.19.0 (.NET SDK) | Trace and request-id propagation across services | Standard, no trace store needed |
| Loki | digest-pinned image | Log storage with a 168 h retention and a small volume | Lightweight log store that suits the memory budget |
| Grafana | patched 13.3.2+gfq.1, digest-pinned | Request totals, traffic/latency charts, HTTP-status bars and request-id logs | Uses the existing Loki datasource |
| Fluent Bit sidecars | digest-pinned image | Ship Harbour and egress NGINX access logs to Loki with tight CPU, memory and buffer limits | Minimal-footprint shipping without a daemon on every node |

See [OBSERVABILITY.md](OBSERVABILITY.md).

## CI/CD

| Technology | Version | Where used | Why chosen |
|---|---|---|---|
| GitHub Actions | actions pinned by commit SHA | Build, test, scan, publish | Native to the repos |
| Image scanning | per-image scan in CI | Gate before publish | Rejects findings at the configured severity within the scanned inventory |
| Protected `release` environment | n/a | Rollback and release-tag moves need a reviewer's approval | Human gate on promotion |
| `docker buildx imagetools` | n/a | Rollback retags the `release` tag to a known-good image | Rolls back an image without rebuilding |
| Immutable `vX.Y.Z` tags and concurrency groups | n/a | Release workflows | Prevents overwritten releases and overlapping runs |

## Testing and quality tools

| Technology | Version | Where used | Why chosen |
|---|---|---|---|
| xunit | 2.9.3 | .NET tests | Standard .NET test framework |
| xunit.runner.visualstudio | 3.1.4 | Test discovery | Required by xunit |
| Microsoft.NET.Test.Sdk | 17.14.1 | .NET test host | Required by `dotnet test` |
| Microsoft.AspNetCore.Mvc.Testing | 10.0.12 | In-process API tests against real routes | Real middleware, no mocks of the framework |
| dotnet-stryker (Stryker.NET) | 5.1.0 | Mutation testing, break threshold 70% | Shows tests would notice wrong code |
| Vitest | 5.1.2 | Frontend unit and component tests | Fast, Vite-native |
| jsdom | 31.0.1 | Browser-like test DOM | Component tests without a browser |
| @testing-library/react | 16.3.3 | Component tests | Tests behave like a user |
| @testing-library/dom | 10.4.2 | DOM queries | Role-based queries encourage accessible markup |
| @testing-library/user-event | 14.6.13 | Simulated user input | Realistic interaction |
| @playwright/test | 1.61.0 | End-to-end tests in a real browser | Exercises the encrypted channel for real |
| @axe-core/playwright | 4.14.1 | Accessibility checks | Automated WCAG checks inside the e2e run |

See [TESTING.md](TESTING.md).

## Security primitives

| Primitive | Where used | Why chosen |
|---|---|---|
| ECDH P-256 | Key agreement between browser and `game-api` at session start | Standard curve, supported by Web Crypto and .NET |
| HKDF-SHA256 | Derives separate request and response keys from the shared secret | Key separation from one agreement |
| AES-256-GCM | Encrypts every request and response body as `{ v, iv, ct }` | Authenticated encryption: tampering fails to decrypt |
| Web Crypto API | Browser side | Built in, no dependency |
| `System.Security.Cryptography` | .NET side | Built in, no dependency |

Request authenticated data binds the route, `If-Match` and `Idempotency-Key`, so a captured request cannot be replayed against another route or with other headers. See [SECURITY.md](SECURITY.md).
