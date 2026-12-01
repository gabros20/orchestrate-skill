# Cursor (`cursor-agent -p`) — engine block (legacy)

Purpose: Provide the headless launch and containment facts for legacy Cursor CLI lanes.

**Legacy since the Grok Build rebrand (announced 2026-11-30 per press).** Cursor became Grok Build: the desktop app is the Grok Build Agents Window, and the
new Grok Build CLI (`grok` 2.x) runs Cursor's agent harness under the Grok TUI. Prefer `engine=grok`
(`engine-grok.md`). The old CLI stays on its channel (`cursor-agent update --channel cursor`); 2026.12.01 still
installs, and its `--api-key` also reads `GROK_BUILD_API_KEY`.

Read when:
- A dispatch shells out to `cursor-agent`, or Cursor is the controller host.

Skip when:
- No Cursor lane is planned.

Inputs:
- The brief as a spec file, model, worktree name, trust posture, and output path.

Produces:
- A stream-json lane in its own worktree; human gates handled outside bare `-p`.

Docs-verified 2026-09-16; launch flags re-read in `--help` 2026-12-01 on 2026.12.01-2cce722. Once the unified CLI
is installed, `agent` runs grok 2.x and the legacy CLI is reachable only as `cursor-agent`. Probe `cursor-agent --help` before
scripting.

```bash
cursor-agent -p --model <id> --output-format stream-json --stream-partial-output \
  --worktree lane-N "$(cat spec.md)" > events.jsonl
cursor-agent -p --resume <chatId> "<nudge>"     # resume by id (create-chat mints one); --continue = latest
# ACP (`cursor-agent acp`) for real blocking asks — not in 2026.12.01 --help, unverified
```
- Headless GOTCHA (recorded 2026-08): in bare `-p` the ask-user tool auto-received "skipped by
  user". Docs now show `-p --mode plan|ask` with presented questions — **re-verify live** before
  dropping the ACP workaround; until then anything human-gated runs through ACP or interactively.
- Untrusted workspaces fail closed without `--trust`/`--force` (`--force`/`--yolo` = one alias pair
  force-allowing commands unless denied; `--trust` and `--approve-mcps` are separate — leave all off). `--worktree-base` picks the base ref;
  `cursor-agent persist [attach]` reconnects to a background agent.
- As CONTROLLER: `.cursor/agents/*.md` subagents give parallel + background dispatch with per-agent
  `model:` (depth 1); custom slash commands don't work in the CLI — invoke the skill.
