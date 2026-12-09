# Security

How Golden Fleece Quest protects the player, the game state and the cluster, and why each control exists. Related: [ARCHITECTURE.md](ARCHITECTURE.md), [ADR.md](ADR.md), [TECH-STACK.md](TECH-STACK.md), [TESTING.md](TESTING.md), [OBSERVABILITY.md](OBSERVABILITY.md), [README.md](README.md).

## 1. Goals and principles

The local demo has no player accounts or profile fields. Its security goals focus on game-state integrity, availability and a restricted platform; avoid personal data in demonstration inputs and audit evidence.

| Principle | What it means here |
|---|---|
| The server is authoritative | The browser only shows state. Every rule (walls, edges, budget, completion) is decided by the C# rules on the server, and a rejected action changes nothing. The hint advice is computed from the server's own stored state, never from anything the browser sends. |
| Defence in depth | The same threat is met at several layers: edge limits and service limits, edge TLS and application-layer encryption, network policy and input validation. |
| Least privilege | Game and observability workloads have narrow network flows, numeric non-root users, dropped capabilities and read-only root filesystems. Workloads that need no Kubernetes API access have no token; Argo CD and Image Updater require scoped API credentials. |
| No secrets in Git | Certificates, deploy keys and registry credentials are created by hand in the cluster. Repository checks block secret patterns and any Secret manifest. |
| Fail closed | An unknown session, a failed decryption, an unexpected unencrypted answer or a missing release approval all end in a refusal, not a guess. |

## 2. Trust boundaries

```mermaid
flowchart LR
    subgraph Untrusted["Untrusted"]
        B["Browser<br/>(React app, in-memory keys)"]
    end
    subgraph Cluster["Kubernetes cluster (Calico, default-deny)"]
        subgraph FE["gf-frontend"]
            H["harbour<br/>NGINX edge: TLS, limits, headers"]
        end
        subgraph BE["gf-backend"]
            G["game-api<br/>decrypts, validates, rules"]
            S["session-store<br/>SQLite on a volume"]
            T["hint"]
        end
        subgraph EG["gf-egress"]
            E["egress gateway<br/>one allowed destination"]
        end
        subgraph EX["gf-external"]
            M["simulated model<br/>(untrusted answers)"]
        end
        subgraph OB["gf-observability"]
            O["collector, Loki, Grafana"]
        end
    end
    B -- "TLS 1.2/1.3 + encrypted bodies" --> H
    H -- "plain HTTP, bodies still ciphertext" --> G
    G -- "HTTP" --> S
    G -- "HTTP" --> T
    T -- "HTTP" --> E
    E -- "HTTP" --> M
    G -. "action spans" .-> O
    H -. "access logs" .-> O
    E -. "audit logs" .-> O
```

| Boundary | What crosses it | Protection |
|---|---|---|
| Browser to harbour | Everything the player sends | TLS, HSTS, CSP and other headers, rate and size limits, application-layer encryption of bodies |
| harbour to game-api | Proxied API calls | Network policy (only harbour may reach game-api), encrypted bodies, request id replaced at the edge |
| game-api to session-store and hint | Game state, hint requests | Network policy (session-store accepts only game-api; hint accepts only game-api), timeouts, retries with idempotency, validation on arrival |
| hint to the model | Board and state for advice | Only through the egress gateway; the answer is validated before it reaches the player |
| Services to observability | Spans and log lines | Narrow policy flows only; no bodies, keys or query strings are logged |

## 3. Threat model (STRIDE)

