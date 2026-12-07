# Sprint-Projex

Sprint is orchestration in a loop: given a **goal**, the orchestrator repeatedly derives the next objective, runs it through a workflow chain, verifies, absorbs the result, and goes again — until the goal is reached or a stop signal fires. When enabled, derive may instead fork the goal into parallel child sprints that converge back before the loop continues (§ Fork & Converge).

 Everything in `orchestrate-projex.md` — subagent handoff, nesting depth, review-after-return, patch-vs-revise disambiguation, human escalation, completion report, chain notation — applies unless overridden here. Unlike orchestrate, sprint produces its own document: the **sprint nav** (§ Sprint Nav) — a sprint-flavored Navigation serving as the sprint's backbone: goal, branches, worktree, position, iteration outcomes. Committed to base at start, so an in-flight sprint stays visible from base and a later session can be handed back into it (§ Resume). Sub-workflows still produce their own artifacts.

## Core Contract

Two invariants define sprint — **loop** and **piecemeal**. Everything else is configurable:

1. **Loop until goal** — iterations continue while the goal is unmet and no stop signal has fired. No fixed iteration count.
2. **Piecemeal steps** — each iteration takes **one** derive outcome: one objective, sized to the active step size (§ Step Size), or — fork enabled — one fork of independent sub-goals (§ Fork & Converge). An objective too big for the strategy is decomposed at derive.

**Loop skeleton.** Every iteration is `derive → strategy → absorb`. Derive and absorb are **structural** — present in every sprint, not strategy members, cannot be removed or retargeted by chain notation. Derive is dispatched to an independent subagent (§ Iteration Loop A); absorb is the orchestrator's own step. The strategy is the configurable middle: the work steps that turn one objective into verified change. A fork iteration replaces the strategy with fork setup → parallel child sprints → converge (§ Fork & Converge); converge is structural like derive and absorb.

**Default strategy:**

```
plan → patch! → audit → [patch]
```

- **plan** — author a plan for that objective alone; commits to the sprint branch
- **patch!** — execute the plan via patch-projex plan-execution mode; required-success
- **audit** — validate the executed work against the plan's success criteria
- **[patch]** — optional fix for audit findings; orchestrator judges

The user may configure a different strategy via chain notation (`orchestrate-projex.md § Explicit Chain Notation`) — steps, their annotations, and their models. The orchestrator interprets whatever strategy is active and orchestrates it toward the derived objective (§ Iteration Loop B). A `navigate` step inside a supplied strategy is an ordinary navigate-projex dispatch on whatever scope roadmap the objective concerns — it is **never** read as targeting the sprint nav (§ Sprint Nav). The loop skeleton, stop signals, and worktree requirement hold regardless of strategy. Like the step size, the strategy is fixed at setup and recorded in the sprint nav header — a resumed sprint inherits it from there, and changing it mid-sprint is a human instruction logged as a Revision Log entry.

## Step Size

`step` is a derive-time constraint controlling how much one objective may cover. Default `minimal`.

| `step` | Derive emits |
|---|---|
| `minimal` | the smallest objective with observable progress — one criterion flips, one file resolved, one test goes green |
| `standard` | one coherent unit of work that a single strategy run can plan, execute, and check without splitting |
| `extended` | several related changes as one objective; "too big" is judged against the strategy's actual capacity, not against minimality |

`step` bounds what the derive subagent may emit and is the yardstick the orchestrator reviews the returned objective against (§ Iteration Loop A). No strategy step reads it; `strategy:` and `step:` are orthogonal — one sets what an iteration does, the other how much it bites off.

Fixed at setup and recorded in the sprint nav header; a resumed sprint inherits it from there. Changing it mid-sprint is a human instruction, logged as a Revision Log entry.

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

## Sprint Nav

The sprint's document of record is a **sprint-flavored Navigation**: `{yymmddhhmm}-{sprint-name}-sprint.md`. Navigate-projex is its backbone — living while open, revised every iteration, closed only by its own closing step (here, sprint finalize) — with sprint deltas:

| | Plain nav | Sprint nav |
|---|---|---|
| Scope | a lasting scope's roadmap | one sprint's goal |
| Reviser | agent proposes, user disposes | derive subagent — no user in the loop |
| Roadmap | pre-planned phases/milestones | `## Iterations` table — steps emerge one at a time from derive, never batched ahead |
| Lifespan | many cycles | one sprint; born and closed with it |
| Closing | navigate-projex § CLOSING A NAVIGATION | sprint finalize only |

