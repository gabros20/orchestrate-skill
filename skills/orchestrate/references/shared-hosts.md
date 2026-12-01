# Hosts — running orchestrate on any Agent-Skills agent

Purpose: Bind orchestration primitives to the current Agent Skills host and degrade unsupported behavior explicitly.

Read when:
- The host is not the reference implementation or any primitive is uncertain.

Skip when:
- All required host primitives were already verified in the current session.

Inputs:
- Current toolset, host identity, selected strategy, and required primitives.

Produces:
- Resolved primitive bindings, unavailable capabilities, and named degradation.

## Contents

- Detect your host (zero tool calls — look at your own toolset)
- Capability matrix
- The degradation ladder (apply in order, state the step you landed on)
- Strategy availability by host
- ASK_USER bindings
- WORKTREE binding (canonical, works everywhere)
- State & transcript paths (for monitoring/evolve deep reads)
- Per-host quirks that bite
- Invocation names per host

Orchestrate is written against six abstract primitives; Claude Code binds all of them natively,
other hosts bind a subset. This file is the adapter: detect your host, look up the bindings,
degrade honestly where a binding is missing. Strategy files stay written in Claude Code terms
(the reference host) — non-Claude hosts translate through the tables here.

**Facts drift.** The matrix below was researched 2026-07-14 against vendor docs. Before relying
on a binding you haven't used this session, verify it (`<cli> --help`, probe your own toolset) —
same rule as xcli flags. Kimi added 2026-07-20 — CLI flags live-probed against 0.28.0; host
primitives from vendor docs. Pi added 2026-08-13 — docs-verified only (pi.dev/docs/latest), no
live probe yet.

## Detect your host (zero tool calls — look at your own toolset)