| Category | Threat | Mitigation | Where |
|---|---|---|---|
| Spoofing | A client forges `X-Request-Id` to pollute logs or hide a trace | The edge replaces the inbound id with its own; services accept only a short safe-character id and otherwise generate one | harbour `nginx.conf`, services lab headers |
| Spoofing | An attacker answers as the server on the plain hop (forged success) | The browser treats any unencrypted answer on an encrypted route as tampering, except the listed pre-decrypt errors, 413 and 429, and shows "result unknown" | ADR-0019 Amendment 2, web API client |
| Spoofing | A handshake is answered by an attacker | The handshake runs inside TLS to harbour; network policy limits who can reach game-api | ADR-0005, ADR-0019, GitOps policies |
| Tampering | A request body or response body is modified in transit | AES-256-GCM authentication tag; any change fails decryption with one error code and nothing is saved | game-api secure channel |
| Tampering | A body is replayed against another route | The AAD binds the method and path | ADR-0019 |
| Tampering | A captured move is replayed with a changed `If-Match` or `Idempotency-Key` | Both headers are bound into the request AAD; a changed value fails decryption, and the same key returns the original answer without a second move within the 24-hour record-retention window | ADR-0019 Amendment 2, ADR-0007 |
| Tampering | Two writers or a stale tab overwrite each other | Optimistic concurrency (`ETag` / `If-Match`, 412 `STALE_VERSION`) and a compare-and-swap save | game-api, session-store |
| Tampering | A malicious or buggy model answers with an illegal move | The hint is validated against the rules before it is returned; otherwise a deterministic fallback hint is used | hint, game-api |
| Tampering | A pull request adds a Secret, another project or an unpinned image to the deploy repo | Policy checks in CI, protected `main`, Argo CD project limits | GitOps checks, Argo CD projects |
| Repudiation | A failed or rejected action cannot be traced | Request ids correlate responses, stdout, access logs and action spans. An edge rejection has an edge record but no game-api span because it never reached the API | [OBSERVABILITY.md](OBSERVABILITY.md) |
| Information disclosure | Bodies are readable on the plain hop inside the cluster | App-layer payload encryption between browser and game-api | ADR-0019 |
| Information disclosure | Stack traces or internals leak in errors | One error shape `{ code, message, requestId }`; unhandled faults return a generic message | services error mapping |
| Information disclosure | Logs carry secrets or personal data | Logs hold paths without query strings, status codes and ids; no bodies, keys, salts or IVs; synthetic identifiers only | harbour log format, services |
| Information disclosure | The server key leaks later and exposes recorded traffic | A fresh ephemeral server key per handshake, discarded at once: no long-lived key to leak (forward secrecy) | ADR-0019 |
| Information disclosure | Decryption failures act as an oracle | One code and one message for every decryption failure | ADR-0019 |
| Denial of service | Request floods or huge bodies | Edge `limit_req` and body limit; per-route rate limits and body limits in each service (429 and 413); handshake rate limit; bounded secure-session table with idle expiry | harbour, services |
| Denial of service | A slow or failing dependency stalls play | Timeouts, retries only where safe, circuit breakers, graceful degradation (hint falls back, store outage is 503 not a hang) | services |
| Denial of service | A handshake flood evicts a real player's key | The table is bounded; expired entries go first; the player silently re-handshakes and no game data is lost | ADR-0019 |
| Elevation of privilege | A compromised pod moves sideways or calls out | Default-deny policies enforce listed flows and the hint-to-model gateway route. The model is inside `gf-external`; DNS and observability flows are explicit exceptions | GitOps `network-policies` |
| Elevation of privilege | Container breakout or privilege escalation | Non-root, `allowPrivilegeEscalation: false`, capabilities dropped, read-only root file system, seccomp `RuntimeDefault`, no service account token | GitOps deployments |
| Elevation of privilege | A bad image reaches the cluster | Images pinned by digest, Action versions pinned by commit, vulnerability gates, promotion by reviewed pull request and a protected release environment | CI, Image Updater, GitOps |
| Elevation of privilege | An XSS runs script in the page | A strict Content Security Policy (`script-src 'self'`, no inline script, `frame-ancestors 'none'`) | harbour |

## 4. Layered controls

### 4.1 TLS and headers at the harbour edge

harbour is the only entry point. It terminates TLS 1.2 and 1.3 with an mkcert certificate that is mounted from a Secret created by hand; the key never enters Git or an image. Every response carries:

