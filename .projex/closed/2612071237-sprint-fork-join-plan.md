# Sprint Fork/Join — Parallel Child Sprints

> **Status:** Complete
> **Author:** Agent (plan-projex)
> **Parent:** User
> **Source:** Direct request
> **Related Projex:** 2612071258-sprint-fork-join-patch.md
> Partial Execution: all steps (1–5) completed via 2612071258-sprint-fork-join-patch.md
> **Worktree:** No

---

## Summary

Sprint runs one lane: derive emits exactly one objective per iteration, on one branch/worktree. Add opt-in fork/join: top-level derive may return `fork` — N independent sub-goals, each run as a **child sprint** (own nav, branch, worktree, derive loop) in parallel; parent waits, **converges** (sequential merge into sprint branch + integration check), then resumes its loop. One fork level only — children never fork.

**Scope:** `sprint-projex.md` spec + one README line. No script changes.
**Estimated Changes:** 2 files — `sprint-projex.md` (~12 edit sites, 1 new section), `README.md` (1 line pair).

---

## Objective

### Problem / Gap / Need

Single-lane enforced at: Core Contract invariant 2 | derive contract "exactly one outcome" | Step Rules "never a batch" | one sprint branch + worktree | `{uid}#N` iteration uid | one-row absorb. Independent workstreams of one goal serialize. Need: derive-controlled parallelism with parent-owned planning and convergence, bounded nesting.

### Success Criteria

- [ ] `fork: <N>` invocation option documented; default `off`; recorded in nav header (`Fork:`), with `Converge:` chain
- [ ] Derive contract lists `fork` as a 4th outcome, gated on `Fork` on and no `Fork Of` header
- [ ] Fork criteria stated: 2..N sub-goals | each verifiable | each ≥ 2 iterations at active `step` | pairwise-disjoint footprints | no inter-sub-goal dependency
- [ ] One-level rule stated with depth rationale; child derive never returns `fork`
- [ ] Fork setup: child uid `{sprint-uid}-f{N}{x}`, child navs committed by parent, child worktrees created with sprint `<work-root>` as repo root
- [ ] Children dispatched as parallel nested orchestrations via § Resume on the pre-built nav
- [ ] Child deltas: footprint boundary | Stalled returns to parent | no branch close | no parent-nav writes
- [ ] Converge: sequential merge-close | stalled-child merge-or-abandon with nav preserved under `.projex/abandoned/` | conflict handling | empty `.projexwt/` cleanup | converge strategy | outcome rule
- [ ] Resume handles an in-flight fork
- [ ] Every pre-existing single-lane rule still holds verbatim when `Fork: off`
- [ ] `tests/new-projex.test.sh` passes (asserts `sprint-projex.md` keeps `> **Parent:** {sprint-parent}` and contains no `new-projex.sh`)

### Out of Scope

- Grandchild forks (any child forking)
- Cross-sibling dependencies / stacked child branches / non-trunk joins (arbitrary DAG)
- Event-driven derive (re-deriving while children run)
- Script changes, `orchestrate-projex.md` changes
- Pre-existing test-suite breakage (scripts committed `100644` → exit 126; `run-all.sh` total line reports `FAIL=0` despite failing suites) — separate issue

---

## Context

### Current State

`sprint-projex.md` (243 lines): orchestrate-in-a-loop. `derive → strategy → absorb`; one sprint branch `projex/sprint/{uid}` in worktree `{repo-name}/.projexwt/{uid}`; nav committed to base at setup; squash-close at finalize. Inherits orchestrate handoff/depth/chain notation.

`orchestrate-projex.md`: nested orchestration one level (orchestrator 0 → nested 1 → workflow 2 → helpers 3, cap 4); nested orchestrator dispatches no `orchestrate`. Parallel-group safety: mutating steps parallel only in own worktrees.

Scripts: `projex-worktree` places worktree at `<repo-root>/.projexwt/<last-branch-segment>`; close scripts look for it at the same location from the `<repo-root>` they get and assert `<repo-root>` has `<base>` checked out (any registered worktree qualifies).

### Key Files

