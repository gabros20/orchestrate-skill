# Synthesis — Google / Antigravity refresh, 2026-12-01

Trigger: **new-model**. The Gemini 4 family appeared in the Antigravity docs: Neon, Carbon, Hydrogen and Argon, plus the Orchestrator pair. The local `agy` is 1.5.21, while the adapter was docs-verified on 2026-09-16.

Scope: Google models and the Antigravity CLI only. All lanes returned: 1, 2, 3, 4, 5, 7, 8 and 10. Lane 5 (Reddit/HN) found Reddit RSS blocked and used search snippets, so its coverage is thin. Grades are [V] vendor, [B] independent benchmark, [P] practitioner and [L] local probe; the source file and section are in each lane file.

**Final gate:** ran, Opus, fresh context (`.orchestrate/review-task9-final-r1.md`). r1 failed on wording only: 4 mismatches, 2 unsupported, 2 grade errors and 3 overclaims, plus 8 low. No number was wrong. r2 passed after the fixes (`review-task9-final-r2.md`). All 18 findings were applied, except two: #5 (lane numbers per catalog cell; the catalog traces through this file's Lane column, as the 10-13 catalog did) and #17 (no change needed).

## Changes vs catalog

| Row | Old → new | Grade | Lane |
|---|---|---|---|
| Index versions | AA II v4.3.2 / CAI v1.5 → **II v5.0.2 / CAI v2.1**, which are re-based (Opus 5.5 max CAI 66 → 58.2). New Google cells carry v5 numbers tagged `v5`. Old rows keep v4.3.2 until a sweep. **Compare like with like.** | [B] | 3, 7 |
| Gemini 4 Neon | absent → new row. `agy` slugs `gemini-4-neon-{low,medium,high,xhigh}` on Pro/Ultra/Enterprise; API `gemini-4-neon` at $3 / $15 (cache $0.15). II v5 61.5 xhigh ($6.44) · 59.8 high ($3.74) · 54.9 medium ($1.90). CAI v2.1 **58.6 xhigh at $6.86/task, #1**, 0/966 attempts fell back. Context: 1,048,576 on the API, but **"up to 512K" in Antigravity** | [V] [B] | 1, 3, 7, 8 |
| Gemini 4 Hydrogen | absent → new row. `gemini-4-hydrogen-{low..xhigh}`, the **only Gemini 4 model on every Antigravity plan, and the only one this account lists** [L]. $1.50 / $7.50, free API tier. II v5 54.1 xhigh ($3.16) · 51.0 high ($1.87) · 26.9 low. CAI v2.1 52.3 xhigh at $4.45, taking 405 steps per task | [V] [B] [L] | 1, 2, 3, 7 |
| Gemini 4 Carbon | absent → "not placed". $4 / $20 from 2026-12-01 ($2 / $10 intro until 11-30); no xhigh. II v5 60.1 high ($7.76) · 58.4 medium ($6.59). CAI v2.1 55.5 high at $9.75; AA does not state the price basis (lanes 3 and 7 disagree), so treat the $ as ±2×. **Dominated by Neon** on II, CAI and Vals. tbench 64.55 is within the CI of the leaders | [V] [B] | 1, 3, 7 |
| Gemini 4 Argon | "Watch: AA 53 high at $1.99, CAI 63.8" → **"not placed: dominated"**. $4 / $20 from 12-01. II v5 50.5 high ($7.06). CAI v2.1 45.5 at $9.46. Its "no harness here" note is stale: opencode and OpenRouter run it [L] | [V] [B] [L] | 1, 3, 8 |
| `opencode / agy · gemini-3.8-flash` | Status → **previous generation**; Google names Hydrogen as the upgrade. Price stays $0.75 / $3.75 until 12-31, then **$1.50 / $7.50 from 2027-01-01**. AA v5 no longer lists it on the leaderboard (II page 30.7 high, $3.02). TB 4.1 is 18.2, unusable for terminal loops. In `agy` it is **Enterprise-only**. The Zen 2× note is unconfirmed: opencode metadata shows first-party price, which is metadata, not billing | [V] [B] [L] | 1, 3, 7, 8 |
| Gemini 3.7 Flash | (not in catalog) → retired from AI Studio; API calls auto-route to 3.8 | [V] | 1 |
| Gemini 3.6 Flash, 3.1 Pro | (not in catalog) → not placed. 3.1 Pro is still preview at $2 / $12 (≤200K) and is the only one with a long-context tier. Both are Enterprise-only in `agy` | [V] | 1 |
| Antigravity Orchestrator | absent → Watch. `gemini-pro-orchestrator-neon` (Pro/Ultra: Neon or Carbon or Opus 5.5 planner; Hydrogen, Neon or Sonnet 5.5 executor) and `gemini-pro-orchestrator` (Enterprise: Carbon High + Hydrogen High). Its effort is **not adjustable** with `--effort`. Vendor claim: "near-Carbon task success … 24% less quota, 19% faster". No independent benchmark | [V] | 1, 10 |
| Claude in Antigravity | absent → note. Opus 5.5 and Sonnet 5.5 (thinking) are served through `agy` on non-trial Pro, Ultra and Enterprise. **This is not a Gemini vote:** a panel must not count it as another lineage | [V] | 1, 10 |
| Role: long-horizon worker · frontier | `claude · opus-5-5 · xhigh, or codex · gpt-6-astra · xhigh` → add **`agy · gemini-4-neon · xhigh` (Pro/Ultra plan)**. CAI v2.1 58.6 at $6.86, against Opus 5.5 max 58.2 at $12.61 and Fable 5.2 high 58.2 at $7.51; that is within the CI at about 0.55× the Opus cost. Practitioners: "Opus-class, faster, more verbose" [P, 8 posts]; it stops early on under-specified tasks [P, lane 5]. The board default is **unchanged** because the model is plan-gated and absent on most installs | [B] [P] | 3, 4, 7, 8 |
| Role: peer (other lineage) | `codex · gpt-6.1-sol · high; kimi · k3 · max` → add **`agy · gemini-4-hydrogen · high`** (every plan, including free), or `gemini-4-neon · high` where the plan has it; `opencode · opencode/gemini-4-neon · high` runs Neon here off-plan. Lane 5: Gemini self-review in the same context is over-optimistic, so give it fresh context | [V] [B] [L] [P] | 1, 2, 5, 7 |
| Role: architect / reviewer / long-context reader / vision | **unchanged**. Neon as a final reviewer is contested (10 of 72 architecture claims wrong [U, relayed via a promotional account]). For long context, Google's GraphWalks (Neon 95.2 (Neon card) vs Opus 66.8 (Carbon card), vendor-run) contradicts AA's MLCR (Neon xhigh 0.317 vs Fable max 0.439) → recorded as a conflict, and the pick does not move. For computer use, Google's own OSWorld-2.1 has Opus 5.5 ahead of Carbon (87.2 vs 81.5) | [V] [B] [P] | 1, 3, 4 |
| Effort: Gemini 4 | new. **Neon**: knee high, peak xhigh (+1.7 II for 1.72×; xhigh only for long agent loops, where it leads CAI). **Hydrogen**: knee high, **never low or medium** for agent or tool loops (TB 4.1 6.6 / 28.3); xhigh adds nothing on TB. **Carbon**: medium (low costs more than medium). Defaults differ by surface: the API defaults to high (medium for Carbon), Antigravity docs say medium → **pass the effort explicitly** | [B] [V] | 1, 7 |
| `engine-agy.md` and board `ENGINES["agy"]` | **`--cwd` does not exist**, so every agy `board launch` failed before the model ran [L]. The wrapper already `cd`s into the repo, so the fix is to drop the flag. Other stale points: `--print-timeout` defaults to 0s (no limit), not 5m, and a timeout exits 3. `--effort` now takes low…max. Headless defaults to `auto` mode where available, otherwise `default`, which soft-denies shell with exit 0. A `--mode` flag exists. The model slug carries the effort. stream-json `init` and `result` carry `conversation_id` and `usage`, so `session: none` / `receipt: none` can become real values. An unknown `--conversation` or `--model` exits non-zero. Subagents take `model: inherit\|flash\|pro` | [L] [V] | 10 |
| Controller probe (2026-12-01, 3 one-line prompts on free Hydrogen quota) | **`-p` takes the prompt as its value**: `agy -p --model x "…"` exits 2 ("-p took \"--model\" as its prompt"). So the old template and the RESUME line were broken twice over. The brief on stdin with no `-p` runs print mode. A base id + `--effort` works (`init.model` = `gemini-4-hydrogen`). **A suffixed slug + a different `--effort` is refused** ("conflicts with --effort=low"). stream-json confirmed: `init` → `step_update` → `result{conversation_id,status,response,num_turns,usage,duration_seconds}` | [L] | controller |
| Cursor → Grok Build (added after the gate, 2026-12-01; own fact-check: r1 had 4 medium and 6 low findings; r2 passed with 2 low left, both fixed) | The Cursor app became the Grok Build Agents Window (announced 2026-11-30: the-decoder.com/spacexsi-absorbs-cursor-into-grok-build…, explainx.ai/blog/cursor-becomes-grok-build-desktop-rebrand-november-2026, x.com/build/status/2127470300136964424 [P, press]; cursor.com/changelog now redirects to grok.com/product/build [L]). The new `grok` 2.x CLI on the unified channel runs Cursor's harness under the Grok TUI and serves third-party models. The legacy Cursor CLI still installs. Installed locally: grok 2.0.6 [unified] [L]. Launch flags are unchanged on `--help` [L]. `--no-auto-update` is accepted by 1.0.97 and 2.0.6 [L]. Docs are saved in `grok-build-docs/`. **Live probe** (2.0.6, one prompt): the board launch line and the `grok usage` receipt work unchanged. Grok 4.7 ignores `--reasoning-effort` with a warning. Usage names it `grok-4.7`. This account's `grok models` lists only `grok-4.7` | [V] [L] | controller |
| Gemini 4 tier map (user request, after the gates) | The catalog matrix gains Carbon and Argon rows (not placed) and a tier map. Neon sits at the Fable 5.2 high / Opus 5.5 max level (CAI v2.1 58.6 vs 58.2 / 58.2). Carbon sits at the Sonnet 5.5 max level on agent work (CAI 55.5 vs 56.3, TB 4.0 63.1 vs 64.1, WebDev 1769 vs 1773, Vals 68.8 vs 69.5; II 60.1 vs 54.7). Google's cards pit Hydrogen against Sonnet 5.5 and Terra; independently it sits below Sonnet max (CAI 52.3). Argon is the efficient tier under Carbon (CAI 45.5, II 50.5). Terra has no independent data | [B] [V] | 1, 3, 7 |
| Non-Google generations (out of scope, flagged) | Fable 5.2 (now the `fable` alias), GPT-6.2 Astra / Sol and GPT-6.1 Terra exist. Codex labels GPT-6 Astra and 6.1 Sol "Previous generation", and gpt-5.6-sol/-terra retire 2026-12-23. **A full sweep is due:** board `CATALOG` defaults still name gpt-6.1-sol / gpt-6-astra / fable-5-1 | [L] [B] [V] | 2, 3 |