| Header | Purpose |
|---|---|
| `Strict-Transport-Security` | The browser must use HTTPS for this name (short max-age) |
| `Content-Security-Policy` | `default-src 'none'` with `'self'` allowed only for scripts, styles, images, fonts and connections; no framing, no forms, no plugins |
| `X-Content-Type-Options: nosniff` | No MIME sniffing |
| `Referrer-Policy: no-referrer`, `Permissions-Policy`, `Cross-Origin-Opener-Policy: same-origin` | Reduce leakage and browser capabilities |
| `X-Request-Id` | The id for this request, set by the edge |

Only `GET` and `POST` reach `/api/`; `/internal/` is never reachable from outside. Edge errors use the same JSON error shape as the services.

### 4.2 Application-layer payload encryption (ADR-0019)

TLS ends at harbour, so the hop from harbour to game-api is plain HTTP inside the cluster. The request and response bodies on the five game routes stay encrypted all the way to game-api, so anything that reads that hop sees ciphertext.

```mermaid
sequenceDiagram
    participant B as Browser
    participant G as game-api
    B->>B: new ECDH P-256 key pair (private key non-extractable)
    B->>G: POST /api/secure/handshake { v, clientPublicKey }
    G->>G: check the point is on the curve
    G->>G: new ephemeral ECDH key pair, shared secret
    G->>G: HKDF-SHA256 (salt, info with session id) -> request key and response key
    G->>G: discard the server private key, keep only the two derived keys
    G-->>B: { secureSessionId, serverPublicKey, salt, expiresInSeconds }
    B->>B: same derivation
    B->>G: encrypted request + X-Secure-Session
    G-->>B: encrypted response
```

| Element | Choice |
|---|---|
| Key agreement | ECDH on P-256; the server validates that the client point is on the curve |
| Key derivation | HKDF with SHA-256 over the shared secret and a random 32-byte salt; the `info` text carries the session id and a direction, so there is one key for requests and a different key for responses |
| Cipher | AES-256-GCM with a fresh random 12-byte IV for every body and a 16-byte tag; a new random IV is generated for each encryption |
| Associated data | `GFQ1`, method and path. For requests it also binds the `If-Match` and `Idempotency-Key` header values (empty when absent). A response is bound to the method and path it answers |
| Forward secrecy | The server key pair is created per handshake and dropped at once. There is no server key to configure, store or rotate, and no Secret |
| Key storage | Derived keys live only in game-api memory and browser memory. Secure sessions expire after 30 minutes without a successful POST decryption; GET does not refresh that timer. The table holds at most 1000 |
| Enforcement | The five game routes require encryption. A plaintext body, or a missing `X-Secure-Session`, is rejected with 400 `ENCRYPTION_REQUIRED`. Health, readiness and the OpenAPI document are not encrypted |
| Error behaviour | Any failure to decrypt (malformed envelope, wrong key, tampering, wrong route) gives the same 400 `DECRYPTION_FAILED` with the same message. An unknown or expired session gives 401 `SECURE_SESSION_UNKNOWN` and the browser re-handshakes once |
| Dependencies | None added. Web Crypto in the browser; `System.Security.Cryptography` in C# |

A shared known-answer test vector fixes every byte of the contract, so the TypeScript and C# implementations are proven to agree. The primitives are library calls; the project code only wires them together.

**MITM hardening (Amendment 2).** A review against an active attacker on the plain hop found and closed two gaps:

- Request replay. The request AAD binds the two integrity-critical headers, so replaying a captured move with a fresh `Idempotency-Key` fails to decrypt, and replaying it with the same key returns the original answer without applying a second move.
- Response forgery. The browser trusts the response content type: an unencrypted 2xx, 409, 412 or 422 on an encrypted route is never parsed or shown; the result is reported as unknown. Only the pre-decrypt error codes, 413 and 429 may arrive unencrypted, because they carry no game data.

Idle expiry is refreshed only after a successful decryption, because the plain session id is not proof of key possession. AES-GCM authenticates content; move deduplication additionally depends on the Idempotency-Key and its retained record. It does not add player authorization or unlimited replay protection.

