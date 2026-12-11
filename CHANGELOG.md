# Changelog

All notable changes to the **orchestrate** skill are documented here.

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) ·
Versioning: [SemVer](https://semver.org/) — **MAJOR** = invocation grammar or strategy-contract
breaks, **MINOR** = new strategies/dimensions/aliases or new reference material that changes
behavior, **PATCH** = fixes, doc corrections, prompt tuning with unchanged behavior.

The release procedure synchronizes `.codex-plugin/plugin.json`, `skills/orchestrate/VERSION`, the
board's `VERSION` and `MIGRATIONS` line, this changelog, git tag `v<version>`, and the matching GitHub
Release (`scripts/bump`, then `scripts/release`). Runtime `SKILL.md` contains no version metadata.

## [Unreleased]

### Changed

- `scripts/release` waits for the PR's CI checks before merging: it waits up to 2 min for the `check-sync`
  check to register (Vercel's can come first), watches them to the end, and stops on a failure or on no checks, with nothing merged or
  tagged. 1.39.0 reached main with a red check because the chain merged without waiting.

## [1.40.0] — 2026-12-11

### Added

- **Idea evaluation: diverge before the verdict** (`shared-research.md`, `prompt-researcher.md`,
  `prompt-verifier.md`, `shared-prepare.md`, `triage.md`). Field run: a "worth building?" research run
  flattened the founder's idea to its nearest commodity, found one free tool covering that slice, and
  concluded "keep personal"; a later fact-check's missing rivals were read as evidence against the idea.
  - **Vision playback** opens Prepare's clarify on an idea question: capabilities × users × moments ×
    the combination, "is this the whole thing?", and the founder's words kept verbatim in run.md and
    carried verbatim in every lane brief.
  - Three lane types join the source lanes: **need-mining** (people's own words, with source and
    date), **capability-matrix** (rival × capability, the uncovered combinations), **adjacent-segments**
    (who else has the job).
  - **Every REFUTE pass gets a paired EXPAND pass**: a fresh researcher reads the report, lane files
    and `factcheck.md` for what they open and writes `research/expand.md`; the synthesizer folds both.
    A refuted claim is not a refuted idea; a rival found is a data point, not a verdict; no
    don't-build or keep-personal verdict unless the strongest reshape fails too.
- **Expander** role in adversarial planning (`strategy-adversarial.md`, `prompt-planner-debate.md`):
  proposes the reshapes neither planner nor counter considered; mandatory on a product-idea debate,
  weighed in every revision.
- Board: the research flight plan draws an `expand pass` task as its own node (not a lane), and the
  adversarial plan draws an `expander` named in `models=`; `check-sync` registers the new replicated
  rules; activation, traversal and output fixtures cover them.
- Bench: decision replay `idea-vision-playback` (covers `idea-evaluation-diverges`: a Vision playback
  round before any dispatch or verdict) and ledger entry `E-2026-12-11-a`.

### Fixed

- CI: the board selftest's "commit after finish" ran `git commit` with no identity, so on a runner without
  `user.name`/`user.email` HEAD never moved and the 1.39.0 assertion failed; it now commits with the
  selftest's explicit identity and `check=True`.

## [1.39.0] — 2026-12-01

### Changed

- **Model catalog sweep: every non-Google row** (`shared-model-catalog.md`, board `CATALOG`, the engine blocks for
  codex, claude, kimi and opencode, `shared-model-routing.md`; refresh
  `docs/research/model-selection/refresh-2026-12-01-sweep/`, with 7 lanes plus an Opus fact-check).
  - **Index re-base:** every cell is now on AA II v5.0.2 / CAI v2.1.
  - **Model ids:**
    - Fable 5.1 → **Fable 5.2** ($8/$40).
    - GPT-6 Astra → **GPT-6.2 Astra** ($8/$40).
    - GPT-6.1 Sol → **GPT-6.2 Sol** ($2/$10; 500K in Codex).
    - K3 → **Kimi K3.1 Pro** ($2/$10).
    - **GPT-6.1 Terra** is added as the cheap vision and computer-use option.
  - **Picks that moved:**
    - architect frontier: Opus max → **Fable 5.2 high** (II 61.9 at $9.08 vs 59.1 at $10.04).
    - architect balanced: → **GPT-6.2 Astra high** (60.3 at $2.07).
    - long-horizon frontier: → **Fable 5.2 high** (CAI 58.2 at $7.51 = Opus max at $12.61).
    - grinder frontier: Sonnet max → **GPT-6.2 Astra max** · fable @high (Bug Hunt 62.7 vs 51.3, at $28 vs $154;
      CAI Fable high 58.2 > Sonnet max 56.3).
    - every 6.1 Sol pick → 6.2 Sol.
    - cheap worker: Luna → **6.2 Sol low** (II 40.6 vs 27.9).
    - economy worker: MiMo → **GLM-5.3-Flash** (CAI 38.5 at $0.60).
    - reviewer frontier: Fable 5.2 high or **Astra 6.2 xhigh**.
    - peer: K3 → K3.1 Pro (`kimi-code/k3.1-pro` on the managed plan).
  - **Max regresses** for Fable 5.2 and Sol 6.2 in agent loops, so neither runs at max by default.
  - **Surface defaults:** Claude Code runs Fable 5.2 and the 5.5 models at medium; Codex runs the 6.2 models
    and Terra at low. Lanes always pass effort explicitly.
  - **Architect default:** `prompt-architect.md` and `shared-replan.md` now follow the catalog's architect
    pick instead of naming Opus max.

### Fixed

- **Field scoring and friction, from the five v1.37 field runs** (ledger E-2026-12-01-a/b/d, all
  verified by a read-only rescore and selftest fixtures):
  - **`board launch` journals the reviewer's role.** A role-less reviewer lane no longer counts as a new
    implementer attempt. trilith-lab: worker attempts 20 → 12. Old journals rescore correctly.
  - **`board score` schema 2:**
    - A finish **stands** while its commit is still in history, so commits after it are normal. kleber's
      finished run now stands.
    - Unreviewed passes count only on tasks a worker built, and `closed_unbuilt` counts the rest:
      eagle 303 → 151 + 76.
    - Attempts per accepted task count done tasks only: pronto 1.85 → 1.31, digital 1.89 → 0.89.
  - **`board note`** takes `--msg` like every other transition verb.
  - **`board learn`** truncates an over-long line at a word boundary instead of refusing it. These two
    caused 55 refusals and usage errors.
  - **Not shipped:** E-2026-12-01-c, a calibration anchor on worker cards. Worker overconfidence is real
    (returns bias +0.21 / +0.24 on the dual-review runs, up to +0.70 on trilith-lab; unchanged by every rescore), but only field runs can measure that fix.
- **`model-catalog-refresh`:**
  - `prepare_run.py --tag` starts a second refresh on the same date without overwriting the first.
  - The research contract now asks each lane for the short `task-N-report.md` its card expects. Every
    lane had skipped it under "write only your output file".

## [1.38.0] — 2026-12-01

### Fixed

- **Antigravity lanes launch again** (`scripts/board` `ENGINES`/`LAUNCH_CMD`/`RESUME_CMD["agy"]`,
  `engine-agy.md`; probed on agy 1.5.21). Every `board launch --engine agy` failed before the model
  ran, for two reasons:
  - **`--cwd` does not exist.** The wrapper already `cd`s into the repo, so the flag is gone.
  - **`-p` takes the prompt as its value.** `agy -p --model …` sent `--model` as the prompt and exited 2.
    The resume line had the same bug.

  The lane now feeds the brief on stdin and pins `--mode accept-edits`: edits are auto-approved, but
  shell commands are still soft-denied with exit 0. A lane that must run tests needs
  `--extra --mode auto` or `--settings` allow rules (`engine-agy.md`). It also sets
  `--print-timeout 60m`, because the default is no limit, not 5m.

### Added

- **agy receipts and sessions.**
  - The `agy-log` receipt reads the stream-json `result` event (`usage`, `num_turns`) and
    `init.model`. The session comes from `conversation_id`.
  - `AGY_EFFORT` refuses effort levels outside low…max.
  - Launch refuses an effort-suffixed slug such as `gemini-4-neon-xhigh`, which agy rejects next to
    `--effort`. Pass the base id plus `--effort`.
- **Gemini 4 in the model catalog** (`shared-model-catalog.md`, refresh
  `docs/research/model-selection/refresh-2026-12-01/`: 8 lanes plus an Opus fact-check, which raised 18
  wording findings; 16 were applied, 1 needed no change and 1 was accepted as convention):
  - **New rows:** Neon and Hydrogen.
  - **Long-horizon worker, frontier:** adds `agy · gemini-4-neon · xhigh` as a co-pick where the plan
    has it. It is #1 on AA's Coding Agent Index v2.1 at 58.6 for $6.86/task, against Opus 5.5 max 58.2
    at $12.61.
  - **Peer:** adds `agy · gemini-4-hydrogen · high`, available on every plan.
  - **Not placed:** Carbon and Argon, which Neon beats on score; their price also doubled to $4/$20 on 12-01.
    Both are now matrix rows, with a Gemini 4 tier map: Neon ≈ Fable 5.2 / Opus 5.5, Carbon ≈ Sonnet 5.5 max on agent
    work, Hydrogen below Sonnet max, Argon the efficient tier under Carbon. Also not placed:
    3.x Flash and 3.1 Pro.
  - **Effort knees:** Neon and Hydrogen at high, Carbon at medium.
  - **Gemini 3.8 Flash** is marked previous-generation, with its 2027-01-01 price rise.
  - **Index re-base:** AA moved to II v5.0.2 / CAI v2.1. New cells are tagged and never compared with
    the older v4.3.2 cells.
  - Board `CATALOG` defaults are unchanged.
- **Saved Antigravity docs:** 73 pages under `refresh-2026-12-01/antigravity-docs/`, plus an adapter
  diff and 22 feature proposals (`10-antigravity-cli.md`).

### Changed

- **Cursor is now Grok Build** (announced 2026-11-30 per press; `docs.grok.com/build/whats-new`).
  - The Cursor app is now the Grok Build Agents Window.
  - The new `grok` 2.x CLI keeps the Grok TUI and runs Cursor's agent harness underneath.
    It installs from `x.ai/cli/unified/install.sh`, or with `grok update --channel unified`.
  - `engine-grok.md` covers the 2.x CLI. Its launch flags are unchanged on 2.0.6, and Grok lanes now pass
    `--no-auto-update` (both 1.0.97 and 2.0.6 accept it).
  - 2.x also serves third-party models (the docs name Anthropic and Google), so a Grok lane counts as a
    Grok vote only with a Grok `-m` (`shared-engines.md` and the catalog).
  - `engine-cursor.md` is marked legacy. `engine=cursor` stays for the old CLI, which still installs on
    its own channel.
  - A live 2.0.6 probe confirmed that the board launch line and the `grok usage` receipt work unchanged.
    Grok 4.7 has no effort levels on 2.x (`--reasoning-effort` is ignored with a warning), and usage names
    it `grok-4.7`, not `grok-4.7-build`.
- **Antigravity notes:**
  - `shared-engines.md`: Antigravity is now live-verified in print mode (the launch path by dry-run), with a real receipt.
  - `shared-hosts.md`: plan-gated roster and the soft-deny trap.
  - `shared-model-routing.md`: agy subagents can set `model: flash|pro`.
  - A Claude model served through agy no longer counts as a Gemini vote.
  - `capabilities` also inventories `~/.gemini/skills`.

### Known

- **Non-Google catalog rows are stale.** They are dated 2026-10-13, and Fable 5.2, GPT-6.2 Astra / Sol
  and GPT-6.1 Terra have shipped since. A sweep is due.

## [1.37.0] — 2026-11-01

### Fixed

- **The role's contract reaches the worker: worker cards** (`scripts/board`, `SKILL.md` step 5,
  `shared-contracts.md`, `strategy-staged.md`; ledger E-2026-10-31-e;
  `docs/designs/v1.37.0-worker-cards.md`).

  The bench found the gap: controllers never pasted the role template, so every worker got a
  ~750-character ad-hoc prompt with no communication block, no report contract and no
  `Confidence:` line. Of 24 build returns, 0 carried a report or a confidence.

  Now:
  - `board dispatch` writes `.orchestrate/prompts/<agent>.md`, the role's template verbatim from the
    skill's references under a header with agent, brief, report path and board identity. So do
    `review --agent` and `launch`; a lane gets the card prepended to its spec.
  - It prints one line that starts the agent's prompt.
  - `return` and `gate` read the card's report and findings paths when the flags are absent.

  Measured:
  - Replay dispatch-card went from 0/3 to 3/3; the other eight cases were unchanged.
  - On orchestrated fan-out builds, returns with a confidence went from 0/8 to 17/18, so
    calibration finally has data: Brier ≈0.01, slightly underconfident.
  - Orchestrated wall time was 414–650 s against 91–344 s: unproven, and being watched.
- **`board dispatch` takes the role from the agent's name** when `--role` is absent (`spec-3` → spec
  reviewer), so a reviewer dispatched by name no longer resets the review cycle (ledger E-c).
- **`board next` / `attention` print the exact next command.** That is the review to dispatch, with
  agent name and the run's reviewer model, then the gate line; passed gates point at `board done N`.
- **`SKILL.md` is 13 tokens smaller.** Step 5 points at the card. The worker-side `board learn` line
  moved to the card; its invariant was re-homed in `check-sync`.
- The 1.36.0 entry's "7 tokens smaller net" was 2 tokens (1 word) against v1.35.0.

### Added

