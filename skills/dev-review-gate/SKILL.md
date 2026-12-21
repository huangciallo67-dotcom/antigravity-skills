---
name: dev-review-gate
description: >
  Enforces a phased development and adversarial ("black-face") code review gate
  for multi-agent and local-first software engineering. Use before non-trivial
  features, refactors, bug fixes, or architectural changes to lock read-only
  boundaries, execute atomic stages, run independent severity-graded reviews
  (P0/P1/P2), and verify real host tests before declaring STATUS: PASS.
---

# Dev Review Gate (分阶段开发与黑脸审查门禁)

## Purpose
Prevent scope creep, silent regressions, mock-only false positives, and "looks good to me" hand-waving during AI-assisted or multi-agent development.

## When to Trigger
- Starting a refactor, multi-file feature, state-machine/concurrency fix, or bug fix with regression risk.
- Coordinating implementation and review across multiple agents or models (e.g., Antigravity + Codex CLI + independent reviewer).
- Before merging a branch or declaring a task complete.

---

## Workflow

### Phase 0: Read-Only Boundary & Contract Lock (只读边界与契约锁定)
Before modifying any file, write a short **Execution Contract**:
1. **Goal & Non-Goals**: State the exact problem being solved and explicitly list what is out of scope.
2. **Write Scope vs. Read-Only Lock**:
   - `ALLOWED_WRITE`: Explicit list of files/modules permitted to change.
   - `READ_ONLY_LOCK`: Working, high-risk, or unrelated modules that MUST remain zero-diff unless explicitly escalated and approved by the user/architect.
3. **Acceptance Criteria & Budgets**:
   - Functional behavior / interface contracts (inputs, outputs, invariants, edge cases).
   - Hard quantitative budgets where applicable (e.g., latency thresholds, memory/CPU ceiling, zero-crash guardrails, permission/UIPI boundaries).
   - Required test & diagnostic commands on the target host.

### Phase 1: Atomic Phased Implementation (分阶段原子开发)
1. Split changes into small, logical, independently testable commits/steps.
2. **Hard Prohibitions**:
   - NEVER weaken, delete, or skip failing existing tests to make CI green.
   - NEVER introduce undocumented magic thresholds or silent fallbacks that hide failures.
   - NEVER modify files inside `READ_ONLY_LOCK` without stopping to request scope expansion.
   - NEVER fabricate benchmark numbers or claim a command passed without running it.
3. After each atomic step, run targeted unit/regression tests and verify `git diff --stat` stays within `ALLOWED_WRITE`.

### Phase 2: Adversarial "Black-Face" Review Gate (独立黑脸审查)
Once implementation compiles and passes targeted tests, switch into an adversarial reviewer role (or hand the diff to an independent/heterogeneous model) and audit against:
- **Correctness & State Machine Edges**: race conditions, timeouts, cancellation, partial failures, empty/malformed inputs, duplicate triggers.
- **Boundary & Security Integrity**: OS permission boundaries (e.g., foreground/UIPI guards), path traversal, injection, secret/PII leakage in logs.
- **Contract & Zero-Diff Compliance**: check `git diff` against `READ_ONLY_LOCK` and Phase 0 invariants.
- **Test Quality**: verify tests actually assert real behavior rather than tautologically mocking the unit under test.

Classify every finding strictly by severity:
- **P0 (Blocker)**: Crash, data corruption/loss, security/permission bypass, broken contract, or CI/build failure. **Must fix.**
- **P1 (Major)**: High-likelihood edge-case bug, state leak, performance budget violation, missing regression test for changed logic, or scope violation. **Must fix before PASS.**
- **P2 (Minor)**: Naming, readability, non-urgent cleanup. Fix if cheap, otherwise log clearly without blocking delivery.

**Loop Rule**: Any P0 or P1 finding sends the change back to Phase 1 for a targeted fix, followed by a re-review of the fix diff. Do not waive P0/P1 verbally; if a finding is intentionally by-design, document the explicit contract justification and get architect sign-off.

### Phase 3: Host Verification & Delivery Verdict (宿主机实测与交付裁定)
1. Run the full relevant test suite and health checks on the real host environment (e.g., `pytest -v`, project `doctor`/diagnostics, linters).
2. Confirm clean `git status` / `git diff --stat` (no stray temporary files, debug prints, or accidental edits to locked files).
3. Emit a structured **Delivery Report**:

```markdown
## Delivery Report
- **Scope**: <1-sentence summary>
- **Changed Files**: <list>
- **Read-Only Lock Verified**: YES / NO (details if NO)
- **Review Findings**: P0: <n> (all resolved), P1: <n> (all resolved), P2: <n> (resolved/deferred)
- **Verification Executed**:
  - `<exact command>` -> <exact pass/fail/skip counts>
  - Key metrics / benchmarks (if applicable): <measured values only>
- **Remaining Risks / Real-Machine Boundaries**: <honest list of what was NOT tested>
- **Verdict**: `STATUS: PASS` | `STATUS: BLOCKED`
```

## Hard Stop Conditions (`STATUS: BLOCKED`)
Declare `STATUS: BLOCKED` immediately if:
- Any P0 or P1 issue remains unresolved.
- Tests could not be executed or have unexpected failures.
- A locked file was altered without approval.