| File | Role | Change Summary |
|------|------|----------------|
| `sprint-projex.md` | Sprint spec | Add § Fork & Converge; amend Core Contract, Nav, Invocation, Setup header, Resume, Iteration Loop, Stop Signals, Step Rules, Finalize, Inherited, Output |
| `README.md` | Workflow overview | Sprint one-liner mentions fork/converge |

### Dependencies

- **Requires:** none
- **Blocks:** none

### Constraints

- `tests/new-projex.test.sh`: `sprint-projex.md` must keep literal `> **Parent:** {sprint-parent}` and must not contain `new-projex.sh` (classified `manual:` creator in `tests/fixtures/projex-creators.txt`)
- Branch naming: child branch cannot be `projex/sprint/{uid}/…` — git refuses a ref nested under existing ref `projex/sprint/{uid}`. Flat suffix required
- Depth cap 4; nested orchestration one level (`orchestrate-projex.md § Nested Orchestration`)
- `Fork: off` must reproduce today's behavior exactly

### Assumptions

- Nested worktree layout works with unmodified scripts — **verified** by probe in a scratch repo: sprint worktree created from base; two child worktrees created with sprint worktree as `<repo-root>` and sprint branch as `<base-ref>` (landed at `.projexwt/{uid}/.projexwt/{uid}-f1{a,b}`); sprint-worktree `git status --porcelain` clean; `projex-merge-close <sprint-wt> <sprint-branch> <child> … --worktree` ✓ ×2 (branches deleted, worktrees removed); `projex-squash-close <repo-root> main <sprint-branch> … --worktree` ✓ — only a warning for the leftover empty `.projexwt/` dir (ignored content), removal still succeeded. PowerShell scripts derive suffix/path identically (`($BranchName -split '/')[-1]`, `Join-Path`) — not executed
- Concurrent commits in sibling worktrees are safe (separate HEAD/index per worktree; distinct refs)
- Default `Fork: off` is acceptable — opt-in keeps existing sprints unchanged and avoids fork overhead (worktree + nav + merge) on goals that don't need it. User may flip at review

### Impact Analysis

- **Direct:** `sprint-projex.md`, `README.md`
- **Adjacent:** `orchestrate-projex.md` (parallel-group safety, nested orchestration — referenced, unchanged); close scripts (used with sprint worktree as repo root — supported today)
- **Downstream:** in-flight sprint navs lack `Fork:`/`Converge:` header lines → treated as `Fork: off` (stated in spec)

---

## Implementation

### Overview

Five steps, all on `sprint-projex.md` except Step 5. Step 2 adds the new section; Steps 1, 3, 4 hook existing sections into it. Every edit below is an exact `old → new` replacement.

### [PATCHED] Step 1: Core Contract, intro, Step Rules — one outcome, not one objective

**Objective:** Relax "one objective" to "one derive outcome"; keep linear behavior intact when fork is off.
**Confidence:** High
**Depends on:** None

**Files:**
- `sprint-projex.md`

**Changes:**

Intro, line 3:

```markdown
// Before:
Sprint is orchestration in a loop: given a **goal**, the orchestrator repeatedly derives the next objective, runs it through a workflow chain, verifies, absorbs the result, and goes again — until the goal is reached or a stop signal fires.

// After:
Sprint is orchestration in a loop: given a **goal**, the orchestrator repeatedly derives the next objective, runs it through a workflow chain, verifies, absorbs the result, and goes again — until the goal is reached or a stop signal fires. When enabled, derive may instead fork the goal into parallel child sprints that converge back before the loop continues (§ Fork & Converge).
```

Core Contract invariant 2:

```markdown
// Before:
2. **Piecemeal steps** — each iteration takes **one** objective, sized to the active step size (§ Step Size). An objective too big for the strategy is decomposed at derive.

// After:
2. **Piecemeal steps** — each iteration takes **one** derive outcome: one objective, sized to the active step size (§ Step Size), or — fork enabled — one fork of independent sub-goals (§ Fork & Converge). An objective too big for the strategy is decomposed at derive.
```

Loop skeleton paragraph — append one sentence after "…the work steps that turn one objective into verified change.":

```markdown
// Before:
The strategy is the configurable middle: the work steps that turn one objective into verified change.

// After:
The strategy is the configurable middle: the work steps that turn one objective into verified change. A fork iteration replaces the strategy with fork setup → parallel child sprints → converge (§ Fork & Converge); converge is structural like derive and absorb.
```