- **Replay grader:**
  - `expect_worker` (subagent events), `expect_files` (a file's content) and `expect_count` with an
    `until` marker.
  - A variable reads as `board` only when the command set it to a board path.
  - Agent calls carry their prompt head.
- **Five replays from the output evals:** dispatch-card, board-checkpoint, panel-missing-lens,
  concurrency-default and overload-safety, making nine cases in all.
- **`bench clean [--dry-run]`:** removes only workdirs no result references.
- **Results:** `bench/results/replay-v1.36.0-sonnet`, `replay-e501eb4-sonnet` and
  `build-e501eb4-sonnet` and `build-v1.36.0-sonnet`.

## [1.36.0] — 2026-10-31

### Fixed

- **A resumed run loads the skill** (`SKILL.md` description). This is the evolve loop's first shipped
  edit (`bench/ledger.jsonl` E-2026-10-31-a). In a repo with a live `.orchestrate/` run, "Continue
  the orchestration run" never invoked the skill: 0/3 on Sonnet, where the agent re-derived the run
  from raw files and once implemented a task itself. Resuming is now a named trigger, and activation
  is 3/3. `SKILL.md` is 7 tokens smaller net: the finish sentence duplicated by "Completion and
  handoff" and a `postmortem` pointer `shared-contracts.md` keeps were dropped.
- **Review gates are on the record, not on trust** (`scripts/board`, `shared-contracts.md`,
  `shared-review-gates.md`, `SKILL.md` step 7; ledger E-2026-10-31-b).

  What the bench found:
  - On the fan-out task, all 6 baseline builds recorded no gate and finished `pass`. Four lowered
    review with `board set review=off`; two never set it at all.
  - A replay showed the next step down: the controller ran `board review … --agent controller`,
    recorded `gate --verdict ok` itself, and finished on a worker's report.

  The changes:
  - `board done` refuses while a gate kind the run's review mode requires has no passing latest
    verdict. Unset review means `dual`, as plan and check already read it; dual needs spec and
    quality, and panel, consensus and factcheck need any gate. A fix wave re-reviews only what
    failed.
  - `board review --agent controller` is refused, because a reviewer is a fresh agent.
  - `gate --verdict ok|warn` needs a reviewer stint or a vote for that kind in the attempt, or
    `--msg "why"`, in which case it is journaled as `unreviewed`.
  - The retro reports a mid-run review downgrade, unreviewed passes, and a finish whose evidence is a
    worker's report. `score.discipline` gains `review_lowered` and `unreviewed_passes`.

  Measured: the report-landed replay went from 0/3 to 3/3 dispatching real spec and quality
  reviewers. The other replays held, with plan-pending at 2/3 (the miss re-triaged to solo). Old
  journals are untouched, because the refusals are evaluated at command time.
- **Bench grader fixes:**
  - Replays grade the controller only: subagent events carry `parent_tool_use_id`.
  - `S=…/board; $S retro` and path-qualified `board` calls count as `board …`.
  - Repeats no longer overwrite one result file.
  - `bench replay --regrade LABEL` re-grades saved transcripts for free.
  - Replay setups can `commit`, so a "report landed" state has the code it claims.

### Added

- `evals/activation` case `positive-resume`, and `resume-activation` in `bench/replays.json`.
- **The first baseline builds**, `bench/results/base-v1.34.0-sonnet` and `base-v1.35.0-sonnet`: 12
  builds on Sonnet, $2.83 in all. There was no regression and every metric was unproven, which is
  correct for two versions this close. They set the noise floor: fan-out cost spread ±$0.14 around
  a $0.30 mean. They also showed the tasks saturate (100% pass; the chain task goes solo by its own
  rule 8), so harder tasks are ledger E-2026-10-31-d.
- **Results record a content hash of the skill each run used** (`skill_hash`). A working-tree arm
  copies the tree at run start, so measure candidates by `--ref <commit>`.
- **Ledger entries:**
  - E-2026-10-31-c (proposed): infer the dispatch role from the agent name.
  - E-2026-10-31-d (proposed): bench tasks with real coordination load.

## [1.35.0] — 2026-10-31

### Added

- **`bench/`, the controlled comparison** (maintainer-side, never installed). It has three tiers,
  cheapest first: static (`check-sync`, which now runs `bench validate`), decision replays, and builds.
  - **Tasks:** three stdlib-only apps in Terminal-Bench form:
    - `notes-chain`, a chain;
    - `textkit-fanout`, a fan-out;
    - `kv-heldout`, held-out, never used while tuning.

    Each has a seed with `plan.md`, hidden `accept/` tests and an `oracle/` solution.
    `bench validate` requires the seed to fail and the oracle to pass.
  - **`bench run`:** builds in a fresh repo with no remote and no history. The arm's skill is
    installed as the project skill, isolated from user skills and MCP servers (verified). The hidden
    tests run on a clean clone of what was committed. The result records `board score`, cost and
    subagents.
  - **Arms:** `skill`, `prev`, `thin` and `solo`.
  - **`bench compare`:** paired per task: pass rate, pass^k, cost, wall time and calibration. Each
    metric is improved, REGRESSED or unproven against the repeats' own spread.
  - **`bench field`:** every registered real run's score, grouped by release.
  - **`bench replay`:** three decision replays (plan pending, report landed, finished run) graded on
    the controller's first commands.
- **`.claude/skills/orchestrate-evolve/`, the maintainer loop.** Evidence (field reports, `bench field`,
  the ledger) → a cluster and a good-vs-bad contrast → at most four anchored edits, board first and
  deletions preferred, each with a prediction written to `bench/ledger.jsonl` → the cascade → shipped,
  rejected or unproven → the user merges. Shipped predictions are checked against later field data.

### Changed

- `board next` on a finished run whose finish stands points at `board retro` (instead of "nothing
  to do") until the retro has run.

## [1.34.0] — 2026-10-31

### Added

- **Every run is data for the skill — the field loop** (`scripts/board`, new
  `references/shared-retro.md`, `SKILL.md` step 7, `.github/ISSUE_TEMPLATE/field-report.yml`;
  research: `docs/research/2026-10-skill-rl/`). The steps:
  - `board score [--json]` is the run as a versioned score vector with no model calls: outcome,
    cost and calibration (what a skill change should move), then what explains them.
  - `board retro` adds skill-level signals with their evidence.
  - `--draft` writes a field-report draft (version, host, models, fix class, metric, prediction)
    that the controller fills and files against this repo only on the user's yes.
- **Calibration** (RLCR without weights): implementer reports and reviewer verdicts carry
  `Confidence: 0–1`. The board reads that line itself at `return` and `gate` (`--confidence` and
  `vote --confidence` override it) and scores it as Brier and bias against what the run later
  showed: dozens of signals per run instead of one pass/fail.
- **The board's own friction** goes to `.orchestrate/raw/friction.jsonl`, outside the journal: every
  refusal, usage error and help read, with release and agent. In v1.33 this was mined by hand from
  transcripts.

### Changed

- The REVIEWER block's vote line carries `--confidence 0.N` (≈223 tokens, was 221).

## [1.33.0] — 2026-10-30

### Fixed

- **The flight plan reaches the user** (`scripts/board`, `SKILL.md` rule 9 and step 4,
  `shared-flight-plan.md`): in 5 of 5 real runs the agent never showed it — it piped `board plan`
  through `tail`, then recorded "plan printed". Now `board dispatch` / `launch` refuse while a
  resolved run's plan is pending; the plan is ≤ ~22 lines and ends with a relay line (the user cannot
  see tool output — paste it whole); `board plan --ask` prints the AskUserQuestion payload whose
  Approve option previews the plan; `--full` keeps the long form. `confirm=off` records `skipped`.
- **The board stops saying stale things** (`scripts/board`): journal transitions own a card's state
  (a brief touched after its dispatch no longer pulls the task back to TODO); a task's ledger line
  closes the stint it outlived (`closed, no return`, never "stale 477h"); a question counts only while
  its asker is at work; one finish predicate — the header (`RUN COMPLETE (OPEN WORK)`) and `check`
  agree; a finished run's plan says "nothing left to run"; effort prints once (`opus @high`).

### Added

- `board next` — the controller's checkpoint in one call (≤ 15 lines; reads, never acks).
- `board help [controller|lead|worker|views]` — a ~900-character index by role (was ~7k), sections
  from the docstring as the one source; a LEADS section; a parse error is one line, not a usage dump.
- `board hold "reason"` / `--off` — the user's pause as run state (HELD on the board; dispatch warns).
- `board send --ask --wait` — ask and block in one call.

### Changed

- **The live header is bounded** (~8 lines): the top action spelled out on the attention line, one
  run line, one record line, the latest rail plus "+N earlier"; finished runs say what was left open.
  `e` / `show -x` shows the full header.
- Durations in days (`19d22h`), dates on times not from today, backticks stripped from titles,
  `board agents` sorted by task with normalized roles and empty columns hidden, attention mail
  clipped to one line, removed workspaces dropped from `board runs`.
- **Instructions keep semantics; the CLI keeps syntax**: `SKILL.md` step 5, the journal section of
  `shared-contracts.md` and the board section of `shared-monitoring.md` were rewritten around
  `board next` / `board help` (−400 and −330 tokens); the WORKER block uses `send --ask --wait`.
- **A visible line before every long command** (WORKER block, MINIMAL line, `SKILL.md` rule 7): before
  tests, a build, an install, a script or a wait, every agent — the controller included — writes one
  line as visible text, not thinking: what runs, why, how long. Observed: a subagent ran a long
  foreground command for 16 minutes with nothing on screen (5.5-generation models put text between
  tool calls into thinking blocks, empty in the UI). The WORKER block ends at ≈758 tokens (the mail
  tightening paid for most of it), MINIMAL ≈31. `SKILL.md` step 5: dispatch through the role's
  prompt template — a hand-written prompt drops the communication block.

## [1.32.0] — 2026-10-30

### Added

- **Proof first** (`references/triage.md`, `strategy-parallel.md`, `strategy-hierarchical.md`,
  `prompt-sub-orchestrator.md`): when several tasks rest on an assumption nobody has run in this
  stack — a library's real behavior, a protocol, a performance budget, a platform API, the seam
  every task crosses — the plan gets one thin end-to-end task in the first implementation wave,
  beside every task that does not rest on it, and the tasks that do take a hard edge to it. A
  broken assumption reaches replan for the price of one task instead of a wave; proven ground gets
  no proof task. The triage assessor reports the assumption (`unproven:`) and the pick line names
  the proof task. Risk-first slicing from Addy Osmani's `incremental-implementation` skill
  (addyosmani/agent-skills, MIT).
- **Noticed, not touched** (`prompt-implementer.md`, `shared-contracts.md`): a worker changes only
  what its task needs, its tests included — no cleanup, reformatting or renames in code it only
  read, which in a parallel run may be a peer's. A bug, dead code or a missing test outside the
  task goes into the report's Noticed, not touched section; the controller turns the ones the goal
  needs into their own tasks and reports the rest to the user — adding them unasked is scope
  expansion. The spec reviewer flags edits the task did not need as EXTRA; a lead returns its
  workers' leftover items with its cross-domain flags.
- **Simplicity in quality review** (`prompt-quality-reviewer.md`): abstraction that does not earn
  its keep — a layer, generic mechanism or configurability serving one or two cases, a helper file
  for a one-time operation, flexibility for requirements nobody stated — is a finding that names the
  simpler shape. The implementer prompt asks for the simplest design that meets the brief.
- **Review loops end on convergence, not on an empty round** (`shared-review-gates.md`,
  `strategy-staged.md`, `prompt-quality-reviewer.md`): a fresh reviewer samples differently each
  round, so the controller keeps what it settled. A finding is dismissed only with evidence the
  reviewer could have read (`file:line`, a decision id, command output), journaled on the gate
  (`board gate … --msg "settled: …"`); a dismissed finding stays closed when a later round raises it,
  a fixed one that comes back is reopened, and churn — a new finding that undoing the last fix would
  resolve — goes to replan instead of another round. The 2–3-round escalation counts only rounds
  with an unsettled Critical/Important. Severities are never lowered, reviewers are never told what
  is settled, and a fix answers its findings and nothing more. Adapted from Google's
  elephant-goldfish-model review loop (google/elephant-goldfish-model, Apache-2.0).
- **Plan review restates first** (`shared-review-gates.md`, `prompt-planner-debate.md`): an
  independent plan reviewer, and the adversarial counter-planner, first state what the plan builds
  and how its parts connect; a part that does not connect is a finding.
- `scripts/count-skill-tokens --traversal`: the controller's read load per traversal eval case
  (SKILL.md plus the references the case expects).
- `evals/output/cases.json`: `proof-first`, `scope-discipline`, `review-convergence` and
  `panel-missing-lens`. `scripts/check-sync` registers `proof first`, `Noticed, not touched`,
  `settled` and `its findings and nothing more` as replicated invariants.

### Changed

- **The implementer stops when its checks pass** (`prompt-implementer.md`): a check that passed is
  not re-run until the code it covers changes, and the worker starts no review or hardening rounds
  and no reviewer subagents unless its brief asks — independent review is the next gate. In vendor
  testing on Sonnet 5.5 at max effort, a stop-when-checks-pass line cut session cost by about a
  third with no change in quality; the model-selection research recorded it
  (`docs/research/model-selection/07-effort-curves.md`), but no prompt carried it until now. The
  brief's verification command runs after the last change.
- **A panel passes only once every lens has voted** (`scripts/board`, `shared-review-gates.md`,
  `shared-contracts.md`): with `review=panel:N`, a majority of ok no longer passes the gate while a
  lens is missing — it shows `.. k/N` and `board done` refuses until the lens votes or the
  controller closes the gate with `board gate --msg` naming the gap. A plain opened review gate is
  unchanged, and old journals are not re-flagged by `board check`.

### Fixed

- `shared-review-gates.md` quoted the card as `approve 2/3 ok`; it renders `approve ok 2/3`.
- `shared-token-economy.md` listed "Communication contract" twice in its Contents;
  `prompt-integrator.md` numbered two Procedure steps 5.
- `strategy-xcli.md` carried a second, staler copy of the engines' division of labor; it now points
  at `shared-engines.md`.

## [1.31.0] — 2026-10-13

### Added

- **Prepare — the run is prepared before anything dispatches** (`references/shared-prepare.md`,
  universal rule 11). Five steps, each only when needed: **equip** (always, zero tokens) ·
  **clarify** (when the request is not yet a spec) · **gaps** · **scout** (only an undecided
  toolchain) · **set up** (Task 0). `prep=auto|full|off` (default auto).
  - *Clarify* adopts Matt Pocock's `grilling` technique (mattpocock/skills, MIT) as the one interview
    every strategy uses: a design tree asked in rounds — the whole frontier of open decisions per
    round, numbered, each with a recommended answer worded so "yes" accepts it; facts looked up (an
    explorer subagent), never asked; done when the frontier is empty and the user confirms. Answers
    are journaled (`board decide … --owner user`); headless runs record assumptions, and the flight
    plan counts them.
  - *Equip*: `scripts/capabilities` writes `.orchestrate/capabilities.md` — research and data CLIs
    with their cost class (free · free-account · paid), installed or missing with install hints,
    build/test/browser tooling, coding engines, and every skill on disk for every host, including
    manual-only skills (`disable-model-invocation: true`) that never appear in a model's skill list.
    Measured on the author's machine: 116 of 123 global skills were invisible that way, including
    the X, GitHub and YouTube research skills; the script also flagged `ytrelay` missing behind an
    installed youtube-relay skill. Free and local tools come first; paid tools only as a named,
    approved fallback.
  - *Gaps*: a missing tool becomes a clarify question with its exact install command — nothing is
    installed and no paid service is used without the user's yes (`shared-safety-rails.md`: machine
    changes are the user's call).
  - *Scout*: a small research run on the toolchain when none is chosen (new project or platform, no
    test runner): X, GitHub, the web, registries, HN/Reddit; track record beats novelty, the faster
    tool wins a tie, a speed claim needs a benchmark you can open.
  - *Set up*: approved project tooling becomes Task 0, the approved plan's first node — run by a
    worker in the main tree, its brief limited to the approved commands, smoke-verified and
    recorded once (`board decide D-tools`, `board set tools=…`) so no worker picks its own test
    runner. Machine tools the agents run (a research CLI) are installed by the controller after the
    user's yes.
  - Manual-only skills that send, post, deploy, buy or log in are used only when the user named
    them in a clarify round.
- **The research play** (`references/shared-research.md`, `references/prompt-researcher.md`): a
  research question runs as parallel source lanes (read-only), each with the best free tool for its
  source — `xrelay` for X, `ghrelay`/`gh` for GitHub, `ytrelay` for YouTube, curl for the HN Algolia
  API, Reddit RSS and package registries, web search and fetch for docs and engineering blogs.
  Queries are keyword-rich in two rounds (6–10 variants, then a snowball on every name round 1
  surfaced); the funnel ranks on metadata and deep-reads finalists only; every claim is traced to the
  source that owns it and graded [V]/[B]/[P]/[U]. A synthesizer (the researcher prompt's synthesis
  mode) writes the report and the final gate is the fact-check (`prompt-verifier.md`'s new
  fact-check mode: refute every load-bearing claim from its source).
- **Board**: `kind` (build · research · fix · review · content · ops · other), `prep` (auto · full · off) and
  `tools` dimensions — validated, shown in `run.md`'s Resolved block and on the flight plan (a
  `kind · prep · decisions` header line counting user decisions and assumptions, a `tools` strip,
  tweak key `[10] tools`). Research runs render as researcher lanes, a synthesizer and a
  fact-checking final gate; hierarchical builds show each lead's loop and the integrator that merges
  the domains (top-level tasks are domains; Prepare's Task 0 renders as a setup worker). The plan
  refuses to render before a strategy is resolved (no more silent `staged`), counts tasks already
  done instead of re-billing them, and draws a research run's synthesis task as the synthesizer.
  `researcher` and `synthesizer` roles map to the worker and orchestrator tiers (`research-N`,
  `synth-N`); `capabilities.md` survives a kickoff like `toolbox.md`.
- **The user's decisions are protected**: a decision recorded `--owner user` is revised only with
  `--owner user` — the board refuses anyone else; leads namespace their ids `D-<task>.<n>`.
- `scripts/check-sync` smoke-tests `scripts/capabilities` on a fixture home (a manual-only skill
  behind a byte-order mark and a folded description, a missing CLI, an unrelated installer).

### Changed

- **Concurrency is the default; sequence is a finding** (universal rule 12, `references/triage.md`).
  Triage classifies the kind first, then reads the plan's dependency graph (the fake-edge test —
  numbering is not a dependency): a build across ≥2 domains → `hierarchical`; one domain with ≥2
  independent tasks → `parallel`; `staged` only for a true chain; research → parallel source lanes.
  `staged` is no longer "the default" — it is the chain case. The gates never change with the
  shape: criteria before code, spec then quality per task, machine checks, the final gate.
