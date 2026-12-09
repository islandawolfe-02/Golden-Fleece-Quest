# Architecture

Golden Fleece Quest is a browser treasure-hunt game built as a small set of services and deployed with GitOps to a local Kubernetes cluster (minikube on an 8 GB arm64 MacBook, about 4.5 GB and 4 CPUs, with Calico for network policy). This document describes the one system that the three repositories build together.

| Repository | Holds |
|---|---|
| Golden-Fleece-Quest-Web | React and TypeScript front end, plus `harbour`, the NGINX edge image |
| Golden-Fleece-Quest-Services | The C# services (`game-api`, `session-store`, `hint`), the Node.js simulated model, the Python span collector, tests and CI |
| Golden-Fleece-GitOps | Kubernetes manifests (Kustomize), Argo CD applications, network policies, release promotion settings |

Related documents: [README](README.md), [ADR](ADR.md), [TECH-STACK](TECH-STACK.md), [SECURITY](SECURITY.md), [TESTING](TESTING.md), [OBSERVABILITY](OBSERVABILITY.md).

## 1. Overview and design principles

**In plain words.** A player moves a ship across a 7x7 sea chart to collect three treasures and reach the exit before the moves run out. The browser only draws and sends requests. Everything that decides what is allowed lives on the server, is stored once, and is observable end to end.

| Principle | What it means here |
|---|---|
| The server is the sole authority | The browser never sends game state. It sends a session id and an intent (move, hint). The server loads its own stored state and decides. |
| Pure rules core | The rules take a board, a state and an action, and return a result. No I/O, no clock, no randomness, no mutation of inputs. Randomness lives only in the board generator, behind an injected seed. |
| One owner per data | `session-store` is the only service that touches the SQLite file. `game-api` owns the rules and the public API. `hint` owns the model adapter. |
| Defence in depth | Limits, request ids and validation exist at the edge and again in every service. TLS ends at the edge, and request and response bodies stay encrypted to `game-api` on top of that. Default-deny network policies sit under all of it. |
| Fail safe and degrade, never crash | A broken dependency gives a clear error with a request id, or a fallback (a deterministic hint). Stored state is never half-written. |
| Everything declared in Git | The cluster state is what the GitOps repository says. Images are pinned by digest and only change by a reviewed pull request. |

## 2. System context (C4 level 1)

**In plain words.** A player plays in a browser over one HTTPS address. Maintainers change code and deployment settings only through GitHub. Inside the cluster, Argo CD pulls the desired state from Git, so nothing outside the cluster ever pushes into it. The hint model is outside the logical game boundary because it stands in for a third-party AI provider. Physically it is another pod in this same Minikube cluster, in `gf-external`, reached through the egress gateway.

```mermaid
flowchart LR
  player(["Player<br/>web browser"])
  maint(["Maintainer<br/>reviews and approves"])

  subgraph k8s["minikube cluster"]
    direction TB
    game["Golden Fleece Quest<br/>game, five backend services, data"]
    argo["Argo CD<br/>keeps the cluster equal to Git"]
    updater["Argo CD Image Updater<br/>watches for new releases"]
  end

  model["Hint model<br/>simulated external AI provider"]
  gh["GitHub<br/>three repositories and CI"]
  ghcr[("GitHub Container Registry<br/>multi-arch images")]

  player ==>|"plays over HTTPS"| game
  game -->|"asks for advice,<br/>only through the egress gateway"| model
  maint -->|"pull requests, reviews,<br/>release approval"| gh
  gh -->|"CI builds, scans<br/>and pushes images"| ghcr
  updater -->|"watches the release tag"| ghcr
  updater -->|"writes the new digest<br/>to a review branch"| gh
  argo -->|"pulls desired state<br/>from main"| gh
  argo -->|"syncs"| game
  game -->|"pulls images by digest"| ghcr

  classDef actor fill:#e5b432,stroke:#8a6a12,color:#0b1a33
  classDef svc fill:#123a63,stroke:#e5b432,stroke-width:2px,color:#ffffff
  classDef guard fill:#0b1a33,stroke:#e5b432,color:#ffffff
  classDef datastore fill:#1e5a8a,stroke:#9cc3e6,color:#ffffff
  classDef external fill:#3b3f46,stroke:#9aa3b2,color:#ffffff,stroke-dasharray:5 3
  classDef telemetry fill:#24493b,stroke:#7fc8a0,color:#ffffff
  classDef platform fill:#43305a,stroke:#c79be0,color:#ffffff
  class player,maint actor
  class game svc
  class argo,updater platform
  class model,gh,ghcr external
  style k8s fill:transparent,stroke:#e5b432,stroke-dasharray:4 3,color:#e5b432
```

Application image promotion reaches the cluster after the owner opens and merges the updater branch's PR into `main`; Argo CD then applies it. Platform-image updates follow their own reviewed GitOps changes.

Colours used in the diagrams: gold outline for the game services, dark navy for guards at the edges (proxies, limits, gateways), blue for data stores, green for observability, purple for the delivery platform, and grey dashed for the simulated external AI provider.

## 3. Containers (C4 level 2)

