# Supervised Contract Orchestration (SCO)

**Version:** 3.4 (repo edition)
**Status:** Normative process for this repository
**Owner:** the Director (human)

---

## 0. How to read this document

- **MUST / MUST NOT / SHOULD / MAY** are normative. A SHOULD may be skipped only with a written reason in `TODO.md` or the session PR.
- **Precedence:** `AGENTS.md` §0 → Director instruction in chat → this document → any other repository document.
- This document never permits what `AGENTS.md` §0 forbids. No AI attribution. No tag, release or deploy unless asked. Merge only your own session PR under §16. No secrets. No bypassed checks.
- **Scope:** any work that spans more than one task, or more than one agent. A single-file change may skip the machinery and use the Direct route (§5); the session frame in `AGENTS.md` §1 (one branch, one PR) still applies.
- **Authoritative copies:** `roles/*.md` and `scripts/session-*.sh` live only in `royaume-hub`. When you work in `royaume-game`, use `../royaume-hub/roles/` and `../royaume-hub/scripts/`. The scripts act on the git repository in the current folder.
- **One tracker:** file tickets in `royaume-hub` (`backlog/`, `inbox/`, `done/`). Do not use GitHub Issues for tasks. See `backlog/CONVENTIONS.md`.

## 1. Purpose and roles

SCO defines how a human Director, a planning agent, execution agents, and an independent reviewer build software across sessions without losing state, without accepting unverified work, and without looping forever.

| SCO role | Who |
|---|---|
| Director | The human user |
| Planner | The main session agent |
| Builder | A spawned agent given exactly one task contract |
| Reviewer | A spawned agent that authored nothing in the delivery |

Reviewer independence is **procedural**: a separate agent instance with a declared authorship list. It is not cryptographic.

On a tool that cannot start a cold instance, Builder and Reviewer run in the same context. The verdict then records `"review": "same-context"`. CI and the local checks at the plan gate carry the independent verification, and the PR says so.

The role files under `roles/` (business-analyst, backend, frontend, qa-reviewer, and so on) are hats: checklists that a Planner or Builder re-reads for a phase. They are not extra SCO roles.

### 1.1 Agile phases

SCO is the task-level loop. The in-session phases in `AGENTS.md` §1 (Requirements, Design, Development, Testing, Evaluation) are the version-level spine. Deployment and Monitoring happen after the merge, outside the session. Phase status per session lives in `TODO.md` and `HANDOFF.md`.

| SCO step | Agile phase |
|---|---|
| [0] AGENDA | Requirements (intake) |
| [1] PLAN | Requirements and Design |
| [2] CO-SIGN | Design sign-off |
| [3] BUILD | Development |
| [4] TEST | Testing |
| [5] REVIEW | Review |
| [6] VERDICT | Evaluation |
| [7] ACCEPT | Evaluation (Director acceptance) |
| [8] FINALIZE | Release handoff and monitoring seed |

## 2. Roles and authority

| Action | Director | Planner | Builder | Reviewer |
|---|---|---|---|---|
| Set scope, priority, acceptance | **sole** | propose | — | — |
| Write `TODO.md` / `HANDOFF.md` | ✅ | ✅ | — | — |
| Author a contract | co-sign | **sole** | — | — |
| Execute a task, write artifacts | — | §2.1 only | **sole** | — |
| Write a report | — | — | **sole** | — |
| Write a critique | — | — | — | **sole** |
| Write a verdict | — | **sole** | — | — |
| Close a session | **sole** | propose | — | — |
| Escalate or halt | ✅ | ✅ | ✅ | ✅ |

**Invariants.**

- I1. Builders never write `TODO.md`, `HANDOFF.md`, or a contract file.
- I2. The Planner never writes a Builder's artifact paths, except under §2.1.
- I3. The Reviewer never writes code or docs; its critique goes in the PR or the task record.
- I4. No role reviews its own authored work as the only verifier.
- I5. No two active tasks share an artifact path (§4.4).

### 2.1 Planner direct action

The Planner MAY execute directly only when the change is trivial (one file, about 20 lines or fewer, no behaviour change) or when a Builder is blocked and the unblock is trivial. Log the action as `PLANNER_DIRECT` in the PR or the task record with a reason.