## Role picks (Google rows only)

| Role | Pick | Why |
|---|---|---|
| long-horizon worker, frontier | `agy · gemini-4-neon · xhigh` as a co-pick when the plan has it | Top of CAI v2.1 within the CI, at 0.55× the Opus 5.5 max cost and 0.91× Fable 5.2 high. Verbose output: budget tokens and review for cleanliness |
| peer (Gemini lineage) | `agy · gemini-4-hydrogen · high` (any plan); `gemini-4-neon · high` (Pro/Ultra) | Hydrogen is the only Gemini 4 model agy lists on this account (II v5 51.0 at $1.87). Neon high scores higher (II v5 59.8) and runs here through `opencode · opencode/gemini-4-neon · high`, but CAI measured Gemini only in agy. A distinct lineage for panels |
| cheap / mechanical, standard worker | **no Gemini pick** | GPT-6.2 Sol in Codex dominates on cost: CAI 49.8 at $0.90 vs Hydrogen xhigh 52.3 at $4.45 |
| architect, reviewer, long-context reader, vision | no Gemini pick | Contested or conflicting evidence (see the table above) |
| not placed | Carbon, Argon, 3.x Flash, 3.1 Pro | Dominated, superseded, or Enterprise-only preview |
| watch | Orchestrator (Neon), Neon as a planner | Vendor claims and practitioner role-split posts only; no independent pair benchmark |