**In plain words.** The page and the API arrive through one NGINX edge called `harbour`. Behind it are five backend services: three C# services do the game work, a Node.js `model` stands in for an external AI provider, and a Python `collector` receives action spans. The only way out to the model is a locked-down egress gateway. Every arrow below is a connection the default-deny network policies explicitly allow; anything not drawn is blocked.

```mermaid
flowchart TB
  browser(["Browser"])

  subgraph fe["gf-frontend"]
    direction LR
    harbour["harbour (NGINX)<br/>TLS, static app, /api proxy,<br/>rate and size limits, request id"]
    hship["Fluent Bit<br/>sidecar"]
  end

  subgraph be["gf-backend"]
    direction LR
    api["game-api (C#)<br/>public API, rules,<br/>secure channel"]
    store["session-store (C#)<br/>sole owner of the data"]
    db[("SQLite<br/>on a PVC")]
    hint["hint (C#)<br/>model adapter,<br/>validator, fallback"]
  end

  subgraph eg["gf-egress"]
    direction LR
    egress["egress gateway (NGINX)<br/>the only way out"]
    eship["Fluent Bit<br/>sidecar"]
  end

  subgraph ext["gf-external"]
    model["model (Node.js)<br/>simulated AI provider"]
  end

  subgraph obs["gf-observability"]
    direction LR
    collector["collector (Python)<br/>action spans"]
    loki[("Loki<br/>logs")]
    grafana["Grafana<br/>dashboards"]
  end

  browser ==>|"HTTPS :443<br/>page and /api"| harbour
  harbour ==>|"HTTP :8080 /api<br/>X-Request-Id"| api
  api ==>|":8080"| store
  store ==> db
  api -->|":8080"| hint
  hint -->|":8080"| egress
  egress -->|":5056"| model
  api -.->|"action spans :4319"| collector
  collector -.->|"push :3100"| loki
  harbour -.->|"access log file"| hship
  egress -.->|"audit log file"| eship
  hship -.->|"push :3100"| loki
  eship -.->|"push :3100"| loki
  grafana -->|"query :3100"| loki

  classDef actor fill:#e5b432,stroke:#8a6a12,color:#0b1a33
  classDef svc fill:#123a63,stroke:#e5b432,stroke-width:2px,color:#ffffff
  classDef guard fill:#0b1a33,stroke:#e5b432,color:#ffffff
  classDef datastore fill:#1e5a8a,stroke:#9cc3e6,color:#ffffff
  classDef external fill:#3b3f46,stroke:#9aa3b2,color:#ffffff,stroke-dasharray:5 3
  classDef telemetry fill:#24493b,stroke:#7fc8a0,color:#ffffff
  classDef platform fill:#43305a,stroke:#c79be0,color:#ffffff
  class browser actor
  class api,store,hint svc
  class harbour,egress guard
  class db,loki datastore
  class model external
  class collector,grafana,hship,eship telemetry
  style fe fill:transparent,stroke:#e5b432,stroke-dasharray:4 3,color:#e5b432
  style be fill:transparent,stroke:#e5b432,stroke-dasharray:4 3,color:#e5b432
  style eg fill:transparent,stroke:#e5b432,stroke-dasharray:4 3,color:#e5b432
  style ext fill:transparent,stroke:#e5b432,stroke-dasharray:4 3,color:#e5b432
  style obs fill:transparent,stroke:#e5b432,stroke-dasharray:4 3,color:#e5b432
```

Thick arrows are the path of a game move. Thin arrows are other calls. Dotted arrows are logs and spans.

| Container | Language or base | Port | Responsibility |
|---|---|---|---|
| harbour | NGINX with the React build | 8443 (Service 443) | Ends TLS, serves the static app, proxies `/api` to `game-api`, applies rate and body-size limits, sets the request id, writes a JSON access log |
| game-api | C# on ASP.NET Core | 8080 | Public API, secure-channel middleware, rules, move safety, board generation, calls to the store and hint services, telemetry |
| session-store | C# on ASP.NET Core | 8080 | Validates and stores sessions and idempotency keys in SQLite, runs migrations |
| hint | C# on ASP.NET Core | 8080 | Asks the model through the gateway, validates the answer, falls back to a deterministic hint |
| egress gateway | NGINX | 8080 | Allow-list, timeouts and size limits for the only outbound path to the model, JSON audit log |
| model | Node.js | 5056 | Simulated external AI provider with success, validation and timeout modes |
| collector | Python | 4319 | Receives action spans from `game-api` and pushes them to Loki |
| Loki | Loki | 3100 | Log store on its own volume |
| Grafana | Grafana | 3000 | Dashboards and request-id queries |
| Fluent Bit sidecars | Fluent Bit | 2020 (health) | Tail the NGINX log files and push to Loki, with a bounded buffer |

The log files live on a shared volume that only NGINX writes. The sidecars mount it read-only, and NGINX never waits for the shipper, so a slow or dead shipper cannot block a request.

## 4. Components (C4 level 3)

### 4.1 game-api

**In plain words.** Every request passes through the same ordered pipeline. The order is deliberate: cheap checks first, then decryption, so a bad request is turned away before it can reach the rules or storage. Telemetry sits near the front so that even a rejected request gets its log line and span.