Writes are structural-only: derive (position + revision log), absorb (iteration row), finalize (closure). Child navs (§ Fork & Converge) are sprint navs of their own: the parent writes them once at fork setup, after which only their child sprint touches them. No strategy step, no chain notation, no other workflow touches the sprint nav — the Navigation rule that only a nav's own closing workflow moves it holds, with finalize playing that role. The `{yymmddhhmm}-{sprint-name}` stem is the **sprint uid** — branch, worktree, and nav all carry it, and every artifact produced inside the sprint references back to it.

Status follows the Navigation exception (SKILL.md § Lifecycle Status): `In Progress` for the sprint's whole open life; terminal states `Complete (Goal Reached)` | `Complete (Exhausted)`, set only by finalize. A Stalled or human-halted sprint stays `In Progress` in `.projex/` — that is what keeps it discoverable for later adoption.

**Distinct from any scope roadmap.** A goal may derive from an ordinary nav (`@{nav}.md finish Phase 2`); that external nav is recorded via `> **Nav:** {nav-filename}` in the sprint nav header — the standard nav-derivation mark — and the sprint's outcome is reflected into it at finalize. The two are separate documents with separate lives: the external nav steers a scope, the sprint nav backbones one sprint. Sprint never creates a scope roadmap; that is navigate-projex's business.

## Invocation

```
/sprint-projex.md <goal>
/sprint-projex.md <goal> step: <minimal|standard|extended>
/sprint-projex.md <goal> strategy: <chain>
/sprint-projex.md <goal> fork: <N> [converge: <chain>]
/sprint-projex.md @{yymmddhhmm}-{name}-sprint.md
```

**Examples:**
- `/sprint-projex.md All TODO comments in src/api resolved`
- `/sprint-projex.md Parser test suite green on CI`
- `/sprint-projex.md @2602011430-engine-roadmap-nav.md finish Phase 2`
- `/sprint-projex.md Migrate every config reader to the new schema strategy: plan, patch!, stress, [patch]`
- `/sprint-projex.md Parser suite green strategy: plan<fable>, patch<opus when the objective is debug work|sonnet>!, audit<sonnet>, [patch]` — the default shape with per-step models, the executing one judged fresh each iteration
- `/sprint-projex.md Retire the v1 event bus step: extended` — fewer, larger objectives (§ Step Size)
- `/sprint-projex.md Port every service client to the v2 SDK fork: 3` — derive may split independent clients into up to 3 parallel child sprints (§ Fork & Converge)
- `/sprint-projex.md @2608060448-vertical-axis-sprint.md` — adopt the in-flight sprint that nav records (§ Resume)

The goal must be verifiable — "improve the code" is not a goal; "all callers migrated off `LegacyClient`" is. A goal that cannot be checked cannot terminate the loop. Vague goal → sharpen with the human before setup.

## Setup

Setup always starts a **fresh** sprint. Adopting an in-flight one is the user's call, made at invocation by passing its sprint nav (§ Resume) — setup defines no discovery step. An orchestrator that nonetheless notices an active overlapping `projex/sprint/*` branch or `In Progress` sprint nav should surface it before branching rather than build beside it silently: a second sprint branch over the same scope squash-closes into base while the real history — tracked position, prior iterations — sits ignored on the original.

1. **Resolve repo root** — `git -C <goal-context-dir> rev-parse --show-toplevel` (SKILL.md § Repo Resolution). Record `{base-branch}` via `git -C <repo-root> branch --show-current` — finalization needs it.
2. **Create the sprint nav and commit it to base.** `{yymmddhhmm}-{sprint-name}-sprint.md` in the goal's `.projex/` folder. Commit on `{base-branch}` **before** the worktree exists — same principle as plan-before-execution: base must record the sprint while it runs.
Resolve `{sprint-parent}` from an explicit causal nav/subject; else supplied orchestrator Parent; else `User`.

