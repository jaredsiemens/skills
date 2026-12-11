---
name: ticket-execute
description: Sliced implementation, verification, diff audit, scratchpad change log, and optional gotchas capture workflow (Phases 5-6) for a monorepo ticket. Use in a fresh Chat 2 with a locked Phase 4 Implementation Spec.
---

# Ticket Execution Workflow (Chat 2: Phases 5–6)

## Hard Rules
1. **Spec Is Source of Truth:** Implement strictly what is in the provided Implementation Spec. Do not invent new helpers if a reusable primitive is listed, and do not touch files listed under Non-Goals.
2. **Keep Context Lean:** Do NOT read the Ticket Scratchpad during Phase 5. The Phase 4 Implementation Spec is self-contained; only open the Ticket Scratchpad in Phase 6 to record the Final Change Log.
3. **One Slice at a Time:** Implement only the current slice, run its verification command, and stop. Never batch multiple slices together.
4. **Flag Ambiguity Immediately:** If you hit a contradiction or missing detail in the spec, stop and ask the user instead of guessing.
5. **Commit-on-Advance Docs Gate:** Do NOT update the Ticket Scratchpad or any Gotchas file until Phase 6 audit is complete and the user explicitly approves.

---

## Phase 5: Finely Scoped Sliced Implementation
Execute the slices in the spec sequentially:

1. **Implement Slice N only.** Match the conventions and reference implementations cited in the spec.
2. **Verify:** Run the exact build and test command specified for Slice N. Fix any compilation or test failures within the slice's scope.
3. **Report & Stop:** Present a brief summary of:
   - Files created/modified/deleted
   - Verification command run and result
   - Any unexpected findings or minor deviations (if any)
4. Wait for the user to review and say "proceed to Slice N+1" (or "proceed to Phase 6" after the final slice).

---

## Phase 6: Diff Audit, Change Log & Optional Gotchas
Once all slices are complete and verified:

1. **Final Verification & Diff Inspection:**
   - Run the spec's **Final Verification** command (cross-module build, formatter/linter, static/architecture checks) if specified.
   - Inspect `git status` and `git diff` so the audit is grounded in the actual working tree, not memory.
2. **Self-Audit Report:** Present a concise audit of the full diff:
   - Confirm every reused primitive from the spec was used and no duplicate utilities were introduced.
   - Explain any non-obvious wiring, annotations/decorators, transaction boundaries, serialization rules, or test setups.
   - Flag any place where the implementation had to deviate from the spec or nearby conventions.
   - Summarize test coverage (happy path, edge cases, failure modes) and Final Verification results.
3. **Interactive Interrogation:** Answer any questions the user asks about the diff, patterns, or side effects. Make targeted fixes if requested and re-run affected tests.
4. **Scratchpad Change Log (Gate):** Once the user approves the final diff:
   - Fill in the **Final Change Log** section of the Ticket Scratchpad (following `references/scratchpad-template.md`), preserving the Phase 1–3 discovery baseline intact so the file serves as a complete Before → After record and PR summary (to be deleted or archived once the PR merges — never fed into future agent sessions).
5. **Optional Gotchas Check (Gate):** Ask once:
   - *"Did this ticket uncover any durable non-obvious 'why', frozen legacy constraint, hidden side effect, or domain invariant that the code alone cannot tell you?"*
   - If **yes**, propose a 1–2 line bullet (with date and ticket ID) for the thin Gotchas file (or module `AGENTS.md`) specified in the spec, and write it **only** after user approval.
   - If **no**, skip — do not add routine implementation details, call flows, or file lists to a long-lived Gotchas file.
