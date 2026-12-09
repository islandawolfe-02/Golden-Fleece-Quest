# Golden Fleece Quest

A myth-themed sea-chart puzzle game, built as a small system of microservices and delivered with GitOps to a local Kubernetes cluster.

![Golden Fleece Quest title screen](screenshots/title-screen.png)

This repository is the documentation and showcase entry point for the project. The application and deployment code live in three repositories, linked [below](#the-three-repositories). See [PROJECT-STATUS.md](PROJECT-STATUS.md) for the dated release map and verification evidence.

## The story

Jason and the Argonauts sail the Argo to win the Golden Fleece. In this game you steer the Argo across a fog-covered sea chart from the harbour (start, top-left) to the lighthouse (exit, bottom-right).

- The chart is a 7x7 board. You see only what you have sailed near.
- Three treasures are hidden on it: the Golden Fleece, the Dragon's Tooth and Medea's Charm. Each is worth 10 points; collect all three and reach the lighthouse to win with 30 points.
- You have a limited number of "days of provisions". That is the move budget: the shortest route that collects all three treasures and reaches the lighthouse, plus 10 spare moves, and never fewer than 30.
- Ten rocks are placed at random on every new voyage, and every board is checked to be winnable before you sail it.
- Sailing into a rock, or off the edge of the known world, wrecks the Argo and the voyage is lost.
- The seer is a hint service backed by a simulated AI model. It can suggest a direction. It never changes the game.
- Every visit opens the title screen. **Play** starts a new voyage; **Resume voyage** restores the saved voyage when this browser has a session pointer. Starting a new voyage keeps the previous session on the server.

## Screenshots

| | |
|---|---|
| ![The 7x7 sea chart at the start](screenshots/voyage-7x7.png) | ![Asking the seer](screenshots/ask-the-seer.png) |
| The 7x7 sea chart at the start: fog of war, the Argo in the harbour, compass controls, the seer, provisions and the treasure list. | Asking the seer: the server-validated hint. |
| ![A won voyage](screenshots/voyage-won.png) | ![A wrecked voyage](screenshots/voyage-wrecked.png) |
| A won voyage: all three treasures, score 30, the lighthouse lights up. | A wreck: sailing off the edge ends the voyage. |
| ![A refused move on the reference board](screenshots/refused-move-reference-board.png) | ![The ship's papers drawer](screenshots/ships-papers-drawer.png) |
| The 3x3 reference board: a blocked move is refused with its error code and request id, and nothing changes. | The ship's papers drawer: resume a voyage by session id, the ship's log, and rehearsal tools for failure drills. |
| ![The game on a 320px phone screen](screenshots/mobile-7x7.png) | |
| Works on a 320px-wide phone screen. | |

## Why this project exists

This is a software engineering academy capstone. The starting point was the academy's Week 5 package: a small, working treasure-hunt game in which a browser calls one ASP.NET Core API, the API runs the C# game rules and saves to SQLite, and a simulated AI server offers hints. It runs as a few local processes on one machine.

The capstone question was: what does it take to run a game like this the way a production system is run? The project had to prove that the system:

- keeps working when a dependency is slow or down, and says so clearly instead of crashing;
- never loses a move or applies it twice, even with retries, double-clicks or two open tabs;
- lets any failed request be followed by its id from the browser to the logs;
- is protected in layers, so one broken defence is not a breach;
- is deployed only from Git, with a reviewed promotion step and a rollback that never touches player data;
- still feels like a polished, accessible game.

How it does that:

- **Five backend services, each with one job.** Three C# services run the game: `game-api` (the public API and rules), `session-store` (the only owner of the database) and `hint` (checks the AI's advice). A Node.js `model` plays the external AI provider, and a Python `collector` receives the action spans.
- **Resilience.** Timeouts, retries and circuit breakers; optimistic concurrency with `ETag` and `If-Match`; `Idempotency-Key` replay for repeated requests; graceful 503 responses when a dependency is down.
- **Defence in depth.** TLS at an NGINX edge, rate and size limits at the edge and again in each service, request ids end to end, default-deny network policies, an egress gateway as the only way out, and application-layer encryption of request and response bodies.
- **Observability.** NGINX access logs and action spans in Loki, with Grafana request totals, traffic graphs, p95 response times, HTTP-status bars and request-id log panels. General service stdout logs are available through `kubectl logs`.
- **GitOps delivery.** CI builds, scans and publishes images to GHCR. Image Updater writes release digests to the `image-updates` branch; the owner opens and reviews a pull request, and Argo CD deploys after its merge to `main`. Rollback follows the same review path using a known-good image digest and retains the database.
- **The server is the only judge of game state.** The browser asks; the server decides.

The frontend also aims for accessible play: myth-themed art, motion that respects reduced-motion settings, keyboard controls and automated accessibility checks. Tested coverage is described in [TESTING.md](TESTING.md); this is not a claim of a complete WCAG 2.2 AA conformance audit.

## The three repositories

| Repository | What it holds | Main tech |
|---|---|---|
| [Golden-Fleece-Quest-Web](https://github.com/islandawolfe-02/Golden-Fleece-Quest-Web) | The game in the browser, and the `harbour` NGINX edge image (HTTPS, static files, `/api` routing). | React, TypeScript, NGINX |
| [Golden-Fleece-Quest-Services](https://github.com/islandawolfe-02/Golden-Fleece-Quest-Services) | The three C# services, the simulated model and the span collector. | C# on .NET 10, ASP.NET Core, SQLite, Node.js, Python |
| [Golden-Fleece-GitOps](https://github.com/islandawolfe-02/Golden-Fleece-GitOps) | Kustomize and Argo CD desired state, network policies, runbooks and patched platform-image recipes. | Kustomize, Argo CD, Kubernetes (minikube) |

## System at a glance

```mermaid
flowchart LR
    B[Browser] -->|HTTPS| H[harbour<br/>NGINX edge]
    H --> G[game-api]
    G --> S[session-store]
    S --> DB[(SQLite)]
    G --> I[hint]
    I --> E[egress gateway<br/>NGINX]
    E --> M[simulated<br/>model]
    G -. action spans .-> C[collector]
    C -.-> L[Loki]
    H -. access log .-> FH[Fluent Bit sidecar]
    E -. audit log .-> FE[Fluent Bit sidecar]
    FH -.-> L
    FE -.-> L
    GR[Grafana] --> L
```

## How a move flows

The browser encrypts the move body and sends it over HTTPS to the harbour edge, which applies rate and size limits and forwards it. `game-api` decrypts the body and applies the pure C# rules to the session's stored state. It saves the result through `session-store` with the version check (`If-Match`), so a stale or repeated request cannot corrupt the game. It then encrypts the reply. Every response carries a request id, so a failed move can be followed from the browser through the logs in Grafana.

## Highlights

- **Simple, predictable rules.** The game rules are plain C# that never touch files, the network or randomness, so the same move always gives the same result and every rule is easy to test. Random boards come from a separate generator.
- **Every board is winnable.** A breadth-first reachability check with bounded retries guards each new board, and a property test covers 1,000 seeds.
- **Server-authoritative state.** The seer reads the server's stored state, not the browser's, and its advice never alters the game.
- **Safe retries.** `ETag` and `If-Match` stop lost updates; `Idempotency-Key` replays the original response for a repeated request.
- **Graceful failure.** Timeouts, retries and circuit breakers keep one slow dependency from taking the game down; a down store gives a clear 503 with a request id.
- **Request id end to end.** Trace a failed action from the response, to the service's log line, to its action span and the edge log in Grafana.
- **Network lockdown.** Default-deny network policies enforce the hint-to-model path through the egress gateway. The simulated model runs inside the cluster in `gf-external`; DNS and observability flows are allowed separately.
- **Encrypted bodies on top of TLS.** The browser and `game-api` derive a separate request key and response key from a fresh handshake; the cipher is checked against a published known-answer test vector so both halves interoperate.
- **GitOps with promotion control.** Images are pinned by digest, promoted through a reviewed pull request, and rolled back by re-pointing a release tag, with the database untouched.
- **Accessible play.** Keyboard controls, live regions and reduced-motion support, tested with axe and browser interaction checks.
- **Maintained platform images.** Patched NGINX, Fluent Bit, Grafana and Image Updater builds retain HIGH/CRITICAL vulnerability gates; each new build needs a fresh scan and runtime verification.

## Local access

This is a local Minikube deployment, not a publicly hosted game. From the GitOps checkout, run `bash scripts/play.sh` and open `https://localhost:8443`. The cluster and locally trusted TLS certificate must already be configured; follow the [GitOps bootstrap runbook](https://github.com/islandawolfe-02/Golden-Fleece-GitOps/blob/main/docs/bootstrap.md) for installation. Grafana access and dashboard use are in [OBSERVABILITY.md](OBSERVABILITY.md).

## Read more

- [PROJECT-STATUS.md](PROJECT-STATUS.md): release versions, tested commits and evidence limits.
- [ARCHITECTURE.md](ARCHITECTURE.md): the system design, service boundaries and deployment layout.
- [ADR.md](ADR.md): the key decisions, with the options considered and the reasons.
- [TECH-STACK.md](TECH-STACK.md): the languages, frameworks and packages, and why each was chosen.
- [SECURITY.md](SECURITY.md): the threat model and the layers of defence.
- [TESTING.md](TESTING.md): how the rules, services, browser flows and pipeline are tested.
- [OBSERVABILITY.md](OBSERVABILITY.md): logs, spans, request ids and tracing a failure in Grafana.
