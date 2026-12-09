# Architecture decision records

This page is an overview of the recorded decisions and their current implementation. The linked source records and implementation files are authoritative for their recorded revision. It summarises the architecture decisions behind Golden Fleece Quest: a browser game (React and TypeScript), a backend of five services (three of them in C#), and a GitOps deploy repository that runs everything on a local Kubernetes cluster (minikube). For the system as a whole see [ARCHITECTURE.md](ARCHITECTURE.md); for the stack, security, testing and observability views see [TECH-STACK.md](TECH-STACK.md), [SECURITY.md](SECURITY.md), [TESTING.md](TESTING.md) and [OBSERVABILITY.md](OBSERVABILITY.md). The project overview is in [README.md](README.md).

## What an ADR is

An architecture decision record (ADR) is a short note that captures one significant decision: the problem, the options weighed, what was chosen and what it costs. Records are kept so that a later reader can see why the system looks the way it does, not only what it does. A decision is never edited away; if it changes, an amendment or a new ADR says so.

Each section below uses the same format:

- **Context**: the forces and constraints behind the decision.
- **Decision**: what was chosen.
- **Options considered**: the main alternatives, briefly.
- **Consequences**: what the decision costs, gains and constrains.

Number 0012 was never used. The numbering has a gap and nothing is missing.

## Status of all ADRs

| ADR | Title | Area | Status |
|---|---|---|---|
| [0001](#adr-0001-deploy-route-pull-based-gitops-with-argo-cd-image-updater) | Deploy route: Argo CD Image Updater with promotion controls | delivery | Accepted |
| [0002](#adr-0002-nginx-as-the-single-entry-point) | Reverse proxy as the single entry point | edge | Accepted |
| [0003](#adr-0003-enforced-egress-gateway-for-the-hint-path) | Enforced egress gateway for the hint path | security | Accepted |
| [0004](#adr-0004-frontend-liveliness-libraries) | Frontend liveliness libraries | tooling | Accepted |
| [0005](#adr-0005-https-for-the-apis) | HTTPS for the APIs | security | Accepted |
| [0006](#adr-0006-backend-resilience-tracing-and-openapi-packages) | Backend resilience, tracing and OpenAPI packages | resilience | Accepted |
| [0007](#adr-0007-move-safety-with-a-session-version-and-an-idempotency-key) | Move safety: session version and idempotency key | resilience | Accepted |
| [0008](#adr-0008-enhanced-treasure-hunt-boards) | Enhanced treasure-hunt boards | game | Accepted |
| [0009](#adr-0009-ship-edge-logs-to-loki-with-a-fluent-bit-sidecar) | Ship edge logs to Loki with a Fluent Bit sidecar | observability | Accepted |
| [0010](#adr-0010-board-constants-and-computed-move-budget) | Board constants and computed move budget | game | Accepted |
| [0011](#adr-0011-a-dedicated-deploy-repository-kustomize-and-app-of-apps) | A dedicated deploy repository (Kustomize, app-of-apps) | delivery | Accepted |
| [0013](#adr-0013-extend-the-supplied-source) | Extend the supplied source | tooling | Accepted |
| [0014](#adr-0014-dev-and-test-only-tooling-for-the-services-repository) | Dev and test only tooling for the services repository | tooling | Accepted |
| [0015](#adr-0015-mutation-testing-with-strykernet) | Mutation testing with Stryker.NET | tooling | Accepted |
| [0016](#adr-0016-frontend-build-test-and-lint-tooling) | Frontend build, test and lint tooling | tooling | Accepted |
| [0017](#adr-0017-tooling-and-third-party-images-for-the-deploy-repository) | Tooling and third-party images for the deploy repository | tooling | Accepted |
| [0018](#adr-0018-a-crash-ends-the-voyage-on-generated-boards) | A crash ends the voyage on generated boards | game | Accepted |
| [0019](#adr-0019-application-layer-payload-encryption) | Application-layer payload encryption | security | Accepted |

## Decision map

```mermaid
flowchart TD
  A0001["0001 Deploy route<br/>Image Updater"] --> A0011["0011 Deploy repo<br/>Kustomize, app-of-apps"]
  A0011 --> A0017["0017 Deploy repo tooling"]
  A0011 --> A0003["0003 Egress gateway"]
  A0002["0002 NGINX edge"] --> A0005["0005 HTTPS"]
  A0002 --> A0009["0009 Log shipping"]
  A0005 --> A0003
  A0005 --> A0019["0019 Payload encryption"]
  A0006["0006 Resilience packages"] --> A0003
  A0006 --> A0007["0007 Version and idempotency"]
  A0007 --> A0019
  A0013["0013 Extend supplied source"] --> A0008["0008 Boards"]
  A0008 --> A0010["0010 Constants and budget"]
  A0010 --> A0018["0018 Crash rule"]
  A0013 --> A0014["0014 Services tooling"]
  A0014 --> A0015["0015 Mutation testing"]
  A0004["0004 Frontend libraries"] --> A0016["0016 Frontend tooling"]
  A0002 --> A0016
  A0009 --> A0017
```

---

## Delivery

### ADR 0001: Deploy route: pull-based GitOps with Argo CD Image Updater

Source: [recorded ADR](https://github.com/islandawolfe-02/Golden-Fleece-GitOps/blob/2899f03da93e5198b2b775b997e8e24c924d9577/adr/0001-deploy-route-pull-based-gitops.md).

**Context.** The application must reach a cluster running on a personal machine that hosted CI runners cannot reach. The application repository is public, and there must be no deployment token stored in it. The promotion of images must stay tightly controlled.

**Decision.** Pull-based delivery. CI publishes images to the container registry. Argo CD Image Updater, a controller inside the cluster, watches the registry and writes the new image digest back to Git; Argo CD pulls it. Controls:

- Promotion is deliberate: a version tag (`vMAJOR.MINOR.PATCH`) exists only for a published release, after tests and the vulnerability gate pass. Other builds carry a commit-hash tag and are ignored by the updater.
- The digest is pinned in Git, not the mutable tag. A moving `release` tag plus a digest strategy is the basis of rollback.
- Write-back goes to a separate branch. `main` is protected and needs a pull request with passing checks, so nothing reaches the cluster until it is merged.
- The updater's Git write credential is an SSH deploy key limited to the deploy repository, created by hand as a Kubernetes Secret and rotated every 90 days or at once after a suspected leak.

**Options considered.** (1) Dispatch from CI with a token: simple, but puts a credential in the public repository. (2) Image Updater: chosen. (3) A self-hosted runner applying with `kubectl`: rejected, because a pull request from a public repository could run code on the host and the path bypasses Git history and drift correction. (4) A classroom release script only: weak GitOps evidence. Flux image automation was skipped to avoid a second GitOps engine on a small cluster.

**Consequences.** No deploy credential in the application repository; Git holds every promotion and every rollback. Cost: one extra controller pod, a harder story to explain than a dispatch, and promotion latency of minutes. Rollback is a Git revert or a pin to an earlier digest, never an edit of the live cluster.

### ADR 0011: A dedicated deploy repository, Kustomize and app-of-apps

Source: [recorded ADR](https://github.com/islandawolfe-02/Golden-Fleece-GitOps/blob/2899f03da93e5198b2b775b997e8e24c924d9577/adr/0011-new-deploy-repo-for-p5-kustomize-app-of-apps.md).

**Context.** An earlier deploy repository was built around a renderer that writes a generated JSON list, a fixed resource whitelist and three namespaces per installation. Extending it for this system (network policies, sidecars, five namespaces, an image-updater overlay) would change shared code and make the desired state harder to read.

**Decision.** A new repository, `Golden-Fleece-GitOps`, written as plain Kustomize YAML: a `base/` per component, one overlay per installation and an app-of-apps root application. Together with the code repositories this gives three repositories in total: `Golden-Fleece-Quest-Web`, `Golden-Fleece-Quest-Services` and `Golden-Fleece-GitOps`. Further decisions recorded with it:

- A fresh cluster with a network-policy-enforcing CNI (Calico) and a pinned, trimmed Argo CD install.
- Image Updater is itself an Argo application managed by this repository.
- Log sidecars mount the log volume read-only.
- Repositories can go private later; read credentials for Argo are then created by hand and are never in Git.
- Service split B (three C# services) is recorded here.

**Options considered.** Extend the old repository (one repo, but shared-code risk and unreadable generated output) versus a new Kustomize-native repository (chosen). Application layout: a monorepo plus deploy repo, or one repo per component group; three repositories was chosen.

**Consequences.** Readable, reviewable desired state with one failing check per policy rule. Cost: one more repository to maintain and a one-off bootstrap (apply `bootstrap/`, then create the TLS and deploy-key Secrets); after that every change is a pull request.

### ADR 0017: Tooling and third-party images for the deploy repository

Source: [recorded ADR](https://github.com/islandawolfe-02/Golden-Fleece-GitOps/blob/2899f03da93e5198b2b775b997e8e24c924d9577/adr/0017-tooling-and-third-party-images-for-the-deploy-repo.md).

**Context.** The deploy repository needs checks (render, schema, policy, digest) and runs about seven third-party images that no application repository builds. Every tool must be pinned and scanned.

**Decision.** Small tested scripts in bash and Python (PyYAML is the only Python dependency) plus the `kustomize` and `kubeconform` binaries, downloaded at exact versions and verified against SHA-256 values in a lock file. Images are pinned by digest and scanned with Trivy on pull requests and weekly; a high or critical finding fails the job. Every policy rule has one failing fixture and one passing manifest.

**Options considered.** A policy engine such as conftest or Kyverno (a second language to explain); a ready-made linter such as kube-linter (does not know the project's own rules); Python standard library only (no YAML parser, so fragile text parsing).

**Consequences.** One readable dependency and a handful of pinned tools; the rules the project cares about (allowed projects, network-flow matrix, image allow-list) are checked directly. Reversing it means rewriting the rules in another language, which is why it is recorded.

---

## Edge and security

### ADR 0002: NGINX as the single entry point

Source: [recorded ADR](https://github.com/islandawolfe-02/Golden-Fleece-GitOps/blob/2899f03da93e5198b2b775b997e8e24c924d9577/adr/0002-api-gateway-reverse-proxy.md).

**Context.** With several services the browser would need one origin and port per service. A reverse proxy gives one origin, can create a request id, limit size and rate, and terminate TLS. It must stay thin and never hold game rules.

**Decision.** NGINX, in an image called harbour, serves the React build and proxies `/api`. It creates or sanitises `X-Request-Id`, forwards `traceparent`, applies rate and size limits and terminates TLS (ADR 0005). Its logs reach Loki through ADR 0009.

**Options considered.** No gateway (more CORS and ports, no showcase); YARP or Ocelot (an extra .NET pod and packages); Envoy (heavier to read); Kubernetes Ingress or Gateway API (extra addon pods and wider permissions).

**Consequences.** One origin, one small image, no business logic at the edge. Cost: an extra hop and a single point of failure at one replica; the configuration is not C#, so the backend showcase lives in the services. Replacing NGINX later would reopen ADR 0005 and ADR 0009.

### ADR 0003: Enforced egress gateway for the hint path

Source: [recorded ADR](https://github.com/islandawolfe-02/Golden-Fleece-GitOps/blob/2899f03da93e5198b2b775b997e8e24c924d9577/adr/0003-egress-gateway-for-hint-path.md).

**Context.** The only outbound path is from the hint service to a simulated model. The pattern companies use for outside providers is a gateway that owns the destination allowlist, timeouts, limits and audit log. A gateway is real only if nothing can bypass it.

**Decision.** An NGINX egress gateway in its own namespace, plus Calico network policies in Git that allow the hint pods to reach only the gateway, and the gateway to reach only the model. The model runs as its own pod in its own namespace to mimic an outside provider. The gateway provides: a single allowed destination (everything else gets 403), connect and read timeouts shorter than the model's own deadline (so a slow model gives a gateway 504 and the hint service falls back), no retries (retry lives in one place, the C# policy), an outbound rate limit and body cap, request-id pass-through and a JSON audit log shipped to Loki.

**Options considered.** NGINX gateway (chosen); Envoy; Squid as a forward proxy; a C# YARP service; Istio ambient (recorded as a future upgrade: it would add automatic mTLS but does not fit the memory budget of an 8 GB machine); Cilium (a different CNI, not used).

**Consequences.** The bypass attempt is blocked by policy and the 403 and timeout paths are observable. Cost: at least two extra pods and a CNI that enforces policy. The policies are declared in Git and proven by a probe on the cluster.

### ADR 0005: HTTPS for the APIs

Source: [recorded ADR](https://github.com/islandawolfe-02/Golden-Fleece-GitOps/blob/2899f03da93e5198b2b775b997e8e24c924d9577/adr/0005-https-for-the-apis.md).

**Context.** All traffic was plain HTTP. No secret material may live in Git.

**Decision.** TLS ends at NGINX with a certificate from a local CA (mkcert) for `localhost` and `127.0.0.1`. The Kubernetes TLS Secret is created by hand and is never in Git. Inside the cluster traffic is plain HTTP, restricted by network policy. HSTS is sent with a short max-age and no `includeSubDomains` or `preload`, because browsers ignore ports and a long HSTS would force HTTPS on every other localhost service.

**Options considered.** (a) mkcert at NGINX: chosen. (b) cert-manager with a self-signed issuer (extra pods and cluster-scoped objects). (c) Sealed Secrets (a controller for one certificate). (d) mTLS or a mesh (too heavy for the memory budget).

**Consequences.** Smallest and clearest option, no extra pods, a trusted lock icon. Cost: one deliberate non-GitOps step (the Secret) and manual renewal. Network policy becomes a managed resource kind. ADR 0019 adds encrypted game bodies between browser and game-api; the handshake itself relies on TLS to the edge and restricted internal routing.

### ADR 0019: Application-layer payload encryption

Contract and implementation: [secure API endpoints](https://github.com/islandawolfe-02/Golden-Fleece-Quest-Services/blob/328f1f8b00d88e6e32b123d99b25d8d64afadc21/docs/api-endpoints.md).

**Context.** TLS ends at the edge, so the hop from harbour to `game-api` is plain HTTP guarded only by a network policy. The aim is a security showcase: request and response bodies stay encrypted from the browser to `game-api`. It is an extra feature on top of TLS, not a replacement and not needed for any acceptance criterion.

**Decision.** A handshake followed by authenticated encryption per body.

- `POST /api/secure/handshake`: the browser sends an ECDH P-256 public key; `game-api` makes a fresh ephemeral key pair for that handshake, derives two keys with HKDF-SHA256 (one per direction) and discards its private key at once. Only the derived keys are kept, in memory.
- Bodies are encrypted with AES-256-GCM, a fresh random 12-byte IV each time, and carried as `{ "v": 1, "iv", "ct" }` with the media type `application/vnd.gfq.secure+json`.
- The associated data binds the method and path, so a body cannot be replayed against another route.
- `game-api` requires encryption on the browser-facing game routes; a plaintext body is rejected. Paths, methods, status codes and headers stay plain. Probes and the handshake are never encrypted.
- No new npm or NuGet dependency: Web Crypto in the browser, `System.Security.Cryptography` in C#. A known-answer vector proves both sides agree byte for byte.
- Secure sessions expire after 30 idle minutes; the table is capped at 1000 entries and evicts expired sessions first, then the longest idle.

**Amendment 2 (MITM hardening).** A security review found two integrity gaps against an active attacker on the plain hop, and both were closed:

- The request associated data now also binds `If-Match` and `Idempotency-Key`, so an attacker cannot alter them, and a captured move cannot be modified to use new integrity-critical headers. A fresh key fails decryption; the same key hits the idempotent replay of ADR 0007 and applies no second move.
- The browser rejects an unencrypted answer on an encrypted route. Only the encryption layer's own pre-decrypt errors and the edge's 413 and 429 may arrive in plain form; any other plain response is treated as tampering and reported as result unknown.
- The idle timeout refreshes only after a successful decrypt, so a plaintext session id alone cannot keep a session alive.
- A malformed handshake field returns 400, not 500.
- The server key stays ephemeral for every handshake; no key is stored, configured or rotated.

**Options considered.** TLS only; stateless per-request ECIES (no server memory, but larger and harder to explain); a JOSE/JWE or HPKE library (a new dependency on both sides); a static server key in a Secret (needs a Secret, rotation and wiring, and has no forward secrecy).

**Consequences.** Forward secrecy and ciphertext on the plain hop, with no new dependency or secret. Limits, accepted and documented: it does not defend against script injection in the page, adds no player authentication, and the handshake is only as authentic as TLS to the edge. Residuals: a captured valid older response could be replayed for the same route (response freshness), and the query string is not bound (no current route reads one). Secure sessions live in memory, so a `game-api` restart makes the browser re-handshake once. Plaintext clients no longer work against `game-api` by design; end-to-end tests go through the real page.

---

## Resilience and move safety

### ADR 0006: Backend resilience, tracing and OpenAPI packages

Source: [recorded ADR](https://github.com/islandawolfe-02/Golden-Fleece-GitOps/blob/2899f03da93e5198b2b775b997e8e24c924d9577/adr/0006-backend-resilience-telemetry-openapi-dependencies.md).

**Context.** The backend is the showcase. Outbound calls need timeouts, retries and circuit breakers, requests need tracing, and each service needs an OpenAPI contract. No dependency may be added without a decision and a scan.

**Decision.**

1. **Resilience:** `Microsoft.Extensions.Http.Resilience` (built on Polly), one visible, commented pipeline per client with every number a named constant.
2. **Tracing:** keep what exists: the framework's W3C `traceparent` handling and the OpenTelemetry package already referenced. No trace backend, to save memory.
3. **OpenAPI:** `Microsoft.AspNetCore.OpenApi` generates each service's document from endpoint metadata; a test asserts that every documented endpoint and status code appears.

**Options considered.** Hand-written retry and breaker code or a hand-written OpenAPI file (both rejected: easy to get subtly wrong); Polly used directly (more concepts, no gain); OTLP exporters plus Tempo or Jaeger (another pod on a small cluster).

**Consequences.** Proven code and fewer lines to defend, at the price of a dependency tree to pin and scan. Retry is allowed only where it is safe: reads, and writes that carry an idempotency key.

### ADR 0007: Move safety with a session version and an idempotency key

Source: [recorded ADR](https://github.com/islandawolfe-02/Golden-Fleece-GitOps/blob/2899f03da93e5198b2b775b997e8e24c924d9577/adr/0007-move-safety-version-and-idempotency.md).

**Context.** A double-click or a retried request can send the same legal move twice, and the rules alone cannot tell a second intended move from a repeated one.

**Decision.** Both protections.

- **Version and ETag.** A new `Version` column (added by an expand migration with a default, so an older image still works) rises by one per accepted move. State responses carry an `ETag`. An `If-Match` that differs from the stored version gets **412 `STALE_VERSION`** and nothing changes.
- **Idempotency-Key.** On the action route, the single writer (`session-store`) records the key, a hash of the request body and the first response in a new table. The same key and body replays the stored response byte for byte with no second move; the same key with a different body gets **422 `IDEMPOTENCY_KEY_REUSED`**. Records live 24 hours and are cleaned on write, in the same transaction, with no background job. The key is validated for length and characters.

**Options considered.** Nothing extra; version only (a retry after a lost response gets 412, not the original answer); key only (no stale-state protection).

**Consequences.** The ETag answers "your view is out of date"; the key answers "I already did this". A rejected request never writes. The move-safety headers are optional at the route layer, but browser-facing game routes now require the encrypted channel of ADR 0019; ordinary plaintext clients do not work. The store client does not automatically retry writes. A browser retry with the same key can recover the recorded answer after an unknown result within the retention window.

---

## Game

### ADR 0008: Enhanced treasure-hunt boards

Source: [recorded ADR](https://github.com/islandawolfe-02/Golden-Fleece-GitOps/blob/2899f03da93e5198b2b775b997e8e24c924d9577/adr/0008-enhanced-treasure-hunt-boards.md).

**Context.** The supplied game is one fixed 3x3 board. Acceptance still needs the East, East, South, South win with score 10 on that board. The enhancement should be larger and replayable, while the rules core stays pure.

**Decision.** A 7x7 board with random walls on every new game or reset; the 3x3 `reference` board stays selectable and fixed. Randomness lives in a `BoardGenerator` that takes an injected, seeded random source, never in the rules core. After placing walls, a breadth-first search must reach every treasure and the exit; otherwise the layout is discarded and retried up to a bounded number of attempts, then a known-good fallback board is used. The generated walls and seed are stored with the session (expand migration) and a board is never regenerated on load. Hints read the stored board server-side and never change state.

**Options considered.** Keep only 3x3; one fixed larger board (weak replay value); fully random maze (largest test surface); the chosen random walls with fixed start and exit.

**Consequences.** A solvability guarantee backed by property tests over many seeds, reproducible boards from a seed, and restart-safe sessions. Cost: a migration and a generator to test; a new image with an edited template would change size, start and exit only, since walls and treasures are stored.

### ADR 0010: Board constants and computed move budget

Source: [recorded ADR](https://github.com/islandawolfe-02/Golden-Fleece-GitOps/blob/2899f03da93e5198b2b775b997e8e24c924d9577/adr/0010-board-constants-and-computed-move-budget.md).

**Context.** Fair random boards need fixed, explainable constants and a move budget that is always winnable.

**Decision.** Start (0,0) and exit (6,6) fixed; three treasures worth 10 each at random cells; ten walls at random cells; nothing overlaps and nothing sits on the start or exit; at most 100 generation attempts, each a cheap 49-cell search. The budget is computed per board: the shortest route from the start through all three treasures (best of six orders, using breadth-first distances) to the exit, plus 10 extra moves. The game is won on the exit with all three treasures (score 30). The seed is stored and logged at creation but never returned by the API. A property test checks 1000 seeds.

**Amendment: a floor of 30 on the 7x7 budget.** On many boards the shortest route plus 10 left too little room to explore. The budget is now the larger of that value and 30, so it is never below the shortest route and stays winnable. The 3x3 reference board keeps its supplied budget of 6, and sessions keep the budget stored when created.

**Options considered.** A fixed budget per template (proves reachability but not winnability); a density formula for walls (difficulty drifts); a fixed wall count (chosen).

**Consequences.** Constant difficulty and a validator rule that the stored budget is at least the shortest route. The brute-force route search is fine for three treasures and would need dynamic programming beyond about eight.

### ADR 0018: A crash ends the voyage on generated boards

Implementation: [voyage crash rules](https://github.com/islandawolfe-02/Golden-Fleece-Quest-Services/blob/328f1f8b00d88e6e32b123d99b25d8d64afadc21/src/GameApi/VoyageRules.cs).

**Context.** The supplied rules refuse a move into a rock or off the edge with a 409 and unchanged state, which acceptance criterion 2 relies on. The redesigned game wants a rock or the edge to be a real danger.

**Decision.** On generated boards only, a move the rules refused as a wall or edge is turned into an accepted move: 200 with status `lost`, position, score and moves left unchanged, version up by one, and idempotent replay as for any accepted move. A wreck is `lost` with moves remaining, which distinguishes it from running out of provisions; any further move is 409 `GAME_COMPLETE`. On the `reference` board the supplied refusal stays. The web app shows a wreck scene derived from the state alone. The rule sits in a new pure class beside the supplied rules.

**Options considered.** Keep the refusal everywhere (rocks are decoration); end the voyage on every board (criterion 2 could no longer be shown); edit the supplied rules (rejected, see ADR 0013).

**Consequences.** Criterion 2 holds on the reference board and the 7x7 game has a real lose condition. Behaviour differs by board id (200 versus 409), which the API documents. No new field or migration.

---

## Observability

### ADR 0009: Ship edge logs to Loki with a Fluent Bit sidecar

Source: [recorded ADR](https://github.com/islandawolfe-02/Golden-Fleece-GitOps/blob/2899f03da93e5198b2b775b997e8e24c924d9577/adr/0009-ship-nginx-logs-to-loki.md).

**Context.** NGINX writes to stdout and has no Loki output, so edge rejections (429, 413) and the edge side of the request id were invisible in Grafana.

**Decision.** A Fluent Bit sidecar in the edge pod, sharing a disk-backed volume with NGINX. NGINX writes a JSON access log (including `requestId`, status, method, path without query, request time and upstream status) to a file and to stdout. Fluent Bit adds only low-cardinality labels (`session`, plus a fixed `source`); the request id stays inside the line and is found with a text filter, to avoid exploding the Loki index. The sidecar mounts the log volume read-only. Failure behaviour is designed: Loki down means bounded buffering and then dropping, never blocking NGINX; the sidecar has a liveness probe that depends only on itself. The recorded outage thresholds (edge about 5 seconds, gateway about 30 seconds, or a second crash within 10 minutes) are triggers to review a separate shipper pod. That fallback is a manual operational decision, not an automatic relocation controller.

**Options considered.** A sidecar (chosen) versus a separate shipper pod fed over syslog, which stays the fallback.

**Consequences.** One request id can be followed from the browser through the edge, the services and the model call in a single Grafana query. Cost: one small extra container, and a coupling in which a crash-looping sidecar makes the pod not ready, which is mitigated by tight limits and bounded buffers.

---

## Tooling

### ADR 0004: Frontend liveliness libraries

Source: [recorded ADR](https://github.com/islandawolfe-02/Golden-Fleece-GitOps/blob/2899f03da93e5198b2b775b997e8e24c924d9577/adr/0004-frontend-liveliness-libraries.md).

**Context.** The game should feel polished, with smooth transitions between screens, without displacing the tested flow.

**Decision.** Motion for transitions (screen enter and exit, shared elements, spring easing with named constants), canvas-confetti for the win, TanStack Query for server state and Tailwind CSS for styling. No sound library. `prefers-reduced-motion` is respected and confetti is skipped when it is set. Animations never decide game outcomes, and the UI always shows the server's response as the truth.

**Options considered.** react-spring or CSS only; plain `fetch` with state; plain CSS; Howler for sound (rejected); heavier engines such as Phaser or PixiJS (not chosen).

**Consequences.** Less code for polish, at the cost of a few dependencies to pin and scan and explain.

### ADR 0013: Extend the supplied source

Source: [recorded ADR](https://github.com/islandawolfe-02/Golden-Fleece-GitOps/blob/2899f03da93e5198b2b775b997e8e24c924d9577/adr/0013-extend-the-supplied-source.md).

**Context.** The system extends a supplied, working package rather than starting over. Supplied files stay unchanged; owned changes are additions beside them.

**Decision.** Four decisions: store the board with the session through an expand migration (nullable `BoardJson` and `Seed` columns; null means the fixed board for that id); read the release label from an environment variable; a new multi-stage, multi-architecture container build with digest-pinned bases; and containerise the supplied collector. An optional `LISTEN_HOST` setting in the collector and model defaults to loopback and is set to all interfaces only in cluster manifests.

**Options considered.** Walls inside the existing state JSON; a separate boards table; regenerating from the seed on load (breaks restart safety); keeping the supplied single-architecture container.

**Consequences.** Older images still read newer databases, rollback stays possible, and no new package is needed.

### ADR 0014: Dev and test only tooling for the services repository

Source: [recorded ADR](https://github.com/islandawolfe-02/Golden-Fleece-GitOps/blob/2899f03da93e5198b2b775b997e8e24c924d9577/adr/0014-dev-and-test-only-tooling-for-the-services-repo.md).

**Context.** The backend needs correct EF Core migrations and the ability to start each service inside a test, without adding runtime dependencies.

**Decision.** The `dotnet-ef` local tool, `Microsoft.EntityFrameworkCore.Design` (private to the build) and `Microsoft.AspNetCore.Mvc.Testing`, all dev or test only and pinned exactly. A CI step asserts the design package never reaches a published image.

**Options considered.** Hand-written migrations and hosts (a hand-written snapshot can break migration); third-party in-memory providers (hide real SQLite behaviour).

**Consequences.** Removes the riskiest hand-written code at the price of three pinned development dependencies.

### ADR 0015: Mutation testing with Stryker.NET

Source: [recorded ADR](https://github.com/islandawolfe-02/Golden-Fleece-GitOps/blob/2899f03da93e5198b2b775b997e8e24c924d9577/adr/0015-mutation-testing-with-stryker-net.md).

**Context.** A passing suite shows that tests agree with the code, not that they would notice wrong code.

**Decision.** Stryker.NET as a pinned local tool, scoped to the pure-logic projects: the rules, the board library, the generator, the move-safety parsers and hashes, the hint advisor and the crash rule. HTTP routes, EF mappings, migrations and resilience pipelines are out of scope. The run fails below a 70 percent threshold. Each survived mutant is either killed by a new test or logged with a reason. It runs locally and in CI on pull requests that touch in-scope paths.

**Options considered.** A line-coverage gate (shows that code ran, not that tests would fail); hand-made mutations; mutating everything (mostly noise).

**Consequences.** Stronger tests on the logic that matters, at the cost of a run of some minutes. The score is a signal; equivalent mutants mean 100 percent is not the goal.

### ADR 0016: Frontend build, test and lint tooling

Source: [recorded ADR](https://github.com/islandawolfe-02/Golden-Fleece-GitOps/blob/2899f03da93e5198b2b775b997e8e24c924d9577/adr/0016-frontend-build-and-test-tooling.md).

**Context.** The frontend needs a bundler producing a static folder, unit and end-to-end tests, accessibility checks and lint.

**Decision.** Vite and strict TypeScript; Tailwind through its Vite plugin; Vitest with jsdom and Testing Library; a hand-written fake `fetch` rather than a mocking library; Playwright (one exact version for both the supplied checker and our own tests) with `@axe-core/playwright` for accessibility in a real browser; ESLint; vendored fonts with licence texts; a non-root NGINX base image pinned by digest.

**Amendment 1: ESLint.** ESLint 9 was flagged unsupported by the package manager, and the static accessibility plugin supported only up to ESLint 9. The decision is ESLint 10 and dropping `eslint-plugin-jsx-a11y`. Accessibility is proven by axe in a real browser and role-based Testing Library queries; the plugin returns when it supports ESLint 10.

**Options considered.** Next.js or Create React App; Jest; MSW; Cypress; Biome; Prettier.

**Consequences.** One toolchain that serves the static build, with accessibility evidence from real rendering instead of static rules.

---

## Microservice design

### Why three services

The game logic is split into three C# services (split B): `game-api`, `session-store` and `hint`. Two more backend services run beside them: the Node.js `model`, which plays the external AI provider, and the Python `collector`, which receives action spans. So the backend runs five services in total, and the decision below is about how to split the C# game logic.

| Option | Verdict |
|---|---|
| One monolith | Rejected. It would hide the boundaries that make the system worth showing: nothing would stop game code from touching storage, and the untrusted model call would sit in the same process as the data. |
| Three services (chosen) | Each service has one reason to change, one kind of data and one failure mode, which is what the resilience and security decisions rely on. |
| More than three (for example separate board, rules and move services) | Rejected. Extra pods cost memory on a small cluster, and the pure rules and boards are better as shared libraries than as network services. |

### Responsibilities and data ownership

| Service | Single responsibility | Data it owns |
|---|---|---|
| `game-api` | The browser-facing API. Starts games, applies moves through the pure rules, asks for hints, enforces the encryption layer and the edge-style limits. | Nothing durable. It holds no persistence; the only state in memory is the secure-session key table (ADR 0019). |
| `session-store` | The single writer. Persists sessions, the stored board and seed, the version and the idempotency records. | The SQLite database. It is the only component that touches it, on a volume with a recreate rollout so there is one writer. |
| `hint` | The authoritative adapter in front of an untrusted simulated model. It builds the question from server-held state, validates whatever comes back and falls back to a deterministic hint when the model is slow or wrong. | None. It reads state, never writes it, and a hint never changes the game. |

### Contracts between services

- **Transport.** HTTP and JSON, with the `game-api` to `session-store` and `game-api` to `hint` calls inside the cluster.
- **Request id.** The edge sets its own `X-Request-Id`, replacing any value the client sent; every service propagates and logs it, together with `traceparent`, so one id follows a request across the whole system.
- **Error contract.** Every error is `{ "code", "message", "requestId" }`. New codes are additions; the browser reads those three names.
- **Move safety.** `ETag`, `If-Match` and `Idempotency-Key` pass through, and the store is the one place that decides (ADR 0007).
- **API documents.** Each service generates its own OpenAPI document and a test checks it against the documented endpoints (ADR 0006).

### How the boundaries are enforced

Boundaries are enforced, not just agreed. Calico network policies in the deploy repository default-deny traffic and allow only the arrows in the diagram below, so `hint` cannot reach `session-store` and nothing but `game-api` can reach the store. The hint-to-model path is restricted to the egress gateway (ADR 0003), which allows the configured model destination and audits forwarded requests. The simulated model is in the same cluster, with DNS and observability flows allowed separately.

```mermaid
flowchart LR
  B["Browser"] -->|HTTPS| E["harbour<br/>NGINX edge"]
  E -->|"/api, encrypted bodies"| G["game-api"]
  G -->|"HTTP/JSON"| S["session-store"]
  S --- D[("SQLite volume")]
  G -->|"HTTP/JSON"| H["hint"]
  H -->|"HTTP"| X["egress gateway<br/>NGINX"]
  X -->|"HTTP"| M["simulated model"]
  G -. "denied by policy" .-x M
  H -. "denied by policy" .-x S
```

### Shared pure libraries

The `Rules` library (the supplied game rules, unchanged) and the `Boards` library (grid, validator, shortest route, move budget) are pure: no clock, no random numbers, no I/O, no network. Randomness enters only through an injected seeded source in the generator. Purity matters for three reasons: the same inputs always give the same answer, so tests are deterministic and mutation testing is meaningful (ADR 0015); the same validator can run in both `game-api` and `session-store`, so an unwinnable board is rejected at the store as well as at generation; and an automated guard keeps the libraries free of forbidden calls.

### Trade-offs accepted

- **Network hops.** Each move crosses `game-api` to `session-store`. This costs latency and creates failure modes that a monolith would not have, which is why the resilience section below exists.
- **More pods.** Three services plus the edge, the egress gateway, the model, the collector, Loki and Grafana must fit a 4.5 GB cluster on an 8 GB machine. Every pod has to justify its memory, and heavier options (a service mesh, a trace backend) were declined for that reason.
- **More to explain.** Contracts, policies and probes add surface area; each is covered by a test or a failing-first check.

---

## Resilience features

| Mechanism | Failure it handles | Where |
|---|---|---|
| Timeouts on every outbound call | A hung dependency holding a request open | All three clients |
| Retries only for safe or keyed requests | Transient blips, without double-applying a move | Store reads; the model client for connection failures, 502 and 503 |
| Circuit breakers | A dead dependency being hammered | Store client, hint client, model client |
| Optimistic concurrency (`ETag` / `If-Match`, 412 `STALE_VERSION`) | A stale view or repeated move | `session-store` |
| Idempotency-Key replay | A double-click or a retry after a lost response | `session-store` |
| Store lock wait shorter than the caller's timeout | A move committing after the client has already been told the result is unknown | `session-store` and `game-api` |
| 503 `STORE_UNAVAILABLE` with request id | The store being down or slow | `game-api` |
| Hint validation plus deterministic fallback | A slow or misleading model | `hint` |
| Gateway read timeout below the model's deadline | A slow model | Egress gateway |
| Rate limits and body-size limits (429 with `Retry-After`, 413) | Floods and oversized bodies | Edge and every service |
| Probes designed around the database | A database fault causing restart loops | `session-store` |
| Bounded generation with a fallback board | An unsolvable random board | Board generator |
| Expand-then-contract migrations | A rollback meeting a newer schema | `session-store` |
| Rollback by digest | A bad release | Deploy repository |
| Bounded secure-session table | Memory exhaustion by handshakes | `game-api` |

### Timeouts, retries and circuit breakers

All three clients use `Microsoft.Extensions.Http.Resilience` with a visible pipeline and named constants (ADR 0006). The breaker sits outside the retry, so it counts one outcome per request rather than one per try.

- **Store client.** A read has a 1 second attempt timeout, up to two retries with a short, jittered, doubling delay, and a total limit of 3.5 seconds. A write has a 2 second attempt timeout and is never retried: a blind second write could move twice, so the browser instead re-sends the same `Idempotency-Key`. The breaker opens when half of the calls in a 30 second window fail (with a minimum sample, so one failure in a quiet minute does not open it) and stays open for 10 seconds, which is also the `Retry-After` the player sees. Only connection failures, timeouts and 502, 503 and 504 count; a 4xx is a bug on our side and does not trip it, and the store's own "database busy, nothing changed" 503 does not either, because that is a live service answering. The client's own timeout is derived from the pipeline's longest path plus a margin, so it can never cut a retrying read short.
- **Hint client.** No retry: a hint is advice and the player can ask again, so a retry would only double the wait. Its attempt timeout is longer than the hint service's own deadline, so the service's fallback normally answers first. A breaker protects it.
- **Model client.** Retries are limited to connection failures, 502 and 503, never a 504 (a slow model gets slower with more waiting), 403 or 429. Only a gateway timeout or its own timeout counts toward the breaker. Replies are read only up to a size cap so a runaway answer cannot fill the pod.

### Optimistic concurrency and idempotency

The version and `If-Match` check stops a stale or repeated move with a 412 and no change. The `Idempotency-Key` replays the stored first answer exactly, so a retry never moves twice. Records expire after 24 hours and are cleaned in the same transaction as a new write (ADR 0007). With the secure channel, the same replay is re-encrypted with a fresh IV and the current key, so the plain bytes are identical.

### Store lock wait and graceful degradation

The store's lock wait is shorter than the caller's write timeout, to reduce the chance of a write still waiting on a lock after game-api has timed out. A timeout or lost response still needs an independent read or an idempotent retry to establish whether a commit occurred. A lock timeout is answered as a 503 "busy, nothing changed", not as a stale-version error. When the store is down, slow or its breaker is open, `game-api` answers **503 `STORE_UNAVAILABLE`** with the request id and a `Retry-After`, never a bare 500, so the failure can be traced end to end.

### Hint validation and fallback

The hint service builds the question from state held on the server, never from anything the browser sends. Whatever the model returns is validated: only permitted directions are accepted. A timeout, a bad answer or an open breaker gives a deterministic fallback hint, and a hint never changes game state. The egress gateway's read timeout is deliberately set below the model's own deadline, so a slow model produces a gateway 504 and the fallback, rather than a long wait.

### Rate limits and body-size limits

Limits exist at the edge and again in each service, as defence in depth. In the services, a rejected request returns **429 `TOO_MANY_REQUESTS`** with a `Retry-After` of at least one second, or **413 `PAYLOAD_TOO_LARGE`**, before anything is read or written, so a rejection changes nothing. Probes are never counted, so a busy service stays observable. Body limits fit each service: 1 KB for `game-api` (a move body is about 40 bytes), 32 KB for the store (a save can carry a stored idempotent answer), 16 KB for the hint service and 2 KB for encrypted bodies. The edge and game-api both allow a 2 KB encrypted envelope; the game-api also enforces the 1 KB plaintext body limit after decryption.

### Probes that avoid restart loops

Liveness and readiness are separate. Liveness checks only the process, so a database fault never causes a restart. Readiness on `session-store` queries the database table, so a database fault removes the store from rotation (traffic stops) without killing the pod, which would not fix a database problem and would only cause a restart loop. `game-api`'s readiness is process-only, because its store failures are already handled gracefully with 503 and a breaker.

### Solvable-board generation with a fallback

Board generation retries a bounded number of times (100), each attempt checked by breadth-first search. If every attempt fails, a known-good fallback board, validated at startup, is used and a warning is logged, so starting a game never fails for the player (ADR 0008 and ADR 0010).

### Expand-then-contract migrations and rollback by digest

Schema changes first add nullable or defaulted columns and new tables, supporting the older images tested against that schema; a column is made mandatory only after no old image can run (ADR 0007, ADR 0013). A rollback candidate still needs explicit compatibility verification. Rollback re-points the release tag at a known-good image digest through a manual, reviewed workflow, and it never resets the database. This is why the database and the image can be recovered separately.

### Bounded secure-session table

The secure-channel table holds at most 1000 sessions, expires each after 30 idle minutes, and when full evicts expired sessions first and then the longest idle. The idle timer refreshes only after a successful decrypt. A handshake flood can therefore at worst evict an idle live session, which costs that browser one extra handshake and leaks no key (ADR 0019, Amendment 2).