```mermaid
flowchart TB
  req(["Request from harbour"])

  subgraph pipe["Middleware pipeline, in order"]
    direction LR
    lab["1. Lab headers<br/>request id"]
    tel["2. Action telemetry<br/>log line and span"]
    rate["3. Rate limiter<br/>per-route policy"]
    size["4. Body size limit"]
    sec["5. Secure channel<br/>decrypt and encrypt"]
    err["6. Error mapping<br/>code, message, requestId"]
    gate["7. Request gate<br/>one move at a time"]
    lab --> tel --> rate --> size --> sec --> err --> gate
  end

  routes["Routes"]

  subgraph move["Handling a move"]
    direction LR
    idem["Idempotency-Key<br/>seen before? replay it"]
    load["Load session<br/>and version"]
    ifm["If-Match check<br/>412 if stale"]
    rules["Pure rules<br/>and voyage rules"]
    save["Save with the expected<br/>version and the key"]
    idem --> load --> ifm --> rules --> save
  end

  sclient["Session-store client<br/>timeouts, retries for reads only,<br/>circuit breaker"]
  hclient["Hint client<br/>timeout, circuit breaker,<br/>no retry"]
  storeSvc[("session-store")]
  hintSvc["hint"]
  coll["collector"]

  req --> lab
  gate --> routes
  routes -->|"move"| idem
  routes -->|"ask the seer"| hclient
  load --> sclient
  save --> sclient
  sclient -->|":8080"| storeSvc
  hclient -->|":8080"| hintSvc
  tel -.->|":4319"| coll

  classDef actor fill:#e5b432,stroke:#8a6a12,color:#0b1a33
  classDef svc fill:#123a63,stroke:#e5b432,stroke-width:2px,color:#ffffff
  classDef guard fill:#0b1a33,stroke:#e5b432,color:#ffffff
  classDef datastore fill:#1e5a8a,stroke:#9cc3e6,color:#ffffff
  classDef external fill:#3b3f46,stroke:#9aa3b2,color:#ffffff,stroke-dasharray:5 3
  classDef telemetry fill:#24493b,stroke:#7fc8a0,color:#ffffff
  classDef platform fill:#43305a,stroke:#c79be0,color:#ffffff
  class req actor
  class lab,rate,size,err,gate guard
  class tel,coll telemetry
  class sec,routes,idem,load,ifm,rules,save,sclient,hclient,hintSvc svc
  class storeSvc datastore
  style pipe fill:transparent,stroke:#e5b432,stroke-dasharray:4 3,color:#e5b432
  style move fill:transparent,stroke:#e5b432,stroke-dasharray:4 3,color:#e5b432
```

| Component | Job |
|---|---|
| Lab headers and request id | Keeps a safe request id from the edge or makes one, and echoes it in `X-Request-Id` and in every error body |
| Action telemetry | One structured completion line and one exported action span for each move request that reaches game-api; the line stays on stdout, and the span goes to the collector |
| Limits | A per-route rate limiter (429 with `Retry-After`) and a body-size check: 2 KB for an encrypted body, then 1 KB for the decrypted plain body (413) |
| Secure channel | Finds the session keys from `X-Secure-Session`, decrypts the body, runs the rest of the pipeline on plain bytes and encrypts the response. It sits outside error mapping, so error bodies are encrypted too |
| Error mapping | Turns every failure into `{ code, message, requestId }` with no stack trace |
| Request gate | Only moves take the gate, one at a time per process. Reads, hints and new games never wait for it, so a slow hint cannot block a move |
| Move handling | Looks up the `Idempotency-Key` first and replays a stored answer, then loads the session, compares `If-Match`, applies the rules and saves with the expected version |
| Rules engine and voyage rules | The pure rules decide a move. The voyage rule turns a crash into a rock or off the edge on a generated board into a lost voyage |
| Session-store client | Timeouts on every call, retries with jitter for reads only (a write is never retried), and a circuit breaker |
| Hint client | Sends the server's own stored state to `hint`, never browser state. Timeout and circuit breaker, no retry |

### 4.2 session-store

**In plain words.** `session-store` is the only service that touches the database. It has four internal routes, refuses a board that cannot be won, and saves each move in a single transaction.

```mermaid
flowchart LR
  api(["game-api"])
  front["Request id, rate limit,<br/>body size limit 32 KB"]

  create["POST /internal/sessions"]
  read["GET /internal/sessions/{id}"]
  save["POST /internal/sessions/{id}/moves"]
  key["GET /internal/idempotency/{key}"]

  val{"Board valid?<br/>no overlaps, reachable,<br/>budget fits"}
  bad["400 INVALID_REQUEST<br/>nothing stored"]
  tx["One transaction:<br/>check the expected version,<br/>write the new state, version + 1,<br/>store the idempotency key,<br/>delete keys older than 24 h"]
  ef["EF Core"]
  db[("game.db<br/>on the PVC")]
  init["migrate init container<br/>applies migrations before start"]

  api -->|":8080"| front
  front --> create
  front --> read
  front --> save
  front --> key
  create --> val
  val -->|"no"| bad
  val -->|"yes"| ef
  save --> tx --> ef
  read --> ef
  key --> ef
  ef --> db
  init -.-> db

  classDef actor fill:#e5b432,stroke:#8a6a12,color:#0b1a33
  classDef svc fill:#123a63,stroke:#e5b432,stroke-width:2px,color:#ffffff
  classDef guard fill:#0b1a33,stroke:#e5b432,color:#ffffff
  classDef datastore fill:#1e5a8a,stroke:#9cc3e6,color:#ffffff
  classDef external fill:#3b3f46,stroke:#9aa3b2,color:#ffffff,stroke-dasharray:5 3
  classDef telemetry fill:#24493b,stroke:#7fc8a0,color:#ffffff
  classDef platform fill:#43305a,stroke:#c79be0,color:#ffffff
  class api actor
  class front,bad guard
  class create,read,save,key,val,tx,ef svc
  class db datastore
  class init platform
```

