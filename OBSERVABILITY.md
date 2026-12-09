# Observability

How to see what the system is doing and how to trace a single failed request from the browser to storage. Related: [ARCHITECTURE.md](ARCHITECTURE.md), [SECURITY.md](SECURITY.md), [TESTING.md](TESTING.md), [TECH-STACK.md](TECH-STACK.md), [ADR.md](ADR.md), [README.md](README.md).

## 1. What can be observed, and why

The goal is to diagnose a failed request in minutes. Requests receive an id at the edge, propagated through the services. Edge and egress access records and game-api action spans are available in Loki; general .NET stdout logs are inspected separately with `kubectl logs`. An independent session read confirms whether game state changed. Requests rejected at the edge never reach game-api and therefore have no game-api action span.

The configured access-log and action-span formats carry request ids, paths, statuses, durations and outcomes rather than request/response bodies or encryption keys. Board creation also logs a reproducibility seed in service stdout. The game has no account or profile fields; use synthetic data for demonstrations and audit evidence.

## 2. Signals

| Signal | Source | Where it goes |
|---|---|---|
| Request id | harbour generates one per request (`$request_id`), replacing any value the client sent. Services accept only a short safe-character id (letters, digits, `.`, `_`, `-`, up to 64) and otherwise create their own. game-api forwards it to session-store and hint, and hint forwards it through the egress gateway | Returned in the `X-Request-Id` response header and in the `requestId` field of every error body |
| Structured logs | The three .NET services write one JSON object per line to stdout, with the request id, trace id and span id as log scopes | Container stdout (`kubectl logs`) |
| Action log line and span | game-api writes one log line and creates one span (`game.action`) for each game action. Rejected moves that reach game-api are included, even ones refused by its rate or size limit; edge-only rejections have no game-api span. The span tags are `requestId`, `status`, `outcome`, `traceId` and `durationMs` | The span is posted to the collector, which pushes it to Loki under `job="academy-w5-actions"` |
| Edge access log | harbour writes one JSON line per request: time, `requestId`, method, path (no query string), status, bytes, request time, upstream status | A Fluent Bit sidecar tails the file and ships it to Loki as `source="nginx"`; the same line is on stdout |
| Egress audit log | The egress gateway writes one JSON line per outbound call: time, `requestId`, method, URI, status, upstream status, request time | A Fluent Bit sidecar ships it to Loki as `source="egress"`; the same line is on stdout |
| W3C trace context | `traceparent` passes through the edge unchanged and is sent on outgoing service calls | Appears as the trace id on log lines and spans |
| Storage | Loki on a persistent volume with 7-day retention | Queried by Grafana |
| Dashboards | A provisioned Loki datasource, Request trace with six visual panels and three log panels, and the supplied Hint request evidence dashboard | Read-only anonymous Viewer through a loopback port-forward |

The Fluent Bit sidecars mount the log folder read-only, run with tight CPU and memory limits and a small bounded buffer (2 MB), and retry a limited number of times, so a Loki outage cannot grow their memory or block NGINX. NGINX never waits for the shipper. Loki labels are deliberately few (`session` and `source`); the request id stays inside the log line and is found with a text filter, so the index stays small.

## 3. Pipeline

```mermaid
flowchart LR
    B["Browser"] -->|"HTTPS"| H["harbour (NGINX)<br/>sets X-Request-Id"]
    H -->|"X-Request-Id"| G["game-api<br/>JSON logs, action span"]
    G -->|"X-Request-Id"| S["session-store"]
    G -->|"X-Request-Id"| T["hint"]
    T -->|"X-Request-Id"| E["egress gateway<br/>audit log"]
    E --> M["simulated model"]
    H -->|"access.log"| FB1["Fluent Bit sidecar<br/>(read-only mount)"]
    E -->|"access.log"| FB2["Fluent Bit sidecar<br/>(read-only mount)"]
    G -->|"action span (JSON)"| C["collector"]
    FB1 -->|"source=nginx"| L[("Loki<br/>persistent volume<br/>7-day retention")]
    FB2 -->|"source=egress"| L
    C -->|"job=academy-w5-actions"| L
    L --> GR["Grafana<br/>Request trace dashboard"]
    G -.->|"stdout"| K["kubectl logs"]
    S -.->|"stdout"| K
    T -.->|"stdout"| K
```

Network policy allows exactly these flows: game-api to the collector, the collector, harbour, the egress gateway and Grafana to Loki, and nothing else into or out of the observability namespace.

## 4. Trace a failed request

The rehearsal tool "Fail next save" injects a fault after the SQL update but before the transaction commits; disposal rolls the transaction back. It needs the services to run with `TRAINING_FAILURES=1`. The player sees a failed move, and the stored state shows whether the move was actually saved.