Step Rules, first bullet:

```markdown
// Before:
- Derive emits **one** objective per iteration — never a batch, at any step size

// After:
- Derive emits **one** outcome per iteration — one objective or one fork, never a batch of objectives, at any step size. A fork hands out sub-goals, not objectives: each child derives its own, one at a time
```

**Rationale:** Fork is a single derive outcome; sub-goals are goals, not pre-planned objectives, so piecemeal and never-batched-ahead survive.

**Verification:** `grep -n "one\*\* derive outcome\|one\*\* outcome per iteration\|§ Fork & Converge" sprint-projex.md` → hits in Core Contract, intro, Step Rules.

**If this fails:** `git -C <repo-root> checkout -- sprint-projex.md`.

---

### [PATCHED] Step 2: New section `## Fork & Converge`

Verify-Projex: Encouraged

**Objective:** Specify fork criteria, one-level rule, fork setup, dispatch, child deltas, converge.
**Confidence:** Medium — new behavior; git mechanics verified, orchestration semantics untested in practice
**Depends on:** Step 1

**Files:**
- `sprint-projex.md`

**Changes:** insert between end of `## Step Size` (after "Changing it mid-sprint is a human instruction, logged as a Revision Log entry.") and `## Sprint Nav`:

````markdown
## Fork & Converge

`fork: <N>` lets derive split the goal into up to `N` parallel **child sprints** — each its own sprint on its own branch and worktree — converged back onto the sprint branch before the loop continues. Default `off`: a sprint without it never forks, and every rule elsewhere in this spec holds unchanged. Fixed at setup, recorded in the nav header; a nav without a `Fork:` line reads as `off`.

**One level.** Only a top-level sprint forks. A child's nav records `Fork: off`; its derive never returns `fork`. Depth decides it: parent orchestrator `0` → child sprint orchestrator `1` (a nested orchestrator, `orchestrate-projex.md § Nested Orchestration`) → its derive and strategy subagents `2` → their sub-workflow helpers `3`. A grandchild does not fit the cap, and each hop hides another layer behind a Completion Report. An `orchestrate` unit in a child's strategy runs directly inside the child, never as a further nested orchestrator.

### When derive forks

All must hold; otherwise derive returns an ordinary objective:

- 2 ≤ sub-goals ≤ `N`
- Each sub-goal verifiable on its own — same bar as the sprint goal (§ Invocation)
- Each needs ≥ 2 iterations at the active `step` — forking single objectives is a disguised batch
- Footprints pairwise disjoint — each sub-goal declares the files/areas it will touch; overlap means not independent
- No sub-goal depends on another's output; together they advance the goal

Fork return:

```
fork:
  - sub-goal: <verifiable goal>
    footprint: <paths | areas>
    step: <size>        # optional — default inherits
    strategy: <chain>   # optional — default inherits
    cap: <N>            # optional child iteration cap
  - sub-goal: ...
```

Orchestrator reviews it like any derive return — overlapping footprints, an unverifiable or undersized sub-goal, a hidden dependency, width over `N` → revision round with specific feedback.

### Fork setup *(structural, orchestrator)*

Sequential, on the sprint branch, in `<work-root>`:

1. **Child uid** `{sprint-uid}-f{N}{x}` — `N` the iteration, `x` = `a`, `b`, … per child (e.g. `2608071530-vertical-axis-f3b`). Flat, never `{sprint-uid}/…`: git refuses a branch nested under the existing `projex/sprint/{sprint-uid}`.
2. **Child navs** — one `{child-uid}-sprint.md` per sub-goal in the sprint nav's `.projex/`, from the § Setup template with: `Goal` = sub-goal verbatim | `Base Branch` = `projex/sprint/{sprint-uid}` | `Sprint Branch` = `projex/sprint/{child-uid}` | `Worktree Path` = `{repo-name}/.projexwt/{sprint-uid}/.projexwt/{child-uid}` | `Fork: off` | `Converge` omitted | `{sprint-parent}` = the parent sprint nav filename | `Step`/`Strategy` from the fork entry, else the parent's | plus two lines after `Parent`:

   ```markdown
   > **Fork Of:** {parent-sprint-nav-filename} — iteration N
   > **Footprint:** {declared footprint}
   ```

   Commit all child navs at once:

   ```bash
   {projex-scripts}/stage-n-commit.{sh|ps1} <work-root> "projex(sprint): fork iteration N" .projex/{child-uid-a}-sprint.md .projex/{child-uid-b}-sprint.md
   ```