Because the move, the version increase and the idempotency key commit together, a crash can never leave a move without its key or the reverse. A save with a stale expected version returns 412 `STALE_VERSION`, and a key reused for a different request returns 422 `IDEMPOTENCY_KEY_REUSED`; in both cases nothing is written.

### 4.3 hint

**In plain words.** `hint` treats the model as untrusted. It asks the model through the egress gateway, checks the answer against the moves the rules actually allow from the stored position, and falls back to a safe, predictable hint when the model is slow, down or wrong.

```mermaid
flowchart LR
  api(["game-api<br/>sends the stored state"])
  route["POST /internal/hint<br/>request checks"]
  perm["Permitted directions<br/>from the rules"]
  mc["Model client<br/>timeout, retry on connection error,<br/>502 or 503, circuit breaker"]
  egw["egress gateway"]
  model["model"]
  val{"Is the advice a<br/>permitted direction?"}
  ok["Model hint<br/>source: model"]
  fb["Deterministic fallback<br/>first permitted direction<br/>in N, E, S, W order"]

  api -->|":8080"| route
  route --> perm
  route --> mc
  mc -->|":8080"| egw
  egw -->|":5056"| model
  mc -->|"answer"| val
  perm -.-> val
  val -->|"yes"| ok
  val -->|"no"| fb
  mc -->|"timeout, gateway error<br/>or open breaker"| fb
  perm -.-> fb

  classDef actor fill:#e5b432,stroke:#8a6a12,color:#0b1a33
  classDef svc fill:#123a63,stroke:#e5b432,stroke-width:2px,color:#ffffff
  classDef guard fill:#0b1a33,stroke:#e5b432,color:#ffffff
  classDef datastore fill:#1e5a8a,stroke:#9cc3e6,color:#ffffff
  classDef external fill:#3b3f46,stroke:#9aa3b2,color:#ffffff,stroke-dasharray:5 3
  classDef telemetry fill:#24493b,stroke:#7fc8a0,color:#ffffff
  classDef platform fill:#43305a,stroke:#c79be0,color:#ffffff
  class api actor
  class route,perm,mc,val,ok svc
  class egw,fb guard
  class model external
```

The reply always says where the advice came from (`model` or `fallback`) and why a fallback was used (validation, timeout or unavailable). Nothing in this path changes the game state.

### 4.4 Browser title and saved voyages

Every page visit or reload opens the title. Play creates a new voyage; Resume voyage appears when `localStorage.goldenFleeceSessionId` points to a saved session and loads that session from the server. The browser keeps a pointer, not an authoritative database copy. Ship's papers can load a known session id. A new voyage does not delete older rows. Secure-channel keys are separate, live in memory and can be re-established after a restart.

## 5. Deployment view

**In plain words.** Each concern lives in its own namespace, and every namespace starts with all traffic denied. Only the specific flows below are opened. Network policies are enforced by Calico.

```mermaid
flowchart TB
  user["Browser"]

  subgraph argocd["namespace argocd"]
    root["Root Application"]
    iu["Image Updater"]
  end

  subgraph fe["gf-frontend"]
    feSvc["Service harbour :443"]
    feDep["Deployment harbour<br/>+ Fluent Bit sidecar<br/>+ TLS Secret (mounted read-only)"]
  end

  subgraph be["gf-backend"]
    apiSvc["Service game-api :8080"]
    apiDep["Deployment game-api"]
    stSvc["Service session-store :8080"]
    stDep["Deployment session-store<br/>(Recreate, init container migrate)"]
    pvc[("PVC session-data 1 Gi")]
    hSvc["Service hint :8080"]
    hDep["Deployment hint"]
  end

  subgraph eg["gf-egress"]
    egSvc["Service egress-gateway :8080"]
    egDep["Deployment egress-gateway<br/>+ Fluent Bit sidecar"]
  end

  subgraph ex["gf-external"]
    mSvc["Service model :5056"]
    mDep["Deployment model"]
  end

  subgraph ob["gf-observability"]
    cSvc["Service collector :4319"]
    lSvc["Service loki :3100"]
    lDep["Deployment loki (Recreate)"]
    lpvc[("PVC loki-data 1 Gi")]
    gSvc["Service grafana :3000"]
  end

  user -->|"HTTPS"| feSvc --> feDep
  feDep -->|"allowed"| apiSvc --> apiDep
  apiDep -->|"allowed: only game-api"| stSvc --> stDep --> pvc
  apiDep -->|"allowed: only game-api"| hSvc --> hDep
  hDep -->|"allowed: hint to gateway only"| egSvc --> egDep
  egDep -->|"allowed: gateway to model only"| mSvc --> mDep
  apiDep -->|"allowed"| cSvc
  cSvc -->|"allowed"| lSvc
  feDep -->|"log shipping, allowed"| lSvc
  egDep -->|"log shipping, allowed"| lSvc
  gSvc -->|"allowed"| lSvc
  lSvc --> lDep --> lpvc
  root -.->|"syncs"| fe
  root -.->|"syncs"| be
  iu -.->|"proposes digests"| root
```

