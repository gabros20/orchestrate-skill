# Grok Build (`grok -p`) — engine block

Purpose: Provide the verified launch, session, receipt, model and quirk facts for Grok Build CLI lanes.

Read when:
- A dispatch, resume or receipt involves `grok`.

Skip when:
- The run never shells out to Grok.

Inputs:
- The brief as a prompt file, the cwd, a pre-generated session id, and the output path.

Produces:
- A launch with a known session id, a resumable session, and a `grok usage` receipt.

Live-verified 2026-09-22 on grok 1.0.40; flags re-checked 2026-12-01 on **grok 2.0.6 [unified]** (`--help`,
docs.grok.com/build). Probe `grok --version`, `grok --help` and `grok models` once per session.

**Grok Build CLI (2.x; rebrand announced 2026-11-30 per press — the docs page is undated):** Cursor was folded
into Grok Build. The new `grok` keeps the Grok TUI
and runs Cursor's agent harness underneath, and also answers to `agent`. Install with
`curl -fsSL https://x.ai/cli/unified/install.sh | bash`. From legacy grok 1.0.x use `grok update --channel unified`
(in the docs, not in `update --help`); from the old Cursor CLI use `cursor-agent update --channel grok`. The version starts with `2.` on the unified CLI; the 1.0.x legacy channel
and the legacy Cursor CLI (`engine-cursor.md`) still install. The launch flags below are unchanged on 2.0.6, and
`--no-auto-update` is added in scripts, as the docs advise. **Live probe 2026-12-01 (2.0.6, one prompt):** the exact
board launch line exits 0. The `json` output has `text`, `stopReason`, `sessionId`, `usage` and `modelUsage`.
`grok usage <id>` keeps its shape (`session.totalTokens`, `modelCalls`, `primaryModelId`).

```bash
ID=$(uuidgen)                                  # pin the session id BEFORE launch — no store grep later
grok --no-auto-update --cwd /path/to/repo -m grok-4.7 --reasoning-effort high -s "$ID" \
  --prompt-file spec.md --output-format json > out.json 2> stderr.txt
board dispatch N --agent task-N-grok --model grok-4.7 --engine grok --session "$ID" --log raw/lane-N.json
grok usage "$ID"                               # token/cost receipt per session (or per turn) → board return --tokens
grok -r "$ID" --prompt-file nudge.md           # resume by id (-c = continue "last": cwd-scoped, never from a controller)
grok -w wt-name --prompt-file spec.md          # -w/--worktree: a new git worktree for the session
```
- **Third-party models (2.x):** `/model` lists third-party and open models next to Grok, depending on the plan
  (the docs name Anthropic and Google), billed at the provider's API rate. First-party: Grok 4.7, 4.6 and 4.5,
  and Composer 2.5. Auto is the Grok Build Router: its Agents Window id is `auto-smart`, the CLI id is unverified,
  and it can route to Claude. **Lineage follows `-m`, not the binary:** a third-party model run through `grok` is
  not a Grok vote, and Auto is never one. This account's 2.0.6 `grok models` lists only `grok-4.7` [L].
- Models (`grok models`, 1.0.40): **`grok-4.7`** (default; xAI's frontier model since 2026-09-21,
  500k context, $2/$6 per M in/out under 200k prompt, $4/$12 above) · `grok-4.7-build-fast` (the
  same model on faster serving: about 2× output speed at 2× the price — measured live, one
  turn ≈30k tokens cost $0.034 against $0.021; a latency lane, never a cheap tier) · `grok-4.6` ·
  `grok-4.5`. `grok models` lists what the account sees — run it before pinning; lists drift.
  The 2M-context Grok (`grok-4-1-fast`) was retired 2026-05-15; `grok-4.3` / `grok-4.20` (1M) are
  API-only, not in the CLI. Grok 4.7 is dominated as a worker (AA 46 at $2.73) — peer / speed lane
  (`shared-model-catalog.md`).
- Receipt naming: on 2.0.6 `modelUsage` names **`grok-4.7`**. On 1.0.40 a lane pinned `-m grok-4.7` reported
  **`grok-4.7-build`** (the fast variant: `grok-4.7-build-fast`). That is the same model, not drift — do not pass
  it as `--observed-model`; `-m grok-4.7-build` itself is refused ("unknown model id").
- `--reasoning-effort` (alias `--effort`): **on 2.0.6, Grok 4.7 has no effort levels.** Any value, `max` included,
  is ignored with a warning ("Grok 4.7 has no effort levels") [L]. On 1.0.40 it took `low|medium|high|xhigh` only,
  and `max`/`minimal` were errors. `board launch --engine grok` still refuses `max` up front. Effort for
  third-party models through 2.x is unverified.
- `-p`/`--single` are one flag (both spellings work). `--prompt-file` replaces inline quoting;
  `--json-schema`, `--agents <JSON>` / `--agent <NAME>`, `--no-subagents`, `--max-turns` (the lane
  cap), `--sandbox <PROFILE>` (env `GROK_SANDBOX`), `--permission-mode
  default|acceptEdits|auto|dontAsk|bypassPermissions|plan`, `--allow/--deny`, `--tools` /
  `--disallowed-tools`, `--disable-web-search`, `--rules <RULES>`, `--system-prompt-override`,
  `--fork-session`, `--prompt-json`, `--worktree-ref` (1.0.40 additions).
- `--output-format plain|json|streaming-json|streaming-messages-json`, plus `stream-json` on 2.x (NDJSON: system,
  user, assistant, thinking, tool_call, retry and result lines). `streaming-messages-json` is the Anthropic Messages
  wire format, so one Claude `stream-json` parser serves both engines. On 2.x, `-p` with no prompt reads stdin.
- Approval: `--always-approve` is all-or-nothing — prefer read-only tasks, or babysit.
- Observability: `grok dashboard` (every session incl. subagents), `grok trace <ID>`, `grok export
  <ID>` (Markdown transcript). Sessions on disk: `~/.grok/sessions`. Long-lived modes: `grok agent
  stdio` (ACP) · `headless` · `serve` · `leader`. Custom agent types in `.grok/agents/`; hook
  events (`PreToolUse` … `SubagentStop`, `TaskCompleted`) in `~/.grok/user-settings.json`.
- Host quirk: reads `.claude/` (skills/rules/agents) wholesale — a repo carrying Claude config
  configures Grok too; skills load at session start only.