3. **Child worktrees** — one per child, sprint `<work-root>` as repo root, sprint branch as base:

   ```bash
   {projex-scripts}/projex-worktree.{sh|ps1} <work-root> projex/sprint/{child-uid} projex/sprint/{sprint-uid}
   ```

   It lands inside the sprint worktree — exactly where the close scripts look when handed `<work-root>` at converge.

### Dispatch

Children run as one parallel group of nested orchestrations, each a subagent invoked as `/sprint-projex.md @{child-uid}-sprint.md` — § Resume adopting a nav the parent already set up. Safe under `orchestrate-projex.md § Explicit Chain Notation` → *Parallel-group safety*: each member mutates only its own worktree. Handoff: standard, plus the depth clause (depth 1) and three facts — the child does not fork, does not close its branch, and returns a Completion Report on Goal reached | Exhausted | Stalled | Human.

The parent waits for every child. No derive runs while children are in flight.

### Child sprint deltas

A sprint whose nav carries `Fork Of` runs the normal loop, except:

- Derive never returns `fork`
- **Footprint is a boundary** — an objective outside it is not derivable; work that needs it → `nothing to do`, blocker noted in `## Current Position`
- **Stalled** → halt and return to the parent orchestrator, not the human. The parent is the child's user (`orchestrate-projex.md § Role`)
- **Finalize** — steps 1, 2, 4, 6 only: no external nav, no branch close. The nav closes into `.projex/closed/` on the child branch; converge carries it to the sprint branch
- Never writes the parent nav or the sprint branch

### Converge *(structural, orchestrator)*

After every child returns, on the sprint branch:

1. **Integrate each child, one at a time**, by its result:
   - **Goal reached | Exhausted** → merge-close; merge, not squash, so child iteration history survives until the sprint's own final squash:

     ```bash
     {projex-scripts}/projex-merge-close.{sh|ps1} <work-root> projex/sprint/{sprint-uid} projex/sprint/{child-uid} "projex(sprint): converge {child-uid}" --worktree
     ```

   - **Stalled | Human-halted** → orchestrator judges: merge as above if the retained work is coherent; else abandon. Before abandoning, keep the record: copy the child-branch nav over the sprint-branch copy (`git -C <work-root> show projex/sprint/{child-uid}:.projex/{child-uid}-sprint.md`), set `Status: Abandoned (Stalled)`, `move-n-stage` it to `.projex/abandoned/`, commit. Then:

     ```bash
     {projex-scripts}/projex-abandon.{sh|ps1} <work-root> projex/sprint/{sprint-uid} projex/sprint/{child-uid} --worktree
     ```

   - **Merge conflict** (exit `1`, rolled back) → a footprint was wrong. Resolve only when every conflict lies inside the declared footprints of the children involved (`--resolve-conflicts`, exit-`2` path, `close-projex.md` § 7); else abandon that child as above.

2. **Remove the empty `.projexwt/`** left in `<work-root>` — the final close otherwise warns about ignored content.
3. **Run the converge strategy** — header `Converge:`, default `audit, [patch]` — against the merged sprint branch, checking every merged sub-goal together. Chain notation applies as for the strategy (§ Iteration Loop B). It exists because children pass alone and can still break together; disjoint footprints don't rule that out.
4. **Outcome** — **success**: ≥ 1 child merged and the converge strategy satisfied | **failure**: otherwise. A failed converge leaves the merged state in place; the next derive reads it as retained work plus failure evidence, like any failed iteration.

Then absorb (§ Iteration Loop C).
````

**Rationale:** Parent builds child navs + worktrees itself so every write to the sprint branch is serialized through one actor; children then reuse § Resume verbatim — no new child-start path. Merge (not squash) at converge because the sprint squashes at finalize anyway, and squash-close of a child cannot be re-run after conflict resolution (`close-projex.md` § 7). Converge strategy is mandatory: disjoint footprints catch textual conflicts, not semantic ones.