Flows the network policies allow, and nothing else (plus DNS to `kube-dns` in every namespace):

| From | To | Port | Why |
|---|---|---|---|
| harbour | game-api | 8080 | The only way into the API |
| harbour | Loki | 3100 | Log shipping |
| game-api | session-store | 8080 | Sole owner of the database. No other pod may call it |
| game-api | hint | 8080 | Ask the seer |
| game-api | collector | 4319 | Action spans |
| hint | egress gateway | 8080 | The only route out of the backend namespace |
| egress gateway | model | 5056 | The only pod allowed to reach the model |
| egress gateway | Loki | 3100 | Audit log shipping |
| collector | Loki | 3100 | Span push |
| Grafana | Loki | 3100 | Queries |

Consequences: `hint` cannot reach `session-store`, and a pod in the backend namespace that tries to call the model directly is dropped by policy; the call has to go through the gateway, where it is allow-listed, time-limited and logged. Resource requests and limits are set on every container because memory is the binding constraint of the cluster; for example the .NET services run with limits of 160 to 192 MiB and the NGINX pods with 48 to 64 MiB.

## 6. Sequences

### 6.1 Secure channel handshake

**In plain words.** TLS ends at the edge, so the hop from `harbour` to `game-api` is plain HTTP inside the cluster. To keep game bodies unreadable on that hop, the browser and `game-api` agree on keys once per page load, then every body is encrypted. The server key pair is ephemeral and thrown away immediately, so there is no long-lived key to leak.

```mermaid
sequenceDiagram
  participant B as Browser (Web Crypto)
  participant H as harbour
  participant G as game-api
  B->>B: generate ECDH P-256 key pair (private key non-extractable, memory only)
  B->>H: POST /api/secure/handshake { v, clientPublicKey } over TLS
  H->>G: same request over HTTP, with X-Request-Id
  G->>G: check the point is on the curve
  G->>G: generate a fresh server ECDH key pair for this handshake
  G->>G: ECDH shared secret, then HKDF-SHA256 with a random salt
  Note over G: two keys: one for requests, one for responses
  G->>G: keep only the two derived keys under secureSessionId, discard the server private key
  G-->>B: 200 { v, secureSessionId, serverPublicKey, salt, expiresInSeconds: 1800 }
  B->>B: same ECDH and HKDF, keep two AES-GCM keys
```

Cipher and framing: AES-256-GCM with a fresh 12-byte random IV for every body. The associated data binds the method and path, and for requests also the `If-Match` and `Idempotency-Key` header values, so a captured request cannot be altered or replayed under a new key. Keys expire after 30 idle minutes (refreshed only after a successful decrypt), and `game-api` holds at most 1000 secure sessions, evicting expired ones first. After a `game-api` restart or an expiry the browser receives 401 `SECURE_SESSION_UNKNOWN`, silently re-handshakes and repeats the same request once. The client also rejects an unencrypted success answer on an encrypted route as tampering. Details are in [SECURITY](SECURITY.md).

### 6.2 A move, end to end

```mermaid
sequenceDiagram
  participant B as Browser
  participant H as harbour
  participant G as game-api
  participant S as session-store
  B->>H: POST /api/sessions/{id}/actions<br/>X-Secure-Session, If-Match, Idempotency-Key, encrypted body
  H->>H: end TLS, check rate and size, set X-Request-Id
  H->>G: forward unchanged
  G->>G: limits, decrypt body
  G->>S: load session, version and board
  S-->>G: stored state
  alt If-Match does not equal the stored version
    G-->>B: 412 STALE_VERSION (encrypted, nothing written)
  else version matches
    G->>G: rules decide the move
    alt legal move
      G->>S: save move, version + 1 and idempotency key in one transaction
      S-->>G: saved
      G-->>B: 200 new state, ETag (encrypted body)
    else refused on the reference board (wall, edge)
      G-->>B: 409 ILLEGAL_ACTION (encrypted, nothing written)
    else move after the game ended
      G-->>B: 409 GAME_COMPLETE (encrypted, nothing written)
    else crash on a generated board (rock or edge)
      G->>S: save status lost, version + 1
      G-->>B: 200 status lost, position and score unchanged
    end
  end
  B->>G: GET /api/sessions/{id} (independent check)
  G-->>B: stored state
```

On the fixed 3x3 reference board a wall or edge move is refused with 409 and no state change. On a generated board the same move is a real danger: the voyage ends as an accepted move (200, `lost`, version incremented), and any further move gets 409 `GAME_COMPLETE`. A move that loses the race to a newer one fails the version check and is refused with 412 rather than overwriting.

### 6.3 Idempotent retry

**In plain words.** If a network drop hides the reply, the browser can safely repeat the same request. The server recognises the key and returns the original answer instead of moving twice.