| You have… | You are on |
|---|---|
| an Agent/Task tool + AskUserQuestion + `WebFetch` (if you have `FetchURL`/`AgentSwarm` instead, you're on Kimi — last row) | **Claude Code** — every binding native; you can stop reading this file |
| `invoke_subagent` / `send_message` / `ask_question` | **Antigravity** (IDE or `agy` CLI) |
| a `skill` tool that loads skills by name | **opencode** |
| `delegate_task` + `clarify` | **Hermes** |
| TOML agents in `~/.codex/agents`, `apply_patch`, sandbox modes | **Codex CLI** |
| `.cursor/agents` subagents, `--worktree` sessions | **Cursor CLI** |
| `/goal`, `/loop`, `/fork` slash commands + auto-worktree subagents | **Grok Build** |
| `AgentSwarm` + `FetchURL` tools, `/swarm` slash command | **Kimi Code CLI** |
| only `read`/`bash`/`edit`/`write`/`grep`/`find`/`ls` + skills as `/skill:<name>` commands | **Pi** — the thinnest host: no subagent, ask-user, or background primitive; everything multi-agent lands on ladder step 2 |

Record the resolved host in `.orchestrate/run.md` next to the dimensions. If detection is
ambiguous, ask the user — a wrong host assumption mis-binds every dispatch after it.

## Capability matrix

| Primitive | Claude Code | Codex | Cursor (legacy) | Antigravity | opencode | Grok Build | Hermes | Kimi Code CLI | Pi |
|---|---|---|---|---|---|---|---|---|---|
| DISPATCH (spawn subagent) | ✅ Agent tool, depth 5 | ✅ agents TOML (`model`, `model_reasoning_effort`, `sandbox_mode`, `developer_instructions`), `multi_agent` stable; `ultra` effort = automatic delegation | ✅ agent files, depth 1 | ✅ `invoke_subagent`, depth 10 | ⚠️ synchronous only | ✅ up to 8, auto-worktree | ⚠️ `delegate_task`, 3, flat | ✅ `Agent` tool, built-ins coder/explore/plan, nesting ≥1; custom defs undocumented | ❌ none built in |
| …with per-dispatch model pin | ✅ | ✅ `model` + effort in TOML | ✅ `model:` frontmatter | ❌ inherits parent | ✅ agent file `model:` | ❌ unconfirmed | ❌ accepted, silently ignored | ❌ undocumented | ✅ per xcli process |
| PARALLEL (N at once) | ✅ | ✅ (≤6) | ✅ + background | ✅ async by default | ❌ in-session | ✅ (≤8) | ⚠️ (≤3) | ✅ `AgentSwarm`/`/swarm`, cap via `KIMI_CODE_AGENT_SWARM_MAX_CONCURRENCY` (no doc'd limit) | ❌ xcli processes only |
| MESSAGE (inter-agent) | ✅ SendMessage / teams (+ `board send`) | ⚠️ `board send` (checkpoint) | ⚠️ `board send` | ✅ `send_message` any-to-any (+ `board send`) | ⚠️ `board send` | ⚠️ `board send` | ⚠️ `board send` | ⚠️ `board send` | ⚠️ `board send` |
| ASK_USER (structured) | ✅ AskUserQuestion | ⚠️ TUI-only | ⚠️ broken in `-p`; ACP only | ✅ `ask_question` | ✅ `question` tool | ⚠️ free-form via `/plan` | ⚠️ `clarify`, 120s timeout | ✅ `AskUserQuestion` (never asks in auto/`-p`) | ⚠️ free-form chat only |
| WORKTREE helper | ✅ isolation/EnterWorktree | ✅ `codex exec --worktree` (0.154) | ✅ `--worktree` | ✅ per-subagent option | ❌ plain git | ✅ automatic | ❌ plain git | ❌ plain git (`/fork` = session branch, not filesystem) | ❌ plain git |
| BACKGROUND shell tasks | ✅ | ❌ nohup+poll | ✅ | ✅ `/tasks` | ⚠️ | ✅ | ⚠️ | ✅ native (Ctrl+B, `/tasks`, auto-returning subagents) | ❌ nohup+poll |
| LOOP (native re-feed) | ✅ Stop hook | ❌ | ❌ | ✅ Stop `decision:"continue"` + `/schedule` | ❌ | ✅ `/goal`, `/loop` | ❌ | ✅ `/goal` + blockable Stop hook + Cron tools | ❌ external driver (`--mode rpc` possible) |
| Workflow-script engine | ✅ Workflow tool | ❌ | ❌ | ❌ (teamwork = paid preview) | ❌ (external SDK) | ❌ | ❌ | ❌ | ❌ |
| Headless worker mode | ✅ `claude -p` | ✅ `codex exec` | ✅ `cursor-agent -p` | ✅ `agy` (brief on stdin) | ✅ `opencode run` | ✅ `grok -p` | ✅ `hermes -z` | ✅ `kimi -p` | ✅ `pi -p` / `--mode json` |

## The degradation ladder (apply in order, state the step you landed on)

1. **Native binding** from the matrix above.
2. **xcli shell-out** — every host can run bash, so every host can drive any headless engine
   (`shared-engines.md` indexes the per-engine blocks; rules in `strategy-xcli.md`). This
   recovers PARALLEL (N background
   processes in worktrees), model pinning (pick the engine/model per process), and DISPATCH depth.
3. **Solo with a warning** — do the work in-context, tell the user which strategy you couldn't
   honor and why. Never silently pretend a primitive worked.

Degradation is stated, never silent: write the landed-on bindings in run.md and say the downgrade
out loud ("team unavailable on codex → hierarchical with file handoff").

## Strategy availability by host

- Portable everywhere (natively or via ladder step 2): `staged` · `parallel` · `hierarchical` ·
  `advisor` · `adversarial` · `xcli` · `loop`.
  - opencode/Hermes parallel: N headless processes (or `opencode serve` + SDK), not in-session.
  - Pi as controller: EVERY multi-agent primitive is ladder step 2 by construction — Pi ships no
    subagents at all, so dispatch/parallel/pin all mean "an xcli process in a worktree". The
    upside: pinning is fully explicit per process, nothing can be inherited by accident.
  - Loop outside Claude/Antigravity/Grok/Kimi: external driver — `while :; do <cli> -p "$(cat
    prompt.md)" …; check_stop && break; done`, state in files + git per `strategy-loop.md`.
  - Kimi loop: native `/goal <objective>` state machine (active/complete/blocked/paused);
    headless exit codes 0=complete/3=blocked/6=paused; stop criteria must live in the objective
    text (no turn-limit flag); Stop hook exit-2 can extend the loop Ralph-style, but hooks
    FAIL-OPEN on script error/timeout — don't hang safety on the hook alone.
- `team`: Claude Code (experimental teams) or Antigravity (`send_message` approximates; no shared
  task list). Elsewhere → **file-mail team**: parallel workers in worktrees + `board send`/`inbox`
  at integration points (`strategy-team.md`) — messages arrive at checkpoints, never mid-turn;
  name that latency in the flight plan. `hierarchical` with file handoff remains the fallback
  when the tasks do not actually need to talk.
- `workflow`: Claude Code only. Elsewhere → a controller-held driver script fanning out headless
  engines per item (keep workflow.md's pilot/budget/verify discipline), or `parallel`.
- Model-tier separation (`shared-model-routing.md`) on Antigravity/Grok/Hermes/Kimi: per-dispatch
  pins don't exist — route tiered work through xcli engines, or run one model and use effort knobs.

## ASK_USER bindings

Claude Code `AskUserQuestion` · Antigravity `ask_question` (multi-choice) · opencode `question` ·
Codex `request_user_input` (interactive TUI only) · Hermes `clarify` (120s timeout, then the agent
proceeds on best judgment; blocked inside leaf subagents) · Cursor: interactive or ACP only — in
`-p` mode the question is auto-answered "skipped by user", so NEVER put a human gate inside a
headless Cursor worker · Grok: no structured primitive; ask free-form in an interactive session ·
Kimi `AskUserQuestion` (structured; suppressed in auto mode and always in `-p` — NEVER put a human
gate inside a headless Kimi worker) · Pi: no structured primitive — ask free-form in an interactive
session; headless (`-p`/`--mode json`/`--mode rpc`) cannot ask at all, so human gates never go
inside a headless Pi run.
Universal fallback: stop and ask in plain conversation — a gate that can't render is still a gate.

## WORKTREE binding (canonical, works everywhere)

```bash
git worktree add /tmp/wt-<task> -b agent/<task>   # create
git worktree remove /tmp/wt-<task>                # mandatory cleanup (see shared-isolation.md)
```
Host accelerators (optional): Claude `isolation:"worktree"` / `--worktree` · Cursor `--worktree` ·
Grok subagents auto-worktree · Antigravity per-subagent worktree option.

## State & transcript paths (for monitoring/evolve deep reads)

| Host | Where state lives |
|---|---|
| Claude Code | `~/.claude/projects/<encoded-cwd>/<session>.jsonl` · daemon/jobs under `~/.claude/` |
| Codex | `$CODEX_HOME` (default `~/.codex`) — sessions/rollouts/logs |
| Grok Build | `~/.grok/sessions` |
| Kimi Code CLI | `~/.kimi-code` (`KIMI_CODE_HOME`) — `sessions/<workDirKey>/<sessionId>/` with `state.json` + `agents/<id>/wire.jsonl` per subagent · `session_index.jsonl` · `kimi export <id>` for ZIP capture |
| Pi | `~/.pi/agent/sessions/` (cwd-organized; `--session-dir` relocates) · `/session` shows file/id/tokens · `/export` → HTML/JSONL |
| Cursor / Antigravity / opencode / Hermes | stores vary and drift — don't script against them; capture each run's `--json`/stream output to `.orchestrate/raw/` and read THAT |

## Per-host quirks that bite

- **Codex**: `codex exec` hangs forever on open stdin — pipe the brief; `exec` takes no `-a`,
  `resume` takes no `--sandbox` and ignores a positional prompt; `--last` is hijacked by any later
  run in the cwd — resume by id (`engine-codex.md`). No background shells — `nohup … &` + poll
  the output file. Tool names differ from Claude's entirely (shell/apply_patch/…): never tell a
  Codex worker to "use the Edit tool".
- **Cursor → Grok Build (announced 2026-11-30)**: the Cursor app is now the Grok Build Agents Window, and the `grok` 2.x CLI
  runs Cursor's harness (`engine-grok.md`). The legacy Cursor CLI notes follow.
- **Cursor**: headless ask-user is broken (above); custom slash commands don't work in the CLI —
  invoke the skill, not a command file.
- **Antigravity**: `agy` headless is live-verified (`engine-agy.md`): `-p` takes the prompt as its
  value, there is no `--cwd`, the model roster is plan-gated (`agy models`), and an unpinned `--mode`
  soft-denies shell with exit 0. `/swarm` and `/teamwork` add a shared board, but are interactive only.
  The App reads `~/.gemini/config/skills`; the CLI also reads `~/.gemini/antigravity-cli/skills` and `~/.gemini/skills`.
- **Gemini-lineage consent**: skill activation may show the user a confirmation prompt
  (Gemini CLI always; Antigravity may) — first activation isn't silent.
- **opencode**: delegation blocks the session — treat it as staged-only in-session; skills are
  invoked via its `skill` tool, there is no slash form.
- **Grok Build**: reads `.claude/` (skills/rules/agents) wholesale — a repo carrying Claude
  config effectively configures Grok too; skills load at session start only (adding one
  mid-session needs a new session); approvals are all-or-nothing (`--always-approve`).
- **Hermes**: skills live user-level (`~/.hermes/skills`, no confirmed project dir), invocation is
  explicit `/orchestrate` only (no description auto-trigger); its schema likes
  `version`/`author` frontmatter (we ship `version`); don't mutate context/toolset mid-session
  (its prompt-cache doctrine).
- **Kimi**: `-p` forces `auto` permission mode — no headless approval gating (containment =
  worktree + diff review); hooks FAIL-OPEN on script error/timeout; no `--cwd` flag — `cd` first; tool
  names differ (`FetchURL` not WebFetch — never brief a Kimi worker with Claude names); skills
  read from `.kimi-code/skills/` + `.agents/skills/` (project) and `~/.kimi-code/skills/` +
  `~/.agents/skills/` (user), NOT `.claude/skills/`, auto-trigger on description; conventions
  file is AGENTS.md (`/init`); model/effort switch invalidates prompt cache — pin per session;
  `/import-from-cc-codex` imports Claude Code/Codex config.
- **Pi**: NO sandbox and NO approval prompts — built-in tools run with the pi process's full user
  permissions, and headless modes bypass even the project-trust gate; containment is external only
  (worktree + diff review minimum, container for untrusted work). Loads `AGENTS.md`/`CLAUDE.md` by
  default; project-local resources gate on `defaultProjectTrust` (`~/.pi/agent/settings.json`).
  Skills read from `~/.pi/agent/skills/` + `~/.agents/skills/` (global) and `.pi/skills/` +
  `.agents/skills/` (project, after trust); `"enableSkillCommands"` toggles the `/skill:<name>`
  form. No MCP/subagents/background bash natively — extensions can add them, but never assume one
  is present. Docs-verified 2026-08-13; probe `pi --help` before scripting.

## Invocation names per host

Slash `/orchestrate`: Claude Code, Cursor, Antigravity CLI (skills auto-register as commands),
Hermes, Grok. Tool-call: opencode (`skill` tool). Codex: skills surface by name/description —
"use the orchestrate skill". Kimi: auto-triggers on description; manual `/skill:orchestrate` or
bare `/orchestrate` when unreserved; `Skill` tool. Pi: `/skill:orchestrate` explicit form, plus
description auto-trigger (skill descriptions sit in the system prompt; the agent `read`s SKILL.md
on match — Agent Skills progressive disclosure). Natural-language activation works on every
host that auto-triggers on description (all except Hermes).
