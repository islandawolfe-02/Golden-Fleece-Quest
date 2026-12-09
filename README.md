<h1 align="center">Golden Fleece Quest</h1>

<p align="center">
  <strong>A myth-themed puzzle game, from browser to Kubernetes.</strong><br>
  Server-authoritative gameplay · Encrypted requests · Observable services · Reviewed GitOps delivery
</p>

<p align="center">
  <img src="assets/quest-banner.svg" alt="Sail the Argo. Find the Golden Fleece. A Greek galley on a navy sea." width="1200">
</p>

<p align="center">
  <a href="https://github.com/islandawolfe-02/Golden-Fleece-Quest-Web/actions/workflows/publish.yml"><img src="https://img.shields.io/github/actions/workflow/status/islandawolfe-02/Golden-Fleece-Quest-Web/publish.yml?branch=main&amp;event=push&amp;label=Frontend%20CI&amp;logo=githubactions&amp;logoColor=white&amp;labelColor=0B1B33" alt="Frontend main CI status"></a>
  <a href="https://github.com/islandawolfe-02/Golden-Fleece-Quest-Services/actions/workflows/publish.yml"><img src="https://img.shields.io/github/actions/workflow/status/islandawolfe-02/Golden-Fleece-Quest-Services/publish.yml?branch=main&amp;event=push&amp;label=Backend%20CI&amp;logo=githubactions&amp;logoColor=white&amp;labelColor=0B1B33" alt="Backend main CI status"></a>
  <a href="https://github.com/islandawolfe-02/Golden-Fleece-GitOps/actions/workflows/validate.yml"><img src="https://img.shields.io/github/actions/workflow/status/islandawolfe-02/Golden-Fleece-GitOps/validate.yml?branch=main&amp;event=push&amp;label=GitOps%20CI&amp;logo=githubactions&amp;logoColor=white&amp;labelColor=0B1B33" alt="GitOps main CI status"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache--2.0-E6B530?labelColor=0B1B33" alt="License: Apache-2.0"></a>
</p>

<p align="center">
  <a href="TECH-STACK.md#frontend"><img src="https://img.shields.io/badge/React-19.3.1-61DAFB?logo=react&amp;logoColor=white&amp;labelColor=0B1B33" alt="React 19.3.1"></a>
  <a href="TECH-STACK.md#frontend"><img src="https://img.shields.io/badge/TypeScript-6.0.3-3178C6?logo=typescript&amp;logoColor=white&amp;labelColor=0B1B33" alt="TypeScript 6.0.3"></a>
  <a href="TECH-STACK.md#backend-services"><img src="https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&amp;logoColor=white&amp;labelColor=0B1B33" alt=".NET 10"></a>
  <a href="TECH-STACK.md#platform"><img src="https://img.shields.io/badge/Kubernetes-Minikube-326CE5?logo=kubernetes&amp;logoColor=white&amp;labelColor=0B1B33" alt="Kubernetes deployment on Minikube"></a>
</p>

<p align="center">
  <a href="#the-story">The game</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#the-three-repositories">Repositories</a> ·
  <a href="#system-at-a-glance">Architecture</a> ·
  <a href="#local-access">Local access</a> ·
  <a href="#read-more">Documentation</a>
</p>

---