```markdown
# Sprint: [Sprint Name]

> **Status:** In Progress
> **Goal:** [verifiable goal, verbatim]
> **Base Branch:** {base-branch}
> **Step:** {minimal | standard | extended}
> **Strategy:** {chain — the default of § Core Contract, or the supplied one, verbatim}
> **Fork:** {off | N — max child sprints per fork}
> **Converge:** {chain — only when Fork is on; default `audit, [patch]`}
> **Sprint Branch:** projex/sprint/{yymmddhhmm}-{sprint-name}
> **Worktree Path:** {repo-name}/.projexwt/{yymmddhhmm}-{sprint-name}
> **Nav:** {external nav filename — only when the goal derives from one; omit otherwise}
> **Parent:** {sprint-parent}
> **Started:** YYYY-MM-DD HH:MM

## Vision

[The goal expanded: what done looks like, how it is verified. Fixed at setup — derive revises position, never the goal or the step size.]

## Current Position

**As of YYYY-MM-DD (iteration N):**

[State vs goal — revised by every derive. The sprint's memory.]

## Iterations

| # | Objective | Result | Artifacts |
|---|-----------|--------|-----------|
| 1 | [objective] | Success \| Failure \| Nothing | [plan, patch, audit filenames] |
| 2 | fork: [child-uid-a], [child-uid-b] | Success \| Failure | [child nav filenames, converge artifacts] |

## Open Questions

- [ ] [Surfaced mid-sprint, needs human judgment — derive may add; human or finalize resolves]

## Revision Log

| Date | Iter | Summary |
|------|------|---------|
| YYYY-MM-DD | — | Sprint started |
```

```bash
{projex-scripts}/stage-n-commit.{sh|ps1} <repo-root> "projex(sprint): start {sprint-name}" .projex/{yymmddhhmm}-{sprint-name}-sprint.md
```

3. **Create the sprint worktree** — the whole sprint runs on one ephemeral branch inside a worktree; base is untouched until close:

```bash
{projex-scripts}/projex-worktree.{sh|ps1} <repo-root> projex/sprint/{yymmddhhmm}-{sprint-name}
```

Record `{repo-name}/.projexwt/{yymmddhhmm}-{sprint-name}` as `<work-root>` in the sprint nav; `<repo-root>` stays the base checkout (SKILL.md § Worktree Mode → *Two paths, two names*). Dispatched sub-workflows receive `<work-root>` as their repo argument — a sub-workflow handed `<repo-root>` would commit the sprint's work to base.

All iteration work — plans, patches, audit documents, sprint nav revisions — commits to the sprint branch inside the worktree. Patch-projex's "commit to current branch" behavior lands on the sprint branch by construction.

**Auxiliary-artifact commits inside the sprint:** the worktree must be clean at close, so auxiliary artifacts (audit docs, sprint nav revisions) are committed to the sprint branch as part of each iteration. This is sanctioned here — the human reviews the whole sprint at close, and nothing reaches base before that.

## Resume

Invoked with a sprint nav reference (`/sprint-projex.md @{yymmddhhmm}-{name}-sprint.md`), the orchestrator adopts the sprint that nav records instead of running Setup:

1. **Read the sprint nav** — branch, base, step size, strategy, worktree, position, iteration history are all recorded there. Never re-derive from memory or conversation.
2. **Verify the pieces** — branch exists, `git -C <repo-root> worktree list` shows the worktree. Worktree missing but branch alive → re-attach with raw git (`projex-worktree` refuses existing branches): `git -C <repo-root> worktree add {repo-name}/.projexwt/{yymmddhhmm}-{sprint-name} projex/sprint/{yymmddhhmm}-{sprint-name}`
3. **Reconcile the nav** — the sprint-branch copy is authoritative; it carries position revisions and iteration rows the base copy lacks. Read counters and next iteration number from it.
4. **Finish an in-flight fork** — last iteration is a fork with no absorbed row: per child, branch alive and nav `In Progress` → re-dispatch it (`/sprint-projex.md @{child-uid}-sprint.md`); child nav already closed on its branch → it has returned. Then converge (§ Fork & Converge) and absorb.
5. **Re-enter the loop at derive** — position is reassessed there; no setup step repeats.