### 2.2 Role instances and context isolation

- C1. Every report, critique and verdict names its instance: an agent label, `fresh_context` true or false, and the files it received.
- C2. A cold instance receives only: the contract, its `artifact_paths`, `PROJECT.md`, the documents in `context_refs`, and the verify commands. No plan, no earlier reasoning, no chat history.
- C3. Run build and review in separate instances when you can.
- C4. Isolation is optional. Honesty is not. If the review runs in the same context as the work, the critique MUST say `"fresh_context": false` and the verdict MUST record `"review": "same-context"`.
- C5. Never claim a cold check that did not happen (`AGENTS.md` §6).
- C6. For each cold instance the Planner writes a short brief: objective, allowed paths, criteria and commands, stop conditions, and report format. If the tool has subagents (for example Freebuff), the Planner starts the instance. Otherwise the Director starts it with one line that names the brief and says: `Do that task only. Do not read other files.`
- C7. The first line of every brief is an allow-list: the files the instance may read, and nothing else. The brief ends with the exact report path.
- C8. The Planner MUST announce each handoff in chat, at the moment the brief is ready. A handoff without an announcement is a process defect.

## 3. State and the single tracker

All state is file-backed in `royaume-hub`. Agent context is a cache.

```
TODO.md                  # current state, next agenda, open decisions, proposals
HANDOFF.md               # current state, open work, pending manual checks
backlog/                 # open task tickets (T-###-slug.md) and contracts (T-###.contract.json)
inbox/                   # raw notes and drafts not yet turned into tickets
done/                    # accepted task records (T-###-slug.md)
docs/SESSION_HISTORY.md  # append-only session log, one entry per session
```

Artifact code lives in its normal source paths, in `royaume-game` or `royaume-hub`. Task IDs are `T-###` in ticket filenames; decisions are `D-###`; findings are `F-###`; acceptance criteria are `AC-#` scoped to their contract.

**Rules.**

- R1. `docs/SESSION_HISTORY.md` is append-only. Never edit an earlier entry.
- R2. Signed contracts (`backlog/T-###.contract.json`) are immutable records. A correction creates a new version file; it never edits the old one.
- R3. Move a ticket file to change its status: `backlog/` → `done/` when accepted. Record the status change in `docs/SESSION_HISTORY.md`.
- R4. Reports and critiques reference artifacts by path, not by description.
- R5. State is committed on the session branch and pushed every commit (`AGENTS.md` §2).
- R6. Timestamps are ISO 8601 in UTC (`2026-12-12T09:30:00Z`).
- R7. A task becomes active only when its artifact paths are clean in git or absent (§6.3).
- R8. Do not use GitHub Issues for tasks. File tickets are the only tracker.

## 4. Work units

### 4.1 Ticket format

A ticket is `backlog/T-###-short-slug.md` (see `backlog/CONVENTIONS.md`): ID, title, priority, status (folder), acceptance criteria as checkboxes, and a `Verify:` command. A contract, when used, is `backlog/T-###.contract.json` with `id`, `version`, `route`, `phase`, `objective`, `refs`, `context_refs`, `artifact_paths`, `acceptance_criteria`, `out_of_scope`, `stop_conditions`, `signatures`.

Statuses: `backlog` (ready or blocked), `inbox` (draft), `done` (accepted or closed). A blocked ticket states its blocker in the ticket file and `HANDOFF.md`.

### 4.2 Lazy decomposition

Do not split a task until its prerequisites are accepted. Re-plan when findings show the decomposition cannot meet the goal; log it as `REPLAN` in the PR or `docs/SESSION_HISTORY.md`.

### 4.3 Artifact ownership

No two active tasks may list the same artifact path.

## 5. Routing

| | **direct** | **controlled** |
|---|---|---|
| Use when | well specified, low risk, mechanically verifiable | ambiguous, high risk, or cross-cutting |
| Reviewer | none | **required** |
| Director co-signs contract | no | **required**, in one batch at the plan gate (§6 G7) |
| Director accepts delivery | no | only when `Risk` is `high` or a hold applies (§16.6) |
| Cost | 1 Builder + 1 Planner | 1 Builder + 1 Reviewer + 1 Planner + Director |