**Verification:** Section present; contains `{sprint-uid}-f{N}{x}`, `Fork Of`, `projex-worktree.{sh|ps1} <work-root>`, `projex-merge-close.{sh|ps1} <work-root>`, `Abandoned (Stalled)`, `audit, [patch]`. File still has no `new-projex.sh`.

**If this fails:** revert section insertion.

---

### [PATCHED] Step 3: Sprint Nav, Invocation, Setup header, Resume

Do-Projex: Encouraged

**Objective:** Wire fork into the nav contract, invocation, header template, and resume.
**Confidence:** High
**Depends on:** Step 2

**Files:**
- `sprint-projex.md`

**Changes:**

Sprint Nav — writes paragraph:

```markdown
// Before:
Writes are structural-only: derive (position + revision log), absorb (iteration row), finalize (closure).

// After:
Writes are structural-only: derive (position + revision log), absorb (iteration row), finalize (closure). Child navs (§ Fork & Converge) are sprint navs of their own: the parent writes them once at fork setup, after which only their child sprint touches them.
```

Invocation block:

```markdown
// Before:
/sprint-projex.md <goal> strategy: <chain>
/sprint-projex.md @{yymmddhhmm}-{name}-sprint.md

// After:
/sprint-projex.md <goal> strategy: <chain>
/sprint-projex.md <goal> fork: <N> [converge: <chain>]
/sprint-projex.md @{yymmddhhmm}-{name}-sprint.md
```

Invocation examples — insert after the `step: extended` example:

```markdown
// Before:
- `/sprint-projex.md Retire the v1 event bus step: extended` — fewer, larger objectives (§ Step Size)

// After:
- `/sprint-projex.md Retire the v1 event bus step: extended` — fewer, larger objectives (§ Step Size)
- `/sprint-projex.md Port every service client to the v2 SDK fork: 3` — derive may split independent clients into up to 3 parallel child sprints (§ Fork & Converge)
```

Setup header template — after the `Strategy` line:

```markdown
// Before:
> **Strategy:** {chain — the default of § Core Contract, or the supplied one, verbatim}
> **Sprint Branch:** projex/sprint/{yymmddhhmm}-{sprint-name}

// After:
> **Strategy:** {chain — the default of § Core Contract, or the supplied one, verbatim}
> **Fork:** {off | N — max child sprints per fork}
> **Converge:** {chain — only when Fork is on; default `audit, [patch]`}
> **Sprint Branch:** projex/sprint/{yymmddhhmm}-{sprint-name}
```

Iterations table template — add a fork row example:

```markdown
// Before:
| 1 | [objective] | Success \| Failure \| Nothing | [plan, patch, audit filenames] |

// After:
| 1 | [objective] | Success \| Failure \| Nothing | [plan, patch, audit filenames] |
| 2 | fork: [child-uid-a], [child-uid-b] | Success \| Failure | [child nav filenames, converge artifacts] |
```

Resume — replace step 4:

```markdown
// Before:
4. **Re-enter the loop at derive** — position is reassessed there; no setup step repeats.

// After:
4. **Finish an in-flight fork** — last iteration is a fork with no absorbed row: per child, branch alive and nav `In Progress` → re-dispatch it (`/sprint-projex.md @{child-uid}-sprint.md`); child nav already closed on its branch → it has returned. Then converge (§ Fork & Converge) and absorb.
5. **Re-enter the loop at derive** — position is reassessed there; no setup step repeats.

A nav carrying `Fork Of` is a child: adopting it runs the child deltas (§ Fork & Converge), and its derive never forks. Its lifecycle commands (step 2's worktree re-attach included) take the parent sprint's `<work-root>` as repo root — the child worktree lives inside it.
```

**Rationale:** Resume doubles as the child start path, so it must also recover a parent interrupted mid-fork, and re-attach a child worktree at its nested location.

**Verification:** grep `fork: <N>`, `> **Fork:**`, `> **Converge:**`, `Finish an in-flight fork`, `fork: [child-uid-a]`.

**If this fails:** revert this step's hunks.