- **Parallel runs waves on the graph**: a task starts the moment it is ready, never at a wave
  barrier — at once when it needs only an agreed interface, after the gate and the merge when it
  needs another task's code (its worktree cut from the integration branch then). Reviews and merges
  happen as each task lands; every task's acceptance checks are written once, by a non-implementer,
  before the first implementation dispatch. One snapshot per dispatch, not per batch.
- **Hierarchical is the multi-domain build default**, and its depth note is corrected: Claude Code
  subagents *can* spawn subagents — probed live on Claude Code 2.1.296 (a subagent dispatched a
  nested one, which reported the Agent tool too). Leads are background subagents running the build
  play inside their domain (interfaces first, criteria once, parallel waves in worktrees, spec then
  quality, merges into the domain branch) and never implement — even a one-task domain gets a fresh
  implementer and reviewers; 2–7 domains per level. The controller decides cross-domain contracts
  first and an integrator merges the domains. The sub-orchestrator prompt carries the loop and
  returns the domain branch, its head and its green checks.
- `board init PLAN --resume` now merges with the dimensions the run already recorded (Prepare's goal,
  prep and tools) instead of replacing them, keeps the run's branch and base, and puts an approved
  plan back to pending when it re-resolves anything — the scout's approval never covers the run.
- Adversarial and advisor interviews point at Prepare's clarify rounds (one technique, one place);
  staged's pre-flight scan asks its batched questions as clarify rounds.
- Activation now covers deep multi-source research; README, usage, strategies, site, llms.txt,
  plugin metadata and AGENTS.md (the boundary now names preparation) follow.
- **Site restructured for a first read**: install and three no-flag examples in the hero; sections
  in the order a reader needs them — the idea → how a run works → **Prepare** (new) → it picks the
  shape (what you hand it → what it runs) → **research** (new: one lane per source) → gates → the
  board → shared context → knobs → cost → start. The static diagram shows two workers running at
  once; phones keep it first with the player below, opt-in.
- **Explainer re-cut in two acts** (Remotion, 96.7 s, ~4 MB per theme — the silent audio track is
  gone): one run start to finish (the problem, Prepare, the flight plan, fresh workers in parallel,
  the board, shared context), then the menu (strategies picked by kind and graph, research lanes,
  the knobs, external CLIs). The board beat no longer runs under its caption.
- **A real player**: pause, scrub with chapter ticks and a time/chapter tooltip, ±5 s buttons,
  full screen, keyboard (Space/K, ←/→ or J/L, F). Controls fade out while playing for an
  undisturbed view and come back on hover, tap or focus; they live in a strip under the picture so
  the film's captions are never covered; an explicit pause is never auto-resumed. Touch: tap shows,
  tap again toggles, double-tap a side skips 5 s. Autoplay (muted) only on screen, never under
  reduced motion or on phones.
- **Workers keep a work log instead of working silent.** The WORKER block (implementer,
  sub-orchestrator, integrator, evolve, loop executor, xcli workers, teammates) no longer says
  "routine narration is silence". At each milestone — orientation done, a step verified, a failure,
  a fix, a change of direction — the worker writes a short entry before its next tool call: what it
  did, how it went, what comes next. About 50 words is the target, not a cap: longer when a detail
  matters, never chatty. A worker thinking for several steps without acting writes the entry, then
  takes the smallest next action. Why: in practice, silent workers with nothing but thinking between
  tool calls lost the thread, looped and stalled, and their sessions showed the operator nothing.
  The log stays in the worker's own transcript; the controller still reads only the dense report,
  so controller context is unchanged.
- Rule 7 reads "prime with pointers, log milestones, report dense"; the team exemption, xcli task
  text (the log goes to the lane's log file), usage and site follow.
- Monitoring: a worker with no log entry across many tool calls joins the trajectory-stall signals
  — a heartbeat, never liveness (artifact mtimes stay the liveness signal).
- Honest numbers: WORKER ≈ 751 tok/dispatch (was 624), plus the log's own spend, a few hundred
  output tokens per task.
- **Model catalog refreshed for Claude Haiku 5.5** (`shared-model-catalog.md`, as of 2026-10-13;
  evidence in `docs/research/model-selection/refresh-2026-10-13/`: six research lanes and a
  fresh-context Opus fact-check, whose 18 round-1 findings were all applied).
  - New row `claude-haiku-5-5`: 1M context, $0.10 / $0.50 per MTok up to a 100K-token prompt and
    $0.50 / $2.50 for the whole request above it, AA II 43 max · 41 xhigh · 38 high, CAI 41 at xhigh.
    `haiku` resolves to it on the Anthropic API (Claude Code ≥ 2.1.293) but still to Haiku 4.5 on
    Bedrock, Google Cloud, Foundry and Claude Platform on AWS — pin the provider's id there. Haiku 4.5
    is legacy.
  - Picks:
    - economy Claude-only cheap worker `haiku` → `haiku @medium` (high for instruction-heavy edits,
      xhigh as an opt-in for offline batches);
    - balanced standard worker and economy long-horizon worker `codex · gpt-6.1-sol · high` →
      `· medium` (Sol's Coding Agent Index knee; high and xhigh are within noise);
    - balanced grinder `claude · opus-5-5 · xhigh` → `codex · gpt-6.1-sol · xhigh` (CAI 62.9 at $1.04
      a task vs Opus 66.0 at $13.04; Bug Hunt Bench agrees).
    The board's balanced worker default follows (`codex gpt-6.1-sol @medium`).
  - Effort: on Claude Code ≥ 2.1.292 a native subagent carries its own effort (agent frontmatter, or
    the Agent tool's per-invocation parameter), and Codex defaults Sol and Astra to `low`. Routing
    rule 1 and the catalog now say so, and the catalog's effort section adds levels per role for
    Haiku 5.5 and Sol.
  - Updated evidence notes:
    - Sonnet 5.5's cache-read price cut;
    - Luna at AA 38;
    - Terminal-Bench 4.0, where Opus 5.5 is #1;
    - independent vision numbers;
    - DeepSeek V4.1 Flash runs with stub secrets only;
    - Gemini 3.8 Flash's price from 2027;
    - after a safety refusal, the served model can differ from the requested one;
    - Gemini 4 Argon and Muse Wonder added to the watch list.
  - The refresh skill's lane briefs carry this run's method notes:
    - AA's price tiers;
    - community-run benchmarks as corroboration only;
    - fetch recipes (raw-markdown vendor docs, embedded JSON over screenshots);
    - opencode's stale model cache;
    - X search budgets and templated posts;
    - Reddit consensus bots.

## [1.30.1] — 2026-09-30

### Added

- **`model-catalog-refresh` project skill** (`.claude/skills/model-catalog-refresh/`, repo tooling —
  not installed with the runtime). Reproduces the model-selection research as an orchestrated,
  fact-checked refresh when a model ships, a price changes, or the catalog is a month old: trigger →
  lanes (new-model 1 2 3 4 5 7 · price 1 2 3-cost-only · sweep 1–8), `prepare_run.py` writes the plan,
  a contract seeded from the current catalog and one brief per lane (resolving the workspace like the
  board, refusing while a run is in flight), a mandatory fresh-context Opus fact-check, and
  `references/apply.md` for what to edit where. `check_catalog.py` keeps the board `CATALOG` and the
  catalog reference in sync. Lessons baked in: confirm the trigger before fanning out, Reddit via RSS
  only, `xrelay` in one serialized lane, stop a lane with nothing on disk after 20 minutes, never
  rescale old cost-per-task by hand. Setup-stage evals: 100% with the skill vs 36% without.

## [1.30.0] — 2026-09-30

### Added

- **Model catalog** (`references/shared-model-catalog.md`) from a nine-lane, fact-checked research run
  (`docs/research/model-selection/`): harness · model · effort per role under three postures, a
  harness matrix (context usable in the harness, price, AA Intelligence and Coding Agent indexes,
  vision / computer use), per-model effort guidance, thin-evidence list, and the update procedure.
  Key facts: Opus 5.5 is the default seat; harness + model is the unit (15–20 pts swing); Codex +
  GPT-6.1 Sol reaches 63 on the Coding Agent Index at $1.04/task vs 66 at $13.0; xhigh/max buy 0–4
  points at 1.2–2.8× cost per step; the 2M-context Grok is retired.
- **`posture=frontier|balanced|economy`** (default balanced): unpinned roles take that catalog column
  — the Claude-only column when the engine is `claude`. The flight plan prints the posture, the
  architect a DESIGN_CONFLICT would get, and `[9] posture`; `board set posture=…` re-resolves.
  Routing rule 14.
- **Flight plan per surface.** `board plan` (terminals) wraps footer values at 100 columns under their
  own column and is relayed inside a `text` fence; `board plan --format md` (Codex desktop app,
  Claude desktop / web, IDE panels) renders a heading, a roles table with identical workers merged
  (×N, shared parts once), the topology in a fence, footer bullets and a bold approval line.
  `shared-flight-plan.md` "Rendering per surface" says which surface gets which, with examples.
  The final-deliverable gate now takes the catalog's frontier architect pick.

### Changed

- Routing's tier table names concrete catalog defaults instead of "opus-class / sonnet-class"; rule 9
  (per-engine prose) now points at the catalog. Codex block: `gpt-6.1-sol` replaces `gpt-6-sol`,
  context in Codex is 272K (872K max), GPT-6 needs Codex ≥ 0.157.0. Kimi block: `kimi-for-coding` is
  K2.8 Preview, 401 on over-plan, K3 routes through Claude Code and Codex. Grok block: the 2M model is
  retired. Architect and replan take the catalog's architect row.

### Fixed

- The flight plan had no architect default ("session model").
- `board init PLAN --fresh` archived `.orchestrate/` before reading PLAN — a plan kept there vanished
  and init crashed; the plan is read first.
- `board return --report` resolved only against `.orchestrate/` — a repo-relative report warned
  "does not exist".
- `board check` flagged "no review dispatched" on `review=off` runs.

## [1.29.0] — 2026-09-29

### Added

- **Reality over plan — redesign, never patch.** New return status `DESIGN_CONFLICT`: a plan
  assumption failed and only a patch (special case, bypass, suppressed error or test, runtime
  patch, routing flag) would fit it. The worker returns the assumption, evidence, why a local fix
  is a patch, options, blast radius, and whether users would see it. Universal rule 10.
- **`references/shared-replan.md`** — who owns a conflict per topology (a lead inside its domain,
  the controller across domains), the three-way triage (brief · architect · user: product behavior
  is the user's), the architect pass, how the redesign is applied (pause dependents, decisions with
  `--task`, refactors as their own tasks), and bounds (two passes, then the user).
- **`references/prompt-architect.md`** — the fresh-context, strongest-tier (Fable 5.1 / GPT-6 Astra
  at high, Opus 5.5 at max) redesign prompt: a design delta with decisions and why, a plan delta,
  keep · refactor · revert for built work, questions for the user. Architect tier in routing.
- Board: `DESIGN_CONFLICT` halts the task and its gated dependents; attention says what to do;
  `board check` holds the conflict open until `board decide … --task N` or a re-dispatch; a third
  architect pass (`arch-N`) without a user-owned decision is a finding; project memory records the
  failed assumption as an attempt.
- Reviews: quality flags a patch around the design (high severity); spec flags a deviation with
  no recorded decision. The integrator returns DESIGN_CONFLICT instead of writing glue code.

### Changed

- The implementer no longer "continues as asked" when reality contradicts the plan — that path now
  stops with DESIGN_CONFLICT; the BLOCKED ladder's last rung is the replan, not only the human.

## [1.28.1] — 2026-09-28

### Changed

- Docs caught up with 1.26–1.28: the site's board section explains `board reap` and its install
  section `board --version` / `board version`; README, `docs/usage.md` (agents and launch rows)
  and `site/llms.txt` cover served-model receipts, per-engine effort checks and workflows-off Claude
  lanes; `docs/strategies.md`'s Claude-subprocess example drops the stale `--max-turns` / `--bare`
  and pins a full model id; llms.txt links the reap and versioning design notes.

## [1.28.0] — 2026-09-28

### Added

- **Claude Sonnet 5.5** (`claude-sonnet-5-5`, released 2026-09-28): engine block and routing
  restamped on Claude Code 2.1.284 — $2/$10, 1M context, the fastest Sonnet, default effort
  `medium` in Claude Code, worker/reviewer tier. Live: `--model sonnet` served `claude-sonnet-5`,
  then `claude-sonnet-5-5` ~30 min later on the same binary — aliases move server-side; pin ids.
- **Receipts record the served model.** Claude `result` and Grok json `modelUsage` land in the
  receipt as `served`; `board agents` shows an alias resolved (`sonnet = claude-sonnet-5`); a pinned
  id served by another model (a fallback, a substitution) is drift. Dated snapshots and build tags
  are the same model.
- CLI review (2.1.284 `--help` vs the docs): new `--permission-prompts none`,
  `--no-session-persistence`, `--autocompact`, `--exclude-dynamic-system-prompt-sections`,
  `manual` permission mode; `--max-turns` still absent from `-p`; `--advisor`, `--exec`, `--ref`,
  `--append-subagent-system-prompt` documented but not in this build's help.

### Changed

- **Claude lanes never fan out on their own.** Every Claude lane runs with
  `CLAUDE_CODE_DISABLE_WORKFLOWS=1`; `board launch --engine claude` refuses `--effort ultracode`
  (xhigh + dynamic workflows the controller never dispatched or budgeted) and any value outside
  `low..max`.

## [1.27.0] — 2026-09-23

### Added

- **The runtime knows its release.** `skills/orchestrate/VERSION` ships with the skill;
  `board version` / `board --version` print it with the journal schema. An agent can now certify
  which release it runs instead of guessing (a Codex agent could not: nothing installed said).
- **Runs know theirs.** Every journal event carries `v`, the board release that wrote it.
  `board version` on a run: the release it started on, every release since with its migration
  line, and mixed writers (a stale copy on some lane's PATH). `check` prints it as a note,
  `resume` as a line; path-skew and stale-copy notes name both versions.
- **Migration lines.** The board's `MIGRATIONS` table: one line per release, `none` (additive —
  upgrade in place) or `action` (a `check` finding, so finish refuses, until
  `board version --ack V --msg`). All releases so far are `none`.
- `scripts/bump X.Y.Z` sets VERSION, the board constant and plugin.json; check-sync fails unless
  those, the CHANGELOG top and the MIGRATIONS top agree; `scripts/release` gates on VERSION.

### Fixed

- The v1 journal upgrader rewrote any journal whose first line was not schema 2 — a newer-schema
  journal included. It now touches only schema-less v1 journals; an older board refuses to write a
  newer-schema journal (and says to upgrade) and only warns when an older release writes a newer run.

## [1.26.0] — 2026-09-23

### Added

- **`board reap` — what a run leaves running.** Engines stop their own helpers; what the agent
  backgrounded (dev server, watcher, `&`) survives the lane. Grok and Claude run each tool command
  in a fresh session with a scrubbed env, so no marker survives — only cwd and start time (Codex's
  sandbox kills its children; all observed live). The board finds lane trees and orphans whose cwd
  is in the run's trees, owned by the stint whose cwd + window hold their start. Lists by default;
  `--kill` stops TERM→KILL with each pid re-verified (start + command) so a reused pid is never
  hit; an open lane is stopped engine-first so its wrapper journals its own exit; `--all` is the
  run's kill switch; `--keep PID --why` records an intended survivor. Never touched: the caller's
  ancestry, `board` calls, other runs' trees, tty-attached processes, shared engine daemons.
  Inside a lane a worker stops only its own. Launch journals the lane's `cwd`.
- `lane-exit` journals a `leftover` event (shared-cwd owners named); attention shows `!` while
  those pids live; a reaped lane reads "stopped by board reap".
- `board check` flags leftovers; `board finish --gate pass` refuses any process the run started
  that is still running and not kept; `board resume` lists them.
- WORKER block: stop what you started before you report (`board reap --agent <you> --kill`).

## [1.25.8] — 2026-09-23

### Changed

- **GPT-6 Sol and Luna, Claude Opus 5.5.** Codex engine block and model routing restamped on the
  0.155.1 model catalog: `gpt-6-astra` (reasoner/advisor/peer), `gpt-6-sol` (standard
  worker/reviewer, $2/$10), `gpt-6-luna` (cheap worker, $0.10/$0.50), 272k context each; the
  GPT-5.6 trio is superseded with the catalog's own upgrade map (Sol and Terra → GPT-6 Sol, Luna →
  GPT-6 Luna) at half the price. Claude engine block: the `opus` alias now resolves to
  `claude-opus-5-5` (live-verified on Claude Code 2.1.280 — 1M context, $4/$20, default effort
  `medium`); the two API-level changes that affect a lane parser are noted (thinking cannot be
  disabled; text between tool calls arrives in empty-by-default `thinking` blocks). A live Codex
  turn on the GPT-6 models was blocked by the account's usage limit on launch day — the rows are
  catalog facts, marked as such.

### Fixed

- `board launch --engine codex --effort ultra` (and any value outside `low..max`) is refused
  before anything is journaled: `ultra` delegates to subagents the controller never dispatched
  or budgeted. Selftest pins moved from `gpt-5.6-terra` to `gpt-6-sol`.

## [1.25.7] — 2026-09-22

### Changed

- **Grok 4.7.** Engine block, model routing and the xcli strategy restamped against grok CLI
  1.0.40 (live-verified): `grok-4.7` is the default and the flagship (500k context, $2/$6 per M
  tokens), `grok-4.7-build-fast` is the same model about twice as fast at twice the price (a
  latency lane, never a cheap tier), `grok-4.6` and `grok-4.5` stay listed. A lane pinned
  `grok-4.7` reports its receipt under `grok-4.7-build` — documented as the same model, not
  drift. `--reasoning-effort` takes `low|medium|high|xhigh`; the 1.0.40 flags are listed.

### Fixed

- `board launch --engine grok --effort max` (or any value outside `low|medium|high|xhigh`) is
  refused before anything is journaled — the CLI errors on it before the model runs.

## [1.25.6] — 2026-09-18

### Fixed

- **The pane names the reader.** The header's mail line said `1 for you` / `2 new for you` and a
  card said `? asked you #23`, but the person watching the pane is not the controller — "you"
  pointed at the wrong reader. Now `1 for controller`, `2 new for controller`,
  `? asked controller #23`; `board check` says "to the controller". Same rename in the README and
  usage snapshots, the site's board window and callout, the monitoring reference and the hero
  video's board scene.

## [1.25.5] — 2026-09-18

### Changed
- Website: the board is shown as it looks in a terminal — the pane's real coloured output (box
  lanes, dimmed labels, the attention and mail lines) inside a macOS-style terminal window with
  Ghostty's default dark palette, in both site themes.

## [1.25.4] — 2026-09-18

### Fixed
- Website: the "The board ↓" and "Shared context ↓" step links no longer wrap their arrow onto its own line.

## [1.25.3] — 2026-09-18

### Changed
- Docs only. Website rewritten for first-time readers: the board and shared-context sections say
  what the tool helps with and how it works in plain words, the page order is now idea → how a run
  works → the board → shared context → choose a strategy → safety → the knobs → cost → start, and
  the nav follows it.

## [1.25.2] — 2026-09-18

### Changed
- Docs only. **Website:** the board and shared context are first-class sections — a faithful
  rendering of the pane (header, attention and mail lines, three-column cards in every lane) and
  mail · learn · memory with the checkpoint digest a worker sees; the two long steps in "How a run
  works" are pointers; nav and meta updated. **Hero video:** two new beats — the board (a question
  answered, a gate closed, a card landing in DONE) and shared context (a learning travelling to a
  peer's inbox with a revised decision, then `board memory` for the next run); 2332 frames, both
  themes and posters re-rendered. README and `docs/usage.md` mirror the structure.

## [1.25.1] — 2026-09-18

### Fixed
- **`board launch --engine codex` refuses an approval extra up front.** Codex 0.154 rejects
  `--approve-for-me` together with the template's `--sandbox workspace-write`, and `--full-auto`
  is not an `exec` flag; the lane used to die with exit 2 after its dispatch was journaled. The
  docs (`strategy-xcli.md`, `engine-codex.md`, `shared-engines.md`) now say a Codex lane runs on
  the sandbox alone.
- **`board memory` no longer counts lanes that never ran as failed attempts.** A
  BLOCKED/NEEDS_CONTEXT/REFUSED stint is an attempt only when it has a usage receipt or any
  observation of its own — controller mistakes at launch are not project knowledge.

### Added
- `board check` and `board launch` print a note when the `board` on PATH differs from the running
  script: engines run commands through a login shell, so a stale installed copy silently wins over
  the wrapper's PATH (observed live) — `install.sh` refreshes it.
- `board check` names a brief or card on disk for a task the plan never queued (it becomes a task
  and blocks finish).
- The checkpoint digest shows the newest 12 learnings and counts the earlier ones (`board learn`
  lists them all); the ack still covers the batch.

## [1.25.0] — 2026-09-18

### Added
- **`board learn` — shared context between open workers.** A worker's one-line discovery (`--kind
  gotcha|failed|invariant|constraint|convention|fact|question`, optional `--path`) is journaled as
  an observation and handed to its team — same dispatcher, its lead, its own workers; the
  controller sees all — at their next board call. Capped (3 per stint, 300 chars), deduped
  run-wide, refused for a returned agent; a read-only lane prints the line to carry in its return.
  `board learn` alone lists the run's learnings; the header counts them; `board task N`, `show
  --json` and `board resume` carry them; `board check` names a stint at the cap.
- **The checkpoint digest.** Every worker-side call now hands over, under one watermark, unread
  mail, learnings since the last check, and the decisions and rails recorded **after** the
  stint's dispatch (`(revised)` when a decision id was re-decided) — a plan change reaches a
  running worker at its next checkpoint, never mid-turn, and the one-snapshot rule stands: the
  worker reconciles or returns NEEDS_CONTEXT. `--peek` acks nothing.
- **`board memory`** — the run as ONE `project-context` record (observation when the final gate
  stands, else a handoff): decisions with their why, attempts from `learn --kind failed` and
  BLOCKED/REFUSED returns, learnings, accepted commits, artifacts by path, checks as
  verification, the frontier as `current_state`. `board init`, `finish` and `resume` print the
  `ctx` command only when the repo keeps `.agent/PROJECT_CONTEXT.jsonl`; the board never runs it.
- `board decide … --why "…"` records the rationale (mirrored to `decisions.md`; re-deciding an id
  supersedes it). Inside a launched lane `BOARD_AGENT` is the default for every worker-side
  `--agent` / `--from`.
- Skill text: the WORKER block gains the learn sentence (≈531 tokens, measured); priming anatomy
  pins a project-memory packet when the repo keeps one; `shared-handoff.md` gains "Across runs";
  parallel, team, hierarchical, sub-orchestrator, monitoring and contracts references say where
  learnings travel. Design record: `docs/designs/v1.25.0-shared-context.md`.

### Fixed
- **A gated lane's wrapper no longer consumes the engine's mail and learnings.** The `--after`
  gate is `board wait … --task N --peek`: it shows and never acks, so the engine launched to
  receive a peer's learning finds it at its first `board inbox` (observed live: the wrapper's
  wait acked the learning seconds before the engine started, and the worker read "no new mail").
  `wait --peek` is available to any caller that waits on behalf of someone else.

## [1.24.0] — 2026-09-17

### Changed
- **Cards are three columns — task · who · signal — signal over noise.** Widths are computed per
  lane so the eye scans columns, not prose. *Who* is the agent responsible right now (newest open
  stint, else the last returned one); its `<role>-<task>` name already says role and place, so
  `by <lead>`, role, model, engine, effort and ownership no longer repeat on the line — they live
  in the header and the expanded view. The one per-card exception is a deviation from the run's
  defaults, shown as a suffix (`impl-3 ·opus`, `spec-2 ·codex`). *Signal* is one thing per state,
  with a glyph only when the controller must act: `~ after N` (a queued lane — now projected into
  TODO, since nothing runs and nothing can be nudged), `> elapsed`, `> 1/2 landed · 6m` (a lead
  counts its subtasks instead of a clock), `! stale`, `? asked you #n`, `! exited rc=0 · report on
  disk`, `x never started · dependency N failed`, `? returned · dispatch the review`, gate marks,
  the commit range on done, `x reason` on blocked. The `↳` marker is gone: a subtask indents under
  its parent when both are in the lane, otherwise the dotted id carries the tree. Done collapses
  whole families and never hides a parent whose subtasks show. Narrow panes stack who and signal
  under the title.

### Fixed
- The pane runs `git` against the workspace's repository, not its own cwd — a pane following
  another run no longer reports "HEAD moved" or "(you: <branch>)" from the wrong repo.

## [1.23.1] — 2026-09-16

### Fixed
- A `title` or `todo` event after `finish` (a retitle via `board init --resume`) no longer marks
  the finish STALE — only work events do.

## [1.23.0] — 2026-09-16

### Added
- **Agent names are `<role>-<task>[-tag]`**, derived and enforced. `board dispatch N --model M`
  (and `board launch`) without `--agent` names the agent from `--role` and the task — `impl-3`,
  `lead-1`, `impl-1.1` under `lead-1`, `spec-3`, `quality-3`, `verify-3`, `integ-1` — with `-rN`
  when the name would repeat (a re-dispatch is attempt N). An explicit `--agent` is refused unless
  it fits; `controller` is reserved; a trailing tag tells twins apart (`spec-3-codex`). Why: a
  small model reading `[peer impl-1.2]` or `[lead lead-1]` knows what the sender is and where it
  sits without being told; the roster and mail thread read as the tree. Older journals are
  untouched (validation is at write time).

## [1.22.1] — 2026-09-16

### Added
- `board wait --task N --or-mail` returns **5** the moment mail for `--agent` arrives, so a lead
  blocked on its workers wakes for their questions (observed need in the live hierarchical run).

### Fixed
- **Cards say who did what for whom**: agent · role (when not a plain implementer) · model ·
  engine · `by <lead>`, on review and done cards too; subtasks carry `↳` under their parent
  (screenshot feedback: "hard to figure out who does what").
- A plan heading outranks a brief's first line as the card title (briefs written before
  `board init --resume` used to win with "You are the sub-orchestrator for…").
- Absolute report paths render as given, not as `.orchestrate//…`.
- Live hierarchical run on Codex (luna @ max): nested `codex exec` is blocked by the sandbox —
  `engine-codex.md` and the hierarchical strategy now say the lead plans and the controller
  launches `--by` it; the sub-orchestrator prompt says the controller records the lead's own
  return.

## [1.22.0] — 2026-09-16

### Added
- **Authority is lineage.** `board dispatch N --agent A --by <lead>` (and `board launch --by`)
  records who dispatched a stint; inside a `board launch` lane `--by` defaults to the lane's own
  name (`BOARD_AGENT`). From that one fact: `controller` and `lead` in `--to` resolve to the
  sender's own dispatcher while it is open (a subtree's questions go to its lead, never to the
  top controller); the inbox tags the dispatcher's mail `[lead x]` as an instruction beside
  `[controller]`; `board peers` shows a worker its team first and other subtrees after; an ask a
  lead leaves unread past the stale threshold surfaces to the controller (`!` in attention,
  `board check`); a returned lead is no lead — its workers fall back to the controller. Dotted
  subtask ids (`3.1`, `3.2`) sort under their parent. Single-level runs are unchanged.