## Antigravity features: what orchestrate does with them (lane 10)

**Ship now (S):**
- Drop `--cwd`, and move the brief to stdin, because `-p` takes the prompt as its value.
- Refuse an effort-suffixed slug, so lanes use the base id + `--effort`.
- Pin `--mode accept-edits`, the same posture as the Claude template's `acceptEdits`. `accept-edits` itself still soft-denies shell with exit 0, so a lane that must run commands needs `--extra --mode auto` (personal accounts only) or `--settings` allow rules.
- Add the `agy-log` receipt and `stream` session (from `init`/`result`).
- Refuse an effort outside low…max.
- Correct the timeout and exit-code notes, the effort-in-slug note, and the subagent `model:` tiers.
- Mark Claude-via-agy as non-independent.

**Later (M/L):**
- `--json-schema` verdicts for reviewer lanes.
- A warm multi-turn stdin lane.
- PostToolUse `overwriteResult` trimming.
- `/run-workflow` wrapping.
- An ACP driver.

**Overlaps:**
- **`/swarm`, `/teamwork`, `/boost`:** ignore. They are double orchestration and burn quota.
- **Orchestrator:** treat it as one planner+executor worker.
- **`/goal`:** the loop primitive on an agy host.

## Gaps

- **Not run, docs only:** the `--settings` schema, the `flash|pro` subagent mapping, the timeout exit code 3, and the soft-deny-exit-0 path. The slug/effort precedence and the stream-json shapes were probed by the controller.
- **No independent data for:**
  - the Orchestrator pair;
  - computer use or long context for Gemini 4;
  - Gemini 4 in the opencode or Pi harnesses (CAI measured only the Antigravity harness);
  - per-model API rate limits;
  - Hydrogen batch prices.
- **xrelay is broken** (X changed its markup), so lane 4 fell back to Firecrawl search over x.com: no follower counts and no reply reads. Re-run once `x-relay-mcp` is upgraded; the queries are in `.orchestrate/raw/x-queries-1.txt`.
- **Local CLIs broken:**
  - `grok` and `cursor-agent` are dangling symlinks;
  - `pi` is not installed;
  - the Homebrew `codex` fails with ENOENT.

  Reinstalling needs the user's OK.
- **Neon's context window** is 512K in Antigravity vs 1M on the API. It was not probed, so the harness value (512K) goes in the matrix.
