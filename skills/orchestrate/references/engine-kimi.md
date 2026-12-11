# Kimi (`kimi -p`) — engine block

Purpose: Provide the headless launch, model, quota and swarm facts for Kimi Code CLI lanes.

Read when:
- A dispatch shells out to `kimi`, or a panel needs the Moonshot lineage vote.

Skip when:
- No Kimi lane is planned.

Inputs:
- The brief inline, model alias, output format, and the session id for resume.

Produces:
- A stream-json lane on the `auto` permission policy; containment = worktree + diff review.

Live-verified 2026-07-20 (kimi-code 0.28.0); docs-checked 2026-09-16 (0.41.0); model id and price
re-checked 2026-12-01 (vendor docs + opencode registry; local `kimi` 0.28.0 has no provider configured, so
no lane ran) — re-probe `kimi --help` before scripting.

```bash
kimi --version && kimi doctor                 # preflight; not logged in → user runs `kimi login`
cd /path/to/repo && kimi -p "$(cat spec.md)" -m kimi-code/k3.1-pro --output-format stream-json </dev/null > events.jsonl
kimi -S <id> -p "<nudge>"                     # resume by id (-c = most recent, cwd-scoped) — never resume a wedged session
```
- `--output-format text|stream-json` (only with `-p`); no `--cwd` — `cd` first. `-p` forces the
  `auto` permission policy (rejects `--yolo`/`--auto`/`--plan`) — no headless gating exists.
- `-m` is a config alias: the managed plan names it `kimi-code/k3.1-pro`; `kimi-k3.1-pro` works after
  `kimi provider catalog add moonshotai … --default-model kimi-k3.1-pro` [L, lane 8].
- Models: **`kimi-k3.1-pro`** (flagship since 2026-10-23: $2/$10, 1M, open weights;
  `reasoning_effort: low|high|max`, default `max`; CAI v2.1 48.6 at $2.94 in Kimi Code CLI; main
  complaint is subscription limits) replaces `k3` ($3/$15; docs 2026-09-30: 1M on Pro/Allegretto+, 256K
  below; `k3-256k` fixed). No provider here → run it through opencode `opencode-go/kimi-k3.1-pro` · `kimi-for-coding` — now **K2.8 Preview**, upgraded
  in place (up to 1M) · `kimi-for-coding-highspeed` = K2.7 Code HighSpeed (262K, 6× speed at 3×
  quota — not a cheap tier; a misspelled id silently falls back to standard). Over-plan requests
  return **401**, not 403. K3.x also runs inside Claude Code (`ANTHROPIC_BASE_URL=https://api.kimi.ai/coding/`,
  model `kimi-k3.1-pro` — base URL and env unverified [U]) and Codex (custom `~/.codex/models.json`) — vendor-documented routes. Effort
  has NO CLI flag (`/effort`, config overrides, or `KIMI_MODEL_*` env); switching model or effort
  mid-session invalidates the prompt cache.
- Since 0.33 the CLI runs agent-core-v2 by default and the **subagent pool is on by default** —
  instruct workers not to swarm unless intended (nested fan-out multiplies spend). Quota
  exhaustion fails fast since 0.30 (was a silent ~3-min retry); `/usage` remains TUI-only.
- Landmine: malformed tool-call JSON can wedge a session into permanent HTTP 400 loops — kill and
  start a NEW session. State `~/.kimi-code` (`KIMI_CODE_HOME`); CI env `KIMI_CODE_NO_AUTO_UPDATE=1`,
  `KIMI_DISABLE_TELEMETRY=1`. Tool names differ (`FetchURL`, `AgentSwarm`) — never brief with
  Claude names; skills read from `.kimi-code/skills/` + `.agents/skills/`.