---

### [PATCHED] Step 4: Iteration Loop, Stop Signals, Finalize, Inherited, Output

Do-Projex: Encouraged

**Objective:** Make derive, strategy, absorb, stops, and finalize fork-aware.
**Confidence:** High
**Depends on:** Step 2

**Files:**
- `sprint-projex.md`

**Changes:**

Derive contract — outcome bullet:

```markdown
// Before:
- Returns exactly one outcome: `objective` — one step toward the goal, sized to the sprint's `step` (§ Step Size) — | `goal reached` (with evidence) | `nothing to do`

// After:
- Returns exactly one outcome: `objective` — one step toward the goal, sized to the sprint's `step` (§ Step Size) — | `fork` — only when the nav's `Fork` is on and it carries no `Fork Of`; criteria and shape in § Fork & Converge — | `goal reached` (with evidence) | `nothing to do`
```

Derive handoff sentence:

```markdown
// Before:
Handoff carries: worktree path (as target repo), sprint nav filename, goal verbatim, step size with its § Step Size definition, iteration number and uid, and the depth clause (depth 1; derive spawns nothing further).

// After:
Handoff carries: worktree path (as target repo), sprint nav filename, goal verbatim, step size with its § Step Size definition, iteration number and uid, fork width with § Fork & Converge → *When derive forks* when `Fork` is on, and the depth clause (depth 1 under a top-level sprint, 2 under a child; derive spawns nothing further).
```

Derive review sentence:

```markdown
// Before:
The orchestrator reviews the return like any subagent output: an objective oversized for the active `step`, not goal-relevant, or a disguised batch → revision round with specific feedback.

// After:
The orchestrator reviews the return like any subagent output: an objective oversized for the active `step`, not goal-relevant, or a disguised batch → revision round with specific feedback. A `fork` is reviewed against § Fork & Converge → *When derive forks*.
```

Strategy section — opening sentence:

```markdown
// Before:
**B. Strategy** *(configurable)* — the orchestrator runs the active strategy — default or supplied chain — against the objective.

// After:
**B. Strategy** *(configurable)* — the orchestrator runs the active strategy — default or supplied chain — against the objective. On a `fork`, B is fork setup → dispatch → converge instead (§ Fork & Converge), and converge's outcome is the iteration's.
```

Absorb:

```markdown
// Before:
**C. Absorb** *(structural)* — the strategy's own epilogues have closed its artifacts.

// After:
**C. Absorb** *(structural)* — the strategy's own epilogues have closed its artifacts. A fork iteration takes one row listing its children and converge artifacts.
```

Stop Signals — Stalled and Human rows:

```markdown
// Before:
| **Stalled** | 3 consecutive iteration failures | Halt, escalate; leave the worktree intact for the human |
| **Human** | Human interrupts or redirects | Halt at the iteration boundary; log the intervention |

// After:
| **Stalled** | 3 consecutive iteration failures | Halt, escalate; leave the worktree intact for the human. A child escalates to its parent instead (§ Fork & Converge) |
| **Human** | Human interrupts or redirects | Halt at the iteration boundary; log the intervention. Mid-fork, children halt at their own boundaries and the parent stops before converge — § Resume finishes it |
```

Finalize step 5 — append to the trailing sentence:

```markdown
// Before:
Merge-close is acceptable when per-iteration history matters. A Stalled sprint never self-closes: escalate first; abandon (`projex-abandon … --worktree`) only on human instruction.

// After:
Merge-close is acceptable when per-iteration history matters. A Stalled sprint never self-closes: escalate first; abandon (`projex-abandon … --worktree`) only on human instruction. A child sprint skips this step — its parent closes the branch at converge.
```

Inherited From Orchestrate — append:

```markdown
// Before:
Halt only under Sprint Stop Signals or when a genuine human decision is required (picking trade-off, design change, etc.)

// After:
Halt only under Sprint Stop Signals or when a genuine human decision is required (picking trade-off, design change, etc.) Child sprints are nested orchestrations and inherit its one-level rule; a parent stands in as the child's user, so child escalations reach the human only if the parent cannot decide them.
```

Output — first bullet:

```markdown
// Before:
- After close: the sprint nav (in `.projex/closed/`) plus each iteration's strategy artifacts landed on base, each in `.projex/` or `.projex/closed/` per its type's rules — every artifact stamped with its parent sprint and iteration; plus a revised external nav when one was bound

// After:
- After close: the sprint nav (in `.projex/closed/`) plus each iteration's strategy artifacts landed on base, each in `.projex/` or `.projex/closed/` per its type's rules — every artifact stamped with its parent sprint and iteration; plus a revised external nav when one was bound. Forked sprints add each child nav (closed, or `.projex/abandoned/` for an abandoned child) and the children's artifacts, merged in at converge
```

**Rationale:** Minimal hooks; behavior lives in § Fork & Converge, so existing sections stay readable for the linear case.

**Verification:** grep each new phrase; `sed -n '/## Iteration Loop/,/## Stop Signals/p'` reads coherently.

**If this fails:** revert this step's hunks.

---

### [PATCHED] Step 5: README one-liner

Do-Projex: Encouraged

**Objective:** Surface fork in the overview.
**Confidence:** High
**Depends on:** None

**Files:**
- `README.md`

**Changes:**

```
// Before:
    sprint       orchestrate in a loop: next objective, verify, absorb,
                 again — until the goal is reached or a stop fires

// After:
    sprint       orchestrate in a loop: next objective, verify, absorb,
                 again — until the goal is reached or a stop fires;
                 optionally forks parallel child sprints, then converges
```

**Rationale:** Discoverability; no other doc lists sprint behavior.

**Verification:** `grep -n "forks parallel child sprints" README.md`.

**If this fails:** revert hunk.

---

## Verification Plan

### Automated Checks

- [ ] `bash tests/new-projex.test.sh` → `FAIL=0` (guards `{sprint-parent}` literal and `manual:` creator classification)
- [ ] `grep -c "new-projex.sh" sprint-projex.md` → `0`
- [ ] `grep -n "Fork & Converge" sprint-projex.md` → section header + ≥ 6 cross-references

### Manual Verification

- [ ] Read `sprint-projex.md` top to bottom with `Fork: off` in mind — no sentence now implies forking is mandatory or changes linear behavior
- [ ] Read § Fork & Converge as a child orchestrator would after `/sprint-projex.md @{child-uid}-sprint.md` — Resume → child deltas → finalize path is complete without the parent's context
- [ ] Every git command quoted in § Fork & Converge uses the `<work-root>` / `<repo-root>` naming correctly (lifecycle ops for children take the sprint `<work-root>` as their repo root — the deliberate exception, stated)

### Acceptance Criteria Validation

| Criterion | How to Verify | Expected Result |
|-----------|---------------|-----------------|
| Opt-in fork | grep `fork: <N>`, `> **Fork:**` | Present; default `off` stated |
| One level | grep `Only a top-level sprint forks` | Present with depth rationale |
| Converge rules | read § Converge | merge / abandon / conflict / cleanup / strategy / outcome all specified |
| Linear unchanged | manual read | No behavior change when `Fork: off` |
| Tests | `bash tests/new-projex.test.sh` | `FAIL=0` |

---

## Rollback Plan

1. Abandon the execution branch (`projex-abandon`) — spec-only change, nothing else to undo.

---

## Notes

### Risks

- **Semantic conflicts between children** — disjoint footprints miss them: mitigated by mandatory converge strategy (default `audit, [patch]`)
- **Footprint misdeclared** → merge conflict at converge: resolve-in-footprint or abandon child; derive re-plans next iteration
- **Concurrent ref updates** (siblings committing at once) may briefly contend on `packed-refs` lock — git retries per `core.packedRefsTimeout`; worst case a single commit fails and the child's own git discipline (stop on failure, retry) handles it
- **Abandoned stalled child loses its code** — nav + iteration table preserved under `.projex/abandoned/`; orchestrator may merge instead when retained work is coherent
- **Orchestrator wait time** — parent blocks on slowest child; optional per-child `cap` bounds it
- **Untested in practice** — first real forked sprint should be watched; revise spec from its evidence

### Open Questions

None. Decisions taken: depth limited to one fork level (user-confirmed); child Stalled returns to parent (default); `Fork` default `off` (opt-in, reviewable).
