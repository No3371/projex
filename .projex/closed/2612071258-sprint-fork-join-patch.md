# Patch: Sprint Fork/Join

> **Author:** Agent (patch-projex)
> **Parent:** 2612071237-sprint-fork-join-plan.md
> **Directive:** "patch it." — execute 2612071237-sprint-fork-join-plan.md
> **Source Plan:** 2612071237-sprint-fork-join-plan.md
> **Result:** Success

---

## Summary

Executed all 5 plan steps as one patch. Sprint gains opt-in `fork: <N>`: top-level derive may return `fork` → parallel child sprints (own nav/branch/worktree), parent converges (sequential merge + converge strategy) before resuming. One fork level; children never fork. `Fork: off` (default) leaves linear behavior unchanged. Code commit: `f56de21`.

---

## Changes

### Sprint spec

**File:** `sprint-projex.md`
**Change Type:** Modified (+123 / −17 incl. README)
**What Changed:**
- New `## Fork & Converge` (between § Step Size and § Sprint Nav): one-level rule + depth rationale | *When derive forks* criteria + return shape | *Fork setup* (child uid `{sprint-uid}-f{N}{x}`, child navs committed by parent, child worktrees under sprint `<work-root>`) | *Dispatch* (parallel nested orchestrations via § Resume) | *Child sprint deltas* | *Converge* (merge-close / merge-or-abandon / conflict / `.projexwt/` cleanup / converge strategy / outcome)
- Intro, Core Contract invariant 2, loop skeleton, Step Rules: "one objective" → "one derive outcome (objective | fork)"
- Sprint Nav writes: child navs written once by parent, then owned by child
- Invocation: `fork: <N> [converge: <chain>]` + example
- Setup header: `Fork:`, `Converge:` lines; Iterations template: fork row
- Resume: step 4 finishes in-flight fork; child re-attach uses parent `<work-root>`
- Iteration Loop: `fork` outcome gated on `Fork` on + no `Fork Of`; handoff/review/B/C fork hooks
- Stop Signals (Stalled, Human), Finalize step 5, Inherited From Orchestrate, Output: fork-aware

**Why:** Plan Steps 1–4. All 20 replacement anchors matched exactly once; section inserted at plan anchor.

### README

**File:** `README.md`
**Change Type:** Modified
**What Changed:** sprint one-liner + "optionally forks parallel child sprints, then converges"
**Why:** Plan Step 5.

---

## Verification

**Method:** automated checks from plan § Verification Plan + manual read of Resume, Iteration Loop, Stop Signals, Fork & Converge.

**Result:**
```
bash tests/new-projex.test.sh        → PASS=214 FAIL=0
grep -c 'new-projex.sh' sprint-projex.md → 0
grep -c 'Fork & Converge' sprint-projex.md → 13
git log -1 --format='%(trailers:key=Projex,valueonly)' → 2612071258-sprint-fork-join
```

Git mechanics (nested child worktrees, merge-close into sprint branch, squash-close of sprint) verified during planning by scratch-repo probe — see plan § Assumptions.

**Status:** PASS

---

## Impact on Related Projex

| Document | Relationship | Update Made |
|----------|-------------|-------------|
| 2612071237-sprint-fork-join-plan.md | Source plan | All steps `[PATCHED]`; Status → Complete; moved to `.projex/closed/` |

---

## Notes

- First commit attempt put `Projex:` in a paragraph before the attribution lines → git parsed no trailer. Amended (unpushed) so all trailers share the final paragraph.
- Orchestration semantics untested in a live forked sprint; revise from first real run's evidence.
- Unrelated, pre-existing: most shell test suites fail with exit 126 (scripts committed `100644`); `tests/run-all.sh` reports `total: FAIL=0` regardless. Not addressed here.