```mermaid
sequenceDiagram
    participant U as Player
    participant H as harbour
    participant G as game-api
    participant S as session-store
    participant C as collector
    participant L as Loki
    participant R as Grafana
    U->>H: move with "Fail next save" ticked
    H->>H: new request id R1
    H->>G: move (X-Request-Id R1)
    G->>S: save the move (X-Request-Id R1)
    S-->>G: injected failure after SQL update, transaction rolled back
    G-->>H: 500 SAVE_FAILED { requestId R1 }
    H-->>U: 500 + X-Request-Id R1
    G->>C: action span (requestId R1, status 500)
    C->>L: push span record
    H->>L: edge line (requestId R1) via Fluent Bit
    U->>R: enter R1 in "Request ID"
    R->>L: query by text filter on R1
    L-->>R: edge line + action span for R1
    U->>H: GET the session
    H-->>U: stored state, read independently
```

Steps:

1. Start the game with the rehearsal tools enabled and tick "Fail next save".
2. Make a move. The response is 500 `SAVE_FAILED` and its body contains `requestId`. The same value is in the `X-Request-Id` header and on screen in the error line.
3. In `kubectl logs` for game-api, find the JSON line for that request: it carries the request id and trace id, and the action line reports the 500 outcome.
4. In Grafana, open the Request trace dashboard and paste the id into the Request ID box. All six visual panels and three log panels filter on it. The log panels show:
   - the edge (harbour) lines, from the stream labelled `source="nginx"`;
   - the egress gateway lines, from `source="egress"` (empty for a move, populated for hints);
   - the game-api action records, from `job="academy-w5-actions"`, which show status, outcome and duration.

   Log panels use Loki stream selectors and text filters. The visual panels aggregate those access-log records. This deployment grants anonymous Viewer access with no editing; do not rely on an administrator login or Explore access for the demo.
5. Read the session again with an independent request and compare it with what the error implied. This closes the loop: the failure, its id at every hop, and the stored state.

A rejected request that never reached the rules (for example a 429 or 413) is traced the same way: the edge line and the action span both exist, and the stored state is unchanged.

### Traffic and latency charts

Open `http://127.0.0.1:3000/d/p5-request-trace`. Leave Request ID blank for all traffic. The dashboard refreshes every 30 seconds and shows edge HTTP requests, egress model requests, edge p95 response time, requests per minute by hop, rolling p95 response times and HTTP-status bars. Totals and status bars use the selected time range; traffic uses a rolling one-minute window and latency graphs use five minutes.

These are log-derived measurements, not unique-player counts or pod CPU/memory metrics. Edge requests include static assets; a hint can appear at both edge and egress, so do not add the two hops as independent player actions. `No data` can mean no matching requests, an empty time window or missing log delivery. General service stdout is not automatically ingested by these Fluent Bit sidecars.

A local k6 page test generates edge traffic and its own client-side report; its results are not automatically stored as a separate Grafana datasource. Full-game load tests must use the application's encrypted API flow.

## 5. Health and readiness

| Component | Endpoint and probe | What it means |
|---|---|---|
| game-api | `/health` (startup, readiness), `/healthz` (liveness); process-only | Reports that the process is up. It deliberately does not call session-store, so a store outage degrades to 503 `STORE_UNAVAILABLE` for the player instead of restarting the pod |
| session-store | `/health` (startup, readiness) queries the Sessions table; liveness is a TCP check on the service port | A missing schema or database fault returns 503, so the pod leaves rotation without being restarted in a loop |
| hint | `/health`, `/healthz`; process-only | The service has no storage to check |
| harbour | HTTPS `/healthz` on port 8443 for startup, readiness and liveness | Checks NGINX itself rather than game-api |
| egress gateway | HTTP `/healthz` on port 8080 for startup, readiness and liveness | Checks NGINX itself rather than the model |
| Loki | `/ready` | Ready to accept pushes and queries |
| Grafana | `/api/health` | Grafana HTTP/database health; successful Loki queries are checked separately |
| Fluent Bit sidecars | `/api/v1/uptime` on port 2020 | The shipper process is alive; the probe never depends on Loki |

Health and readiness requests are never counted against rate limits, and they are never encrypted.

## 6. Accessing the tools

Both commands bind to the loopback address only, so nothing else on the host's network can reach them:

```bash
kubectl --context=minikube -n gf-frontend port-forward --address 127.0.0.1 svc/harbour 8443:443
kubectl --context=minikube -n gf-observability port-forward --address 127.0.0.1 svc/grafana 3000:3000
```

Open the game at `https://localhost:8443` (the mkcert certificate is trusted by the local browser). Open Grafana at `http://127.0.0.1:3000`, not `http://localhost:3000`. The game answers with an HSTS header, and browsers apply HSTS to the name `localhost` on every port, so `http://localhost:3000` would be upgraded to HTTPS and fail. An IP address is not covered by HSTS. The GitOps repository also provides a helper script that reopens the game tunnel when harbour restarts.

Loki runs without authentication inside the restricted cluster network. Grafana grants anonymous Viewer access; password and form login are disabled, and dashboard/admin writes are denied. Keep port-forwards bound to loopback; these settings are for this local demo, not a public multi-user deployment.

## 7. Operational runbooks

The deploy repository holds the runbooks for bootstrap, rollback, the private-repository switch and key rotation: <https://github.com/islandawolfe-02/Golden-Fleece-GitOps> (see `docs/`). Rollback is a manual, approved workflow that re-points the `release` tag to a known-good image without touching stored data.