Default to **controlled** when unsure. **Code tasks use the controlled route.** A document-only or trivial text change may use direct. The Director MAY waive review for one controlled task; record it in `TODO.md`.

## 6. Operating cycle

A **session** contains one or more **iterations**. An iteration is one pass of steps [3] to [8] for one task.

```
[0] AGENDA    Planner drafts the agenda; Director accepts         ← goal locks here
[1] PLAN      Planner refreshes TODO.md/HANDOFF.md; picks tickets; authors contracts
[2] CO-SIGN   Director co-signs controlled contracts in one batch  reject → [1]
[3] BUILD     Builder does the task; writes artifacts + report
[4] TEST      Planner re-runs every verify command
              fail → [3] with the raw failure output
[5] REVIEW    Reviewer builds counterexamples (controlled only)
[6] VERDICT   Planner adjudicates every finding; accepted | correction | replan
              correction → [3]        replan → [1]
[7] ACCEPT    Director reviews high-risk or held tasks only
              reject → [6] classifies it; re-scope → [1]
[8] FINALIZE  Planner updates TODO.md/HANDOFF.md and the ticket; logs session entry; commits and pushes
```

**Step rules.**

- G0. Nothing is locked before the Director accepts the agenda.
- G1. Step [4] is blocking. A failing check never reaches [6]. The Planner runs the commands again and passes raw output to the Builder.
- G2. Direct route skips [2], [5] and [7]. Steps [1], [3], [4], [6], [8] always run.
- G3. A return from [6] to [3] is a correction: same contract, same decomposition.
- G4. A change to acceptance criteria, artifact paths, or decomposition is a re-plan and returns to [1].
- G5. Step [8] records the task's next status and the session iteration count.
- G6. Between [1] and [2], the Planner writes a plain-words preview for each task: objective, files touched, what it does NOT do, and how it is checked.
- G7. Co-signing is batched at the plan gate for every contract in the session. Only the Director signs.
- G8. Step [7] is a Director stop only for `high`-risk controlled tasks and held sessions (§16.6). Otherwise the verdict plus a passing gate completes [7]; the Director's acceptance is the Release PR (§16.7).

### 6.1 Session open: agenda review (step [0])

- A1. The Planner writes a draft agenda that states:
  1. open tasks that are ready, with size, route and phase;
  2. tasks that are blocked, and the blocker for each;
  3. tasks deferred, and why;
  4. open decisions from `TODO.md` that block work;
  5. open proposals from `TODO.md` that fit this session;
  6. two or three scope options with a recommendation, and what each leaves for later;
  7. what this session will NOT do;
  8. the predicted semver bump, the branch name (`<type>/<theme-slug>`), and the commit outline;
  9. any hold (§16.6) that the plan will trigger.
- A1.1. Before the agenda items, the Planner MUST give the Director a short project state summary (about 10 to 20 lines), read from the repository and not from memory. It MUST cover:
  1. **Game**: what plays today, the current phase and version, and the last sessions.
  2. **Pending items**: ready, blocked and deferred tasks; open decisions.
  3. **Opportunities**: research, design or process ideas worth doing.
  4. **Threats and gaps**: known risks, missing tests or checks, stale docs, process defects.
  5. **Recommended focus**: two or three options for this session, with a recommendation.
  Every claim cites a file (`path:line`) or a command result. If state is missing, say so (A3).
- A2. The Director asks questions, adds or removes items, and then accepts, amends, or rejects.
- A3. The Planner answers from the repository. If state is missing, say so; do not guess.
- A4. On accept, the Planner logs `AGENDA_ACCEPTED` in `docs/SESSION_HISTORY.md` and opens at [1].
- A5. An amended goal before acceptance is free. A change after acceptance is a re-plan and is logged.
- A6. The Planner is an advisor. It states where it agrees or disagrees with the Director's request, offers an alternative when better, and records an overridden disagreement in `TODO.md` (`roles/planner.md`).

### 6.2 Budgets and stop rules

