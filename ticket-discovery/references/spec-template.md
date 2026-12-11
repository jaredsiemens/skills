# Implementation Spec: <Ticket ID & Title>

## 1. Goal & Ticket Type
- **Type:** <Bug fix | Feature | Improvement | Refactor | Extract to Microservice | Merge to In-App>
- **Target End State:** <1–2 sentences describing exact behavioral and operational outcome>
- **Hard Constraints:** <e.g., backward compatible API, no DB schema change, preserve transaction boundary>
- **Ticket Scratchpad Path (Phase 6 write-only):** `<.scratch/TICKET-ID.md>`
- **Gotchas File Path (Optional, Phase 6 only):** `<none, or path/to/AGENTS.md or GOTCHAS.md>`

## 2. Settled Decisions & Non-Goals
- **Settled Decisions:**
  - <Exact edge-case, nullability, idempotency, retry, or transaction rule>
- **Non-Goals (Do NOT touch):**
  - <Explicit list of adjacent legacy files, endpoints, or modules to leave alone>

## 3. Existing Primitives & Conventions to Reuse
- **Utilities / Helpers:** `<exact path and symbol>`
- **Error Handling:** `<exact error type and path>`
- **Reference Implementation:** `<exact path to canonical example to mirror>`
- **Test Harness:** `<exact path to base test class, harness, or fixture>`

## 4. File-Level Change Map
- **Create:** `<exact path>` — <purpose>
- **Modify:** `<exact path>` — <exact symbol/change>
- **Delete:** `<none, or exact path>`

## 5. Implementation Slices (Execute One at a Time)

### Slice 1: <Short Name>
- **Files:** `<exact paths>`
- **Requirements:** <Concrete behavior, signatures, and edge cases>
- **Verify:** `<exact build/test command for this slice>`

### Slice 2: <Short Name>
- **Files:** `<exact paths>`
- **Requirements:** <Concrete behavior, wiring, and tests>
- **Verify:** `<exact build/test command for this slice>`

## 6. Final Verification (Phase 6)
- **Cross-Module / Lint / Arch Checks:** `<exact command(s) for dependent builds, formatter/linter, or architecture tests>`