A software engineering academy capstone that extends a working treasure-hunt game into a small system of microservices. This repository is its documentation and showcase entry point; the implementation lives in [three repositories](#the-three-repositories).

| The chart | The objective | The backend | The deployment |
|:---:|:---:|:---:|:---:|
| **7 × 7** fog-covered sea | **3 treasures** and the lighthouse | **5 services**, each with one job | **Local Minikube**, managed through Git |

## The story

Jason and the Argonauts sail the Argo to win the Golden Fleece. You steer the ship from the harbour in the top-left corner to the lighthouse in the bottom-right, uncovering a sea chart as you explore.

- **Find all three treasures.** The Golden Fleece, the Dragon's Tooth and Medea's Charm are worth 10 points each. Collect them and reach the lighthouse to win with 30 points.
- **Watch your provisions.** Your move budget is the shortest route through every treasure to the exit, plus 10 spare moves, with a minimum of 30.
- **Avoid the rocks.** Ten rocks are placed at random. Sailing into a rock or off the chart wrecks the Argo; each generated board is checked to be winnable.
- **Ask the seer.** A simulated AI provider suggests a direction. The server validates its advice, and a hint never changes game state.
- **Return to your voyage.** Every visit opens the title. Play starts a new voyage; Resume voyage restores a saved one when this browser has its session pointer. Starting again keeps the previous session on the server.

The fixed **3 × 3 reference board** remains available for repeatable checks: East, East, South, South wins with score 10.

## Screenshots

| The sea chart | Ask the seer |
|:---:|:---:|
| ![The 7x7 sea chart with the Argo, fog of war and compass controls](screenshots/voyage-7x7.png) | ![A server-validated hint from the seer](screenshots/ask-the-seer.png) |
| A fresh voyage, with provisions and three hidden treasures. | Advice from the model, validated against the stored game. |

<details>
<summary><strong>More game screens</strong> — title, victory, wreck, refused move and saved sessions</summary>

<br>

| A won voyage | A wrecked voyage |
|:---:|:---:|
| ![A won voyage with all three treasures and score 30](screenshots/voyage-won.png) | ![A lost voyage after sailing off the edge](screenshots/voyage-wrecked.png) |

| A refused reference-board move | Ship's papers |
|:---:|:---:|
| ![A refused move with its error code and request id](screenshots/refused-move-reference-board.png) | ![Ship's papers with saved-session loading, the log and rehearsal tools](screenshots/ships-papers-drawer.png) |

![The title screen and Play button](screenshots/title-screen.png)

</details>

<details>
<summary><strong>Narrow layout</strong> — the 7 × 7 board at 320 px</summary>

<p align="center">
  <img src="screenshots/mobile-7x7.png" alt="The game layout at 320 pixels wide" width="240">
</p>

This shows responsive layout coverage. The supported demonstration is still the local, loopback-only deployment.

</details>

## Engineering highlights

The starting point was the academy's Week 5 package: a browser, one ASP.NET Core API with SQLite, and a simulated hint model. The capstone adds explicit service boundaries, failure handling, layered controls and reviewed delivery while keeping the server as the only judge of game state.

| Concern | How the system handles it | Read more |
|---|---|---|
| **Predictable rules** | Pure C# rules have no files, network, clock or randomness. A separate seeded generator checks solvability, with property tests over 1,000 seeds. | [Design](ARCHITECTURE.md#8-board-generation) |
| **Move integrity** | Server-authoritative state, version checks with ETag / If-Match, and Idempotency-Key replay prevent lost updates and duplicate moves within the recorded contract. | [Move safety](ADR.md#adr-0007-move-safety-with-a-session-version-and-an-idempotency-key) |
| **Graceful failure** | Bounded timeouts, selected retries and circuit breakers; deterministic hint fallback and clear store-unavailable responses. | [Resilience](ADR.md#resilience-features) |
| **Layered security** | TLS, encrypted game bodies, rate/size limits, hardened workloads and default-deny policies enforcing the hint-to-model route. The simulated model runs inside the cluster. | [Security](SECURITY.md) |
| **Request visibility** | Access logs and action spans in Loki; Grafana totals, traffic graphs, p95 latency, HTTP-status bars and request-id panels. General service stdout remains available through kubectl logs. | [Observability](OBSERVABILITY.md) |
| **Reviewed delivery** | Multi-architecture images in GHCR, pinned by digest. Image Updater writes a branch; an owner-reviewed PR reaches main before Argo deploys. Rollback retains the database. | [Delivery](ARCHITECTURE.md#67-release-and-rollback-with-gitops) |
| **Maintained platform images** | Patched NGINX, Fluent Bit, Grafana and Image Updater builds retain HIGH/CRITICAL scan gates. New builds need fresh scans and runtime checks. | [Image recipes](https://github.com/islandawolfe-02/Golden-Fleece-GitOps/tree/main/images) |
| **Dependency upkeep** | Weekly Dependabot update PRs for the configured package ecosystems. CI and owner review remain part of accepting each update. | [Update scope](#dependency-updates) |
| **Accessible play** | Keyboard controls, live regions, reduced-motion support and axe checks in Chromium, Firefox and WebKit. Recorded checks are not a complete WCAG conformance audit. | [Test coverage](TESTING.md) |

## The three repositories

| Repository | Responsibility | Main technologies |
|---|---|---|
| **[Quest Web →](https://github.com/islandawolfe-02/Golden-Fleece-Quest-Web)** | The browser game and Harbour edge: static files, HTTPS and API routing. | React · TypeScript · NGINX |
| **[Quest Services →](https://github.com/islandawolfe-02/Golden-Fleece-Quest-Services)** | Three C# services, the simulated model and the action-span collector. | .NET 10 · SQLite · Node.js · Python |
| **[GitOps →](https://github.com/islandawolfe-02/Golden-Fleece-GitOps)** | Desired state, network policies, runbooks and maintained platform-image recipes. | Kubernetes · Kustomize · Argo CD |

CI badges above track each implementation repository's main-branch workflow. The stack badges describe the documented snapshot; release versions, tested commits and dated evidence are in **[Project status](PROJECT-STATUS.md)**.

## Dependency updates

Dependabot is configured to propose **weekly version updates** in the three implementation repositories:

| Repository | Configured scope |
|---|---|
| [Quest Web](https://github.com/islandawolfe-02/Golden-Fleece-Quest-Web/blob/main/.github/dependabot.yml) | npm packages, GitHub Actions and container bases in `/harbour`. |
| [Quest Services](https://github.com/islandawolfe-02/Golden-Fleece-Quest-Services/blob/main/.github/dependabot.yml) | NuGet, GitHub Actions and container bases for game-api, session-store, hint, model and collector. |
| [GitOps](https://github.com/islandawolfe-02/Golden-Fleece-GitOps/blob/main/.github/dependabot.yml) | GitHub Actions only. |

Update PRs must pass the relevant checks and be reviewed. This configuration does not automatically update Kubernetes image pins or maintain the patched platform images; those follow separate build, scan and reviewed-promotion steps. Version-update configuration is also separate from vulnerability scanning and Dependabot security-alert settings.

## System at a glance

```mermaid
flowchart TB
    B[Browser] -->|HTTPS| H[Harbour · NGINX edge]
    H -->|Encrypted game bodies| G[game-api]
    G --> S[session-store]
    S --> DB[(SQLite · persistent volume)]
    G --> I[hint]
    I --> E[NGINX egress gateway]
    E --> M[Simulated model]
    G -. Action spans .-> C[collector]
    C -.-> L[Loki]
    H -. Access log .-> F[Fluent Bit sidecars]
    E -. Audit log .-> F
    F -.-> L
    GR[Grafana] -->|Queries| L
```

<details>
<summary><strong>Follow one move from browser to storage</strong></summary>

The browser encrypts the move and sends it over HTTPS to Harbour. The edge applies rate and size limits and forwards it. Game-api decrypts the body, loads the stored session and applies the pure C# rules. Session-store saves the result and its version/idempotency data in one transaction, then game-api encrypts the reply. The request id correlates the response, access record, action span and service stdout.

A stale version is refused; a retained idempotency key can recover the first answer after a lost response. The browser's view is never the source of truth.

</details>

## Local access

> [!NOTE]
> This is a local Minikube deployment. The cluster and locally trusted TLS certificate must already be configured. Start with the [GitOps bootstrap runbook](https://github.com/islandawolfe-02/Golden-Fleece-GitOps/blob/main/docs/bootstrap.md) for installation.

From this repository, with the GitOps checkout beside it:

```bash
cd ../Golden-Fleece-GitOps
bash scripts/play.sh
```

Open **https://localhost:8443**. For the dashboard, follow [Grafana access](OBSERVABILITY.md#6-accessing-the-tools) and open **http://127.0.0.1:3000/d/p5-request-trace**.

## Read more

| Document | What you will find |
|---|---|
| **[Project status](PROJECT-STATUS.md)** | Release versions, tested commits, dated CI evidence and remaining verification. |
| **[Architecture](ARCHITECTURE.md)** | Service boundaries, request sequences, persistence and deployment layout. |
| **[Decisions](ADR.md)** | The alternatives, choices and trade-offs behind the system. |
| **[Tech stack](TECH-STACK.md)** | Languages, frameworks, tools and version sources. |
| **[Security](SECURITY.md)** | Trust boundaries, layered controls and accepted limitations. |
| **[Testing](TESTING.md)** | Rules, services, browser flows, mutation scores and execution commands. |
| **[Observability](OBSERVABILITY.md)** | Logs, spans, charts and following a failed request id. |

---

<p align="center">
  <strong>Golden Fleece Quest</strong> · <a href="LICENSE">Apache-2.0</a><br>
  The browser asks. The server decides. Git records what runs.
</p>