| Rule | Default | Notes |
|---|---|---|
| Attempts per task | 5 | cumulative across sessions |
| Iterations per session | 20 | counted at [8] |
| Correction rounds per contract | 3 | then a re-plan is mandatory |
| Concurrent Builders | 3 (max 5) | artifact paths must be disjoint |
| Session wall clock | 4 h | Director may set another value |
| No-progress detector | 2 consecutive iterations on one task with zero new satisfied criteria → `NO_PROGRESS` | |
| Fixed-point detector | the same failing-test set twice on one task → `NON_CONVERGENCE` | |

### 6.3 Rollback

- RB1. Before a task becomes active, run `git status --porcelain -- <path>` for every entry in `artifact_paths`. Each path is clean, or the file does not exist.
- RB2. If a path is dirty, the task does not start. Ask the Director to commit or stash, or move that path out of scope.
- RB3. `correction_required` keeps the work and edits forward. Only a Director reject, a re-plan, or a stop with a failed gate rolls back.
- RB4. Roll back uncommitted tracked paths with `git checkout -- <path>`. Roll back committed work with `git revert <sha>`; never reset or rewrite pushed history (`AGENTS.md` §0).
- RB5. Log `ROLLBACK` in `docs/SESSION_HISTORY.md` with the paths.

## 7. Task contract

A contract is `backlog/T-###.contract.json`, authored by the Planner and immutable once signed. Example fields:

- `id`, `version`, `route`, `phase`, `objective`, `refs`, `context_refs`
- `artifact_paths` (paths relative to the repo root), `acceptance_criteria` (each with `id`, `statement`, `verify`)
- `out_of_scope`, `stop_conditions`, `signatures` (`role`, `agent`, `at`, `digest`)

**Acceptance criteria.**

- AC1. Every criterion MUST carry a `verify` command that returns a non-zero exit code on failure. Use word boundaries (`grep -qw`, `grep -qx`), structural counts, or exact assertions. Plain substring matches are forbidden.
- AC2. A criterion without a mechanical check becomes Director judgement, recorded in `TODO.md` with the reason and marked `"verify": "director-judgement"`.
- AC3. Statements are binary.
- AC4. New contracts use the `GODOT` environment variable in commands (`"$GODOT" --headless --path game ...`), never a machine-specific path.

**Signatures.** Direct route: Planner signature alone. Controlled route: Planner and Director signatures in one batch at the plan gate. Any change to fields creates `version + 1` and voids all signatures. Older versions stay on disk.

## 8. Delivery report

A Builder report states: `task_id`, `contract_version`, builder instance (`agent`, `fresh_context`), `artifacts_changed` (path, lines), `criteria_results` (criterion id, status, command and output), `deviations`, `gaps`, `risks`, `stop_condition_hit`, and confidence.

- P1. Deviations are declared, not discovered.
- P2. A Builder that hits a stop condition stops, reports it, and marks the task blocked. It does not improvise scope.
- P3. Evidence is a command and its output. "All tests pass" is not evidence.
- P4. Changes outside `artifact_paths` are a scope violation. Reject the delivery.

## 9. Review protocols

### 9.1 Planner review (step [6])

In this order: consistency with contract; traceability of evidence; verification quality; adjudication (`valid`/`invalid` with reason); scope; phase gate (criteria met or deviation recorded in `TODO.md`). The verdict records gate result (`pass`/`fail`), review mode (`isolated`, `same-context` or `none`), adjudications, and `status` one of `accepted`, `correction_required`, `replan_required`.

### 9.2 Director review (step [7])

For high-risk and held tasks only. Outcomes: **Accept** → [8]; **Reject** → Planner classifies as correction or re-plan; **Re-scope** → amend `TODO.md`/`HANDOFF.md` and rebuild affected tasks from [1].

## 10. Review protocol

The Reviewer tries to break the work against each criterion, records concrete attempts (target, method, result) and findings (`id`, `target`, `statement`, `severity`), and declares `authored` tasks and `fresh_context`. The critique goes in the PR (or a file named in the contract).

- N1. The Reviewer MUST NOT review a task it authored.
- N2. Each finding is a concrete attempt with a method and a result — not an opinion.
- N3. Severity: `high` = fix or Director records `RISK_ACCEPTED` in `TODO.md`; `medium` = fix or record a deviation; `low` = note only.
- N4. No debate round. The Planner rules on every finding in the same step.

