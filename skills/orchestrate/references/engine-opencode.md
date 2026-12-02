# opencode (`opencode run`) — engine block

Purpose: Provide the verified launch, session, receipt and delegation facts for opencode lanes.

Read when:
- A dispatch shells out to `opencode run`, or opencode is the controller host.

Skip when:
- No opencode lane is planned.

Inputs:
- The brief (attached with `-f`), `provider/model`, variant, agent name, and output path.

Produces:
- A raw-JSON event lane, resumable by session id, with `opencode stats` receipts.

Live-verified 2026-09-16, opencode 1.18.27; model registry re-read 2026-12-01 (1.18.27).

```bash
opencode run -f spec.md "Execute the attached brief." --model <provider/model> --variant high \
  --agent worker --format json > events.jsonl
opencode run -s <session> "<nudge>"            # resume by id (-c continues "last" — cwd-scoped); --fork branches it
opencode stats --days 1 --models               # token/cost receipts; opencode export <id> --sanitize = audit JSON
```
- `--format json` streams raw JSON events; `--variant` = provider-specific reasoning effort
  (high/max/minimal); `--auto` auto-approves permissions (dangerous — leave off); `--attach
  <server-url>`, `--dir`, `--share`.
- Model ids (registry re-read 2026-12-01 after `opencode models --refresh`; listed ≠ entitled — the
  credentials decide): the economy worker is `opencode/glm-5.3-flash --variant max` ($0.15/$0.50, CAI v2.1
  38.5) or `opencode/deepseek-v4.1-flash --variant max`; the Kimi peer is `opencode-go/kimi-k3.1-pro`
  (variants `low|high|max`); `opencode/claude-fable-5-2`, `opencode/gpt-6.2-astra`, `opencode/gpt-6.2-sol`;
  GPT-6.1 Terra only as `openrouter/openai/gpt-6.1-terra`. `opencode-go/mimo-v2.6-pro` has no variants
  (no effort control). Refresh first — the first `opencode models` after idle can serve a stale cache.
- In-session delegation is synchronous — for N-way parallelism run N `opencode run` processes in
  separate worktrees, or drive `opencode serve` (REST) / `opencode acp` (ACP) from the controller.
- `.opencode/agents/*.md` pin model + granular permissions per agent (`opencode agent create/list`);
  `opencode mcp add|list|auth` manages MCP clients; `opencode pr <n>` / `opencode github` is a
  built-in PR lane. Its `question` tool gives structured ask-user in interactive runs only; skills
  are invoked via its `skill` tool (no slash form).
