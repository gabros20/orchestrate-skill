# Task 10 — Antigravity CLI docs crawl and adapter diff (2026-12-01)

Grades: [V] antigravity.google docs (saved under `antigravity-docs/`, index in `antigravity-docs/INDEX.md`) · [L] local probe of `agy` 1.5.21 (raw logs `.orchestrate/raw/10-agy-help.log`, `10-agy-sub.log`, `10-agy-changelog.log`). No prompt was sent; no auth file read. Method note: 73 pages were saved by `curl` of the raw `.md` URLs (live, identical to Firecrawl's `.md` output) after `firecrawl_map` discovered the URL set; Firecrawl scrape was not used for the bulk save because it would have routed every page body through context.

## Summary
- **Changes vs catalog:** `agy` 1.5.21 [L]. Models are now `gemini-4-{neon,carbon,hydrogen,argon}`, `gemini-3.{8,7,6}-flash`, `gemini-3.1-pro`, plus `gemini-pro-orchestrator` (planner/executor pair) [V models.md, cli-headless.md]. Catalog row `opencode / agy · gemini-3.8-flash` stays, but 3.8 Flash is Enterprise-only inside Antigravity [V models.md]; this account lists only Hydrogen low/medium/high/xhigh [L `agy models`].
- **Model slug carries the effort**: `agy models` prints `gemini-4-neon-xhigh`, `gemini-4-hydrogen-medium`, etc. [V, L]. `--effort low|medium|high|xhigh|max` also exists; which wins when both are given is undocumented [U]. Orchestrator ignores `--effort` ("Effort isn't adjustable") [V].
- **Hard bug in our code:** `agy --cwd` does not exist. `agy --cwd /tmp models` prints `flags provided but not defined: -cwd` [L]. `scripts/board` ENGINES["agy"] (line 208), LAUNCH_CMD (221) and `engine-agy.md:21` all pass `--cwd`; a `board launch` of an agy lane fails before the model runs. Fix: run with the process cwd set to the repo (the wrapper `cd`s) and use `--add-dir` for extras.
- `--print-timeout` default is `0s` (no limit), not 5m; on expiry exit code 3 plus `finished_reason":"print_timeout"` (1.5.x) [V, L]. Our "default 5m — the lane cap" is wrong.
- Headless default mode is `auto` since 1.5.7 where available, else `default` (shell commands then Ask and are soft-denied with no TTY); pin with `--mode accept-edits|auto|plan` or `--settings` [V]. `auto` is unavailable for business/enterprise accounts [V].
- Usage receipts exist: `result.usage` = input/output/thinking/cache_read/total tokens, per-step `usage` in stream-json [V]. board has `receipt: none` for agy; it can have a real receipt.
- Session id exists in `init`/`result` (`conversation_id`), so board `session: "none"` can become `"stream"`; unknown `--conversation` now exits non-zero (1.5.20) [L changelog].
- Subagent model: custom subagents have `model: inherit|flash|pro`; default `inherit` [V subagents.md]. "Subagents inherit the parent model" is half true; per-agent tiering is now possible.
- Strategy overlaps (`/swarm`, `/teamwork`, `/boost`, `/goal`, `/run-workflow`, `/schedule`, Orchestrator) are interactive slash features; none is documented as driveable from `-p` except `/goal`-style prompts [U]. Recommendation: wrap Antigravity as an engine lane, delegate nothing to its swarm, ignore the rest except `/goal` and `Stop` hooks in loop strategy.
- Missing from our adapter: stream-json multi-turn stdin lane, `--json-schema` envelope, PostToolUse `overwriteResult`, `--settings`, `--add-dir`, `--disable-slash-commands`, ACP server, exit-code table, `status` values.

## Adapter diff table
| Claim in our files | Current fact (source) | Verdict |
|---|---|---|
| engine-agy.md:17 "Docs-verified 2026-09-16 … not installed here" | `agy` 1.5.21 installed and probed [L] | stale |
| engine-agy.md:21 and board:208, :221 `--cwd /path` | `flags provided but not defined: -cwd` [L]; not in the flag list [V cli-reference.md] | **wrong** (breaks `board launch`) |
| engine-agy.md:21 `--print-timeout 10m` / :26 "default 5m — the lane cap" | default `0s`, "0 waits until the turn completes" [L help, V cli-headless.md]; timeout exit code 3 + `AGY_ERROR` line + `finished_reason: print_timeout` [L changelog] | wrong |
| engine-agy.md:25 `--effort low\|medium\|high` | `low\|medium\|high\|xhigh\|max` depending on model; Neon/Hydrogen add xhigh; invalid combos error with `(available: …)` [V cli-commands-effort.md, models.md] | stale |
| engine-agy.md:21 `--model <slug>` ("slugs unverified") | slugs are `<model>-<effort>` e.g. `gemini-4-neon-xhigh`; unknown model exits 1 with ERROR envelope, no silent fallback [V cli-headless.md, L `agy models`] | missing |
| engine-agy.md:25 `--output-format text\|json\|stream-json`, `--input-format`, `--json-schema` | correct; `--input-format stream-json` needs `--output-format stream-json`, prompt on stdin as `{"event":"user","message":{"content":"…"}}`, `-p` prompt dropped; `structured_output` in result [V cli-headless.md] | still true, detail missing |
| engine-agy.md:23 `agy -p --conversation <id>`; `-c` last | still true; aliases `-r`/`--resume` [L help]; unknown id exits non-zero `conversation "<id>" not found` since 1.5.20 [L changelog] | still true, add exit behavior |
| engine-agy.md:26 `--agent`, `--sandbox` | `--sandbox` = terminal sandbox (macOS `sandbox-exec`, Linux namespaces), "no effect if unavailable" [V sandbox.md, cli-reference.md]; "OS-level unverified" now answered | stale (resolved) |
| engine-agy.md:27 `--dangerously-skip-permissions` "leave off" | still right; headless denies outside-workspace actions an enterprise admin requires reviewed [L changelog 1.5.x] | still true |
| engine-agy.md:27-28 CI auth `modelProvider: "gemini"` + `GEMINI_API_KEY` (≥1.1.13) | settings file is `~/.gemini/antigravity-cli/settings.json`; "Only setting a GEMINI_API_KEY … has no effect"; with a key, Remote Control, `--remote-agent` and voice are not offered [V install.md; L changelog] | still true, add caveat |
| engine-agy.md:29-31 "async subagents to depth 10, any-to-any send_message, per-subagent worktrees" | depth 10 strict; workspace `inherit\|branch\|share`; subagent starts with clean context [V subagents.md] | still true |
| engine-agy.md:30 and shared-model-routing.md:136 "subagents inherit the parent model" | custom agent frontmatter `model: inherit\|flash\|pro`, default `inherit`; swarm workers use the conversation model unless the prompt names another [V subagents.md, swarm.md] | partly stale: pin is possible per agent file |
| engine-agy.md:31-32, shared-hosts.md:154, capabilities:28-29 skill dirs `~/.gemini/config/skills` (IDE) vs `~/.gemini/antigravity-cli/skills` (CLI) | CLI reads `<ws>/.agents/skills` (and parents to repo root), `~/.gemini/config/skills`, `~/.gemini/antigravity-cli/skills`, `~/.gemini/skills`; the App reads only the first two; plugin skills under `~/.gemini/config/plugins/*/skills`; versioned `<pkg>/<version>/SKILL.md` loads one version (`stable` or highest SemVer, 1.5.21) [V skills.md, customization-discovery.md; L changelog] | partly wrong: CLI global dirs are three, capabilities lists two; `~/.agents/skills` is not documented (we only know `.agents/` in workspace and `~/.gemini/config/`) |
| engine-agy.md:32-33 "first skill activation may show a consent prompt" (shared-hosts.md:155) | not found in saved docs [U]; headless cannot answer prompts anyway | unverified |
| shared-engines.md:33 usage `— (docs)`, resume `agy -p --conversation <id>`, session `--conversation <id>`, "dry-run (docs)" | session id is in `init.conversation_id`; usage in `result.usage` and per-step [V cli-headless.md]; live probe of surface done, run not done | stale (receipt and session now known) |
| shared-engines.md:52 "Antigravity = Gemini lineage, the third vote" | Antigravity also serves Claude Sonnet 5.5 / Opus 5.5 (Pro and up) [V models.md]: lineage depends on `--model`; a Claude model via agy is not an independent Gemini vote | missing |
| shared-hosts.md:70 "✅ `agy -p` (flags thin)" | flags are no longer thin (output/input format, json-schema, mode, settings, add-dir, effort, sandbox, remote) [L] | stale |
| shared-hosts.md:151-154 "documented headless surface … probe `--help`" | correct; now probed on 1.5.21 | still true |
| shared-hosts.md:99, strategy-team.md:21 team via `invoke_subagent` + `send_message`, "no shared task list" | `/swarm` and `/teamwork` add a shared message board, verifier, `@monitor` [V swarm.md, teamwork.md]; `/swarm board` cannot be opened headless (1.5.x fix) | stale/missing |
| strategy-loop.md:75 Stop hook `decision:"continue"` re-feeds; `/schedule` covers cron | Stop hook confirmed (`continuationActive` guard field) [V hooks.md]; `/schedule` is conversation-scoped, not for standing jobs (use sidecars/automation) [V commands-schedule.md]; `/goal` = no-premature-stop mode, no iteration cap [V commands-goal.md] | still true; `/goal` missing |
| shared-model-catalog.md:93 `opencode / agy · gemini-3.8-flash` | agy slugs `gemini-3.8-flash-high` / `-medium` only (no low, no xhigh) [V cli-headless.md]; Enterprise plan only [V models.md] | still true, add slugs and plan gate |
| shared-model-catalog.md:128 "Antigravity … rosters unverified locally" | local roster = Hydrogen low/medium/high/xhigh [L, this account]; full docs roster above | resolved |
| board:178 resume `agy -p --conversation {id} "<nudge>"` | valid | still true |
| board:208 `session: "none"`, `receipt: "none"` | init event carries `conversation_id`; result carries `usage` [V] | stale |
| board:208 argv passes `{spec_text}` as argv, no `--mode` | headless default is `auto`/`default` by account, so the lane's approval posture is unpinned [V cli-headless.md] | missing (add `--mode`) |
| capabilities:61 ENGINES includes `agy` | binary name `agy`; subcommands `agent|agents`, `models`, `plugin(s)`, `mcp`, `conversations`, `acp`, `remote-control`, `update` [L] | still true |

## Proposed engine-agy.md
```markdown
# Antigravity CLI (`agy -p`) — engine block

Purpose: Provide the documented headless surface and CI auth for Antigravity (Gemini lineage) lanes.

Read when:
- A dispatch shells out to `agy`, or a cross-lineage panel needs the Gemini vote.

Skip when:
- No Antigravity lane is planned.

Inputs:
- The brief, cwd, model slug, effort, output format, and a conversation id for resume.

Produces:
- A stream-json lane with a pinned mode, a usage receipt and a resumable conversation.

Probed live on agy 1.5.21, docs-verified 2026-12-01 (antigravity.google/docs/cli/headless, /cli/reference).

```bash
cd /path/to/repo && agy -p --model <slug> --mode accept-edits --output-format stream-json \
  --print-timeout 30m "$(cat spec.md)" > events.jsonl      # there is NO --cwd: set the process cwd
agy -p --conversation <id> --output-format stream-json "<nudge>"   # -r/--resume alias; -c = last
```
- Model slug = model + effort, from `agy models` (this account: `gemini-4-hydrogen-{low,medium,high,xhigh}`;
  others need a plan: Neon/Carbon Pro+, Argon/3.x Flash/3.1 Pro Enterprise). `--effort low..max` exists but
  only where the model publishes that level; `gemini-pro-orchestrator` (planner+executor) ignores it.
  Unknown `--model` exits 1 (no silent fallback); unknown `--conversation` exits non-zero (1.5.20+).
- Pin `--mode accept-edits|auto|plan` (unpinned headless runs default to `auto` where available, else
  `default`, where shell commands are soft-denied with exit 0). Never `--dangerously-skip-permissions`;
  grant scoped `permissions.allow` rules via `--settings '<json|file>'` (per-run, never saved).
- Other flags: `--add-dir` (repeatable), `--agent`, `--sandbox`, `--json-schema` (→ `structured_output`),
  `--disable-slash-commands`, `--input-format stream-json` (needs stream-json output; one
  `{"event":"user","message":{"content":"…"}}` per stdin line; close stdin to end) = a warm multi-turn lane.
- `--print-timeout` default `0s` = no limit: always set one. On expiry exit 3, `finished_reason:
  "print_timeout"`. Result `status` ∈ SUCCESS ERROR CANCELED INTERRUPTED INVALID WAITING RUNNING; the
  `result` event carries `conversation_id` and `usage` (input, output, thinking, cache_read, total — the
  board receipt). Counters are cumulative per session in input-stream mode.
- CI auth: `modelProvider: "gemini"` in `~/.gemini/antigravity-cli/settings.json` + `GEMINI_API_KEY`
  (the key alone does nothing; Remote Control/`--remote-agent` are off with a key).
- Interactive `agy` is orchestration-strong (async subagents to depth 10, `send_message`, per-subagent
  worktree `branch`). Custom agent files take `model: inherit|flash|pro` (default `inherit`) for tiering.
  Its own `/swarm /teamwork /boost /run-workflow` are interactive, quota-heavy and not driven from `-p`
  — do not nest them under an orchestrate lane. Hooks (`hooks.json`): Stop `decision:"continue"`;
  PostToolUse `overwriteResult` (1.5.21) can redact tool output. Skills: `<ws>/.agents/skills`,
  `~/.gemini/config/skills`, `~/.gemini/antigravity-cli/skills`, `~/.gemini/skills`.
```
Length check: the draft body is 39 lines against 33 current (limit 46); section headers unchanged.

## Feature proposals table
Overlap column: **O** = Antigravity does what orchestrate does. Treatment: delegate (let Antigravity do it inside one lane) · wrap (use as an engine feature) · ignore.
| Capability (doc) | What orchestrate does today | Proposal | Value | Effort | Risk |
|---|---|---|---|---|---|
| Fix `--cwd` in launch template ([cli-reference](antigravity-docs/cli-reference.md)) | board:208, :221 pass `--cwd {repo}` | Drop it; have the wrapper `cd {repo}` (add `--add-dir` only for extras) | Unblocks every agy `board launch` | S | none; verify with a dry run |
| Pin headless mode ([cli-modes](antigravity-docs/cli-modes.md), [cli-headless](antigravity-docs/cli-headless.md)) | no mode flag; default drifts by account | Add `--mode accept-edits` to the template; document soft-deny trap (shell asks → denied, exit 0, "success" with no work) and detect via empty tool steps | Prevents silent no-op lanes | S | `auto` not on enterprise; accept-edits blocks shell until allow rules exist |
| Usage receipt from `result.usage` ([cli-headless](antigravity-docs/cli-headless.md)) | `receipt: none` | New receipt `agy-usage`: last `result` event, sum tokens (thinking and cache_read separate) | Cost/speed receipts on par with codex/claude | S | cumulative-session counters in stdin mode |
| Session id from stream ([cli-headless](antigravity-docs/cli-headless.md)) | `session: none` | `session: stream` from `init.conversation_id`; resume via `--conversation` | Resume and nudge work for agy lanes | S | none |
| Per-run settings ([cli-reference](antigravity-docs/cli-reference.md)) `--settings` | none | `board launch --extra` template for `--settings '{"permissions":{"allow":[…]}}'` scoped to the lane's commands | Lane permission rules without touching global settings | S | `--settings` is in `agy --help` [L] but missing from the docs flag table; schema = settings.json keys |
| `--json-schema` returns ([cli-headless](antigravity-docs/cli-headless.md)) | review gate parses text | Optional `structured_output` for reviewer/verdict lanes | Reliable machine verdicts | M | schema support per model unverified |
| stream-json multi-turn persistent lane ([cli-headless](antigravity-docs/cli-headless.md)) | nudges restart a process (`--conversation`) | Offer a warm lane: long-lived `agy` fed via FIFO, wait for `result` per turn | Faster nudges, no restart cost | M | session stays open until stdin closes; hang risk; reap needed |
| Model slug roster ([models](antigravity-docs/models.md)) | catalog lists `gemini-3.8-flash` only | Add `agy models` probe to `capabilities`; catalog rows per slug+effort and plan gate | Right slug per account | S | roster differs per plan |
| Claude models via agy ([models](antigravity-docs/models.md)) | agy = Gemini vote | Mark Claude-via-agy as non-independent in panels | Avoids a fake extra lineage | S | none |
| Subagent `model:` tiers ([subagents](antigravity-docs/subagents.md)) | "inherit only" | Update routing note; allow `flash`/`pro` agent files for tier split | Tier separation inside agy host | S | `flash\|pro` map to unknown slugs [U] |
| PostToolUse `overwriteResult` ([hooks](antigravity-docs/hooks.md), changelog 1.5.21) | none | Optional redaction/trim hook for noisy tool output in agy lanes | Smaller context | M | docs still say PostToolUse returns `{}` (stale vs changelog) |
| Stop hook + `/goal` ([commands-goal](antigravity-docs/commands-goal.md), [hooks](antigravity-docs/hooks.md)) **O** | strategy-loop uses Stop hook | Wrap: document `/goal` as the loop primitive on agy host | Native no-premature-stop | S | no iteration cap, so set `--print-timeout` |
| `/swarm` ([swarm](antigravity-docs/swarm.md)) **O** | `team`, fleet | Ignore as lane content; allow as a single lane's internal choice only if brief says so | Avoids double orchestration | S | quota burn; `/swarm board` unavailable headless |
| `/teamwork` ([teamwork](antigravity-docs/teamwork.md)) **O**, paid plans | team/staged review | Ignore (delegate only on user request) | — | S | opaque roles, quota |
| `/boost` ([boost](antigravity-docs/boost.md)) **O**, paid | advisor / adversarial planning | Ignore; optional "hard bug" delegate lane | Deep reasoning on one lane | S | quota; not scriptable headless [U] |
| `/run-workflow` dynamic workflows ([dynamic-workflows](antigravity-docs/dynamic-workflows.md)) **O** | workflow strategy (Claude-only) | Wrap later: agent-authored Python fan-out with JSON-schema results | Parallel review without our host | L | App/CLI only; approval prompt unless permission preset allows |
| `/schedule` ([commands-schedule](antigravity-docs/commands-schedule.md)) **O** | loop interval triggers | Keep as noted; conversation-scoped only | — | S | dies with session |
| Orchestrator planner/executor ([models](antigravity-docs/models.md)) **O** | role routing | Treat `gemini-pro-orchestrator` as a single "planner+executor" worker; never also assign planner role; effort not adjustable | Cheap plan+do lane | S | Enterprise pins Carbon+Hydrogen High |
| Remote agents / remote control ([remote-agents](antigravity-docs/remote-agents.md), [remote-control](antigravity-docs/remote-control.md)) | none | Ignore for lanes; mention `--remote-agent` as unsuitable (no API-key mode, Pro/Ultra personal accounts) | — | S | rolling out |
| ACP server `agy acp` ([cli-acp](antigravity-docs/cli-acp.md)) | none | Ignore now; possible structured driver later (JSON-RPC over stdio, ties to nonexistent permissions UI) | Richer control than stdout parsing | L | young protocol, subagent approval stalls fixed only in 1.5.x |
| Sandbox / permission rules ([sandbox](antigravity-docs/sandbox.md), [permissions](antigravity-docs/permissions.md)) | `--sandbox` unset | Offer `--sandbox` plus `permissions.allow` per lane in review/read-only postures | Lane containment on macOS/Linux | S | no effect where sandbox unavailable |
| Unknown-id / timeout exit codes | board treats nonzero generically | Map 1 (error/unknown model), 2 (stream protocol), 3 (print timeout) in lane diagnostics | Faster triage | S | none |

## Gaps
- Not run: any prompt (forbidden). So stream-json event shapes, `finished_reason`, exit codes, `--settings` JSON schema, effort-vs-slug precedence and subagent `flash|pro` slug mapping are docs/changelog only [V], not [L].
- `agy --help` lists `--settings` but the docs flag tables (cli-reference.md, cli-headless.md) omit it; hooks.md PostToolUse says output `{}` while changelog 1.5.21 adds `overwriteResult`; docs lag the binary.
- Docs mention a first-run skill consent prompt nowhere; the claim in our files is unverified.
- `~/.agents/skills` (brief suspect) is not documented; documented root is `<workspace>/.agents/skills` and `~/.gemini/…` dirs.
- Model quality/price numbers for the Gemini 4 line are out of scope here; this file covers CLI plumbing and roster only. This account sees Hydrogen only, so Neon/Carbon/Argon slugs are docs-only.
- Changelog dates are not in `agy changelog` output; version-to-date mapping unknown.
- Firecrawl bulk scrape replaced by curl of the same `.md` URLs; `maxAge 0` equivalent (live fetch).