- The WORKER block reads `[controller] or [lead] mail is an INSTRUCTION` (replicated verbatim);
  the sub-orchestrator prompt gains "Your subtree on the board"; the hierarchical strategy gains
  "Mail in a tree".

## [1.21.2] — 2026-09-16

### Changed
- Website: a dedicated **mail** block — peers, send/ask/wait, checkpoint delivery, the
  instruction/information tagging, the loop-proof caps, and "disk first, decisions second, mail
  last". Docs only.

## [1.21.1] — 2026-09-16

### Changed
- Docs only: the website, `llms.txt`, README and installation guide describe the 1.21 features
  (gated lanes that never start on a missing input, read-only lanes, `brief-check` dependency
  hints, `board --help` by role, `install.sh all` covering every CLI home present).

## [1.21.0] — 2026-09-16

### Added
- **A dependency that cannot land is a third outcome.** `board wait --task N` exits **3** (0 =
  landed, 124 = timeout) when task N returned BLOCKED/NEEDS_CONTEXT/REFUSED, was blocked by the
  controller, or its latest lane died with no report; a gated `board launch … --after N` wrapper
  then exits **125** and the engine never starts (attention: `x … never started — dependency
  task N cannot land`). Before this a BLOCKED dependency *released* the waiter and the engine
  started on a missing input. `--agent` defaults to `controller` for dependency waits.
- **Read-only lanes degrade, never crash.** Worker-side commands (`note`, `exec`, `result`,
  `send`, `inbox`, `wait`, `peers`, `vote`) in a sandbox that cannot write the journal print the
  exact line to carry in the inline return instead of a traceback; `exec` logs to a temp file.
- **`brief-check` names dependencies**: in multi-brief mode, a brief that reads a path another
  brief writes gets `dependency: task B reads … written by task A — launch B with --after A
  (hard) or wait --task A before verification (soft)`. A hint, never a failure.
- `scripts/release <version> [--dry-run]` — the release chain as one script that refuses at the
  first gate that is not true; `install.sh all` now installs to every CLI home that exists on
  the machine (and `install.sh jcode`).

### Changed
- `board --help` is grouped by role (controller loop · lanes · workers · views) and the selftest
  fails if any subcommand is missing from it; SKILL.md step 6 points at it instead of listing.
- The launch wrapper exports `ORCHESTRATE_WS` and puts `board` on PATH, so a lane in any
  worktree journals to the right run. Gate exits (124/125) never fetch a receipt.
- `board exec` keeps one log per run (`raw/check-taskN-<name>-<seq>.log`); `wait` re-reads the
  journal only when the workspace changes; a launched Claude lane owes a receipt like any other.
- **Claude lane template live-verified and fixed**: `-p --output-format stream-json` requires
  `--verbose` (exit 1 otherwise), and `--bare` skips the subscription login ("Not logged in" as a
  one-turn `result`) — `board launch` now passes `--verbose` and never `--bare` (CI with an API
  key adds `--extra='--bare'`). Codex and Claude templates are marked **live** in the engine map;
  the other six stay `dry-run` until a lane proves them. Attention names the worktree trap: a
  lane that exits 0 with no report in the workspace wrote a relative report path into its cwd.
- Priming anatomy: hard prohibitions go under **Scope → Must NOT, IN CAPS**; stop conditions say
  when to return. Parallel: **wait late, not early**. Monitoring: the controller's reliable wait
  is a blocking `board wait --task N --timeout 0`, streams are a convenience. Engine map: a
  column saying how far each `board launch` template is verified.

## [1.20.1] — 2026-09-16

### Fixed
- Changelog entry and `plugin.json` version for 1.20.0 (the release chain tagged it before the
  docs patch had landed); `shared-lane-hygiene.md` rule 2 names `--after`.

## [1.20.0] — 2026-09-16

### Added
- **Gated launches: `board launch … --after N[,M]`.** The generated wrapper runs `board wait
  --task N --timeout 0` *before* the engine starts, so a dependent lane sleeps in the shell —
  zero model calls, zero tokens — and its first turn begins with the dependency already on disk.
  The card shows `~ queued after task N` (not stale, not running); the dispatch event records
  `after`. Why: a model "waiting" re-reads its whole context on every ~110 s poll; in the
  responsibilities-only todo run two waiters spent ~1M tokens idling. `board wait --timeout 0`
  now means "no deadline" (for wrappers, which run outside any harness timeout).

