# Project status

Documentation snapshot reviewed on **2026-12-10**. This overview repository links the implementation and its evidence; it does not deploy the system or publish application images.

## Release map

The repositories version independently. Frontend v1.0.0 does not imply backend v1.0.0 or a single shared version for every component.

| Repository | Recorded release or revision | Scope |
|---|---|---|
| [Golden-Fleece-Quest-Web](https://github.com/islandawolfe-02/Golden-Fleece-Quest-Web) | [v1.0.0](https://github.com/islandawolfe-02/Golden-Fleece-Quest-Web/releases/tag/v1.0.0), commit [`28f9774`](https://github.com/islandawolfe-02/Golden-Fleece-Quest-Web/commit/28f977444e07b8a7edb15dab06cda6dd8b0898e3) | Browser app and Harbour image; explicit Play / Resume voyage |
| [Golden-Fleece-Quest-Services](https://github.com/islandawolfe-02/Golden-Fleece-Quest-Services) | [v0.1.0](https://github.com/islandawolfe-02/Golden-Fleece-Quest-Services/releases/tag/v0.1.0); reviewed main commit [`328f1f8`](https://github.com/islandawolfe-02/Golden-Fleece-Quest-Services/commit/328f1f8b00d88e6e32b123d99b25d8d64afadc21) | Game API, session store, hint adapter, simulated model and collector |
| [Golden-Fleece-GitOps](https://github.com/islandawolfe-02/Golden-Fleece-GitOps) | Reviewed main commit [`2899f03`](https://github.com/islandawolfe-02/Golden-Fleece-GitOps/commit/2899f03da93e5198b2b775b997e8e24c924d9577) | Deployment state, platform-image recipes and Grafana charts. The older `gitops-prep-2026-12-06` tag is a preparation checkpoint, not this current snapshot |

The frontend v1.0.0 image index is:

```text
ghcr.io/islandawolfe-02/golden-fleece-quest-web/harbour@sha256:c41eaa6492cc4124fa3c015932ae802c8134b9860820b0c1fb166d3b459ecab9
```

Argo deployed that digest after [GitOps PR #6](https://github.com/islandawolfe-02/Golden-Fleece-GitOps/pull/6). At the recorded 2026-12-08 check, Harbour's rollout completed and all 12 Argo applications were Synced / Healthy. [PR #7](https://github.com/islandawolfe-02/Golden-Fleece-GitOps/pull/7) subsequently merged the Grafana charts. Recheck the running cluster before the next demonstration; this page is a dated record, not a live status display.

## Verification evidence

| Evidence | Recorded result | Source |
|---|---|---|
| Backend main CI, 2026-12-07 | Six .NET suites: 67 / 108 / 16 / 254 / 140 / 95 passing tests; 87 Node program checks; 12 Python checks; HTTP integration pass | [Run 47828507604](https://github.com/islandawolfe-02/Golden-Fleece-Quest-Services/actions/runs/47828507604) |
| Frontend main CI, 2026-12-08 | 414 tests in 41 files; browser matrix and image checks passed. Browser jobs run 25 scenarios across Chromium, Firefox and WebKit per hint mode | [Run 48078132047](https://github.com/islandawolfe-02/Golden-Fleece-Quest-Web/actions/runs/48078132047) |
| Frontend release promotion | v1.0.0 publication, platform checks and approved `release` tag move passed | [Run 48087861580](https://github.com/islandawolfe-02/Golden-Fleece-Quest-Web/actions/runs/48087861580) |
| GitOps main CI after chart merge | Validation passed at `2899f03`, including image/platform scans and native Grafana checks | [Run 48120895845](https://github.com/islandawolfe-02/Golden-Fleece-GitOps/actions/runs/48120895845) |
| Mutation testing, 2026-12-03 | All seven scoped targets met the 70% break threshold; scores and exclusions recorded | [Mac evidence](https://github.com/islandawolfe-02/Golden-Fleece-Quest-Services/blob/328f1f8b00d88e6e32b123d99b25d8d64afadc21/evidence/mac/2026-12-03-mutation-scores.txt) |
| Live NetworkPolicy TCP matrix, 2026-12-08 | All 110 planned checks completed with the allowed-connection control | [Mac evidence](https://github.com/islandawolfe-02/Golden-Fleece-GitOps/blob/2899f03da93e5198b2b775b997e8e24c924d9577/evidence/mac/2026-12-08-netpol-full-20261208-180329.txt) |

The frontend merge run needed one retry after an intermittent WebKit hint result. The final run passed; the cause of that intermittent result was not established. Passing scans apply to the scanned image/package inventory and vulnerability database at that time. They do not constitute a permanent vulnerability clearance, full penetration test or complete accessibility conformance audit.

## Saved data and local access

- The supported demonstration is local: Minikube on the Mac, with loopback-only game and Grafana port-forwards. A narrow-layout screenshot does not imply a publicly reachable mobile deployment.
- Game sessions are stored in SQLite on `session-data`. They have no automatic expiry. Stopping and starting Minikube retains the data; deleting the cluster or storage can destroy it. A PVC is persistence, not a backup.
- Play creates another session; Resume uses the saved browser pointer. The 30-minute in-memory secure-key expiry and 24-hour idempotency-key retention are separate from game-session lifetime.
- Request trace now includes request totals, traffic and latency graphs, HTTP-status bars and the original log panels. These use access logs indexed in Loki, not pod CPU/memory measurements.

## Evidence still to record

The owner confirmed trusted Safari access and the reference-board win. Record the current release's Play/Resume flow and the chart layout with actual traffic during demonstration preparation. Historical checks cover only their recorded scope; dedicated DNS UDP/TCP checks, deploy-key refusal on protected main, live shipper/Loki outage drills, retained-PVC restore/rollback and key-rotation rehearsals need their own dated acceptance evidence before being described as complete.

The tool-by-tool security audit document is deferred to the next work session. Detailed operational procedures remain in the [GitOps runbooks](https://github.com/islandawolfe-02/Golden-Fleece-GitOps/tree/2899f03da93e5198b2b775b997e8e24c924d9577/docs).

When implementations change, update this snapshot's refs and evidence together. Use the source repositories' current instructions for execution rather than treating historical test output as a new pass.