```mermaid
sequenceDiagram
  participant B as Browser
  participant G as game-api
  participant S as session-store
  B->>G: move east, Idempotency-Key K
  G->>S: apply and store K with the response (one transaction)
  S-->>G: saved
  G--xB: reply lost
  B->>G: same move, same Idempotency-Key K
  G->>S: look up K
  S-->>G: stored first response
  G-->>B: the first response again (no second move)
  B->>G: same key K with a different body
  G-->>B: 422 IDEMPOTENCY_KEY_REUSED (nothing written)
```

Keys are kept for 24 hours and deleted on write in the same transaction, so no background job is needed. A replay is re-encrypted with a fresh IV, so the ciphertext differs while the plain bytes are identical.

### 6.4 Ask the seer

```mermaid
sequenceDiagram
  participant B as Browser
  participant G as game-api
  participant S as session-store
  participant H as hint
  participant E as egress gateway
  participant M as model
  B->>G: request a hint (session id only)
  G->>S: load the stored state and board
  G->>H: stored state and board
  H->>E: ask, with X-Request-Id
  E->>M: forward (allow-listed destination)
  alt model answers with a legal direction
    M-->>E: advice
    E-->>H: advice
    H-->>G: advice, source model
  else model answers with an impossible direction
    M-->>E: bad advice
    E-->>H: bad advice
    H->>H: validator rejects it
    H-->>G: fallback hint, reason validation
  else model too slow
    M--xE: no answer before the gateway read timeout
    E-->>H: 504
    H-->>G: fallback hint, reason timeout
  end
  G-->>B: 200 hint
  Note over G,S: a hint never writes game state
```

The gateway read timeout is deliberately shorter than the model's own deadline, so a slow model produces a visible gateway 504 and a clean fallback instead of being masked. The fallback is the first legal direction in N, E, S, W order. If `hint` itself is unreachable or its breaker is open, `game-api` answers 503 `HINT_UNAVAILABLE`; moves keep working.

### 6.5 Store outage

**In plain words.** If `session-store` goes down, the game does not crash or hang. Players get a clear 503 with a request id, the circuit breaker stops hammering the store, Kubernetes takes the broken pod out of rotation without a restart loop, and play resumes on its own once the store is back.

```mermaid
sequenceDiagram
  autonumber
  participant B as Browser
  participant G as game-api
  participant S as session-store
  participant K as Kubernetes

  rect rgba(200, 80, 80, 0.12)
    Note over S: database or pod unavailable
    B->>G: move (encrypted)
    G->>S: load session (1 s per attempt, retried with jitter)
    S--xG: no answer
    G-->>B: 503 STORE_UNAVAILABLE with requestId (encrypted)
  end

  rect rgba(229, 180, 50, 0.14)
    Note over G: half of the recent calls failed, so the breaker opens for 10 s
    B->>G: next move
    G-->>B: 503 at once with Retry-After, store not called
  end

  rect rgba(120, 160, 220, 0.14)
    K->>S: readiness probe GET /health (queries the database)
    S-->>K: 503, pod marked Not Ready and removed from the Service
    K->>S: liveness probe TCP :8080
    S-->>K: port open, so no restart
  end

  rect rgba(127, 200, 160, 0.14)
    Note over G,S: after the break, the breaker half-opens and lets one trial call through
    G->>S: trial read
    S-->>G: 200
    Note over G: breaker closes and play resumes
  end
```

`session-store` readiness queries the database, so the pod leaves rotation while the volume or migration is unavailable. Its liveness probe is a plain TCP check, so a database error never causes a restart loop; the pod restarts only if the process stops listening. A write commits atomically or rolls back. A timeout or lost response does not by itself prove that no commit occurred; the client must re-read or retry with the same idempotency key to reconcile an unknown result. The breaker opens when at least half of at least three calls in a 30-second window fail, and stays open for 10 seconds.

### 6.6 Tracing a failed request id

```mermaid
sequenceDiagram
  participant B as Browser
  participant H as harbour
  participant G as game-api
  participant C as collector
  participant L as Loki
  participant R as Grafana
  B->>H: action with the injected SAVE_FAILED fault
  H->>G: X-Request-Id set by the edge
  G->>G: fault raised, error mapped
  G-->>B: error body { code, message, requestId } and X-Request-Id header
  G->>G: structured log line with RequestId and TraceId
  G->>C: action span (requestId, status, outcome, duration)
  C->>L: push span line
  H->>L: edge log line with the same id (via the sidecar)
  R->>L: query by requestId
  L-->>R: edge access record and action span
  Note over G,R: inspect general service stdout separately with kubectl logs
  B->>G: GET the session
  G-->>B: stored state unchanged
```

One id correlates the browser error, edge access record, .NET stdout line and action span. Grafana queries the access records and exported span; `kubectl logs` supplies the general .NET service log. The follow-up GET proves the failed request stored nothing. More in [OBSERVABILITY](OBSERVABILITY.md).

### 6.7 Release and rollback with GitOps

**In plain words.** A release builds tested application images. A controller in the cluster notices the approved `release` digest and writes the configured overlays on `image-updates`. The owner opens a pull request, waits for checks, reviews and merges it. Only then does Argo CD change the cluster. Rolling back means pointing the release tag at an older, known-good image; the database is never touched.