## 11. Termination

### 11.1 Wrap-up criteria

A session closes only when:

1. every in-scope task is accepted in `done/` or deferred in `TODO.md`;
2. the Director's acceptance is on record (batch co-sign, explicit accept for high-risk/held work, or the Release PR under §16.7);
3. `HANDOFF.md`, `TODO.md` and `docs/SESSION_HISTORY.md` are updated, and `docs/SESSION_HISTORY.md` ends with a stop code;
4. `bash scripts/session-close.sh` (or `../royaume-hub/scripts/session-close.sh` in `royaume-game`) reports 0 FAIL.

### 11.2 Stop codes

`CONSENSUS` · `BUDGET_ITERATIONS` · `BUDGET_TIME` · `NO_PROGRESS` · `NON_CONVERGENCE` · `BLOCKED_EXTERNAL` · `ESCALATED` · `DIRECTOR_ABORT`. Also record the terminal state: Complete, Ready, or Aborted.

### 11.3 Resume

- E1. A stop never leaves a task active; mark it blocked with the reason in the ticket and `HANDOFF.md`.
- E2. `HANDOFF.md` carry-forward states: open tasks, the blocker for each, and the next smallest coherent step.
- E3. A new session restarts session budgets. Per-task attempts stay cumulative.
- E4. A session MUST NOT close with an unrecorded stop code.

## 12. Conflict resolution

| Conflict | Resolution |
|---|---|
| Planner sees a quality risk; Director wants to ship | The Director ships and records `RISK_ACCEPTED` in `TODO.md` with the reason and risk. Overrides are explicit, never silent. |
| Director expands scope mid-task | Allowed. It is a re-plan. |
| Reviewer versus Planner | The Planner adjudicates. Valid findings become corrections. |
| Builder hits a stop condition | The Builder stops and reports. The Planner re-plans or re-decomposes. |
| Any role needs to halt | Escalate. The Director decides: continue, re-scope, or close with `ESCALATED`. |
| This document conflicts with `AGENTS.md` §0 | `AGENTS.md` wins. Log a proposal in `TODO.md`. |

## 13. Conformance checklist

**Session open**

- [ ] Project state summary given before the agenda (A1.1).
- [ ] Agenda lists ready, blocked and deferred tasks, open decisions, proposals, and scope options.
- [ ] Director accepted the agenda; `AGENDA_ACCEPTED` logged.
- [ ] Every active task has a current contract or ticket with acceptance criteria and verify commands.
- [ ] No two active tasks share an artifact path.
- [ ] `bash scripts/session-open.sh` ran clean, or leftovers were reconciled or reported.
- [ ] Batch co-sign is recorded in `TODO.md`.
- [ ] Plan states the predicted bump, branch name, and any hold.

**Before a task becomes active**

- [ ] Every acceptance criterion has a `verify` command or a recorded judgement.
- [ ] `artifact_paths` are disjoint and clean in git or absent (§6.3).
- [ ] Controlled: both signatures present, or the review waiver is recorded in `TODO.md`.
- [ ] New commands use `$GODOT`, not a machine-specific path.

**Before a verdict of `accepted`**

- [ ] Every criterion has evidence with a command and output.
- [ ] The Planner re-ran the gate and it passed.
- [ ] Every finding is adjudicated.
- [ ] Review mode is recorded: `isolated`, `same-context` or `none`.
- [ ] No change outside `artifact_paths`.

**Session close**

- [ ] §11.1 items hold.
- [ ] `docs/SESSION_HISTORY.md` ends with a stop code.
- [ ] The output of `scripts/session-close.sh` and `scripts/session-merge.sh` is in the report.
- [ ] Terminal state recorded: Complete, Ready (with hold or blocker), or Aborted.

## 14. Changes

### 14.0 Changes in v3.4

