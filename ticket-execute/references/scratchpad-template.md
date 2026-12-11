# Ticket Scratchpad & Change Log: <Ticket ID & Title>

> **Ephemeral Artifact:** Scoped strictly to this ticket for human verification during discovery and PR summary after execution. Delete or archive when the PR merges — never feed into future agent sessions.

## 1. Overview
- **Ticket ID:** `<TICKET-ID>`
- **Type:** <Bug fix | Feature | Improvement | Refactor | Extract to Microservice | Merge to In-App>
- **Primary Module(s):** `<module-path>`
- **Intent:** <1–2 sentences on the problem being solved>
- **Date:** <YYYY-MM-DD>

## 2. Module Dependencies (Baseline)
```mermaid
graph LR
  UpstreamModule --> TargetModule
  TargetModule --> DownstreamModule
```
- **Visibility / Architecture Rules:** <e.g., module visibility, internal packages, lint/arch rules>

## 3. Baseline Execution Flow
```mermaid
sequenceDiagram
  participant Caller
  participant Entry as EntryPoint#symbol
  participant Service as Service#symbol
  participant Store as Store#symbol
  Caller->>Entry: Request
  Entry->>Service: Command
  Service->>Store: query/write
```
- **Key Files:**
  - `<path/to/entry-point>`
  - `<path/to/service>`
  - `<path/to/store>`

## 4. Inputs, Outputs & State (Baseline)
- **Inputs / Contracts:** <HTTP/gRPC/RPC endpoints, event schemas, DTO/type paths>
- **Outputs / Side Effects:** <Response payloads, emitted events, external calls>
- **Persistence:** <DB tables, caches, lock/transaction behavior>
- **Config & Feature Flags:** <exact property/env keys and defaults>

## 5. Settled Decisions & Gotchas
- <Exact edge-case, nullability, idempotency, retry, compatibility, or transaction rule agreed in Phase 2>

## 6. Reusable Primitives & Conventions
- **Utilities / Helpers:** `<path/to/helper#symbol>` — <purpose>
- **Error Handling:** `<path/to/error-type>` — <mapping/behavior>
- **Canonical Examples:** `<path/to/reference-impl>` — <why this is the standard>
- **Test Harness / Fixtures:** `<path/to/test-harness>`
- **Build / Test / Lint Commands:** `<exact verified commands>`

## 7. Final Change Log (Populated in Phase 6)
- **Summary (Before → After):** <2–4 bullets on what changed behaviorally/structurally>
- **Files Changed:**
  - **Created:** `<path>` — <purpose>
  - **Modified:** `<path>` — <change>
  - **Deleted:** `<none, or path>`
- **Spec Deviations:** `<none, or brief explanation>`
- **Verification Run:** `<exact commands run and pass/fail results>`
- **Durable Gotcha Promoted?** `<No | Yes — added to <gotchas-file-path>>`