```mermaid
sequenceDiagram
  participant M as Maintainer
  participant CI as App repo CI
  participant R as GHCR
  participant IU as Image Updater
  participant D as GitOps repo
  participant A as Argo CD
  participant K as Cluster
  M->>CI: publish a release vX.Y.Z
  CI->>CI: build, test, vulnerability gate
  CI->>R: push multi-arch image tagged vX.Y.Z
  M->>CI: approve the protected release step
  CI->>R: move tag release to the new digest
  IU->>R: poll tag release
  R-->>IU: new digest
  IU->>D: commit digest to branch image-updates
  M->>D: open pull request to main, CI checks, review, merge
  A->>D: pull main
  A->>K: sync by digest
  Note over M,K: rollback
  M->>CI: run rollback workflow with an existing version (protected approval)
  CI->>R: re-point release to that version's digest
  IU->>D: propose the known-good digest
  M->>D: review and merge
  A->>K: sync older image, volumes untouched
```

The current migrations are additive (section 7), supporting compatibility with the older images tested against that schema. A rollback candidate still needs compatibility verification; additive schema changes alone do not prove that every historical binary is compatible. Argo CD syncs with pruning off and self-heal on, and the volumes are never pruned.

## 7. Data model and persistence

**In plain words.** Two tables hold everything. `Sessions` keeps each voyage, its board and its version. `IdempotencyKeys` keeps the first answer to every keyed move, so a repeated request gets the same answer instead of a second move.

```mermaid
erDiagram
  SESSIONS ||--o{ IDEMPOTENCY_KEYS : "keyed moves"
  SESSIONS {
    string SessionId PK "32 hex characters"
    string BoardId "reference or random-7x7"
    string StateJson "position, moves left, score, collected, status"
    string BoardJson "rocks, treasures, budget (nullable)"
    long Seed "never returned by the API (nullable)"
    long Version "plus one per accepted move"
  }
  IDEMPOTENCY_KEYS {
    string IdempotencyKey PK "sent by the browser"
    string SessionId "the session it changed"
    string BodyHash "fingerprint of the request"
    int ResponseStatus "status of the first answer"
    string ResponseBody "the first answer, replayed"
    long ResultVersion "session version after the move"
    datetime CreatedAtUtc "older than 24 h counts as new"
  }
```

The four migrations, applied in order and all expand-only:

```mermaid
flowchart LR
  m1["1. InitialSessions<br/>the Sessions table"]
  m2["2. AddBoardJsonAndSeed<br/>board and seed columns"]
  m3["3. AddVersion<br/>the ETag version"]
  m4["4. AddIdempotencyKeys<br/>the replay table"]
  m1 --> m2 --> m3 --> m4
  classDef actor fill:#e5b432,stroke:#8a6a12,color:#0b1a33
  classDef svc fill:#123a63,stroke:#e5b432,stroke-width:2px,color:#ffffff
  classDef guard fill:#0b1a33,stroke:#e5b432,color:#ffffff
  classDef datastore fill:#1e5a8a,stroke:#9cc3e6,color:#ffffff
  classDef external fill:#3b3f46,stroke:#9aa3b2,color:#ffffff,stroke-dasharray:5 3
  classDef telemetry fill:#24493b,stroke:#7fc8a0,color:#ffffff
  classDef platform fill:#43305a,stroke:#c79be0,color:#ffffff
  class m1,m2,m3,m4 datastore
```

| Item | Detail |
|---|---|
| Version | The `ETag` is the version, and `If-Match` is checked against it. It rises by one on each accepted move |
| Seed | Stored with the session and written to the board-creation log line so a layout can be reproduced, but never sent to the client |
| Board | The generated rocks, treasures and budget are stored, so a restart restores the identical board. The generator is never called on load. Rows from before the board columns existed read as the reference board |
| Idempotency keys | The first answer is stored for 24 hours. Older keys are deleted inside the next write transaction. `SessionId` links a key to its session; the store's code enforces that link, not a database constraint |
| Applying migrations | An explicit `migrate` init container in the `session-store` pod, using the same image and volume. Re-running it finds nothing to apply. The service never creates its schema implicitly |
| Single writer | One replica with the `Recreate` strategy, so the old pod stops before the new one opens the SQLite file on the volume. Argo CD never prunes the volume |
| New game vs storage | Play/New game adds a session. Deleting storage destroys every session and is never a reset |
| Lifetime | Game sessions have no automatic expiry. Stopping and starting Minikube retains the PVC; deleting the cluster or its storage can destroy it. The 30-minute secure-key expiry and 24-hour idempotency retention do not delete voyages |

The current expand-only migrations retain existing columns and tables. This supports the tested rollback candidates, but changes to data semantics still need compatibility checks.

## 8. Board generation

```mermaid
flowchart TB
  start["Start game<br/>(boardId)"] --> ref{"boardId is reference?"}
  ref -->|"yes"| fixed["Fixed 3x3 board, budget 6"]
  ref -->|"no"| gen["Seeded random generator<br/>place 3 treasures and 10 rocks<br/>on the 47 free cells"]
  gen --> bfs{"BFS: start reaches<br/>every treasure and the exit?"}
  bfs -->|"no, fewer than 100 attempts"| gen
  bfs -->|"no, 100 attempts used"| fb["Hand-verified fallback board"]
  bfs -->|"yes"| route["Shortest route over the<br/>6 treasure orders"]
  route --> budget["budget = max(route + 10, 30)"]
  budget --> save["Store board, budget and seed<br/>with the session"]
  fb --> save
  fixed --> save
```

