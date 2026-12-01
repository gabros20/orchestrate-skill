# Antigravity CLI (`agy`) — engine block

Purpose: Provide the headless surface and CI auth for Antigravity (Gemini lineage) lanes.

Read when:
- A dispatch shells out to `agy`, or a cross-lineage panel needs the Gemini vote.

Skip when:
- No Antigravity lane is planned.

Inputs:
- The brief, cwd, base model id, effort, output format, and a conversation id for resume.

Produces:
- A stream-json lane with a pinned mode, a usage receipt and a resumable conversation.

Live-verified 2026-12-01 on agy 1.5.21 (three one-line prompts) and docs (antigravity.google/docs/cli/headless,
/cli/reference, /models).

```bash
cd /path/to/repo && agy --model gemini-4-neon --effort high --mode accept-edits --print-timeout 60m \
  --output-format stream-json < spec.md > events.jsonl          # there is NO --cwd: the process cwd is the repo
agy --conversation <id> --output-format stream-json -p "<nudge>"  # -r/--resume alias; -c = last
```
- **`-p` takes the prompt as its value**: `agy -p --model x "…"` runs `--model` as the prompt and exits 2.
  Put `-p "<prompt>"` last, or feed the brief on stdin with no `-p` (what `board launch` does).
- **Model = base id + `--effort`** (`gemini-4-neon` + `xhigh`). `agy models` prints effort-suffixed slugs
  (`gemini-4-neon-xhigh`); a slug alone also works, but a slug plus a different `--effort` is refused as a
  conflict. Levels per model: Neon/Hydrogen low–xhigh, Carbon low–high, Argon/3.x Flash medium–high. The
  roster is plan-gated — probe `agy models` (Free/Plus: Hydrogen only; Neon/Carbon/Orchestrator: paid Pro/Ultra/Enterprise;
  Argon/3.x Flash/3.1 Pro: Enterprise). Unknown `--model` or `--conversation` exits non-zero, no fallback.
- `gemini-pro-orchestrator[-neon]` (planner + executor in one turn) takes no effort (`/effort` refuses it; whether
  headless `--effort` is ignored or refused is unprobed — the board always passes one); Opus/Sonnet 5.5 are
  also served through agy — a Claude model here is NOT a Gemini vote.
- **Pin `--mode accept-edits|auto|plan`.** Unpinned headless runs use `auto` where available (not on business
  accounts), else `default`. In `default` AND in `accept-edits` (the board's pin) shell commands are
  soft-denied: the run "succeeds" with exit 0 and names the tool on stderr — check the log for tool steps
  before trusting a build lane. Lanes that must run tests: `--extra --mode auto` (personal accounts; last
  `--mode` wins is unverified) or `--settings '{"permissions":{"allow":["command(regex:npm (test|run lint))"]}}'`
  (per run, never saved). Never
  `--dangerously-skip-permissions`; `--sandbox` = OS terminal sandbox, no effect where unavailable.
- `--print-timeout` defaults to `0s` = no limit — always set one; expiry exits 3.
- stream-json: `init` (conversation_id, model, cwd, tools, permission_mode) → `step_update` (step_type,
  state, tool_info, subagent_info, usage) → `result` (status SUCCESS|ERROR|CANCELED|INTERRUPTED|INVALID|
  WAITING|RUNNING, response, num_turns, usage: input/output/thinking/cache_read/total) — the board receipt
  and session. `--json-schema` adds `structured_output`. `--input-format stream-json` = a warm multi-turn
  lane (one `{"event":"user","message":{"content":"…"}}` per stdin line; close stdin to end; counters cumulative).
- CI auth: `modelProvider: "gemini"` in `~/.gemini/antigravity-cli/settings.json` + `GEMINI_API_KEY` (the
  key alone does nothing); billed at API price, Remote Control and `--remote-agent` are off.
- Interactive `agy` is orchestration-strong (async subagents to depth 10, `send_message`, per-subagent
  worktrees); custom agent files take `model: inherit|flash|pro` for tiering. Its `/swarm`, `/teamwork`,
  `/boost` and `/run-workflow` are interactive and quota-heavy — never nest them under a lane. Skills: CLI
  reads `<ws>/.agents/skills`, `~/.gemini/config/skills`, `~/.gemini/antigravity-cli/skills`, `~/.gemini/skills`.