### 4.3 Limits and validation

| Control | Where | Behaviour |
|---|---|---|
| Rate limit | Edge `limit_req` | 429 `TOO_MANY_REQUESTS` with `Retry-After`; the edge sees the client address, so this is the per-client limit |
| Rate limits | Each service | Per-route policies (moves, hints, reads, starts, handshakes) answered before any rule or storage code runs |
| Body size | Edge and services | 413 `PAYLOAD_TOO_LARGE`; the edge and game-api allow room for the encrypted envelope; after decryption the plain-body limit still applies |
| Input validation | Every trust boundary | Strict body shapes, id patterns, header formats and board checks; invalid input gives 400 `INVALID_REQUEST` and stores nothing. The store validates boards again, and the hint service validates the board it receives |
| Error contract | All services | `{ code, message, requestId }`; no stack traces or internals |
| Optimistic concurrency | `ETag` / `If-Match` | A stale version gives 412 and nothing is written; there are no lost updates |
| Idempotency | `Idempotency-Key` | A repeated request returns the original answer byte for byte with `Idempotent-Replayed: true`; the same key with a different request gives 422 |

### 4.4 Network isolation

Every namespace (`gf-frontend`, `gf-backend`, `gf-egress`, `gf-external`, `gf-observability`) starts from a default-deny policy for ingress and egress, enforced by Calico. DNS is allowed explicitly. The allowed flows are:

| From | To | Port |
|---|---|---|
| harbour | game-api | 8080 |
| game-api | session-store, hint | 8080 |
| game-api | collector (action spans) | 4319 |
| hint | egress gateway | 8080 |
| egress gateway | simulated model | 5056 |
| harbour, egress gateway, collector, Grafana | Loki | 3100 |

Network policy denies direct calls from hint or frontend pods to session-store. This is service isolation, not player authorization: the public game API has no accounts, and a known game session id can be loaded through it. The model is reachable only from the egress gateway, and the gateway forwards only the one hint route; anything else is refused and logged. The hint answer is validated before it reaches the player.

### 4.5 Workload hardening

The game and observability containers run as numeric non-root users, with privilege escalation disabled, capabilities dropped, read-only root filesystems, `RuntimeDefault` seccomp and resource limits. Writable PVC or `emptyDir` mounts serve the declared data paths. Platform controllers are a separate scope and need reviewed Kubernetes API/RBAC access. Log folders are mounted read-only into the log shippers, so a compromised shipper cannot alter evidence.

### 4.6 Secrets and the supply chain

| Control | Detail |
|---|---|
| No secrets in Git | The TLS secret, the Image Updater deploy key and any registry credentials are created by hand in the cluster. Repository guards fail on secret patterns and on any Kubernetes Secret manifest |
| Pinned artefacts | Container images are referenced by digest. CI actions are pinned by commit. NuGet and npm dependencies are pinned exactly |
| Vulnerability scanning | Dependency scans (`dotnet list package --vulnerable`, `npm audit`) and image scanning gate the build on high and critical findings |
| Controlled promotion | CI publishes images. The in-cluster Image Updater watches only allow-listed images and release tags and writes new digests to `image-updates`. The owner opens the pull request to the deploy repo. Only a reviewed merge to `main` changes what runs. The deploy key can write to the deploy repo but `main` is protected |
| Protected release | Rollback and release-tag moves run in a protected `release` environment that needs an approver |
| Argo CD boundaries | The game project may deploy only into the five game namespaces and only namespaced kinds; platform applications live in a separate, minimal project |