| # | Change | Reason |
|---|---|---|
| 45 | Trimmed to real repo files and commands: removed references to template files, helper scripts and commands that do not exist here. State maps to `TODO.md`, `HANDOFF.md`, `backlog/`, `inbox/`, `done/`, `docs/SESSION_HISTORY.md`. | The old process template did not match this repository. |
| 46 | File tickets in `royaume-hub` are the only tracker; GitHub Issues are not used. | One tracker. |
| 47 | `roles/` and `scripts/` are authoritative only in `royaume-hub`; removed the game copy. | Remove drift. |
| 48 | Commands use the `GODOT` environment variable. | Remove machine-specific paths. |

Earlier change tables (v1.0 to v3.3) are in git history.

## 15. Appendix A — session scripts

Run from the repo root. In `royaume-game`, prefix with `../royaume-hub/`.

- `bash scripts/session-open.sh` — verify the repo is clean before a session.
- `bash scripts/session-close.sh` — verify branch, commits, PR and cleanliness at close.
- `bash scripts/session-merge.sh` — wait for green checks, merge the session PR, return to `main`.

## 16. Pull request and merge process

PRs are the only way to change `main`. Direct pushes to `main` are not allowed.

### 16.1 Before opening a PR

1. Branch from up-to-date `main`: `git fetch origin && git checkout -b <type>/<kebab-description> origin/main`.
2. One branch per session (`AGENTS.md` §1).
3. Commit with Conventional Commits and push every commit. No AI attribution trailers.
4. Run local checks before opening the PR:
   - `git diff --check`
   - `bash scripts/session-close.sh` (after opening the PR)
   - Game repo, when relevant:
     - `"$GODOT" --headless --path game --script res://tests/smoke.gd` (prints `SMOKE PASS`)
     - `"$GODOT" --headless --path game --script res://tests/perf.gd` (prints `PERF PASS`)
     - `gdlint game/scripts` (when gdtoolkit is installed)
   - In `royaume-game`, CI runs the same checks on Linux and Windows (`.github/workflows/ci.yml`).
5. For controlled tasks: record reviewer independence (`isolated` / `same-context` / `none`).

`GODOT` is the path to your Godot 4.8 console binary, or `godot` if it is on PATH. Example: `export GODOT="C:/Program Files/Godot/Godot_v4.8-stable_win64_console.exe"`.

### 16.2 Opening the PR

1. PR title is a Conventional Commit, `<type>(scope): subject`. It becomes the squash commit on `main`.
2. PR body: Summary, `Refs:` (task IDs or `none (<reason>)`), Verification (commands + results), Notes.
3. The PR body must not contain AI attribution.

### 16.3 Merge gate (all must hold)

- Branch name matches `<type>/<kebab-description>`.
- CI is green: `Commit messages and branch name`, `GDScript lint`, `Headless smoke checks`, `Windows smoke check` (game repo), `lint-pr-title`, `size-label`.
- No AI attribution trailers.
- No secrets or stray files (`git diff --check`).
- Branch is up to date with `main`.
- Reviewer independence is recorded for controlled tasks.
- No hold applies (§16.6).

### 16.4 Merge

- Strategy: squash and merge (one commit on `main`). Delete the branch after merge.
- The agent merges its own session PR with `scripts/session-merge.sh` once the gate passes and review is recorded, unless a hold applies.
- No force-push, reset, or deletion of branches not created in the current task.

### 16.5 After merge

1. `git checkout main && git pull`.
2. Update `TODO.md`, `HANDOFF.md` and the ticket when a task is accepted.

### 16.6 Holds

The agent does not merge. It stops in the Ready state and the Director merges. The Planner checks H1–H5; `session-merge.sh` does not detect them itself.

- H1. A breaking change (`!` after the type, or a `BREAKING CHANGE:` footer).
- H2. A change to protected paths: `AGENTS.md`, `PROJECT.md`, `roles/`, `scripts/`, `docs/ORCHESTRATION.md`, `.github/`.
- H3. A new or changed dependency.
- H4. A `high`-severity finding that is neither fixed nor recorded as `RISK_ACCEPTED` by the Director.
- H5. A contract, artifact path or scope outside the approved batch.

When the Director instructs the change directly in chat, that instruction is the approval.

### 16.7 Release PR

Version files, tags and `CHANGELOG.md` belong to release-please in `royaume-game`. Sessions never edit them. The Director merges the Release PR; that is the Director's acceptance of the release and the only way a tag is created.