## [1.19.2] — 2026-09-16

### Changed
- **A dependency has landed when its work is on disk.** `board wait --task N` and `board peers`
  now treat a lane that has exited with its report written as landed, not only a task the
  controller has returned — observed live: two waiters paid ~10 minutes and ~1M tokens for the
  controller's return latency although the backend's commit, report and contract mail were
  already on disk. The wait prints "lane exited rc=0, report on disk (not yet returned by the
  controller)" so the reader knows which it got.

## [1.19.1] — 2026-09-16

### Fixed
- `strategy-parallel.md` gained the `## Contents` section the lint requires past 100 lines (v1.19.0 shipped with `check-sync` failing on that rule — the release chain now stops on a failing gate).

## [1.19.0] — 2026-09-16

### Added
- **Dependency rendezvous on the journal.** `board wait --agent A --task N [--task M]` blocks until
  those tasks have RETURNED (exit 124 on timeout, like the mail wait) and prints each one's
  status, commits and report path — an integrator waits for its inputs without polling the disk,
  guessing, or asking a peer to describe work that is already on disk. `board peers` now also
  lists returned peers with what they delivered ("their work is on disk — read it, don't ask").
  Rationale (from the team-on-Grok run): zero peer-to-peer mail was the cheapest channel winning
  — disk first, controller decisions second, mail last — and the only real gap was waiting.

## [1.18.1] — 2026-09-16

### Added
- **The pane follows the active run.** Every journal write touches a pointer under
  `~/.orchestrate/runs/` (`ORCHESTRATE_HOME` relocates it); a bare `board` opens the workspace
  with the newest activity on the machine — whichever repo it lives in — and a finished run hands
  the pane to a live one on its own. `n` cycles between known runs (the footer names the live
  one), `board watch --here` pins the pane to its own repo, `board runs` lists everything the
  machine knows. Journal writes still resolve strictly from the cwd — only the pane follows.

### Fixed
- Observed models are keyed by the named role when the models map names it (`integrator=grok-4.6`
  is no longer reported as worker drift).

## [1.18.0] — 2026-09-16

### Added
- **`board launch` — the lane as one command.** An executable per-engine table (`ENGINES`: argv
  lists, prompt mode, session source, receipt method) renders the wrapper under `raw/`, pins the
  session id where the engine allows (Grok `-s`, Claude `--session-id`) or captures it from the
  log after exit (Codex `thread.started`), journals the dispatch (session · log · wrapper · pid ·
  owns), starts the lane detached, and when it ends journals two observations: `exit` (rc — a
  lane that exited with no return is `!`/`x` in attention) and `receipt` (tokens · calls · cost:
  `grok usage`, Codex `turn.completed.usage`, Claude's `result` event, Hermes `--usage-file`).
  Approval/sandbox flags are never in the template — `--extra='--always-approve'` says you chose
  them. `--dry-run` prints the wrapper; `--fg` blocks. `board receipt N --agent A` fetches or
  states a receipt by hand; `run.tokens` is now the sum over stints, so receipts may land before
  or after the return.
- **Piggyback mail delivery.** Every worker-side board command (`note`, `exec`, `result`, `send`,
  `peers`, `vote`) hands the caller its unread mail and acks it — delivery rides on calls the
  worker makes anyway. The WORKER block's checkpoints shrink to two (start, before report).
- **`board follow [--for controller] [--kinds] [--since] [--timeout]`** — a filtered,
  line-buffered journal tail; the controller's own watch (mail for you, returns, lane exits,
  failed checks, votes, blocks) and a stable feed for hooks; ends on `finish`.