## 5. Sequence diagram: attempted man-in-the-middle

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as Attacker on the plain hop
    participant G as game-api
    Note over B,G: (a) Body tampered
    B->>A: encrypted move (If-Match, Idempotency-Key K1)
    A->>G: same request with a modified ct
    G->>G: GCM tag does not verify
    G-->>B: 400 DECRYPTION_FAILED (plain, nothing saved)
    Note over B,G: (b) Captured move replayed
    A->>G: replay with a fresh Idempotency-Key K2
    G->>G: AAD differs, tag does not verify
    G-->>A: 400 DECRYPTION_FAILED (no move applied)
    A->>G: replay with the same key K1
    G->>G: idempotency record found
    G-->>A: original answer, Idempotent-Replayed: true (no second move)
    Note over B,G: (c) Forged answer
    B->>A: encrypted move
    A-->>B: unencrypted 200 with a forged body
    B->>B: content type is not the secure type, status not trusted
    B->>B: show "result unknown", then re-read the session
```

## 6. How to test it yourself

This checklist is for an authorised self-assessment of your own deployment. Run it only against a cluster you own.

1. **Observe ciphertext.** Route the browser through an intercepting proxy whose certificate authority you have trusted locally. Play a move and confirm the request and response bodies on the game routes are `{ "v": 1, "iv": ..., "ct": ... }` with content type `application/vnd.gfq.secure+json`, and that the same move produces a different `iv` and `ct` each time.
2. **Tamper.** Change one character of `ct` in a captured request and send it. Expect 400 `DECRYPTION_FAILED`. Read the session afterwards and confirm the stored state is unchanged.
3. **Replay.** Resend a captured move unchanged: expect the original answer with `Idempotent-Replayed: true` and no second move. Resend it with a different `Idempotency-Key` or `If-Match` header: expect 400 `DECRYPTION_FAILED`.
4. **Plaintext refusal.** Send an unencrypted body to a game route: expect 400 `ENCRYPTION_REQUIRED`.
5. **Forged answer.** In the proxy, rewrite a server response into an unencrypted 200: expect the page to show that the result is unknown and not to render the forged state.
6. **Network isolation.** From a throwaway pod in the frontend namespace, try to reach the session-store service: expect the connection to time out. From the hint pod, try anything other than the egress gateway: expect the same.
7. **Headers.** Request the site over HTTPS and confirm the headers in section 4.1, TLS 1.2 or higher only, and that `/internal/` returns 404.
8. **Limits.** Send a body over the limit (expect 413) and a burst of requests (expect 429 with `Retry-After`). Each rejection carries a request id you can follow in [OBSERVABILITY.md](OBSERVABILITY.md).

## 7. Accepted trade-offs

- Headers, paths and status codes stay plaintext by design. The `ETag` version number is therefore visible on the plain hop.
- In-cluster hops are plain HTTP, protected by network policy. Mutual TLS between services is the upgrade path. The encrypted channel covers the browser to game-api hop only.
- Response freshness is not bound: an active attacker could replay an older valid response for the same method and path.
- Query strings are not part of the AAD. No secure route reads a query value.
- Secure sessions live in memory. A game-api restart means one silent re-handshake; game data is unaffected because it lives in session-store.
- The handshake is protected by TLS to harbour but is not authenticated on the plain hop, which is why TLS and the network policy remain essential.
- There is no player authentication or multiplayer; anyone who can reach the game can play or load a known session id. Keep the demo local and use synthetic data. Loki and Grafana access stays restricted to the cluster and loopback port-forwards.
- A handshake flood can evict a live player's key once expired entries are gone. The cost is one extra handshake.

### Evidence limits

Passing dependency or image scans describe the inventory and vulnerability database at the recorded time. They do not establish that every bundled component is covered or that the software has no vulnerabilities. Platform rebuilds and later database updates require new checks; see the [maintained image notes](https://github.com/islandawolfe-02/Golden-Fleece-GitOps/blob/2899f03da93e5198b2b775b997e8e24c924d9577/images/README.md) and [PROJECT-STATUS.md](PROJECT-STATUS.md). Tool-by-tool security audit evidence will be recorded separately; this design document is not that audit.

## 8. Reporting a vulnerability

Please do not open a public issue for a security problem. Open a private security advisory on the relevant GitHub repository (Golden-Fleece-Quest-Web, Golden-Fleece-Quest-Services or Golden-Fleece-GitOps) and include the steps to reproduce and the request id if you have one.