| Constant | Value |
|---|---|
| Board size | 7x7, start (0,0), exit (6,6) |
| Treasures | 3, worth 10 each, win by standing on the exit with all three (score 30) |
| Rocks (walls) | 10, never on the start, exit or a treasure |
| Generation attempts | up to 100, each checked by BFS |
| Move budget | shortest start-to-all-treasures-to-exit route over the 6 possible treasure orders, plus 10, with a floor of 30 |
| Reference board | fixed 3x3, one treasure worth 10, budget 6, winning by East, East, South, South; always selectable so the original rules stay demonstrable |

The randomness is injected as a seeded source, so tests are deterministic. A property test checks 1,000 seeds for solvability. The fallback board is shipped in the image, validated at startup, and a service with an invalid fallback refuses to start rather than serve an unwinnable game.

## 9. Cross-cutting concerns

### Request ids and tracing

The edge sets `X-Request-Id` and does not trust a client-supplied one. Each service keeps the incoming id or makes one if it is missing, adds it to every log line and every error body, and passes the W3C `traceparent` header on.

### Limits at both layers

| Layer | Limit |
|---|---|
| harbour | Request rate limit with 429 and `Retry-After`; body-size limit with 413; both rejected before reaching any service |
| game-api | Per-route rate limiter; 1 KB plain body, 2 KB encrypted body; a handshake rate limit |
| session-store, hint | A backstop body limit (32 KB and 16 KB) and rate limiter |
| egress gateway | Allow-list, size limit and read timeout on the model path |

### Probes and health

| Service | Readiness | Liveness | Notes |
|---|---|---|---|
| game-api | `/health` (process only) | `/healthz` (process only) | Does not depend on the store, so a store outage gives clean 503s rather than restarts |
| hint | `/health` (process only) | `/health` (process only) | |
| session-store | `/health` queries the database | TCP on the service port | Not Ready while the volume or migration is unavailable, never restarted for a transient error |
| harbour | `/healthz` over HTTPS | `/healthz` over HTTPS | NGINX has its own probes |
| egress gateway | `/healthz` over HTTP | `/healthz` over HTTP | NGINX health is independent of the model and Loki |
| Fluent Bit sidecars | `/api/v1/uptime` on 2020 | `/api/v1/uptime` on 2020 | Separate container probes; Loki output health is not the readiness criterion |
| Loki, Grafana | `/ready`, `/api/health` | | |

A start-up probe allows the .NET services time to start before liveness applies.

### Error contract

Every failure returns a JSON body of the shape `{ code, message, requestId }`. There are no stack traces, and the code is stable so a client can branch on it. Main codes: `INVALID_REQUEST` (400), `ENCRYPTION_REQUIRED` and `DECRYPTION_FAILED` (400), `SECURE_SESSION_UNKNOWN` (401), `NOT_FOUND` (404), `ILLEGAL_ACTION` and `GAME_COMPLETE` (409), `STALE_VERSION` (412), `IDEMPOTENCY_KEY_REUSED` (422), `PAYLOAD_TOO_LARGE` (413), `TOO_MANY_REQUESTS` (429), `STORE_UNAVAILABLE` and `HINT_UNAVAILABLE` (503).

### Configuration and resources

All configuration is read from environment variables set from the manifests in the GitOps repository, and no secret value is ever an environment variable in Git. The manually created Secrets include the `harbour` TLS certificate and the Image Updater deploy key; private-repository or registry access can require additional credentials. Every container has CPU and memory requests and limits, and `session-store` runs with a read-only root file system and dropped capabilities, writing only to its volume and a temporary directory. The model and collector have the smallest limits (96 MiB and 64 MiB).

### Resilience policies

All three clients use timeouts and circuit breakers from the resilience package. Only store reads and selected transient model failures retry. Store writes and the game-api-to-hint call do not retry inside those clients; a browser retry of a move keeps its idempotency key. A timed-out call whose result is unknown is reported as such so the client can re-read the stored state.

## 10. Quality attributes

| Attribute | How the design achieves it |
|---|---|
| Availability | A broken store or hint service degrades only its own feature; the model path falls back to a deterministic hint; probes take unready pods out of rotation without restart loops; single-writer volume with `Recreate` avoids corruption |
| Integrity | Server-side authority, pure rules, `If-Match` versioning, idempotency keys, one transaction per move, expand-only migrations, an authenticated cipher that binds method, path and the safety headers |
| Confidentiality | TLS at the edge, AES-GCM bodies to `game-api`, ephemeral keys, default-deny network policies, no secrets in Git, no body or key ever logged, seed never returned |
| Observability | One request id from browser to Loki, structured logs, action spans, edge and gateway audit logs in Grafana (see [OBSERVABILITY](OBSERVABILITY.md)) |
| Operability | Everything declared in Git, digest-pinned images, reviewed promotion, a one-step rollback that leaves data alone, small bounded resource limits |
| Accessibility | A keyboard-playable board, live-region announcements, reduced-motion support and focus management in the web app (see [TESTING](TESTING.md)) |