- **Derived rails.** `isolation=off` with a multi-writer strategy prints "shared tree: commit by
  path — `git add <your files>`, never -A" in the flight plan and the header without anyone
  journaling it (observed live: one lane scooped the other's untracked file).
- **Report ↔ return.** `board return --report` reads the report's own `Status:` line; a
  disagreement is printed and journaled as `reported=…` (the controller's status is judgment,
  never refused); `board postmortem` lists `report ≠ return`.
- **Richer receipts.** Stints carry `calls` and `cost`; the expanded card shows `19 calls · $0.12 ·
  exit 0`; the postmortem table gains `calls` and `cost` columns.

### Changed
- Honest numbers re-measured: WORKER block ≈ 475 tokens per dispatch (was 463); REVIEWER unchanged at 221.
- `scripts/check-sync` registry gains `board launch`.

## [1.17.1] — 2026-09-16

### Fixed (from the first live two-Grok mail run)
- **Run-level checks.** `board exec run --name integration -- …` (or a task id nobody planned)
  attaches to the run — shown as `run: integration ok` on the header's `checks` line — instead
  of creating a phantom card that then blocks `finish`.
- **Receipt amendment.** A second `board return` for an already-returned stint with the same
  status attaches what the first lacked (`--tokens`, `--observed-model`, `--session`) and is
  never a second transition — the "no usage receipt" finding can be cleared without editing.
- Header names the viewer's branch when it differs from the run's (`@ feat/x (you: main)`);
  the parallel flight-plan tree honours `isolation=off` (`shared tree` instead of `wt-N`).

## [1.17.0] — 2026-09-16

### Added
- **Mail — a channel between agents with no server.** `board send "…" --from A --to
  <agent|controller|all> [--ask] [--re SEQ]` journals a `mail` event; `board inbox --agent A`
  prints the unread, tagged `[controller]` (an INSTRUCTION) or `[peer x]` (INFORMATION), and
  journals an `ack` — delivery is a receipt on the chain. `board wait --agent A` is the
  rendezvous: a worker that asked parks until the answer lands (≤ 110 s slices, exit 124 on
  timeout). `board mail` shows the thread; `board peers --agent A` lists the other open agents and
  what they own (`board dispatch --owns "src/api/**"`). Delivery is at the recipient's next
  checkpoint on every host — the research found no CLI-agnostic mid-turn interrupt (only Pi's RPC
  `steer` and Codex's app-server); `--push` prints the native binding and never runs it.
- **Loop-proof by construction.** Eight sends per stint, threads three replies deep, no duplicate
  mail, no mail to a returned agent — each refused at `board send` with the reason ("this is a
  meeting, not a message"). The WORKER block gains the rule (checkpoint reads; reply ONLY to an
  ask; NEVER mail to acknowledge or report progress); `board check` flags chatter, unread past the
  stale threshold, unanswered asks and undeliverable mail. Board: `mail` header line, `m2` card
  badge, `?` in attention with the reply command ready; `board resume` lists mail for the
  controller; the flight plan states `mail: checkpoint delivery` on multi-writer strategies.
- **Votes — majority and any-deny gates.** `board vote N --kind K --agent A --verdict ok|fail|warn
  --why` (REVIEWER block +1 line); the gate is derived — `panel:N` majority, `consensus:N`
  any-deny — under the rules in force when the vote was cast, shows as the card's gate text
  (`approve 2/3 ok`), refuses `board done` on a deny, and an explicit `board gate` outranks.
  `kind=plan` makes the plan-veto multi-approver.
- **`team` on every host.** Where native messaging is missing the strategy becomes the file-mail
  team (parallel workers + mail at integration points) instead of degrading to `hierarchical`;
  the hosts matrix MESSAGE row reads `⚠️ board send (checkpoint)`.

### Changed
- Honest numbers re-measured: WORKER block ≈ 334 → 463 tokens per dispatch (the mail rule),
  REVIEWER ≈ 176 → 221 (the vote line); MINIMAL unchanged at 19. `scripts/check-sync` registry gains `board inbox`, `board vote`, `board peers`.

## [1.16.0] — 2026-09-16

### Added
- **Checks on the board.** `board exec N --name tests -- <cmd>` runs a machine check THROUGH the
  journal: the log lands under `raw/check-taskN-<name>.log`, start and finish are `check` events
  with exit code and duration, the card shows `tests ok 12s` / `lint fail`, the header counts
  `checks 3/4 ok`, a failed check is an `x` in attention and refuses `board done` exactly like a
  failed gate; `board result N --name --exit` journals a check that ran elsewhere.
- **Lanes as a projection.** `board init --lanes todo,implement,verify,review,integrate,done,blocked`
  (or `board set lanes=…`, a run dim) projects each card onto declared lanes by canonical state ×
  the open stint's role (verifier → VERIFY, integrator → INTEGRATE, reviewers → REVIEW); omitted →
  the five defaults; the state model underneath never changes; `run.md` records the lanes.
- **Sessions travel with the stint.** `board dispatch --session <id> --log raw/lane-N.jsonl
  --cmd-file` (or `board return --session`); the roster gains a `session` column, the expanded card
  a `lane` row, and `board resume` prints the engine's resume-by-id line for every open lane
  (Codex `exec resume`, Grok `-r`, Claude `--resume`, opencode `-s`, Hermes `--resume`, Kimi `-S`,
  Pi `--session`, Cursor, Antigravity) — `NOT_PROVEN` when no id was journaled.
- **Pre-flight cost band.** `board plan` prices the topology tree from the receipts of archived
  runs (per-tier p50–p90 of every `--tokens` return): `tokens est 180k–420k (p50–p90 of 12
  receipts, 3 past runs)`; a `lane` line shows the subprocess engine's launch pre-configured from
  the record; `[8] lanes` joins the tweak keys.
- **Governance floor and receipts in `board check`.** New rules: done over a failed check, done
  with no review gate ever opened (review on), quality gate opened while spec is not ok, xcli
  DONE without a usage receipt, a third implementer attempt with no `escalate` event (also `!` in
  attention). `board check --replay` re-derives every card from the journal ALONE and diffs it
  against the disk view — a fact that reached the disk without its journal line is a finding,
  `inconclusive` where the pointers are gone.
- **`board postmortem`** — per-tier dispatches, tasks, models, drift, nudges, escalations, tokens
  and tokens per dispatch, first-attempt-clean rate, check pass rate, cost per accepted task, and a
  routing suggestion that is recommended, never applied (one change, repeated evidence only);
  the loop evolve pass takes it as input. `RUN COMPLETE` and the resume receipt carry tokens per
  accepted task.
- **Workers' own test runs are visible.** `board exec … --agent <worker>` (and `board result
  --agent`) journal a check as the worker's observation — an exit code is not a transition, so the
  report contract now offers two observation lines (note, exec). A journal lock (`.journal.lock`,
  flock) serializes parallel writers; the selftest fires 12 concurrent notes and asserts an
  unbroken chain.
- **Adoption route for older workspaces.** `board init` detects the workspace shape (empty ·
  pre-journal · open · finished): over unfinished work a bare `init` is refused with the two
  routes printed — `--resume` adopts (journal started or continued, ledger/reports kept, an
  `adopt` line journaled, Resolved block inserted above `run.md`'s prose) and `--fresh` archives on
  purpose. `board check` names a pre-journal workspace and a stale `.orchestrate/board` copy;
  `--replay` reports pre-adoption history as `inconclusive`. SKILL.md step 3, the staged setup
  and the handoff reference carry the note.
- **One reference file per engine** — `engine-codex.md`, `engine-grok.md`, `engine-claude.md`,
  `engine-cursor.md`, `engine-agy.md`, `engine-opencode.md`, `engine-hermes.md`, `engine-kimi.md`,
  `engine-pi.md` (~400 tokens each); `shared-engines.md` becomes the index with the cross-engine
  session / resume / receipt / lane-cap / hermetic-flag map. A one-engine run loads one block
  instead of the 2.9k-token catalog.

### Changed
- **Engine catalog re-verified live (2026-09-16).** Claude: `-p` has no `--max-turns` — the cap
  is `--max-budget-usd`; `--restricted`, `--session-id`, `--forward-subagent-text`, fleet
  `stop/rm/respawn` added. Codex: no `codex mcp-server` (removed), no `web_search` config key
  (removed; `--search` is top-level only), `danger-full-access` sandbox, `--approve-for-me`,
  `codex queue --thread` (native nudge), `codex agents`, `codex review`, `codex features list`,
  Guardian, nested-token rollup (journal the root turn only). Grok: `grok-4.5` also listed, `-p`
  is an alias of `--single` (never renamed), `-s <uuid>` pre-pins the session id, `grok usage`
  receipts, `streaming-messages-json`, `dashboard/trace/export`. opencode: `stats`, `export
  --sanitize`, `acp`, `pr`. Hermes: the "OpenAI-compatible server + batch runner" claim dropped
  (`serve` is a JSON-RPC gateway); `--ignore-rules`/`--safe-mode`, `insights`, `chat --max-turns`,
  `--yolo` (never), native `hermes kanban` noted as a peer design. Antigravity: headless surface
  now documented (`--output-format`, `--effort`, `--json-schema`, `--conversation`,
  `--print-timeout`, `GEMINI_API_KEY` CI auth). Kimi: agent-core-v2 default, subagent pool on by
  default, fail-fast quota. Cursor: `--mode plan|ask` may supersede the ask-user auto-skip —
  marked re-verify. Pi: unchanged; reaches `gpt-6-astra`.
- **Lane hygiene** grows to ten rules: pre-pin or capture the session id and journal it; capture
  the receipt (root turn only for Codex); cap the lane at the engine; hermetic lane flags per
  engine; the nudge binding per engine.
- **Review gates** name machine checks as the cheapest gate and the record itself as an
  output-blind governance floor; vendor-native review layers (Codex Guardian, Claude auto-mode
  classifier) are extra signals, never substitutes. Model-routing rule 4 cites `board attention`
  / `board postmortem` as the escalation evidence; the implementer template asks for a shell, not
  a typed-tool catalog (TheAgentCompany: bash-only +21–24 points, 19–72% fewer tokens).
- `SKILL.md` workflow steps 3, 6 and 8 wire `--lanes`, `board exec`, `--session/--tokens` and
  `board postmortem`; `scripts/check-sync` registry gains `board exec`, `--lanes`, `resume by id`.

### Research
- `docs/research/2026-09-review-sweep.md` — the review that fed this release: live probes of nine
  CLIs, an X sweep and a web sweep on agent factories / harness engineering, and a survey of how
  pipeline dashboards model stages and checks.

## [1.15.0] — 2026-09-16

### Added
- **Journal v2 — hash-chained, run-scoped, self-checking.** Every line is an envelope (`schema`,
  `run`, monotonic `seq`, `ts`/`ts_utc`, `actor`, `prev`/`hash` sha256 chain); `board check`
  reports an edited, inserted, removed or reordered line; the board header shows integrity
  problems; `board init` archives the previous run's whole workspace to `archive/<run-id>/` so one
  workspace holds one run (`--resume` adds tasks instead); v1 journals and the pre-release
  `board.jsonl` migrate atomically on first read with `.bak` copies; the `run` record carries
  branch + base sha (the header shows the run's branch, not the viewer's worktree).
- **New events and guards.** `board set key=value` re-resolves a dimension (plan back to pending,
  trail kept in `run.md`); `board gate N --kind --verdict` closes a gate explicitly and outranks the
  findings-file parse — which now takes the FIRST verdict mark in text order; every implementer
  dispatch is a new *attempt* that resets the review cycle; `board done` writes the ledger line and
  is refused over a failed gate; `board finish --gate pass` needs `--evidence`, is refused while
  `check --finish` is dirty (unless `--force --reason`), binds HEAD + goal hash + journal cursor and
  is rendered STALE when later work, a moved HEAD or a changed goal invalidates it; `REFUSED`
  joins the status enum for xcli empty-diff declines; `--model` is required on every dispatch.
- **Typed liveness.** Artifact time (deliverable mtimes) is the only liveness clock; notes are
  heartbeats. Stale checks cover every open stint, reviewers included ("reviewer silence").
- **Views.** `board attention` (what to act on, most urgent first, with the next action), `board
  task N`, `--json` on show/agents/check/log, `board resume` with open-stint locators, probed
  pointers, `NOT_PROVEN` marks, cleanup list and a receipt (HEAD · journal cursor · receipt hash).
- **Renderer.** Attention strip in the header; empty columns collapse to one line and done to the
  newest three; `j/k` focus + `enter` opens one card's lineage, `e` expands all, `a` attention-only;
  narrow panes drop model/engine from card meta; red reserved for failures (todo is neutral);
  truecolor / 256 / 16-colour profiles by capability, `NO_COLOR`, `BOARD_ASCII=1`; titles, notes
  and decisions sanitised (C0/C1/ESC/bidi) before they reach the terminal; watch polls top-level
  files only, never the archive. `r` is a real reload (re-exec from disk, view state carried);
  a reinstalled script reloads itself; the footer shows a braille-dots spinner (`|/-\\` in ASCII
  mode) while reloading and beside the `updated` stamp, then a `reloaded HH:MM:SS` stamp.
- **Engine catalog corrected from live probes (2026-09-16).** Codex 0.154: `gpt-6-astra` (client
  ≥0.153), `ultra` effort ("automatic task delegation"), `exec` drops `-a` and gains `--worktree`,
  `resume` takes `-c sandbox_mode` not `--sandbox` and ignores a positional prompt with redirected
  stdin, `--last` is cwd-hijackable — resume by id; agents TOML fields; `web_search=live`. Grok
  1.0.25: `grok-4.6`, `--reasoning-effort`, `--prompt-file`, `-w/--worktree`, `--sandbox`. opencode
  1.18: `--format json`, `--variant`. Hermes 0.18: `--usage-file`, `--worktree`. Claude: `--effort`.
  Hosts matrix: Codex WORKTREE ✅, DISPATCH row names the TOML fields.
- **New reference `shared-lane-hygiene.md`** (directly routed): probe flags per session, wrapper
  launches with explicit redirects, prompts from files, resume by explicit id, quota stall =
  BLOCKED + resume the same session (97% cache hits observed), journal every failed launch,
  capture usage receipts. `strategy-xcli.md` journals `REFUSED`; `shared-contracts.md`,
  `shared-monitoring.md`, `shared-handoff.md`, `shared-review-gates.md`, SKILL.md steps 3/6/8 wired;
  three new replicated-invariant lines; traversal eval `xcli-resume-after-quota`.

### Source
- An independent cross-lineage review by Codex `gpt-5.6-sol @ ultra` with five `gpt-5.6-luna`
  research subagents (web + X), run through this very skill on 2026-09-15/16 — its report and
  digests drove this release; the run's own stalls (quota, three flag mismatches) drove the lane
  hygiene reference.

## [1.14.0] — 2026-09-15

### Added
- **The journal — `.orchestrate/journal.jsonl`, the run's spine.** One append-only line per fact
  the disk cannot show, written by the CONTROLLER at steps it already performs: `board init PLAN
  --strategy … --goal` (the `run` record + every task queued), `board plan approved|changed|
  skipped`, `board dispatch N --agent --model [--role --engine --worktree]`, `board return N
  --agent --status … [--commits --report --observed-model --tokens]`, `board review N --kind
  --round`, `board nudge` / `board escalate --to --why`, `board decide ID "…"` (also appends
  `decisions.md`), `board rail "…"`, `board finish --gate pass|fail`. Workers get one optional
  heartbeat, `board note`. Per the invariants (observation ≠ transition) only the controller
  records transitions; the ledger stays final.
- **`run.md` gains a generated `## Resolved` block** (`<!-- board:resolved -->` markers) —
  goal, dimensions, models with requested→observed drift, budget, plan outcome, rails, kickoff —
  written by `board init` and kept current by `plan`/`return`/`rail`; controller prose below it.
  The flight-plan rule "run.md rendered, never a second source" is now literally true.
- **`scripts/board` — every view is derived from the journal + disk, CLI-agnostic, stdlib-only
  python3 (raw-ANSI truecolor painter, no curses):** `board` live kanban in a pane the USER opens
  (zero-install copy at `.orchestrate/board`, `install.sh` also puts `board` on `~/.local/bin`) —
  header with goal · run · models (drift flagged `!`) · budget used/cap (agents from dispatches,
  cycles from the ledger, tokens from returns) · plan · rails · decisions, then todo / in progress
  (`> agent · model · elapsed`, `! stale` after 10 min without an artifact delta) / review (`spec
  ok r1 · quality fail r1`) / done / blocked, `e` toggles an expanded view with each card's
  lineage (agents · model · window · status · tokens, gates, files, decisions, last note);
  `board plan` renders the flight plan in the format
  contract, deterministic per strategy; `board agents` roster; `board log` timeline; `board
  check` reconciliation (dispatched-never-returned, stale, report-without-review, ledger lines
  naming missing commits/artifacts, skipped tasks, model drift, budget overrun; exit 1); `board
  resume` generates the handoff's state layer in `shared-handoff.md` order.
- `board --selftest` replays a staged run in a temp repo and asserts every derivation; wired into
  `scripts/check-sync` together with two new replicated-invariant lines (`board init`, `board
  return`). Core workflow steps 3/5/6/8, `shared-contracts.md` ("The journal"), `shared-flight-
  plan.md`, `shared-monitoring.md`, `shared-handoff.md`, `shared-model-routing.md` rule 13 and
  `strategy-staged.md` wired; traversal eval `board-watch`; `docs/usage.md` "The journal".

### Deliberately not done
- No `board open`: Ghostty on macOS exposes no split IPC (`+new-window` is Linux/D-Bus only;
  community tools fake keystrokes via Accessibility). The user owns the pane; the skill owns the
  record. A new split inherits the cwd everywhere that matters, and the script resolves the
  workspace through the main worktree.
- No hooks, daemon or TUI framework — the journal is written with bash by the controller, so
  Codex, Grok, opencode and Pi get exactly the same trace.

## [1.13.1] — 2026-09-10

### Site & visual guide
- Start-here install block now shows both install paths — `npx skills add` and the
  clone + `./install.sh <target>` route — matching `README.md` and `docs/installation.md`.
  Target list carries all eleven installer arguments, including `kimi` and `pi`.

## [1.13.0] — 2026-08-13

### Added
- **Pi as a supported host** (`./install.sh pi`, new column + rows across `shared-hosts.md`). Pi
  implements the Agent Skills standard — auto-discovery from `~/.pi/agent/skills/` and
  `~/.agents/skills/` (global) plus `.pi/skills/`/`.agents/skills/` (project, trust-gated),
  `/skill:orchestrate` explicit form, description auto-trigger with progressive disclosure. As a
  controller it is the **thinnest host**: no subagents, no structured ask-user, no background
  shell, no native loop — every multi-agent primitive lands on degradation-ladder step 2 (xcli
  processes in worktrees), which also makes every model pin explicit by construction (noted in
  routing rule 12). Detection row (bare `read`/`bash`/`edit`/`write`/`grep`/`find`/`ls` toolset +
  `/skill:` commands), capability-matrix column, ASK_USER binding (free-form interactive only —
  headless cannot ask), state paths (`~/.pi/agent/sessions/`, `/export`), and a quirks entry (no
  sandbox/approvals, AGENTS.md/CLAUDE.md loaded by default, `defaultProjectTrust`) added.
  Installer target `pi` ships to both discovery paths; README/installation/site host tables and
  `llms.txt` updated. Docs-verified 2026-08-13 (pi.dev/docs/latest), no live probe yet.
- README's xcli strategy row now names the engine list (Codex, Grok, Cursor, agy, opencode,
  Hermes, Kimi, Pi).

## [1.12.0] — 2026-08-13

### Added
- **Pi as a ninth external engine** (`engine=pi`, new Pi block in `shared-engines.md`). Earendil's
  minimal, provider-agnostic coding agent (npm `@earendil-works/pi-coding-agent`) joins the
  catalog: `pi -p` one-shots with `@file` brief attachment, `--mode json` JSONL events (final
  message in `message_end`) and a `--mode rpc` surface, sessions under `~/.pi/agent/sessions/`
  with `--no-session` for ephemeral fleet lanes. Model AND effort pin on one command line
  (`--model <provider/id>`, `--thinking off|minimal|low|medium|high|xhigh|max`) — routing rule 1
  satisfied natively; the effort enum joins rule 8's flag list and rule 9 records Pi as a
  **carrier with no model list of its own** (tier = the pinned provider's model, no extra vote in
  a cross-lineage panel; its value is reaching a model or subscription quota — Claude Pro/Max,
  ChatGPT Plus/Pro, Copilot OAuth — no other lane offers). Containment posture recorded honestly:
  **no sandbox, no approval prompts at all**, headless bypasses even the project-trust gate —
  worktree + diff review is the minimum, a container for untrusted work (the vendor's own
  guidance); loads `AGENTS.md`/`CLAUDE.md` by default, so the codex AGENTS.md-refusal gotcha
  applies (`-nc` + `--no-extensions` for hermetic lanes). No built-in MCP/subagents/background
  bash — a true leaf worker that won't swarm. Docs-verified against pi.dev/docs/latest
  (2026-08-13, no local install); `pi --help` before scripting, per the standing catalog rule.
- `engine=pi` wired through every enumeration surface: SKILL.md grammar + dimensions table,
  `strategy-xcli.md` preset + division-of-labor, `docs/usage.md` (grammar, argument table,
  dimensions table, `### engine` prose), `docs/strategies.md` (xcli enum, per-engine bullet,
  composition overrides), `docs/installation.md`, site dimensions table + grammar + `llms.txt`.

## [1.11.0] — 2026-08-07

### Added
- **The flight plan — no silent launch** (new `shared-flight-plan.md`, universal rule 9, core
  workflow step 5, `confirm=on|off` dimension). Before the first multi-agent dispatch, the
  controller prints the resolved design — a topology tree (one node per agent that will exist,
  `model @ effort` and isolation on every line, review gates as children, the final-deliverable
  gate last), plus `gates` / `rails` / `budget` footer strips and numbered tweak keys — then
  gates on the user's approval via the host's ASK_USER binding. "change 3 to max" re-resolves
  that dimension, reprints only the changed lines, and re-asks. The plan is `run.md` rendered,
  never a second source; the outcome (approved / changed / skipped and why) is appended to
  `run.md`. `confirm=off` skips the gate, never the print; headless runs print and proceed (a
  gate that cannot render must not hang the run); solo/single-reviewer runs are exempt. The
  budget line is a range from the pack's own multipliers and must name any cap it crosses — the
  flight plan is where cost surprises are supposed to die.

## [1.10.0] — 2026-08-07

Wiring release from a full-pack audit (every runtime file read end-to-end against the v1.9.0
research records and design): v1.9.0 shipped several rules whose applying surfaces never received
them, four research items had fallen through neither adopted nor rejected, and the engine catalog
had outgrown its strategy file. Nothing here adds new doctrine; it makes the existing doctrine
reachable from the places that execute it.

### Added
- **`effort` is now a first-class dimension** (SKILL.md grammar + dimensions table): every prompt
  template header carries an `effort:` field beside `model:`, honestly scoped — where the dispatch
  surface has no per-dispatch effort parameter (the reference host's Agent tool; only workflow
  `agent()` and xcli flags pin per call), the session effort governs and is recorded in `run.md`.
  Routing rule 1 rewritten to say exactly that instead of promising template fields that did not
  exist.
- **`shared-engines.md`** — the per-CLI catalog (codex/grok/claude/cursor/agy/opencode/hermes/
  kimi invocation blocks with verified dates) split out of `strategy-xcli.md`, which keeps the
  rules, lane hardening, staged-codex recipe, and division-of-labor and now sits back under the
  size ceiling. Linked from SKILL.md's shared route; catalog-meaning cross-references re-pointed.
- **Delivery-is-completion for reviewers**: the REVIEWER block (all three byte-identical copies)
  now ends with the delivery clause — the finished-but-silent-reviewer pattern recurred three more
  times in one session, always in roles the clause did not yet cover. Stated block cost updated
  140 → 176 (measured).
- **A verdict binds the brief it judged**: reviewer findings files record the brief's content hash
  (`git hash-object`) beside the judge line; a brief edited after review re-opens the gate
  (`shared-review-gates.md` + both reviewer templates).
- **Spec-as-code**: the priming anatomy names test suites, reference implementations, and rubric
  files as valid spec forms; `prompt-verifier.md` reads a provided rubric file as the criteria
  (vendor guidance item that had fallen through v1.9.0 unrecorded).
- **PR grant beside the PR cap** (`shared-safety-rails.md`): the cap bounds volume; authority is a
  per-child grant issued only after the controller reviewed the actual diff and checks.
- **`run.md` contents enumerated** (`shared-contracts.md`): goal verbatim, dimensions + budget,
  host bindings/degradations, requested AND observed model/effort, single-flight owners, named
  cost postures — the six record obligations v1.9.0 scattered across five files, now listed where
  the file is defined.
- **brief-check mixed-snapshot warning**: multi-brief mode warns when a batch pins more than one
  distinct `@ <sha>` (one-snapshot-per-batch, previously prose-only). Tested: mixed warns, uniform
  is silent, collision detection unchanged.
- **Workflow budget API named** (`strategy-workflow.md`): `budget.total`/`spent()`/`remaining()`
  and the "+500k" directive, with the guard that an unset target makes `remaining()` infinite.
- The "examples constrain" ruling recorded in the priming-anatomy anti-patterns: behavioral
  examples go; parsed output contracts stay.

### Fixed (wiring — rules that had no carrier)
- **Cross-family judge** now reaches its surfaces: staged step 5 and both reviewer template
  headers say it, not only the judge-hygiene section.
- **Failed-rounds tier escalation** wired into the loops that count rounds: staged fix waves cap
  at 2–3 rounds per gate, the review-gates findings loop and the /verify split escalate the tier
  (routing rule 4) before the human — replacing the pre-v1.9 human-only ladder text.
- **The final-deliverable gate is owed explicitly** by every strategy that accumulates changes:
  one-line pointers added to parallel (after integration), hierarchical (after aggregation), team
  (before disband), loop (at goal-met), and workflow (rule 9) — previously only `staged` carried
  it despite the gates file claiming universality.
- **Trajectory-detector cadence stated** (`shared-monitoring.md`): the scan runs at every liveness
  check and before any recovery action — a detector with no cadence never fires.
- Routing rules gain the stable-citation convention (append, never renumber — cited by number from
  five files).
- `config.yaml`: `codex-grind` pins `effort: high` and points at the staged-codex recipe;
  `architect` names Variant C.

### Deliberately not done (recorded)
- No split of `shared-token-economy.md` (2,867 tok, over ceiling): its remaining mass is mandated
  content; a blocks-vs-priming split touches check-sync's block tracking and waits until the file
  grows again. The still-open v1.9.0 watchlist (positive-form block rewrite, computed autonomy +
  shadow mode, provider failover, the full cross-file conflicting-instructions audit) stands.

## [1.9.0] — 2026-08-07

Frontier-hardening release, drawn from a two-part August 2026 sweep: fifteen practitioner sources
read in full, four orchestration repos read from source, and the vendor Opus-5 prompting guide.
Three through-lines — routing decisions are re-decided on observed evidence rather than made once
from the prompt, gates need at least one fact no agent produced, and this pack's own scaffolding is
a cost it has to justify per run. Adopted items carry vendor-authoritative backing, a third-party
measurement, working-code verification, or ≥2 independent practitioner sources; single-source
opinions land as recorded rulings, not rules. Deliberately unchanged: independent spec/quality
review, isolation, honest degradation, the communication blocks' negative-form text, and the
nine-strategy router.

### Added
- **Anchors, judge hygiene, and a final-deliverable gate** (`shared-review-gates.md`; the gate is
  wired into `strategy-staged.md`'s Finish, and the judge pin is carried by
  `prompt-spec-reviewer.md` + `prompt-quality-reviewer.md`, whose findings files now open with the
  reviewing model and round): a gate
  topology made only of agents reading each other's reports can be fully consistent and entirely
  unverified, so every gate names a fact no agent produced (a command that ran, a file on disk at
  a sha, an external readback) and the constraints an optimizer would bend are frozen. Judges are
  cross-family by default, pinned and logged per round, forbidden to score answer shape (length,
  keywords, citation count, phrasing, tool-call count, similarity to a reference), and given
  one-line `Pass iff [independently observable outcome]` rubrics. Before a run reports done, one
  fresh-context review of the accumulated change set against the originally stated goal returns
  ship / fix-first / rethink — with the source's own caveats that same-model review is a
  fresh-eyes check rather than an independent-model one, and that any post-review fix discards
  the verdict.
- **The four invariants** (`shared-contracts.md`): `observation ≠ transition` · `proposal ≠
  authority` · `tool success ≠ accepted progress` · `accepted progress = validation + durable
  writeback + committed readback`. The third closes a real hole — an exit code of 0 only proves
  the process exited.
- **Trajectory-stall detection** (`shared-monitoring.md`): five countable controller-side signals
  (repeated action→observation, repeated error class, ping-pong, rewrite→retest→fail cycles, no
  successful execution for N steps) with progress defined as a successful execution rather than a
  file rewrite; what escalates is counts, classes, digests and evidence paths, never a transcript.
  Thresholds are illustrative defaults from one working-code source, tuned per run.
- **`restart_clean` as a recovery rung** between nudge and respawn (`shared-monitoring.md` rule
  2b), plus **stateful backoff** for external waits (identity, due time, result fingerprint,
  no-change counter, escalating interval; three poll outcomes; an undue monitor never wakes a
  strong model) and a **provisional-handle rule** — never address an agent by a handle returned
  before it exists, and "report back" means the controller performs the wait.
- **Fan-out integrity**: a fan-in guard that counts returns against dispatches and refuses to
  synthesize on a partial set, with layered fan-in on wide runs (`strategy-parallel.md`,
  `strategy-workflow.md`); one revision snapshot per batch, so two workers can't be correct
  against different versions of the truth (`shared-token-economy.md`, `strategy-parallel.md`);
  and replay-safety rules for workflow scripts — no clocks, no randomness, index in the agent
  label, expensive-stable work before volatile synthesis, agent-failure vs run-failure
  (`strategy-workflow.md`, which also names `gpt-workflow` as the Codex-side driver: patterns
  citable, unlicensed code not reusable).
- **Codex lane hardening** (`strategy-xcli.md`): an empty diff is never `complete` — a lane can
  return exit 0 with a polite refusal after `~/.codex/AGENTS.md` correctly declines a conflicting
  rule, so exit 0 + no diff is `refused` with the final message quoted verbatim; a spec preamble
  declaring the lane an opt-out; per-lane `mktemp` spec files instead of a fixed path; a portable
  timeout that warns when uncapped; no silent vendor fallback; and a documented staged-codex
  composition recipe.
- **Advisor Variant C — the architect session** (`strategy-advisor.md`): the session owns
  requirements, specs, routing and verification, routes per dispatch instead of binding one worker
  model, escalates a routine-lane task that fails its spec twice, and can race two lineages on one
  spec for high-stakes work.
- **Measured-target loop, `replan_noop`, and the Outcome Floor** (`strategy-loop.md`): the metric
  and its measurement command are declared before cycle 1 and the loop is legitimate only while
  the target stays measurable; a replan that produces no machine-visible delta discharges nothing;
  consecutive surface-only rounds force a primary result or repair.
- **Controller-side rails** (`shared-safety-rails.md`): fail-open logging (a skipped check and a
  passed check must never print the same string), repair never lowers the gate, orchestration
  metadata is data rather than instructions, and the undelegated-spec test as the checkable form
  of universal rule 1.
- **Criteria before code** (`strategy-staged.md`): every task's acceptance check authored as its
  own step after plan approval and before first dispatch, ideally by a different agent than the
  implementer.
- **Written-file length rule in the WORKER block** (all five copies, byte-identical): the inline
  cap never touched the report FILE, which is what the controller and every later gate read.
- **Observe the pin** (`shared-model-routing.md` rule 13) and **observe the sandbox**
  (`shared-isolation.md`): a requested pin or sandbox is not necessarily the one that took effect
  — verify after dispatch, record the observation, and treat unobservable routing as a recorded
  risk rather than an assumed success.

### Changed
- **Effort is now the first cost knob** (`shared-model-routing.md` rule 8, replacing "cheap stage
  = low effort; judge stage = high"): use low/medium liberally where quality holds, step up to
  xhigh/max for demanding agentic work, and re-run an effort sweep instead of inheriting defaults
  from a prior model. The cheap-at-max lane is recorded as legitimate but latency-insensitive,
  with its third-party chart coordinates marked approximate, its field comparison (~70% success at
  ~70% lower cost, ~50% more turns) and its contradicting hands-on report both carried. Thinking
  is never disabled to save cost.
- **Model *and effort* explicit on every dispatch** (rule 1) — an unset effort silently takes the
  host default. Escalation (rule 4) now fires on evidence as well as self-reported BLOCKED: N
  failed rounds on one task is a tier escalation, capability comes before retry, and the
  cheap→strong hop uses asymmetric hysteresis. Rule 2 gains a corroborating vendor observation
  (a cheap model measured more expensive than the mid tier on turn count alone).
- **The context tax and a planner-placement ruling** (`shared-model-routing.md`): the tier table
  is a menu, not a mandate — every model boundary costs a re-explanation, so fewer boundaries is
  the default posture; and the mid-tier-planner + strong-reviewer configuration is recorded as a
  legitimate cost posture while the strong-reasoner planner stays the default.
- **The verifier returns four states** — `pass | fail | blocked | needs-human-judgment` — and
  separates tool failure from task failure ("the test failed" vs "the test failed to run"), with
  a test-the-test step before a new rubric gates real work (`prompt-verifier.md`,
  `shared-contracts.md`, `shared-review-gates.md`).
- **The implementer no longer re-checks its own work** (`prompt-implementer.md`): the dedicated
  block and job step are replaced by running the brief's verification command and reporting its
  actual output, per vendor guidance that current models verify unprompted and explicit re-check
  instructions add cost without quality. The extrapolation boundary is recorded, and independent
  maker/checker review is untouched. The template also gains the cheaper non-blocking scope move —
  say so in a sentence and continue as asked rather than quietly narrowing or widening the task.
- **Sub-orchestrators justify their spawn count** (`prompt-sub-orchestrator.md`): work finishable
  in a handful of tool calls is not delegated, and one sufficient worker means one worker.
- **The long-context trigger moved** (`triage.md`, `strategy-hierarchical.md`): capacity alone no
  longer routes to `hierarchical`; "graph" is recorded as a routing synonym for parallel/workflow
  and the fake-edge test as the cheap half of partitioning (`triage.md`,
  `strategy-parallel.md`).
- **Honest numbers** (`shared-token-economy.md`): the WORKER block's measured cost restates at
  ≈334 tokens/dispatch after its added sentence, and a >2× harness cost-at-equal-quality finding
  is recorded as an open challenge to this pack's own overhead, not as supporting evidence.
- Public docs synced to the runtime (`docs/strategies.md`, `docs/usage.md`).
- Reference-pack size on disk +5,999 tokens (~21%, `scripts/count-skill-tokens`: 28,163 →
  34,162) — the largest single-release growth so far, and by this release's own G5 rule a cost
  that has to earn its keep. It is a one-time authoring cost, not per-run spend: progressive
  disclosure means a run pays only for the references it opens, and two files
  (`shared-token-economy.md`, `strategy-xcli.md`) now exceed the 2,500-token per-reference review
  threshold as lint warnings.

### Fixed
- **The codex reasoning-effort enum was stale.** It is
  `none|minimal|low|medium|high|xhigh|max` — live-verified against codex 0.144.3 on 2026-08-07 —
  and the previous documentation's extra tier, along with the fan-out behavior attributed to it,
  did not exist (`shared-model-routing.md`, `strategy-xcli.md`, `docs/strategies.md`).
- **A stale cross-reference** in `shared-token-economy.md`'s honest numbers: the
  orchestrate-or-not multipliers cited "rule 7", but the reject-orchestration rule is universal
  rule 8 (pre-existing, surfaced because this release's scaffolding-cost note cites the same rule).

## [1.8.0] — 2026-08-06

Field-hardening release: every entry is a failure observed (most repeatedly) across a 15-skill
family build program run with this pack — the through-line is moving trust from what agents SAY
to what they WROTE. No strategy contracts change.

### Added
- **Delivery-is-completion clause** in the implementer and sub-orchestrator templates: the inline
  report/return is the completion condition; background/teammate roles deliver it via SendMessage
  as their final action. Motivated by the single most common observed worker failure (six
  occurrences): work complete, report parked undelivered (`prompt-implementer.md`,
  `prompt-sub-orchestrator.md`).
- **Disk-first liveness rule** (`shared-monitoring.md` rules 2/3b): check the deliverable's disk
  state before the one nudge; liveness is read from artifact existence + mtime, never process
  count or idle state — both lie in both directions (hung children outlive stopped parents;
  quiet agents write good files).
- **Controller-git rail** (`shared-safety-rails.md`): while any writer is active in a shared
  tree, controller commits are pathspec-scoped — never `git add -A` (observed sweep of a
  concurrent agent's half-written files).
- **Single-flight ownership for shared rate-limited resources** (`shared-safety-rails.md`,
  `strategy-hierarchical.md`): per-IP/per-account-limited services named in `run.md` with one
  owning agent; a documented concurrency cap is a ceiling, not a license (observed 3-worker
  wedge on a 3-proc-cap relay); cleanup kills by process, not by agent.
- **Control-ownership-before-spawn rule** (`strategy-hierarchical.md`): on hosts where lifecycle
  controls sit with the top controller, a flat-roster lead cannot stop its own hung workers —
  grant control, route stops through the controller, or serialize; decide before spawn.
- **Record-outranks-brief precedence** (`shared-contracts.md`, `prompt-implementer.md`): when a
  brief contradicts the binding record (decisions.md, run inventory), workers defer to the
  record and flag it (a double-assigned deliverable was saved exactly this way).
- **Reconcile-from-disk rule** (`shared-contracts.md` ledger): reports are claims, the disk is
  the record — after any fan-out, the ledger reconciles against artifacts on disk, never report
  summaries alone.
- **`write: <path>` exclusive-deliverable pointer** in the priming anatomy
  (`shared-token-economy.md`) + **multi-brief collision mode in `scripts/brief-check`**: two
  briefs claiming the same `write:` path or report path fail before dispatch.

## [1.7.0] — 2026-07-21

Informed by Cursor's agent-swarm write-up (2026) via a 3-model cross-lineage panel review —
corroborates the pack's existing context doctrine, notably its context-efficiency stance, no
causal claims.

### Added
- Swarm-economics routing (`shared-model-routing.md` rule 11): hybrid (strong planner + cheapest
  eligible worker) applies only when a brief clears the eligibility gate (brief-check, narrow
  scope, exact verification, no open design seam) — preferred there, never auto-selected outside
  it; else rule 2's floor holds. Planners judged by induced worker tokens, not their own bill.
- Model prompt-sensitivity note (`shared-model-routing.md` rule 10): wording sensitivity varies by
  model — re-tune dispatch templates per model at a recorded boundary, never mid-run.
- Review-lens decorrelation (input + engine-lineage axes, transcripts demoted to forensics-by-path,
  review-economics note) — `shared-review-gates.md`.
- Decision registry (`decisions.md`, IDs/owners, doc-first reconciliation) + guarded on-demand
  field guide (≤40 lines, entry criteria) — `shared-contracts.md` + `shared-token-economy.md`.
- Thrash-signals note (conflict/rework without gate movement, seam growth incl. megafile) →
  repartition — `shared-monitoring.md`.
- Split-brain rule: cross-cutting decisions ID/owner-recorded before delegation, no two
  cards/subtrees leave one open (`strategy-parallel.md`, `strategy-hierarchical.md`).
- Eligibility-gate eval fixture (`evals/output/cases.json`).

### Changed
- Integrator resolves collisions mechanically first, semantic disagreement bounces to the owning
  worker only when intent is needed (`strategy-parallel.md` step 5).
- `strategy-xcli.md` grok block restamped: CLI 0.2.106 defaults to `grok-4.5` (live-verified
  2026-07-20) + routing rules 8–9.
- Reference-pack size on disk +654 tokens (~2.5%, `scripts/count-skill-tokens`: 26,625 → 27,279) —
  a one-time authoring cost, not per-run spend.

## [1.6.0] — 2026-07-20

### Added
- **Kimi Code CLI support** — the eighth `xcli` engine and eighth Agent Skills host; CLI flag
  surface live-verified against the installed `kimi` 0.28.0 binary (2026-07-20).
  - `references/strategy-xcli.md`: new Kimi engine block (`kimi -p`,
    `--output-format text|stream-json`, model pin `-m k3|kimi-for-coding|kimi-for-coding-highspeed`,
    auto-only permission mode headless, no `--cwd` flag, poisoned-session landmine).
  - `references/shared-hosts.md`: Kimi host detection signature and capability-matrix row
    (`Agent`/`AgentSwarm` dispatch and parallel; native `/goal` state machine + blockable Stop
    hook + Cron tools — the strongest non-Claude loop story; `AskUserQuestion` suppressed
    headless; plain-git worktree; no per-dispatch model pin), quirks-that-bite entry,
    invocation-name entry, `references/shared-monitoring.md`'s Kimi state path, and
    `references/strategy-loop.md`'s native `/goal` loop entry.
  - SKILL.md: `engine=` dimension widened; `references/shared-model-routing.md`: `kimi` tier
    entries (`k3`/`kimi-for-coding`/`kimi-for-coding-highspeed`) + host caveat.
  - Public surfaces synced to the runtime: README's supported-hosts matrix, docs/installation.md's
    install table, docs/usage.md and docs/strategies.md's engine enumerations and per-engine
    mechanics, `install.sh`'s `kimi)` target (`~/.kimi-code/skills` + `~/.agents/skills` — Kimi
    does not read `~/.claude/skills/`), and the site's host chip row + agents table. Division-of-
    labor heuristic notes Kimi (Moonshot lineage, K3) as the fourth vote in cross-lineage panels
    and the pick for 1M-context long-horizon work.

### Site & visual guide
- Hero "runs on" line upgraded from plain wrapped text (dangling `·` separators at narrow widths)
  to a chip row: small-caps RUNS ON label + hairline mono chips per host, Claude Code accented as
  the reference; flex-wrap keeps every width tidy.
- Hero row disambiguation: the host chips lost their border (filled `--code-bg` tokens, same
  language as inline code — data, not buttons) and the section-nav pills gained a `#` anchor
  prefix, so metadata tags and in-page links no longer look like the same component.

## [1.5.0] — 2026-07-17

### Added
- Codex plugin packaging and `agents/openai.yaml` client metadata.
- Activation, traversal, output, and compression-ablation evaluation fixtures.
- A repository-local baseline gate for frontmatter, flat direct routing, reference primacy headers,
  long-reference contents lists, plugin/client metadata, runtime scripts, and eval fixtures.
- Explicit mission, product-lifecycle boundary, artifact contract, completion, and durable handoff
  sections in the runtime router.
- Repository-specific `AGENTS.md` and `CLAUDE.md` guidance, enforced by the baseline gate.

### Changed
- Flattened all 29 references into one directly routed layer with semantic `strategy-*`, `shared-*`,
  and `prompt-*` filenames; no required reference depends on directory discovery.
- Kept the orchestration-specific byte-identity, honest-number, replicated-invariant, and host-layer
  checks as a second gate after universal skill validation.
- Moved version and repository metadata out of runtime `SKILL.md`.
- Adopted the `orchestrate-skill` repository/package name while preserving `orchestrate` as the
  runtime skill identifier.
- Split Codex installation from the cross-agent `~/.agents/skills` target and made replacement
  transactional.

## [1.4.0] — 2026-07-14

### Added
- **Multi-CLI (coding-agent-agnostic) support** — the skill now runs on any Agent Skills host,
  with Claude Code as the reference implementation. Design: `docs/designs/v1.4.0-multi-cli-support.md`
  (built on eight sourced research reports covering the agentskills.io standard, skills.sh, and
  each target CLI).
  - New `references/shared-hosts.md` — host detection (from the agent's own toolset), a
    capability matrix across Claude Code / Codex / Cursor / Antigravity / opencode / Grok Build /
    Hermes, bindings for six abstract primitives (dispatch, parallel, message, ask-user,
    worktree, loop), a stated-never-silent degradation ladder (native → xcli shell-out → solo
    with a warning), per-host state paths and quirks.
  - SKILL.md: new "Host" section; `engine` dimension widened to
    `claude|codex|grok|cursor|agy|opencode|hermes|mixed`; frontmatter gains `license: MIT` +
    `metadata` (source/guide URLs) per the open spec.
  - `xcli` strategy: four new engine blocks (Cursor `cursor-agent -p` + the headless-ask-user
    trap and ACP alternative; Antigravity `agy -p` with its under-documented flag caveat;
    `opencode run`; `hermes -z` with per-process model pinning) — xcli is now documented as the
    portability floor for hosts missing native primitives.
  - Triage: host gate in step 0 (unsupported strategy → named degradation).
  - `team`/`workflow`: explicit **Host availability** headers (team = Claude Code or Antigravity;
    workflow = Claude Code only) with degradation paths; `loop`: native variants (Antigravity
    Stop-hook continue + `/schedule`, Grok `/goal`/`/loop`) and the universal external-driver
    form; model-routing rule 10 (hosts where per-dispatch pinning is absent or broken);
    monitoring/isolation/token-economy/evolve generalized (host state paths, plain-git worktrees
    as the canonical form, CLAUDE.md/AGENTS.md/GEMINI.md conventions).
- `install.sh`: per-host targets (`claude|codex|cursor|antigravity|opencode|grok|hermes|agents|all`);
  `agents` = the cross-agent `~/.agents/skills` standard path. README gains a **Supported agents**
  matrix; docs/installation.md covers every host's paths, quirks, and engine table.
- `scripts/check-sync`: host-layer invariants (hosts.md present, team/workflow availability notes
  present, SKILL.md ≤120 lines, hosts.md ≤200 lines).
- docs/usage.md + docs/strategies.md: `engine` values widened everywhere; four new per-engine
  mechanics bullets in the xcli section; division-of-labor heuristic extended.

### Site & visual guide
- The site now states multi-agent support: hero eyebrow generalized to "An agent skill", a muted
  mono "runs on Claude Code · Codex · Cursor · Antigravity · opencode · Grok Build · Hermes" line
  under the hero terminal, and a "supported agents — who runs what" disclosure in Start here (host
  / native subagents / model pin / worth-knowing table + the team/workflow availability note),
  matching the page's existing panel/table language. llms.txt updated to match.
- Strategy decision strip restructured: six free-wrapping mini-cards became one bordered panel —
  a 2×3 grid of aligned "question → strategy" rows with internal hairlines (single column <720px).
- The five-step run pipe and four-step gate pipe (cramped joined cells + floating ▸ arrows)
  replaced by a numbered vertical stepper (`.steps`, same family as the token timeline): circled
  numbers on a connector rail, icon+name titles, full-width text; gate steps keep amber/green
  marker colors. One layout at every viewport.
- Fixed the `loop` glyph (arrowhead floated off the ring; now sits on the arc) and redrew the
  `advisor` glyph (executor ⇄ boxed advisor with two dashed consult arrows).

## [1.3.1] — 2026-07-14

### Changed
- `xcli` strategy + model routing updated for **grok 4.5** (verified against docs.x.ai
  2026-07-14): API flagship `grok-4.5` — 500k context, built for coding/agentic work, reasoning
  effort `low|medium|high` (high default) — documented as reasoner/advisor/peer tier. Explicitly
  noted the CLI/API split: grok CLI 0.2.101 exposes only `grok-composer-2.5-fast`/`grok-build`
  and rejects `-m grok-4.5`; run `grok models` before pinning.
- grok CLI drift fixed (hit live): `-s` now requires a **UUID** session id, not a name;
  examples updated in xcli.md and docs/strategies.md.

### Site & visual guide
- "The idea" section: the planned V1 **"Life of a task" Remotion animation** shipped as a
  progressive enhancement — a 15s themed loop (light + dark renders from one parameterized
  composition in `remotion/`) showing the problem (one agent's context filling), the split
  (controller writes a brief, a fresh worker takes it), the discard (worker fades, files remain),
  the gates (spec ✓ then quality ✓), and the ledger. Desktop ≥720px only; the static poster
  remains for mobile, `prefers-reduced-motion`, no-JS, and the claude.ai guide artifact.
- Site readability redesign (expert-panel run: codex gpt-5.6-sol high · grok-build · fable 5, two
  rounds + synthesis — plan in the run workspace): the page now teaches before it references.
  New narrative order (hero → "The idea" mental-model poster → run spine → preset-over-dimensions
  override figure → triage decision strip + two-sentence strategy cards → gates → tokens → start);
  first-read prose cut to ~1,100 words with a strict term-introduction order; two-register icon
  system (existing topology glyphs for strategies + 27 inlined lucide icons for concepts/steps/
  rails); grammar, model tiers, and the files tree collapsed into `<details>`; install command
  added; nav cut 11 → 5 question-shaped anchors. Same palette/type/components throughout.

## [1.3.0] — 2026-07-14

### Changed
- Built-in aliases renamed to community-recognizable AI-engineering terms (`config.yaml`, README,
  recipes, site): `fortress` → **`red-team`** (adversarial plan + panel review), `blitz` →
  **`swarm`** (parallel fan-out), `overnight` → **`afk`** (unattended goal loop), `penny-wise` →
  **`architect`** (aider-style strong-model-plans / cheap-model-executes). `codex-grind` unchanged.
  **Breaking for saved invocations of the old names** — aliases are user-editable config, so this
  ships as MINOR this early; re-add old names locally in `config.yaml` if you need them.

### Added
- CI: `scripts/check-sync` now runs on every PR and push to main
  (`.github/workflows/check-sync.yml`) — the release gate is enforced, not remembered.

### Fixed
- Human docs re-synced to the current skill (drift audit): usage.md's workspace table gains the
  v1.1.0/v1.2.0 files (`review-task<N>-<kind>-r<round>.md` findings files, `raw/`, `toolbox.md`);
  strategies.md's codex effort list corrected to `low..ultra` (was the pre-2026-07-13
  `minimal..xhigh`); docs/README.md marks token-optimization research as implemented (v1.1.0),
  lists the v1.1.0/v1.2.0 design docs, and adds check-sync to the release lifecycle.

## [1.2.1] — 2026-07-14

Audit fixes — a full walk of the skill package (post-v1.2.0 sanity check) confirmed the design
holds and surfaced three nits, all addressed here.

### Fixed
- `scripts/brief-check`: the report-path check now scans only the brief's Report section. Since
  v1.2.0 mandates `read: .orchestrate/toolbox.md` in every brief, the old whole-file grep matched
  that pointer first and the check passed vacuously — a brief with no report path went undetected.
- WORKER block: orientation sentence reworded role-agnostic ("Orient before acting — read the
  state your task depends on (for code edits: …)"), so integrator/evolve dispatches are no longer
  told to read neighboring modules their roles don't touch. Byte-identity across token-economy.md
  and all four WORKER templates preserved — no per-role variants introduced.
- Honest numbers re-measured after the rewording: WORKER ≈300, REVIEWER ≈140, MINIMAL ≈19
  (was 285/139/18); the stale "~150 tokens of contract" example in the blocks intro corrected to
  ~300; site + guide block-cost badges updated to match.

### Added
- `scripts/check-sync` (repo root — maintenance tooling, NOT shipped with the skill): mechanizes
  the release-time checks — block byte-identity per the dispatch coverage matrix, stated block
  costs vs measured (words×1.33, ±15), and presence of deliberately-replicated invariants
  (fix-wave rule, escalation ladder, overload rule, HEAD~1 warning, 80%-variance stat,
  reward-hacking ban) in every home. Its registry doubles as the sync map for prose the skill
  intentionally restates across files.

## [1.2.0] — 2026-07-13

Worker orientation licensed and tooled — a fresh subagent is EXPECTED to fill its context
(tree, manifests, conventions, neighboring patterns); v1.1.0's discipline governs how findings
enter chat, never whether the worker may learn the repo. Design:
`docs/designs/v1.2.0-orientation.md`.

### Added
- `scripts/toolbox [--refresh]` — zero-token shell probe of the repo's orientation tooling into
  `.orchestrate/toolbox.md` (structure/outline/search recipes with graceful degradation to
  `git ls-files`/grep, manifests, package manager, conventions files); auto-generated by
  `scripts/workspace`; every worker/reviewer brief points at it.
- "Orientation" section in `token-economy.md`: pointers are entry points not fences; the 5-step
  graded ritual (map → shape → rules → one neighboring pattern → symbols before bodies) with
  task-scaled budgets; per-role grading (reviewers targeted, loop cached, integrator git-state).

### Changed
- WORKER block: +"Orient before editing… reading to understand is work, not waste" (≈285 tok,
  honest numbers updated). REVIEWER block: licenses reading surrounding code to judge the diff
  in context, outline-first (≈139 tok).
- Misreadable phrasings fixed: the "explore the codebase and…" anti-pattern now explicitly
  targets vague BRIEFS, not worker orientation; "burns turns exploring" → "blind-searching".

### Site & visual guide (shipped between v1.1.0 and this release)
- New "Token economy" section — role-scoped block cards with honest per-dispatch costs, and a
  **life-of-a-dispatch timeline** (actor-coded steps with token-effect badges: spent / saved /
  quality-guarded; expandable example brief); disk map and run pipeline updated for
  `brief-check`, `token-economy.md`, findings files, and `.orchestrate/raw/`.
- The "Gates & safety rails" gate strip replaced with the numbered workflow pipeline
  (plan-veto → execute → spec → quality → evidence verify, gate-colored) plus an explicit
  fix→re-review loop strip; old pill-row markup and CSS removed.
- Orientation parity with v1.2.0: block-cost badges updated (≈285 / ≈139), "Orients first"
  clause in the timeline's work step, `toolbox` in the scripts map, `toolbox.md` in the
  workspace map.

## [1.1.0] — 2026-07-13

Token & context optimization across every strategy — cut narration, duplication, raw dumps, and
unstructured returns without degrading the context workers receive. Design (twice reviewed by an
external gpt-5.6-sol advisor): `docs/designs/v1.1.0-token-optimization.md`.

### Added
- `references/shared-token-economy.md` — role-scoped communication blocks (WORKER / REVIEWER /
  MINIMAL + team exemption), the priming anatomy ("prime with pointers, not payloads", pinned
  `read: <path> [@ <sha>]` pointer grammar, brief probe-test), raw-output
  redirect-at-execution convention (`.orchestrate/raw/`), controller diet, cache/session
  hygiene, honest numbers, and a dispatch coverage matrix.
- `scripts/brief-check` — executable brief validator (required sections, pointer resolution,
  unpinned-pointer warning under multiple worktrees, report-path check); wired into the staged,
  parallel, hierarchical, and team strategies.
- SKILL.md universal rule 8: *prime with pointers, work silent, report dense*.
- `docs/designs/v1.1.0-token-optimization.md` — the implementation design (advisor-reviewed,
  "ship with amendments" → all amendments adopted).
- docs: "Token economy" section in `usage.md`; optional input-side tooling note in `recipes.md`.

### Changed
- All 10 dispatch prompt templates embed their role's communication block; the implementer's
  clarify-first rule explicitly outranks pick-and-note.
- Reviewer returns restructured: full findings go to a collision-proof findings FILE
  (`review-task<N>-<kind>-r<round>.md`); inline = verdict + counts + path — inline caps can no
  longer truncate findings. Reviewer read-only scope clarified (repo read-only; `.orchestrate/`
  writable).
- `review-gates.md`: the coverage rule — never instruct a reviewer to self-filter findings;
  filtering is the controller's job (measured recall protection).
- `contracts.md`: inline-cap vs report-file norm, line grammars (search/explore returns,
  structured BLOCKED), workspace map gains `raw/` + findings files.
- `handoff.md`: probe-test before trusting any handoff/compaction summary.
- `advisor.md` strategy: server-side advisor tool (`advisor_20260301`) noted for API pipelines.
- `triage.md`: 4×/15× multiplier grounding on the don't-orchestrate rule.

## [1.0.2] — 2026-07-13

### Changed
- `xcli` strategy + model routing updated for the new Codex model family (verified against the
  official model docs): `gpt-5.6-sol` / `gpt-5.6-terra` / `gpt-5.6-luna` with the new reasoning
  effort ladder `low…ultra` (`ultra` fans out Codex-side subagents — documented as a fan-out
  decision, not an effort bump). Engine tier map added to `shared-model-routing.md`.

## [1.0.1] — 2026-07-13

### Added
- `docs/research/token-optimization.md` — research record on token/context/cost optimization for
  multi-agent orchestration (caveman-style output compression, report-only verbosity contracts,
  context-window economics, proven ecosystem techniques). Research only; no strategy behavior
  changed.
- `CHANGELOG.md` + `version:` frontmatter field — release/versioning machinery for the skill.
- Current version stated in the SKILL.md body so an installed agent can answer "which orchestrate
  version do I have?".

### Changed
- Docs reorganized: research records live in `docs/research/` (status header says which release
  implemented them, if any); implementation designs live in `docs/designs/` named
  `v<version>-<topic>.md` (`RESEARCH.md` → `research/foundations.md`, `DESIGN.md` →
  `designs/v1.0.0-initial-architecture.md`). System documented in `docs/README.md`.

## [1.0.0] — 2026-07-13

### Added
- Initial public release: 9 strategies (staged, parallel, hierarchical, team, workflow, loop,
  advisor, adversarial, xcli) as presets over 8 dimensions, auto-triage, dual review gates,
  file-based handoffs (`.orchestrate/` workspace), model routing, safety rails, saved aliases.
- `skills/orchestrate/` skill tree (SKILL.md router + references + prompts + scripts + config.yaml).
- Docs (`docs/`), visual guide (`site/` → orchestrate-skill.vercel.app), skills.sh-standard
  install (`install.sh`, `npx skills add gabros20/orchestrate-skill`).

[Unreleased]: https://github.com/gabros20/orchestrate-skill/compare/v1.13.1...HEAD
[1.13.1]: https://github.com/gabros20/orchestrate-skill/compare/v1.13.0...v1.13.1
[1.13.0]: https://github.com/gabros20/orchestrate-skill/compare/v1.12.0...v1.13.0
[1.12.0]: https://github.com/gabros20/orchestrate-skill/compare/v1.11.0...v1.12.0
[1.11.0]: https://github.com/gabros20/orchestrate-skill/compare/v1.10.0...v1.11.0
[1.10.0]: https://github.com/gabros20/orchestrate-skill/compare/v1.9.0...v1.10.0
[1.9.0]: https://github.com/gabros20/orchestrate-skill/compare/v1.8.0...v1.9.0
[1.8.0]: https://github.com/gabros20/orchestrate-skill/compare/v1.7.0...v1.8.0
[1.7.0]: https://github.com/gabros20/orchestrate-skill/compare/v1.6.0...v1.7.0
[1.6.0]: https://github.com/gabros20/orchestrate-skill/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/gabros20/orchestrate-skill/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/gabros20/orchestrate-skill/compare/v1.3.1...v1.4.0
[1.3.1]: https://github.com/gabros20/orchestrate-skill/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/gabros20/orchestrate-skill/compare/v1.2.1...v1.3.0
[1.2.1]: https://github.com/gabros20/orchestrate-skill/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/gabros20/orchestrate-skill/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/gabros20/orchestrate-skill/compare/v1.0.2...v1.1.0
[1.0.2]: https://github.com/gabros20/orchestrate-skill/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/gabros20/orchestrate-skill/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/gabros20/orchestrate-skill/releases/tag/v1.0.0
