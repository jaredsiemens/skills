---
name: ticket-discovery
description: Read-only discovery, architecture mapping, primitives audit, and specification workflow (Phases 0-4) for a monorepo ticket. Use at the start of Chat 1 before writing code when investigating a bug, planning a feature/improvement/refactor, or extracting/merging a service.
---

# Ticket Discovery Workflow (Chat 1: Phases 0–4)

## Hard Rules
1. **Read-Only on Source Code:** NEVER create, modify, or delete application source or test files.
2. **Commit-on-Advance Scratchpad Gate:** NEVER write to the ephemeral Ticket Scratchpad during active exploration or discussion. Present findings in chat first. Only update the scratchpad **after** the user explicitly approves moving to the next phase, recording only the verified facts from the concluded phase.
3. **Strict Phase Stops:** Stop at the end of every phase and wait for user confirmation before advancing.
4. **Cite Everything:** Every file, type/class, function/method, config key, and helper must include its exact file path.
5. **Fresh Code Truth:** Never read old ticket scratchpads from prior tickets. If a thin long-lived Gotchas file (or module `AGENTS.md`) exists, read it for non-obvious constraints only — always verify current behavior against live code.

## Ticket-Type Lenses
Apply the matching lens throughout Phases 1–3:

| Ticket Type | Focus Areas |
| :--- | :--- |
| **Bug fix** | Trace exact failing path; locate state divergence or swallowed errors; find existing regression tests. |
| **Feature** | Map 2–3 similar end-to-end features; verify API/DTO/event contracts, auth/validation placement, and config defaults. |
| **Improvement** | Establish baseline behavior/query/call count; confirm existing contracts stay intact; avoid unnecessary abstraction. |
| **Refactor** | Identify existing test coverage first; separate structural moves from behavioral changes; verify public module APIs and call sites. |
| **Extract to Microservice** | Audit shared in-memory state, transactions, lazy/eager graphs, and sync calls; define network/serialization contracts, auth, retries, idempotency, and failure modes. |
| **Merge to In-App** | Audit network hops, timeouts, circuit breakers, auth tokens, and eventual consistency; plan clean module boundaries/transactions without leaking internal types. |

---

## Phase 0: Ticket Intake
If the user has not provided the items below, ask for them concisely before reading any code:
1. **Ticket Type** (from the table above)
2. **Intent** (problem being solved / business or technical outcome)
3. **Target End State** (what "done" looks like operationally and behaviorally)
4. **Starting Anchor(s)** (entry point file/symbol, endpoint, module, stack trace — or `"unknown"` with a symptom/endpoint to trace from)
5. **Hard Constraints** (backward compatibility, zero-downtime, no schema changes, latency budgets)
6. **Ticket ID & Scratchpad Path** (ephemeral per-ticket file to create from `references/scratchpad-template.md`, default `.scratch/<TICKET-ID>.md`)
7. **Gotchas File Path (Optional)** (thin long-lived file such as a module `AGENTS.md` or `GOTCHAS.md` for durable non-obvious constraints; omit if none)

**Gate:** Do not start Phase 1 until Intake is complete.

---

## Phase 1: Current-State Exploration
1. If an optional **Gotchas File** was provided (or exists in the target module), read it first for non-obvious constraints. Do NOT read old ticket scratchpads.
2. Trace the execution path from the starting anchor(s) (or locate the anchor from the reported symptom/endpoint) across modules, interfaces, and external boundaries.
3. Inspect build/config files (e.g., `pom.xml`, `build.gradle`, `package.json`, `go.mod`, `pyproject.toml`, `BUILD`, CI configs) to understand dependency/visibility rules and how build, test, and lint/architecture commands are invoked in this repo.
4. Present in chat (do NOT write to the scratchpad yet):
   - **Module Dependency Graph** (Mermaid `graph LR`)
   - **Execution Flow** (Mermaid `sequenceDiagram` with `Component#symbol` and file paths)
   - **Inputs, Outputs & State** (schemas/DTOs, events, DB tables/caches, external calls, config keys/feature flags)
   - **Current-State Gaps & Risks** (filtered through the Ticket-Type Lens)

**Gate:** Stop and ask the user to verify the map.
**On User Approval to Advance:** Create the Ticket Scratchpad (`Overview`, `Module Dependencies (Baseline)`, `Baseline Execution Flow`, `Inputs, Outputs & State (Baseline)`) with the verified Phase 1 facts, then begin Phase 2.

---

## Phase 2: Interactive Discussion (Requirements & Behavior)
1. Ask targeted, numbered questions to resolve all behavioral and domain ambiguities:
   - Edge cases, nullability/empty states, and failure modes
   - Transaction boundaries, idempotency, retries, and timeouts
   - Backward compatibility, wire/schema contracts, and scope limits
2. Do not propose low-level implementation details yet. Push back if a requirement conflicts with Phase 1 constraints or repo gotchas.

**Gate:** Continue Q&A until all behavioral questions are resolved and the user approves moving to Phase 3.
**On User Approval to Advance:** Update the Ticket Scratchpad (`Settled Decisions & Gotchas`) with the agreed domain rules and edge cases, then begin Phase 3.

---

## Phase 3: Primitives & Conventions Audit
1. Search the monorepo for existing utilities, base classes/interfaces, error types, mappers/serializers, logging/metrics wrappers, and test harnesses relevant to the ticket.
2. Pull 2–3 comparable implementations in nearby modules and clearly distinguish **standard/current** patterns from **legacy/one-off** code.
3. Confirm the exact single-module test command and cross-module/lint/architecture verification command used in this repo (from build files, CI config, or a read-only baseline check).
4. Present findings in chat with exact file paths and ask the user to confirm which primitives and conventions must be reused.

**Gate:** Stop and wait for user confirmation.
**On User Approval to Advance:** Update the Ticket Scratchpad (`Reusable Primitives & Conventions`) with the confirmed paths and rules, then begin Phase 4.

---

## Phase 4: Lock In the Implementation Spec
1. Generate a single, self-contained **Implementation Spec** in chat following `references/spec-template.md`.
2. Ensure:
   - Zero open questions, zero TBDs, zero vague verbs.
   - Every file to create/modify/delete has an exact path.
   - Every slice is sized to the smallest compilable unit and can be tested independently with an exact verified build/test command (use expand-and-contract slicing for cross-module signature refactors).
   - A **Final Verification** command covers cross-module compilation, formatters/linters, and architecture/static checks where applicable.
   - Explicit Non-Goals prevent the execution agent from touching unrelated legacy code.
3. Ask the user to review the spec. Once approved, tell the user the spec is ready to paste into a fresh Chat 2 using `ticket-execute`. **End workflow.**