A nav carrying `Fork Of` is a child: adopting it runs the child deltas (§ Fork & Converge), and its derive never forks. Its lifecycle commands (step 2's worktree re-attach included) take the parent sprint's `<work-root>` as repo root — the child worktree lives inside it.

## Iteration Loop

Each iteration is numbered; its uid is `{sprint-uid}#N` (e.g. `2608071530-vertical-axis#3`). Every subagent handoff inside the iteration carries this uid as an established fact, and every artifact the iteration produces records its parent near the top:

```markdown
> **Sprint:** {yymmddhhmm}-{sprint-name}-sprint.md — iteration N
```

Parentage is recoverable from either end: artifact → sprint via the stamp, sprint → artifacts via the nav's iteration table.

Each iteration, in order:

**A. Derive** *(structural, dispatched)* — the orchestrator spawns one **derive subagent** per iteration; it never derives the objective itself. Independence is the point: the orchestrator that just reviewed the strategy carries that iteration's assumptions and its subagents' framing; the derive subagent judges position from the repo and the sprint nav alone — the same isolation rationale as verify-projex.

Derive subagent contract:

- Reads the sprint nav and current repository state, including retained work and the preceding iteration’s failure evidence. After a failure, determines whether the next objective should remove a blocker, complete retained work, or take another goal-relevant approach. An unblocking objective is ordinary sprint work; it requires neither human authorization nor restarting the implementation.
- Revises `## Current Position` and appends a Revision Log row — a sprint-flavored nav revision, minus user discussion (the orchestrator stands in as user at review)
- Returns exactly one outcome: `objective` — one step toward the goal, sized to the sprint's `step` (§ Step Size) — | `fork` — only when the nav's `Fork` is on and it carries no `Fork Of`; criteria and shape in § Fork & Converge — | `goal reached` (with evidence) | `nothing to do`
- Commits the nav revision to the sprint branch: `projex(sprint): derive iteration N`

Handoff carries: worktree path (as target repo), sprint nav filename, goal verbatim, step size with its § Step Size definition, iteration number and uid, fork width with § Fork & Converge → *When derive forks* when `Fork` is on, and the depth clause (depth 1 under a top-level sprint, 2 under a child; derive spawns nothing further). It **never** carries the orchestrator's account of the previous iteration — the nav and the repo are the record; restating them is exactly the contamination the dispatch exists to avoid.

The orchestrator reviews the return like any subagent output: an objective oversized for the active `step`, not goal-relevant, or a disguised batch → revision round with specific feedback. A `fork` is reviewed against § Fork & Converge → *When derive forks*.

**B. Strategy** *(configurable)* — the orchestrator runs the active strategy — default or supplied chain — against the objective. On a `fork`, B is fork setup → dispatch → converge instead (§ Fork & Converge), and converge's outcome is the iteration's. The strategy is a chain to interpret, not a pipeline to replay: apply `orchestrate-projex.md § Explicit Chain Notation` in full (`!`, `+`, `&`, `| … |*N`, `[optional]`, model annotations) and orchestrate as best serves the derived objective — sequencing dispatches, judging optional steps, reviewing each return against the objective, looping glued pairs. Sprint assumes nothing about which steps the strategy contains.

One strategy runs over many unlike objectives, so a model fixed once at invocation is a guess made before the work exists. `step<modelA|modelB>` is the form for that: the orchestrator picks per iteration from the objective in hand — `execute<opus when the objective is debug work|sonnet>` runs the same step heavy on a hunt and light on a rename. The pick and its reason belong in that iteration's review, as with any judged annotation.

Strategy-wide rules, whatever the chain:

- **Everything lands on the sprint branch** — code, documents, commits. A plan-authoring step satisfies plan-before-execution with the sprint branch as base.
- **"Too big" aborts to derive** — any step signaling the objective exceeds it (split heuristics, scope guards, blast-radius findings, a step's own escalation) ends the strategy; return to A with decomposition feedback. Never upgrade ceremony mid-iteration — no full execute → close cycle appears because a step balked.
- **Outcome is the orchestrator's judgment** from the whole strategy run:
  - **success** — the objective is achieved and verified: the strategy's checker steps are satisfied, or, in a checkerless strategy, the orchestrator's own review confirms observable progress
  - **failure** — a required-success step exhausts its attempts, a checker remains dissatisfied after its allowed rounds, or the body finishes without advancing the objective. End this iteration; retain coherent work and evidence, then absorb the failure. Exhausting a body step’s review allowance does not itself halt the sprint or require human approval.
  
Default strategy walk-through: plan specs the objective → `patch!` executes it (ultimate failure here fails the iteration) → audit checks the result — verified → success; fixable findings → run `[patch]`, re-audit once; still rejected → failure.

**C. Absorb** *(structural)* — the strategy's own epilogues have closed its artifacts. A fork iteration takes one row listing its children and converge artifacts. The orchestrator appends the iteration's row to the sprint nav's `## Iterations` table and commits it to the sprint branch — the deep reassessment belongs to the next derive. Update counters, check stop signals, loop.

**Counters:** consecutive-failure count (resets on any success) and consecutive-nothing count (resets when any objective emerges). Both derivable from the sprint nav's iteration table; the orchestrator tracks them explicitly.

## Stop Signals

| Signal | Condition | Action |
|--------|-----------|--------|
| **Goal reached** | Derive concludes the goal is met, with evidence | Finalize |
| **Exhausted** | 2 consecutive `nothing to do` derives while the goal is unmet | Finalize; report the gap between state and goal |
| **Stalled** | 3 consecutive iteration failures | Halt, escalate; leave the worktree intact for the human. A child escalates to its parent instead (§ Fork & Converge) |
| **Human** | Human interrupts or redirects | Halt at the iteration boundary; log the intervention. Mid-fork, children halt at their own boundaries and the parent stops before converge — § Resume finishes it |

An optional iteration cap `N` may be supplied at invocation as a guard rail; hitting it escalates like Stalled. No cap by default — the loop's own signals terminate it.

## Finalize

On Goal reached or Exhausted:

1. **Closing position** — the final derive already revised `## Current Position`; append the closing assessment and sprint summary
2. **Optional sprint-scope audit** — one audit across all iterations together; orchestrator judges whether the strategy's own per-iteration checks already suffice
3. **Reflect into the external nav** — only when the sprint nav header names one: dispatch a nav revision on the sprint branch to check off the milestone and reference the sprint nav
4. **Close the sprint nav** — final iteration row, Revision Log closure entry, `Status:` → `Complete (Goal Reached)` or `Complete (Exhausted)`, move to `.projex/closed/` (`move-n-stage`), commit on the sprint branch. A Stalled or human-halted sprint leaves the nav `In Progress` in `.projex/` — discoverable for later adoption.
5. **Close the branch** — squash by default:

```bash
{projex-scripts}/projex-squash-close.{sh|ps1} <repo-root> {base-branch} projex/sprint/{yymmddhhmm}-{sprint-name} "projex(sprint): {goal one-liner} - {N} iterations" --worktree
```

Merge-close is acceptable when per-iteration history matters. A Stalled sprint never self-closes: escalate first; abandon (`projex-abandon … --worktree`) only on human instruction. A child sprint skips this step — its parent closes the branch at converge.

6. **Completion report** (`orchestrate-projex.md § Completion Report`) plus the sprint nav's iteration table: objective | result | artifacts.

## Step Rules

- Derive emits **one** outcome per iteration — one objective or one fork, never a batch of objectives, at any step size. A fork hands out sub-goals, not objectives: each child derives its own, one at a time
- Every "too big" signal from any strategy step — split heuristics, scope guards, blast-radius findings — means decompose at derive, not upgrade the ceremony
- `step` is a ceiling, not a quota: derive emits the smallest objective that advances the goal and stays coherent, up to that ceiling. A `minimal` objective under `extended` is fine; padding one to fill the ceiling is not
- Prefer objectives with observable progress (a test passes, a criterion flips, a file is gone) over preparatory work; two consecutive purely-preparatory iterations is a smell — surface it in `## Current Position`
- Iteration artifacts stay per-objective: one artifact per strategy step (plus sanctioned fix rounds), all on the sprint branch, each closed per its own type's rules

## Inherited From Orchestrate

Inherit subagent handoff, nesting, per-step review allowances, chain notation, and human escalation for decisions requiring human judgment or authority. Sprint overrides orchestration’s automatic halt after exhausted reviews or required-success failure: those produce a failed iteration and return through absorb to derive. Halt only under Sprint Stop Signals or when a genuine human decision is required (picking trade-off, design change, etc.) Child sprints are nested orchestrations and inherit its one-level rule; a parent stands in as the child's user, so child escalations reach the human only if the parent cannot decide them.

## Output

- After close: the sprint nav (in `.projex/closed/`) plus each iteration's strategy artifacts landed on base, each in `.projex/` or `.projex/closed/` per its type's rules — every artifact stamped with its parent sprint and iteration; plus a revised external nav when one was bound. Forked sprints add each child nav (closed, or `.projex/abandoned/` for an abandoned child) and the children's artifacts, merged in at converge
- Sprint branch squash-merged (or abandoned on human instruction); worktree removed
- The sprint nav is the sprint's document of record — identity, position, iteration outcomes; the completion report carries the summary
