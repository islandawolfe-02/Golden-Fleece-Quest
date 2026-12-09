# Testing

How Golden Fleece Quest is tested, what the recorded runs show and how to run each suite. Tools and versions are in [TECH-STACK.md](TECH-STACK.md); the design under test is in [ARCHITECTURE.md](ARCHITECTURE.md).

## Approach

- **Test-driven development.** Failing-first tests and negative controls are retained where recorded in the implementation repositories. A green result is evidence only for the scope and commit of that run.
- **Readable tests.** Arrange, Act, Assert, with names that describe behaviour (for example, a wall move is refused and the stored state is unchanged).
- **Deterministic core logic.** Time-sensitive unit tests use an injected `TimeProvider`, and board generation uses a seeded random source. Integration and browser tests also depend on real processes, networking and timeouts; their results are recorded separately.
- **Pure rules in isolation.** The rules and board code have no I/O and no randomness, so they are tested directly and mutation-tested.
- **Compare with an independent read.** After every refused action, the test performs a separate GET and checks the stored state is unchanged.
- **Through the real channel.** End-to-end tests drive a real browser through the full encrypted stack: handshake, AES-GCM request and response bodies.

```mermaid
flowchart TB
    E2E["End-to-end: 25 scenarios x 3 browser engines per hint mode"]
    INT["Integration: API in-process, HTTP runner, contract test"]
    UNIT["Unit and component: rules, boards, hint, store, React components"]
    MUT["Mutation testing over the pure logic"]
    E2E --> INT --> UNIT
    MUT -.-> UNIT
```

## Results

Recorded evidence, reviewed on 2026-12-10: backend [CI run 47828507604](https://github.com/islandawolfe-02/Golden-Fleece-Quest-Services/actions/runs/47828507604) at `328f1f8` on 2026-12-07, and frontend [CI run 48078132047](https://github.com/islandawolfe-02/Golden-Fleece-Quest-Web/actions/runs/48078132047) at `28f9774` on 2026-12-08. These runs passed; they do not assert that every later revision or security database will pass. See [PROJECT-STATUS.md](PROJECT-STATUS.md).

| Suite | Tests | What it covers |
|---|---|---|
| Rules.Tests | 67 | Move rules, win and loss, refusal reasons |
| Boards.Tests | 108 | Board validation, solvability, shortest route, generator and loader |
| Contract.Tests | 16 | OpenAPI document against the route table |
| GameApi.Tests | 254 | Endpoints, errors, request ids, idempotency, versioning, secure channel |
| SessionStore.Tests | 140 | Persistence, migrations, limits, concurrency |
| Hint.Tests | 95 | Hint advice, validation, timeout fallback |
| HttpRunner (supplied HTTP integration runner) | PASS | Whole-service flow over real HTTP |
| Node program checks | 87 | Model modes, listen-host settings, containerfile/CI checks and mutation-runner checks |
| Python program checks | 12 | Collector limits and listen-host settings |
| Frontend unit and component | 414 in 41 files | Vitest and Testing Library; lint, typecheck and production build clean |
| End-to-end (Playwright) | 25 scenarios per browser; 75 executions per hint mode | Chromium, Firefox and WebKit; success, validation and timeout modes are separate jobs |

### End-to-end flows

Run against the full encrypted stack with a real browser handshake and AES-GCM:

- East, East, South, South wins with score 10, and a later GET agrees with the screen.
- A wall move is refused with `ILLEGAL_ACTION` and a request id, and a following GET shows unchanged state.
- A move after the win is refused with `GAME_COMPLETE`.
- Sending the same `Idempotency-Key` twice produces one move.
- Two browser tabs on one session: the stale tab gets a 412 and the "other tab" message.
- Reloading returns to the title; keyboard Resume restores the existing voyage without creating a session.
- Play from a returning title starts a new voyage and leaves the prior session stored.
- Loading a session from Ship's papers restores that stored voyage.
- Fail-next-save shows `SAVE_FAILED` with a request id equal to the `X-Request-Id` header, and the state is unchanged.
- A crash wrecks the Argo on a generated board.
- The seer hint leaves game state unchanged.

Thirteen accessibility and layout scenarios are included per browser: axe reports no serious or critical violations on the tested screens, including the returning title with Resume; a keyboard-only playthrough wins; and narrow-layout checks cover the reference and 7x7 boards. Automated checks and WebKit coverage do not constitute a complete WCAG conformance audit or replace a trusted Safari check. The owner recorded successful trusted Safari access and the reference-board win; title/Resume and dashboard layout acceptance should be recorded for the release used in the demo.

## Mutation testing

Stryker.NET changes the code on purpose and re-runs the tests; a change no test notices is a survivor. The break threshold is 70%. The scores below are the [recorded Mac run from 2026-12-03](https://github.com/islandawolfe-02/Golden-Fleece-Quest-Services/blob/328f1f8b00d88e6e32b123d99b25d8d64afadc21/evidence/mac/2026-12-03-mutation-scores.txt), not a new run performed for this overview.

| Target | Mutation score |
|---|---|
| Rules | 100% |
| Boards | 98.03% |
| Game-api board generation | 98.53% |
| Move safety (shared parsers/hashes) | 100% |
| Move safety (API) | 100% |
| Hint | 95.08% |
| Voyage (crash) rules | 100% |

## Security-focused tests

- A known-answer vector for the encryption is shared by the C# and TypeScript code: both must produce the same bytes, which proves the two halves interoperate.
- A tampered authentication tag fails to decrypt.
- A request sent to a different route fails to decrypt.
- A changed `If-Match` or `Idempotency-Key` fails to decrypt, because both are bound into the authenticated data.
- The browser rejects a plaintext response on an encrypted route, so a forged plain answer is not trusted.
- An oversize body gets a 413 with a JSON error.
- Handshake input is validated (key length, session id format, version type).

## Quality gates

| Gate | What it checks |
|---|---|
| Dependency and image scans | NuGet/npm checks and HIGH/CRITICAL image vulnerability gates. Passing results apply to the recorded package inventories, image digests, scanner database and run date; they are not a guarantee of zero vulnerabilities |
| Repository hygiene | No secrets, LF line endings, no attribution lines, no local paths |
| Workflow YAML | Every workflow parses |
| GitOps policy checks | Manifest rules, each with a failing fixture (security context, images pinned, no Secrets in Git, Argo project limits) |
| Network-policy simulator | Every service-to-service flow is checked against default deny plus the explicit allow rules |
| Contract test | The OpenAPI document matches the real routes |
| Style probes | Tiny projects with deliberate mistakes must fail to build, proving the style rules are really on |

## How to run

From the root of each repository:

| Repository | Command | Runs |
|---|---|---|
| `Golden-Fleece-Quest-Services` | `bash scripts/run-tests.sh all` | Probes, all .NET suites, Node and Python tests, HttpRunner |
| `Golden-Fleece-Quest-Services` | `bash scripts/run-mutation.sh all` | Stryker on the pure-logic projects |
| `Golden-Fleece-Quest-Web` | `bash scripts/run-tests.sh unit` | Unit and component tests, lint, typecheck |
| `Golden-Fleece-Quest-Web` | `bash tests/e2e/run-e2e-composed.sh success` | Encrypted end-to-end suite against the composed backend |
| `Golden-Fleece-GitOps` | `bash scripts/run-tests.sh all` | Policy checks, network-policy simulator, guards and release gates |
