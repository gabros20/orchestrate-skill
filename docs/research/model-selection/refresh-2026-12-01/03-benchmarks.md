# Lane 3 — independent benchmarks (Google Gemini 4 family vs incumbents) — fetched 2026-12-01

Grades: [B] independent benchmark · [B-c] single-author community-run · [V] vendor · [L] local · [D] derived by me from cited numbers.
Raw extracts (flight JSON, tables) are in `.orchestrate/raw/t3-*` (agents table: `t3-agents-table.txt`; tbench: `t3-tbench41-table.txt`; Vals: `t3-vals-tables.txt`; ARC: `t3-arc-table.txt`; AA: `t3-aa-models.json`, `t3-aa-agentrows.json`). No screenshots were needed: AA, tbench.ai, Vals, ARC Prize and Scale were server-rendered or embedded flight JSON; LMArena (now arena.ai) is Cloudflare-challenged in headless Chrome, so it was read through Firecrawl (stealth proxy).

## Summary

- **Gemini 4 Neon at xhigh in Antigravity CLI is #1 on AA's Coding Agent Index (CAI) at 58.6, at $6.86/task, 30 min, 177 steps, 0/966 fallback-served attempts** [B, S1]. It is inside noise of Claude Code + Fable 5.2 xhigh (58.5, $15.47, 55/966 fallback-served) and Opus 5.5 max (58.2, $12.61, 77/966). So at equal CAI Neon xhigh costs 0.44–0.54× the Claude rows. Fable 5.2 *high* is the real cost rival: 58.2 at $7.51, 31 min, 55 steps [B, S1].
- **The cheap agent loop is GPT-6.2 Sol in Codex, not Gemini.** Sol xhigh CAI 49.8 at $0.90; high 47.5 at $0.76; medium 45.4 at $0.57 [B, S1]. Hydrogen xhigh (52.3 at $4.45) buys +2.5 CAI points over Sol xhigh for 4.9× the cost; Argon high (45.5 at $9.46) is dominated by every Neon/Carbon/Astra row [B, S1].
- **Carbon is not clearly better than Neon despite 1.33× the price** (4/20 vs 3/15 per MTok) [V, S9]: AA II Neon xhigh 61.5 vs Carbon high 60.1; CAI Neon xhigh 58.6 vs Carbon high 55.5; Vals Index 69.23 vs 68.83; only tbench.ai (Carbon high 64.55±3.2 vs Neon xhigh 61.21±2.9, CIs overlap) and Arena Text (1527 vs 1512) favour Carbon [B]. Carbon's list price doubled on 2026-12-01 ($2/$10 → $4/$20 input/output; Argon too) [V, S9].
- **Terminal work:** tbench.ai 4.1 ranks Claude Code Opus 5.5 / Fable 5.2 max 65.76, Antigravity+Carbon high 64.55, Codex Astra 6.2 max 62.12, Antigravity+Neon xhigh 61.21 — all within ±3 CI [B, S3]. A GitHub Copilot "Copilot Fusion" row leads at 71.21 (multi-model) [B, S3]. Gemini 3.8 / 3.7 Flash score 18.2 / 12.4 in mini-SWE-agent: not usable for terminal loops [B, S3].
- **Vals Index (private proprietary sets, finance/legal/tax/coding): Fable 5.2 70.06, Sonnet 5.5 69.45, Neon 69.23, Carbon 68.83, Opus 5.5 68.70, Argon 67.37, Hydrogen 67.07, Astra 6.2 66.36** — Gemini 4 is competitive on knowledge work at 0.3–0.45× the Opus cost per test ($7.40 vs $24.77) [B, S5].
- **Weak spots for Gemini 4:** AA's long-context benchmark MLCR-AA (Neon xhigh 0.317, Carbon high 0.194, Argon high 0.139 vs Fable max 0.439, Sonnet max 0.417, Astra max 0.394) [B, S1]; BugHunt Hydrogen 28–33/105 [B-c, S12]; no independent computer-use, vision (Arena Vision shows no Gemini 4 row in the top 15), long-horizon (METR) or Fiction.LiveBench data for any Gemini 4 model — see Gaps.
- **Stale boards that cannot move a pick:** Scale SWE-Bench Pro (newest row Muse Spark 1.1, 2026-07-09), SWE-rebench (window 2026-05-15 to 07-01), METR (frozen 2026-09-08; last Google row Gemini 3.1 Pro), Vals SWE-bench Verified/MMMU-Pro (archived) [B].
- **Orchestrator (`gemini-pro-orchestrator[-neon]`): no independent benchmark row anywhere** (AA CAI lists Antigravity CLI with four single models only; tbench, Vals, Arena, BugHunt have none) [B, S1–S5, S12].

## Changes vs catalog (baseline: skills/orchestrate/references/shared-model-catalog.md, 2026-10-13)

| Row | Catalog | Now (2026-12-01) | Grade, source |
|---|---|---|---|
| AA index version | II v4.3.2, CAI v1.5 | **II v5.0.2** (Terminal-Bench 4.1 replaces 4.0; FrontierCode-AA 2.0 regraded; components AA-Briefcase, AutomationBench-AA, TB 4.1, FrontierCode-AA 2.0, Omniscience v1.1, GDP.pdf, HLE-Diamond, CritPt v2 Hard, TB-Science 0.1). **CAI now = FrontierCode 2.0 + SWE-Atlas QnA + Terminal-Bench v4**. Numbers are re-based: Opus 5.5 max CAI 66 → 58.2, II max 58 → 59.1. Do not mix old and new scores. | [B] S1 |
| Incumbent generations | fable-5-1, gpt-6-astra, gpt-6.1-sol | AA/CAI now carry **Fable 5.2** (default-fallback rows), **GPT-6.2 Astra / Sol**, GPT-6.1 Terra; Fable 5.1 and GPT-6 Astra survive as older CAI rows (Fable 5.1 max 52.5 at $11.70; GPT-6 Astra max 53.1 at $7.63) | [B] S1 |
| Gemini 4 Neon | absent | AA II 61.5 xhigh ($6.44) · 59.8 high ($3.74) · 54.9 medium ($1.90) · 44.1 low ($0.88); CAI 58.6 xhigh ($6.86); TB4.1 tbench.ai 61.21 | [B] S1, S3 |
| Gemini 4 Carbon | absent | AA II 60.1 high ($7.76) · 58.4 medium ($6.59) · 54.2 low ($7.19); CAI 55.5 high ($9.75); tbench 64.55 | [B] S1, S3 |
| Gemini 4 Hydrogen | absent | AA II 54.1 xhigh ($3.16) · 51.0 high ($1.87) · 41.1 medium · 26.9 low; CAI 52.3 xhigh ($4.45, 405 steps); tbench 56.36 | [B] S1, S3 |
| Gemini 4 Argon | "Watch": AA 53 high at $1.99, CAI 63.8 | AA II **50.5 high at $7.06**, 47.7 medium at $8.63; CAI **45.5 high at $9.46**; tbench 55.45. Cost/task 3.5× the catalog figure and CAI −18 even allowing for the re-base — **drop from watch to "dominated"** | [B] S1, S3 |
| gemini-3.8-flash | AA II 41 high ($1.24), CAI 42, 1M, 0.75/3.75 | **AA no longer lists 3.8 Flash** (only Gemini 3.5 Flash-Lite 11.7 is on the leaderboard) — catalog AA/CAI cells cannot be re-verified. Independent: Vals Index 53.54 ($5.03/test); tbench mini-SWE 18.18; BugHunt 18/105 (Antigravity high); ARC-AGI-2 89.2% at $0.40; Arena Text 1498 (#11, $0.01/task). Price 0.75/3.75 to 2026-12-31, **1.50/7.50 from 2027-01-01** (3.6 Flash same) | [B] S3, S5, S12, S6; [V] S9 |
| Haiku 5.5 | AA 43 max ($0.21) etc.; CAI 41 xhigh | AA II 36.5 max ($0.41), 34.6 xhigh ($0.25) on v5; CAI max 29.6 ($2.25, 77 min); tbench 40.0; Vals Index 57.04 ($3.17). Tier note below | [B] S1, S3, S5 |
| Sonnet 5.5 | AA 56 max; CAI 68 | AA II 54.7 max ($10.0), 49.9 xhigh ($4.09); CAI max 56.3 ($11.40); weak at high (41.5) — consistent with the catalog's "use xhigh/max" | [B] S1 |
| Opus 5.5 | AA 58 max ($5.98), CAI 66 | AA II 59.1 max ($10.04), 57.5 xhigh ($6.05), 51.8 high ($3.46); CAI max 58.2 ($12.61). Cost per index run is 1.7× the catalog figure (v5 token usage) | [B] S1 |
| GPT-6.1 Sol rows | AA 52 max, CAI 63 | Replaced by **GPT-6.2 Sol**: AA II 57.3 max ($1.01) · 55.6 xhigh ($0.65) · 54.8 high ($0.56) · 52.4 medium ($0.41); CAI 49.8 xhigh ($0.90) · 47.5 high · 45.4 medium ($0.57). GPT-6.1 Sol max CAI 52.2 ($1.51) | [B] S1 |
| Re-checked, unchanged | — | Opus 5.5 is still top-tier on WebDev Arena (#2, 1820); Sonnet 5.5 weak at high; Luna max is the cheapest usable loop (CAI 25.9 at $0.19) | [B] S1, S2 |

## Findings

### F1. AA Coding Agent Index — harness + model + effort, cost per task (the agent-loop cost truth)
Source S1, `artificialanalysis.ai/agents/coding-agents`, embedded flight JSON, fetched 2026-12-01, v1.5.8 agent runs, 966 attempts per row (3 benchmarks), pay-per-token API cost. Rows marked * are AA "Default Fallback" rows (Claude Code may hand a refused turn to an older Opus). **Fallback-served share = fallbackAttemptCount / attemptCount.** Per-step $ = $/task ÷ steps. Efficiency = CAI points per dollar per task.

| agent - model - effort | CAI | $/task | min | steps | $/step | FrontierCode 2.0 | SWE-Atlas QnA | TB v4 | fallback-served | CAI pts/$ |
|---|---|---|---|---|---|---|---|---|---|---|
| Antigravity CLI - Gemini 4 Neon (xhigh) | 58.6 | 6.86 | 30 | 177 | 0.039 | 43.0 | 67.7 | 65.2 | 0/966 | 8.5 |
| Claude Code - Fable 5.2 (xhigh) * | 58.5 | 15.47 | 53 | 95 | 0.163 | 49.2 | 62.1 | 64.1 | 55/966 | 3.8 |
| Devin Fusion CLI - Opus 5.5 max + GPT-6 Luna high | 58.4 | 8.75 | 55 | 111 | 0.079 | 44.3 | 68.3 | 62.6 | 83/966 | 6.7 |
| Claude Code - Fable 5.2 (high) * | 58.2 | 7.51 | 31 | 55 | 0.138 | 48.7 | 61.8 | 64.1 | 51/966 | 7.8 |
| Claude Code - Opus 5.5 (max) * | 58.2 | 12.61 | 65 | 159 | 0.079 | 44.0 | 65.9 | 64.6 | 77/966 | 4.6 |
| Claude Code - Sonnet 5.5 (max) * | 56.3 | 11.40 | 87 | 249 | 0.046 | 39.1 | 64.2 | 65.7 | 45/966 | 4.9 |
| Claude Code - Fable 5.2 (max) * | 55.7 | 44.22 | 129 | 214 | 0.206 | 43.6 | 60.5 | 63.1 | 63/966 | 1.3 |
| Antigravity CLI - Gemini 4 Carbon (high) | 55.5 | 9.75 | 34 | 186 | 0.052 | 38.0 | 63.7 | 64.6 | 0/966 | 5.7 |
| Muse Code - Muse Wonder Full (max) | 54.5 | n/a | 34 | 202 | n/a | 35.0 | 68.8 | 59.6 | 0/966 | n/a |
| Codex - GPT-6.2 Astra (max) | 53.5 | 5.12 | 25 | 51 | 0.100 | 41.7 | 55.1 | 63.6 | 0/966 | 10.4 |
| Codex - GPT-6.2 Astra (xhigh) | 53.1 | 3.20 | 17 | 45 | 0.071 | 43.5 | 53.8 | 62.1 | 0/966 | 16.6 |
| Claude Code - Fable 5.2 (medium) * | 53.0 | 2.89 | 15 | 26 | 0.113 | 35.8 | 63.7 | 59.6 | 44/965 | 18.4 |
| Antigravity CLI - Gemini 4 Hydrogen (xhigh) | 52.3 | 4.45 | 32 | 405 | 0.011 | 36.6 | 60.2 | 60.1 | 0/966 | 11.7 |
| Codex - GPT-6.2 Astra (high) | 52.3 | 2.37 | 16 | 40 | 0.059 | 42.2 | 54.6 | 60.1 | 0/966 | 22.0 |
| Codex - GPT-6.2 Sol (xhigh) | 49.8 | 0.90 | 13 | 43 | 0.021 | 40.4 | 51.3 | 57.6 | 0/966 | 55.4 |
| Codex - GPT-6.2 Astra (medium) | 49.1 | 1.20 | 12 | 30 | 0.040 | 39.9 | 53.8 | 53.5 | 0/966 | 40.8 |
| Kimi Code CLI - Kimi K3.1 Pro (max) | 48.6 | 2.94 | 42 | 185 | 0.016 | 22.0 | 56.7 | 67.2 | 0/966 | 16.5 |
| Codex - GPT-6.2 Sol (max) | 48.6 | 1.22 | 18 | 45 | 0.027 | 41.5 | 46.2 | 58.1 | 0/966 | 40.0 |
| Codex - GPT-6.2 Sol (high) | 47.5 | 0.76 | 11 | 42 | 0.018 | 38.3 | 50.5 | 53.5 | 0/966 | 62.1 |
| Antigravity CLI - Gemini 4 Argon (high) | 45.5 | 9.46 | 38 | 171 | 0.055 | 24.8 | 55.1 | 56.6 | 0/965 | 4.8 |
| Codex - GPT-6.2 Sol (medium) | 45.4 | 0.57 | 8 | 40 | 0.014 | 36.3 | 50.3 | 49.5 | 0/966 | 79.3 |
| Codex - GPT-6.2 Sol (low) | 37.2 | 0.33 | 7 | 34 | 0.010 | 28.1 | 42.5 | 40.9 | 0/966 | 114.2 |
| Claude Code - Haiku 5.5 (max) | 29.6 | 2.25 (tiered) | 77 | 109 | 0.021 | 23.1 | 33.9 | 31.8 | 3/966 | 13.1 |
| Codex - GPT-6 Luna (max) | 25.9 | 0.19 | 24 | 89 | 0.002 | 24.1 | 38.4 | 15.2 | 0/966 | 134.7 |

Notes. (a) Each Gemini 4 model has exactly one effort row in CAI (Neon xhigh, Carbon high, Hydrogen xhigh, Argon high); no medium/low rows, so Gemini effort knees cannot be read from CAI — use AA II below. (b) The same model moves between harnesses (Opus 5.5 max is 58.2 in Claude Code and appears inside the Devin Fusion pair at 58.4), so compare rows, not models. (c) Claude rows carry 44–83 of 966 fallback-served attempts (5–9%), so they partly measure an older Opus after a safety refusal; Antigravity, Codex, Kimi and Muse rows are 0/966. (d) Cost basis is each row's API list price; AA does not show a cost assumption per row. Cost per step: Gemini 4 Hydrogen is the cheapest per step in the Gemini family ($0.011) but takes 405 steps (2.3× Neon's 177), so its loop is long: 32 min vs Neon's 30.

AA also lists an Antigravity row only for these four models; there is **no Gemini 3.8/3.7/3.6 Flash, 3.1 Pro or Orchestrator row** in CAI [B, S1].

### F2. AA Intelligence Index v5.0.2 — model-level (cost = AA's `intelligenceIndexCostPerTask`, 2026-12-01)
Cost uses AA's listed price **at that moment** (Carbon/Argon 4/20 — the post-2026-12-01 price). Haiku 5.5 uses its ≤100K tier only (0.10/0.50) [B, S1]. Speed = output tokens/s; TTFT = time to first answer token (seconds, includes reasoning).

| model (effort) | II | cost per index task | $in/$out per MTok | tok/s | TTFT s |
|---|---|---|---|---|---|
| Fable 5.2 (max*) / (xhigh*) / (high*) | 64.8 / 62.2 / 61.9 | 26.54 / 14.83 / 9.08 | 8 / 40 | 109 | 218 / 70 / 24 |
| GPT-6.2 Astra (max) / (xhigh) / (high) / (medium) | 62.2 / 61.8 / 60.3 / 57.0 | 4.00 / 2.52 / 2.07 / 1.62 | 8 / 40 | ~40 | 200 / 60 / 24 / 4.8 |
| **Gemini 4 Neon (xhigh) / (high) / (medium) / (low)** | **61.5 / 59.8 / 54.9 / 44.1** | **6.44 / 3.74 / 1.90 / 0.88** | 3 / 15 | 95–102 | 68 / 30 / 25 / 15 |
| **Gemini 4 Carbon (high) / (medium) / (low)** | **60.1 / 58.4 / 54.2** | **7.76 / 6.59 / 7.19** | 4 / 20 | 50–65 | 77 / 31 / 9 |
| Opus 5.5 (max*) / (xhigh*) / (high*) / (medium*) | 59.1 / 57.5 / 51.8 / 48.3 | 10.04 / 6.05 / 3.46 / 2.45 | 4 / 20 | 101–115 | 368 / 79 / 26 / 15 |
| GPT-6.2 Sol (max) / (xhigh) / (high) / (medium) | 57.3 / 55.6 / 54.8 / 52.4 | 1.01 / 0.65 / 0.56 / 0.41 | 2 / 10 | ~62 | 108 / 45 / 15 / 3.5 |
| Sonnet 5.5 (max*) / (xhigh*) / (high*) | 54.7 / 49.9 / 41.5 | 10.02 / 4.09 / 1.64 | 2 / 10 | 132–151 | 268 / 30 / 11 |
| **Gemini 4 Hydrogen (xhigh) / (high) / (medium) / (low)** | **54.1 / 51.0 / 41.1 / 26.9** | **3.16 / 1.87 / 0.80 / 0.37** | 1.5 / 7.5 | 154–169 | 46 / 17 / 12 / 8 |
| **Gemini 4 Argon (high) / (medium)** | **50.5 / 47.7** | **7.06 / 8.63** | 4 / 20 | 73–78 | 37 / 8.5 |
| Kimi K3.1 Pro | 46.6 | 3.68 | 2 / 10 | 35 | 3.6 |
| Haiku 5.5 (max) / (xhigh) / (high) | 36.5 / 34.6 / 30.0 | 0.41 / 0.25 / 0.16 (≤100K tier) | 0.10 / 0.50 | 218–246 | 209 / 47 / 20 |
| Grok 4.7 (xhigh) | 35.4 | 7.77 | 2 / 6 | 77 | 48 |
| GPT-6 Luna (max) | 27.9 | 0.15 | 0.10 / 0.50 | 139 | 59 |
| Gemini 3.5 Flash-Lite | 11.7 | 0.69 | 0.30 / 2.50 | 317 | 4 |

Context window: 1,000,000 tokens for every Gemini 4 model, Fable, Opus, Sonnet, Haiku, Astra, Sol [B, S1]. Observations: Neon high (59.8 at $3.74) sits above Opus 5.5 xhigh (57.5 at $6.05) and Opus high (51.8 at $3.46); GPT-6.2 Astra high (60.3 at $2.07) and Sol max (57.3 at $1.01) are cheaper at the same level. Carbon is dominated by Neon on II per dollar at every effort (Carbon low costs $7.19 > Carbon medium cost $6.59: AA's own number, plausibly token-heavy at low). Argon medium costs more than Argon high (8.63 vs 7.06). Neon's TTFT at xhigh is 68 s.

Gemini 4 Neon / Carbon prices on AA match the vendor page below; Carbon/Argon were $2/$10 until 2026-11-30 [V, S9].

### F3. Price tiers — what a cost assumes
- **Gemini API list prices, fetched 2026-12-01** [V, S9] (per MTok in / out / cached-in): Neon 3.00 / 15.00 / 0.15; Carbon **2.00 / 10.00 through 2026-11-30, 4.00 / 20.00 from 2026-12-01** (cache 0.10 → 0.20); Argon same step; Hydrogen 1.50 / 7.50 / 0.075; **Gemini 3.8 Flash and 3.6 Flash 0.75 / 3.75 / 0.075 through 2026-12-31, 1.50 / 7.50 / 0.15 from 2027-01-01**; 3.1 Pro Preview 2.00 / 12.00 for prompts ≤200K, 4.00 / 18.00 above; Batch API −50%. Gemini 4 models list **no prompt-length tier**; caching is implicit only. Gemini 3.7 Flash is not on the pricing page. Antigravity bills by plan, not per token; AA/Vals/tbench dollars are API-list equivalents.
- **AA CAI cost vs list-price recompute** ([D], from AA mean tokens: input incl. cache, cache tokens, output): Hydrogen 18.34M in / 17.24M cached / 199K out → $4.44 at 1.5/7.5/0.075 vs AA $4.45 (match). Neon 13.72M / 13.24M / 126K → $5.32 at listed price vs AA $6.86 (+29%). Carbon 15.31M / 14.71M / 120K → $7.77 at 4/20 vs AA $9.75 (+25%). Argon 16.32M / 14.20M / 127K → $13.86 at 4/20 vs AA $9.46 (−32%; half-price recompute $6.93). The Neon/Carbon gap is consistent with cache-write billing (AA lists cacheWritePrice = input price for Neon/Carbon, none for Argon/Hydrogen); Argon's lower figure is unexplained. **Which price AA used for Carbon/Argon in CAI is not stated** — treat Carbon/Argon CAI dollars as ±2× until re-run after the 12-01 price step.
- **Haiku 5.5 (whole request ×5 above 100K prompt):** AA II cost 0.41 (max) uses the ≤100K tier. In CAI the row carries `hasTieredPricing=true`: $2.25/task, 109 steps, mean input 11.57M tokens/task (10.42M cached), 846K output → **106K tokens per step on average, straddling the 100K break**. [D] ≤100K reconstruction = 1.15M uncached × $0.10 + 10.42M cached × $0.01 + 0.846M × $0.50 ≈ **$0.64/task ($0.0059/step)**; everything above the break ×5 ≈ **$3.2/task ($0.029/step)**; AA's $2.25 ($0.0206/step) is 3.5× the ≤100K figure, i.e. AA applies the tier to a majority of tokens. **Plan cost per step at $0.006 for loops kept under 100K context and ~$0.02–0.03 for loops that grow past it.** Price assumed in each column above is stated in the column header.
- Opus/Sonnet/Fable rows: flat price, cache-read 0.2/0.10/0.2 per MTok [B, S1]. Cost-per-step comparison for the same CAI job: Neon xhigh $0.039 × 177 = $6.86; Opus max $0.079 × 159 = $12.61; Fable high $0.138 × 55 = $7.51 — Fable spends fewer, pricier steps.

### F4. tbench.ai Terminal-Bench 4.1 (current version; page says "Terminal-Bench 4.1")
Source S3, `tbench.ai/leaderboard/terminal-bench/4.1`, flight JSON, fetched 2026-12-01; hosted by Stanford / Harbor / Laude Institute; task set carries a benchmark-canary GUID. 330 trials per row; accuracy ± 95% CI half-width. Runs are submitted per (agent, model, effort) with `agent_org` / `model_org` fields; the board shows no fallback-served share [B].

| rank | harness | model | effort | accuracy % ± CI | $/trial | run date |
|---|---|---|---|---|---|---|
| 1 | GitHub Copilot | Copilot Fusion | max | 71.21 ± 2.88 | 6.02 | 2026-11-17 |
| 2 | Claude Code | Opus 5.5 | max | 65.76 ± 3.11 | 14.30 | 2026-09-22 |
| 2 | Claude Code | Fable 5.2 | max | 65.76 ± 2.85 | 49.98 | 2026-11-09 |
| 4 | Antigravity CLI | Gemini 4 Carbon | high | 64.55 ± 3.23 | 4.12 | 2026-10-28 |
| 5 | Claude Code | Sonnet 5.5 | max | 63.94 ± 3.00 | 22.22 | 2026-09-28 |
| 6 | Codex | GPT-6.2 Astra | max | 62.12 ± 2.30 | 4.27 | 2026-11-17 |
| 7 | Codex | GPT-6.2 Sol | max | 61.52 ± 2.75 | 1.06 | 2026-11-17 |
| 8 | Antigravity CLI | Gemini 4 Neon | xhigh | 61.21 ± 2.85 | 5.82 | 2026-11-18 |
| 9 | Codex | GPT-6.1 Sol | max | 60.91 ± 2.97 | 1.92 | 2026-09-29 |
| 12 | Claude Code | Kimi K3.1 Pro | max | 59.70 ± 4.18 | 3.29 | 2026-10-24 |
| 16 | Antigravity CLI | Gemini 4 Hydrogen | high | 56.36 ± 2.97 | 2.38 | 2026-11-12 |
| 17 | Antigravity CLI | Gemini 4 Argon | high | 55.45 ± 2.85 | 3.36 | 2026-09-30 |
| 32 | Claude Code | Haiku 5.5 | max | 40.00 ± 3.61 | 2.89 | 2026-10-07 |
| 50 | mini-SWE-agent | Gemini 3.8 Flash | high | 18.18 ± 3.36 | 5.54 | 2026-09-02 |
| 53 | Codex | GPT-6 Luna | max | 15.15 ± 2.66 | 0.22 | 2026-09-22 |
| 56 | mini-SWE-agent | Gemini 3.7 Flash | high | 12.42 ± 2.52 | 3.82 | 2026-08-13 |
| 63 | Antigravity CLI | Gemini 3.1 Pro | high | 2.73 ± 1.68 | 11.06 | 2026-02-19 |

No Gemini 3.6 Flash and no Orchestrator row. Per-row `avg_trial_duration_sec` for several rows reads 2–3 minutes (data artifact; ignore). Ordering within ±3 points is noise.

### F5. Vals AI (private sets, run by Vals; dates 2026-11-19..25) [B, S5]
| benchmark | leaders and Google rows |
|---|---|
| Vals Index v2.2 (2026-11-25; finance, coding, legal, tax; cost per test, time) | Fable 5.2 70.06 ($17.94, 44 min) · Sonnet 5.5 69.45 ($16.18, 86 min) · **Neon 69.23 ($7.40, 31 min)** · **Carbon 68.83 ($10.51, 48 min)** · Opus 5.5 68.70 ($24.77, 85 min) · **Argon 67.37 ($10.58)** · **Hydrogen 67.07 ($7.75, 32 min)** · Astra 6.2 66.36 ($10.68) · Sol 6.2 65.07 ($3.18) · Haiku 5.5 57.04 ($3.17) · **Gemini 3.8 Flash 53.54 ($5.03)** · Luna 50.33 ($0.45) · Kimi K3.1 Pro 60.88 |
| Terminal-Bench 4.0, Mini-SWE-agent harness (2026-11-19) | Fable 5.2 65.15 ($14.56) · Opus 5.5 65.15 ($12.04) · Sonnet 5.5 64.14 · Kimi K3.1 63.64 ($4.57) · Astra 6.2 63.13 ($4.69) · **Carbon 63.13 ($7.45)** · **Neon 61.62 ($6.42)** · Sol 6.2 60.61 ($1.13) · **Argon 57.58 ($17.64)** · **Hydrogen 54.04 ($7.56)** · Haiku 5.5 36.36 ($3.12) |
| Vibe Code Bench v1.1 (OpenHands, archived/superseded by v1.1.1; 2026-11-19) | Fable 5.2 93.77 ($22.13) · **Neon 93.70 ($6.76)** · Sonnet 5.5 92.39 ($19.73) · **Argon 91.91** · Haiku 5.5 90.44 ($6.07) · Opus 5.5 90.29 ($35.77) · Astra 6.2 89.90 · **Carbon 89.06** · **Hydrogen 87.78 ($4.55)** · Sol 6.2 87.62 ($3.23). Neon on v1.1.1: 80.23 ±3.25, rank 3/51 [S5, model page excerpt] |

Neon's own Vals page: ranks #1 on Vals Finance Index (68.31) and Legal Index (78.36), on Legal Research Bench, Tax Agent Bench; Pareto frontier on 7 of 14 leaderboards [B, S5; page excerpt via search]. A model-card claim of Vals Index 70.9% for Neon [V, S8] differs from Vals' own current 69.23% (Vals updated 2026-11-25; the earlier Vals post said 70.87%) — use the later Vals value.

### F6. Arena (arena.ai, formerly LMArena) — human preference [B]
Page-level dates and vote counts only; per-row CI and vote counts were not exposed in the extractable view.
- **Text** (2026-11-22; 9,241,799 votes; 428 models) [S2]: 1 Carbon (High) 1527 · 2 Argon (High) 1520 · 3 Neon (xHigh) 1512 · 4 Muse Wonder (Max) 1512 · 5 Opus 5.5 (High) 1507 · 6 Fable 5 (High) 1504 · 8 Fable 5.2 (Max) 1502 · 11 Gemini 3.8 Flash (High) 1498. Cost per task P50: Carbon $0.09, Argon $0.03, Neon $0.08, Opus 5.5 $0.08, Fable 5.2 $0.24, 3.8 Flash $0.01; "Carbon: 7 points above rank 2".
- **WebDev (Code Arena)** (2026-11-23; 1,047,754 votes) [S2]: 1 Fable 5.2 (xHigh) 1822 ($11.88/task) · 2 Opus 5.5 (Max) 1820 ($8.95) · 3 Sonnet 5.5 (xHigh) 1773 ($3.04) · **4 Carbon (High) 1769 ($3.06)** · **5 Neon (xHigh) 1765 ($2.46)** · 6 GPT-6 Astra (Max) 1764 · 7 GPT-6.2 Astra (Max) 1761 ($5.49) · 8 GPT-6.2 Sol (Max) 1755 ($1.49) · 10 GPT-6.1 Sol (Max) 1745 · 11 Fable 5.1 1742 · 13 Sonnet 5.5 (High) 1715 · **14 Hydrogen (xHigh) 1701 ($1.22)**. The top two are 50+ Elo above everything Google.
- **Vision** (2026-11-25; 1,627,093 votes) [S2]: 1 Fable 5 (High) 1309 · 2 Fable 5.2 (Max) 1302 · 3 Opus 4.7 1299 · 6 Qwen3.8-Max 1295 · 7 Gemini 3.7 Flash (High) 1294 · 11 Opus 5.5 (High) 1292 · 12 Gemini 3.8 Flash (High) 1292 · 14 GPT-6.1 Sol (Max) 1289. **No Gemini 4 row in the extracted top 15** (rows beyond 15 not extracted).
- Copilot/coding-agent arena: not present in the three boards read (the "code" route returned nothing extractable).

### F7. ARC Prize semi-private (arcprize.org/leaderboard, results, fetched 2026-12-01) [B, S6]
Percent and $/task. v3 is ARC-AGI-3 per the board's dataset key `v3_Semi_Private`; the score scale of v3 is not documented on the page and Carbon low (65.1) scoring above Carbon medium (63.9) is unexplained — read v3 as indicative only.

| model (effort) | ARC-AGI-1 | ARC-AGI-2 | ARC-AGI-3 (v3) |
|---|---|---|---|
| GPT-6.2 Astra (max) | 98.5 / $0.35 | **95.8 / $0.97** | 70.3 |
| GPT-6.2 Astra (xhigh) | 98.5 / $0.22 | 95.8 / $0.50 | 56.5 |
| **Gemini 4 Carbon (medium)** | 98.5 / $0.16 | **94.2 / $0.38** | 63.9 |
| **Gemini 4 Neon (medium) / (low)** | 98.5 / $0.28 / $0.17 | 93.8 / $0.55 / $0.32 | n/a |
| Fable 5.2 (xhigh) | 98.5 / $0.36 | 93.8 / $0.98 | **81.2** |
| Opus 5.5 (high) / (xhigh) / (max) | 98.5 / $0.16 · 97.5 / $0.22 · 97.5 / $0.64 | 93.3 / $0.41 · 92.5 / $0.67 · 91.7 / $1.85 | n/a |
| **Gemini 4 Hydrogen (xhigh)** | 98.5 / $0.60 | 92.5 / $1.26 | n/a |
| **Gemini 4 Carbon (high)** | 97.5 / $0.41 | 92.1 / $0.68 | n/a |
| **Gemini 4 Argon (high)** | 98.5 / $0.16 | 91.2 / $0.32 | n/a (medium 46.3) |
| **Gemini 4 Neon (high)** | 96.5 / $0.41 | 90.8 / $0.87 | n/a |
| **Gemini 3.8 Flash (high)** | 98.5 / $0.21 | 89.2 / $0.40 | 10.4 |
| GPT-6.2 Sol (max) | 97.5 / $0.11 | 85.8 / $0.26 | 54.9 |
| Sonnet 5.5 (xhigh) | 96.5 / $0.14 | 83.9 / $0.55 | 24.3 |
| Haiku 5.5 (xhigh) | 87.5 / $0.03 | 61.3 / $0.08 | n/a |
| Gemini 3.1 Pro Preview | 98.0 / $0.52 | 77.1 / $0.96 | 0.4 |

Gemini 4 reaches the top ARC-AGI-2 band at medium effort: effort above medium does not help (Neon high 90.8 < medium 93.8; Carbon high 92.1 < medium 94.2).

### F8. Single-author open benchmarks [B-c] — corroboration only
- **Bug Hunt Bench** (github.com/phuryn/bug-hunt-bench README, updated 2026-11-25; 226 rows, 353 scored runs, 56 models; 105 planted bugs in two repos; each model in its own CLI; **runs per row 1–5 (Gemini rows: 3, Argon high and Hydrogen rows: 3)**; judge: blind judge model, **GPT-5.5 via Codex for non-OpenAI arms, Grok for OpenAI arms**; a second judge reproduced six early arms; costs "bill / list / floor / free" per row). Fixed /105: GPT-6.2 Astra max 62.7 ($28.35, 122 min) · **Gemini 4 Neon xhigh 61.0 ($34.42, 56 min)** · Astra xhigh 60.2 · Fable 5.2 max 58.0 ($139.65, 143 min) · **Carbon high 57.3 ($31.32, 114 min)** · **Neon high 56.0 ($20.33, 37 min)** · **Carbon medium 56.0 ($24.95)** · GPT-6.2 Sol max 54.7 ($7.00, 68 min) · Sonnet 5.5 max 51.3 ($154.03) · **Neon medium 48.3 ($11.10)** · **Carbon low 46.0 ($7.67)** · **Argon high 40.7 ($7.16)** · **Hydrogen xhigh 32.7 ($7.07)** · Neon low 29.7 · Hydrogen high 28.3 · Hydrogen medium 24.7 · **Gemini 3.8 Flash high 18.0 ($11.03)** · Hydrogen low 10.3. Bug-finding: Neon xhigh matches Astra and beats Fable 5.2 max at about a quarter of the cost, in less than half the wall time; Hydrogen and Argon are not bug hunters.
- **VulcanBench** (github.com/morganlinton/VulcanBench `docs/results/swe-v4-gemini4-neon-2026-11/gemini4neon-vs-frontier-efforts.csv`, run 2026-11-20..21; 23 tasks per cell, one run per task; "combined" score /100 with code-quality component; **a different judging protocol version per arm: Neon v3.32, Opus 5.5 v3.15, GPT-6.2 Sol v3.31 — arms are not strictly comparable**; solver CLI Antigravity 1.5.12; `api_equivalent_cost_usd` per run, price date not stated). Neon: low 84.3 / 17 passed / $0.73 · medium 87.5 / 23 / $0.92 · **high 87.9 / 23 / $1.19** · extra-high 87.7 / 23 / $1.80. Opus 5.5 high 91.1 / 22 / $3.27; GPT-6.2 Sol high 88.9 / 23 / $0.41 (low 88.4 / $0.23). Neon's knee is **medium** (87.5 at $0.92 vs 87.9 at $1.19); Sol low is as good as Neon at 0.25× the cost on this task set.

### F9. Stale, partial or absent boards (checked, with last data date)
- **Scale SWE-Bench Pro** (labs.scale.com/leaderboard/swe_bench_pro, read 2026-12-01 [S7]): two score sets (public / commercial). Newest row Muse Spark 1.1 (61.5 ±3.1 / 51.5 ±5.5, added 2026-07-09); GPT-5.4 59.1; Opus 4.6 51.9; **Gemini 3.1 Pro (thinking) 46.1 / 32.2 (2026-04-08)**; gemini-3-flash 34.63. **No Gemini 4, Opus 5.5, Fable, GPT-6 row.** The page's `dateModified` equals the render time, not a data update.
- **SWE-rebench** (swe-rebench.com, SSR default window 2026-05-15..07-01, 111 problems) [S10]: Fable 5 high 64.5%, Grok 4.5 63.8, Opus 5 63.4, GLM-5.2 62.9; no Gemini 4 or 5.5 models. Newer windows are client-side and were not fetched.
- **METR time horizons** (metr.org/time-horizons, "no longer actively updated", last updated 2026-09-08; last Google row Gemini 3.1 Pro, 2026-04-15) [S11]: nothing for Gemini 4, Opus/Sonnet/Haiku 5.5, Fable 5.x or GPT-6.x.
- **Vals SWE-bench Verified, MMMU-Pro, Vals Multimodal Index:** archived (saturated) — footnote only [B, S5]. **SWE-bench Verified is not used for any pick.**
- **Epoch AI** benchmarks page: no Gemini 4 hits [S13]. **OSWorld** (os-world.github.io) is the paper site, no leaderboard with these models [S14]. **Fiction.LiveBench / LiveBench:** pages are JS-only (222 and 124 bytes of server HTML) — no data fetched.

### F10. Vendor numbers worth knowing (not independent) [V]
Gemini 4 Neon model card (deepmind.google/models/model-cards/gemini-4-neon, results "as of November 2026", pass@1 xhigh; vs Opus 5.5 / GPT-6.2 Sol) [S8]: AA Index v5.0.1 61 / 59 / 57; Terminal-bench 4.1 (cheating-adjusted) 65.2 / **65.8** / 61.5; FrontierCode 2.0 46.2 / **47.3** / 43.8; CursorBench 4.1 **65.4** / 58.1 / —; HLE-Diamond **71.3** / 67.9 / 64.0; GraphWalks 256k–1M BFS F1 **95.2** / 66.8 / 80.1; Chartography 73.5 / 66.3 / **75.1**; LVBench **89.0**; SEC-bench Pro 90.5; AutomationBench 56.3 / 42.5 / 41.3; Vending-Bench 2 final balance $16,843 (#1, Andon Labs via Google launch post, per llm-stats [S15]). The vendor's TB 4.1 claims put Neon below Opus; independent AA TB4.1 for Neon xhigh is 65.2 [B, S1] and tbench.ai 61.21 [B, S3]. The vendor reports no OSWorld-Verified and no ScreenSpot-Pro for Neon in the excerpt read; no vendor/independent OSWorld for Carbon found.

## Matrix — model × benchmark (best listed effort; date = fetch date unless noted)
Cells: score [source]. "–" = not on that board. All [B] unless marked. Effort in brackets.

| model | AA II (cost) | AA CAI ($/task) | tbench.ai 4.1 | Vals Index | Vals TB 4.0 | Arena Text | Arena WebDev | ARC-AGI-2 | BugHunt /105 |
|---|---|---|---|---|---|---|---|---|---|
| Gemini 4 Neon | 61.5 xh ($6.44) · 59.8 h | 58.6 xh ($6.86) | 61.2 xh | 69.23 | 61.62 | 1512 xh | 1765 xh | 93.8 m · 90.8 h | 61.0 xh |
| Gemini 4 Carbon | 60.1 h ($7.76) | 55.5 h ($9.75) | 64.6 h | 68.83 | 63.13 | 1527 h | 1769 h | 94.2 m · 92.1 h | 57.3 h |
| Gemini 4 Hydrogen | 54.1 xh ($3.16) | 52.3 xh ($4.45) | 56.4 h | 67.07 | 54.04 | – (not in top 15) | 1701 xh | 92.5 xh | 32.7 xh |
| Gemini 4 Argon | 50.5 h ($7.06) | 45.5 h ($9.46) | 55.5 h | 67.37 | 57.58 | 1520 h | – | 91.2 h | 40.7 h |
| Gemini 3.8 Flash | – (not on AA) | – | 18.2 h (mini-SWE) | 53.54 | – | 1498 h | – | 89.2 h | 18.0 h |
| Gemini 3.7 Flash | – | – | 12.4 h (mini-SWE) | – | – | – (Vision 1294) | – | – | 16–22 h |
| Gemini 3.1 Pro | – (no v5 score) | – | 2.7 h | – | – | – | – | 77.1 | – |
| Orchestrator (Neon/Carbon) | – | – | – | – | – | – | – | – | – |
| Fable 5.2 | 64.8 max ($26.5) · 61.9 h ($9.08) | 58.5 xh ($15.47) · 58.2 h ($7.51) | 65.8 max | 70.06 | 65.15 | 1502 max | 1822 xh | 93.8 xh | 58.0 max |
| Opus 5.5 | 59.1 max ($10.0) · 51.8 h ($3.46) | 58.2 max ($12.61) | 65.8 max | 68.70 | 65.15 | 1507 h | 1820 max | 93.3 h · 91.7 max | – |
| Sonnet 5.5 | 54.7 max ($10.0) | 56.3 max ($11.40) | 63.9 max | 69.45 | 64.14 | – | 1773 xh | 83.9 xh | 51.3 max |
| Haiku 5.5 | 36.5 max ($0.41 ≤100K) | 29.6 max ($2.25) | 40.0 max | 57.04 | 36.36 | – | – | 61.3 xh | – |
| GPT-6.2 Astra | 62.2 max ($4.00) · 60.3 h ($2.07) | 53.5 max ($5.12) · 52.3 h ($2.37) | 62.1 max | 66.36 | 63.13 | – | 1761 max | 95.8 max | 62.7 max |
| GPT-6.2 Sol | 57.3 max ($1.01) · 54.8 h ($0.56) | 49.8 xh ($0.90) · 47.5 h ($0.76) | 61.5 max | 65.07 | 60.61 | – | 1755 max | 85.8 max | 54.7 max |
| GPT-6 Luna | 27.9 max ($0.15) | 25.9 max ($0.19) | 15.2 max | 50.33 | – | – | – | 59.3 max | – |
| Kimi K3.1 Pro | 46.6 ($3.68) | 48.6 ($2.94) | 59.7 max | 60.88 | 63.64 | – | – | – | 36 max |

Sources: AA S1 (2026-12-01); tbench S3 (2026-12-01; run dates 2026-09..11); Vals S5 (2026-11-19..25); Arena S2 (2026-11-22..25); ARC S6 (2026-12-01); BugHunt S12 (2026-11-25).

## Per-capability rankings (from the evidence above; ties = within CI)
1. **Architecture / reasoning (AA II, HLE-Diamond, ARC-AGI-2/3):** Fable 5.2 max (64.8) > GPT-6.2 Astra max/xhigh (62.2/61.8) ≈ Fable xhigh > **Neon xhigh 61.5** > Astra high 60.3 > **Carbon high 60.1** > Opus 5.5 max 59.1. ARC-AGI-2: Astra 95.8, Carbon medium 94.2, Neon medium 93.8, Fable xhigh 93.8, Opus 93.3 — all within 2 points. ARC-AGI-3: Fable 5.2 high–xhigh (79–81) leads Astra max (70) by 10; Gemini 4 partial data only. HLE-Diamond (AA): Fable max 0.802, Astra max 0.722, Neon xhigh 0.713, Carbon high 0.691, Opus max 0.679.
2. **Long-horizon agentic coding (CAI, tbench, Vals TB, BugHunt, FrontierCode):** CAI tie at the top — Neon xhigh 58.6 / Fable xhigh 58.5 / Fable high 58.2 / Opus max 58.2 — then Sonnet max 56.3, Carbon high 55.5, Astra max 53.5. FrontierCode 2.0 alone: Fable high/xhigh 48.7/49.2 lead; Neon xhigh 43.0, Carbon 38.0, Argon 24.8. tbench: Opus/Fable 65.8, Carbon 64.6, Astra 62.1, Neon 61.2. BugHunt: Astra max 62.7, Neon xhigh 61.0, Fable 58.0. Verdict: Claude (Fable 5.2 high) and Neon xhigh tie on quality; Neon and Fable high tie on cost; **Neon wins on fallback transparency (0/966)**.
3. **Terminal work:** tbench.ai TB4.1 and Vals TB4.0 both put Opus/Fable max (65.2–65.8) ahead of Carbon (63.1–64.6), Astra (62.1–63.1), Neon (61.2–61.6), Sol 6.2 (60.6–61.5). AA's own TB4.1 component (II table) puts Kimi K3.1 Pro first (0.682), Astra xhigh 0.662 = Carbon high 0.662, Neon xhigh 0.652 = Sonnet max 0.652. Cheapest ≥60%: GPT-6.2 Sol max in Codex ($1.06/trial on tbench, 61.5%).
4. **Knowledge work / tool use (Vals Index, AutomationBench-AA, GDPval-AA):** Fable 5.2 70.1, Sonnet 5.5 69.5, **Neon 69.2**, **Carbon 68.8**, Opus 5.5 68.7. AA AutomationBench-AA: Neon xhigh 79.3%, Carbon high 77.8% (Neon low 76.0%) [B, S16: AA comparison page]. GDPval-AA normalised (AA): Opus 5.5 max 1870, Kimi K3.1 1860, Fable max 1827, Carbon high 1730, Argon high 1630; no Neon score. Tau2/BrowseComp: AA's tau2/tau3 fields are empty for the 5.x generation; not independently available. Vending-Bench 2 is vendor-cited only.
5. **Computer use (OSWorld-Verified, ScreenSpot-Pro):** **no independent score for any Gemini 4 or 5.5/6.x model found**; keep the catalog's "conflict" cell. Gap.
6. **Vision:** AA MMMU-Pro: Astra 6.2 max 0.895, Carbon medium 0.892, Argon medium 0.883, Opus 5.5 max 0.877 (Neon, Hydrogen not scored); Arena Vision (2026-11-25): Fable 5 / 5.2 top, Gemini 3.7/3.8 Flash 1294/1292 ≈ Opus 5.5 1292; no Gemini 4 row in the top 15. Vendor: Neon LVBench 89.0 (video). Verdict: Carbon/Argon are credible vision readers on MMMU-Pro; Arena Vision does not yet show them.
7. **Long context (1M advertised for all):** AA MLCR-AA (AA's long-context reasoning set; expansion of the acronym not stated on the board): Fable 5.2 max 0.439, Sonnet 5.5 max 0.417, Astra max 0.394, Kimi 0.383, Haiku max 0.35, Sol max 0.372 … **Neon xhigh 0.317, Neon high 0.289, Carbon high 0.194, Argon 0.139, Hydrogen xhigh 0.211**. Vendor GraphWalks 256k–1M: Neon 95.2 vs Opus 5.5 66.8 [V]. The two disagree: independent says Gemini 4 long-context reasoning trails Claude/GPT; vendor says graph search at length is strong. Fiction.LiveBench / MRCR v2: not fetched.
8. **Cost-efficiency (CAI points per $/task; AA II per $):** GPT-6 Luna max 135 → GPT-6.2 Sol low 114 → Sol medium 79 → Sol high 62 → Sol xhigh 55 → Astra medium 41 → Astra high 22 → Fable medium 18 → Astra xhigh 17 → Hydrogen xhigh 11.7 → Neon xhigh 8.5 → Fable high 7.8 → Carbon high 5.7 → Opus max 4.6 → Argon high 4.8 → Fable xhigh 3.8. **Among rows with CAI ≥ 55: Neon xhigh (8.5/$) and Fable high (7.8/$) are the efficient pair; Opus max, Fable xhigh/max, Carbon and Sonnet max cost 1.8–6.8× more per point.** AA II per $: Sol max 56.7/$1.01, Sol high 97/$, Astra high 29/$, Neon high 16/$, Neon xhigh 9.5/$, Opus max 5.9/$, Fable max 2.4/$.

## Benchmark profiles and gaming-resistance rating
Rating scale: **High** = private/held-out tasks or fresh tasks, independent operator, reward-hack audit; **Medium** = public tasks or vendor-submitted runs, but audited or large; **Low** = single author, small n, or judge/protocol varies. Rating is my judgement [D].

| benchmark | who runs it | refresh cadence seen | contamination / gaming resistance | isolates | numbers dated |
|---|---|---|---|---|---|
| AA Intelligence Index v5.0.2 | Artificial Analysis (independent) | version bump 2026-11 (5.0.1 → 5.0.2, "removeAfter 2026-12-08" change flags); 9 components | **Medium-High**: independent operator; mix of private (AA-Briefcase, GDP.pdf, Omniscience) and public components (TB 4.1, HLE-Diamond); regrades published | general intelligence + knowledge work | 2026-12-01 |
| AA Coding Agent Index | AA | rows from 2026-09..12; agent versions 1.5.8 | **Medium-High**: 3 benchmarks, 966 attempts per row, **reward-hacking audit (LLM judge "sonnet") with flagged rates ≈1% reported per eval**, fallback counts disclosed | harness + model + effort cost/steps/time per task | 2026-12-01 |
| tbench.ai Terminal-Bench 4.1 | Laude Institute / Stanford (independent host; agents submitted by orgs) | per submission | **Medium**: public tasks with canary GUID; cost and effort self-reported by submitter | terminal/shell agent work | runs 2026-02..11 |
| Vals AI benchmarks | Vals AI (independent; some partner-built, e.g. Harvey, Cognition) | rolling; indexes updated 2026-11-19..25 | **High** for proprietary sets (private test sets, per-test cost); archived ones saturated | domain tasks (finance, legal, tax, coding) | 2026-11-19..25 |
| Arena Text / WebDev / Vision | Arena (formerly LMArena) | rolling; pages dated 2026-11-22..25 | **Medium**: human preference, style/length effects, votes can be steered; large n (1–9M votes) | preference, not capability | 2026-11-22..25 |
| ARC Prize semi-private | ARC Prize Foundation (independent) | per release | **High**: semi-private sets; v3 interactive | fluid reasoning / novelty | 2026-12-01 |
| Scale SWE-Bench Pro | Scale AI | stale: newest row 2026-07-09 | **High** (commercial / held-out repos) but out of date | multi-file SWE tasks | 2026-07..04 |
| SWE-rebench | SWE-rebench maintainers (independent) | monthly windows; SSR showed 2026-05-15..07-01 | **High** (fresh tasks after cutoffs) but stale for this question | fresh GitHub issues | 2026-07-01 |
| METR time horizon | METR | frozen 2026-09-08 | **High** (held-out tasks, reward-hack review) but frozen | long-horizon autonomy | 2026-04..09 |
| Bug Hunt Bench | single author (phuryn) | new models added as shipped (2026-11-25) | **Medium-Low**: 105 bugs, 1–5 runs/row, judge GPT-5.5 (Grok for OpenAI arms); withheld key; cost kinds mixed | bug finding + fixing in a given CLI | 2026-11-25 |
| VulcanBench | single author (morganlinton) | per dir (2026-11-21 Neon) | **Low**: 23 tasks, 1 run per task, judge protocol version differs per arm | maintenance-task quality + cost | 2026-11-20/21 |
| Model-card tables | vendor | at launch | **Not independent** | whatever vendor picks | 2026-11 |

## Gaps
- **Computer use, ScreenSpot-Pro:** no independent Gemini 4 number found (os-world.github.io has no leaderboard; Epoch had no Gemini 4 hit). Needs Epoch Benchmarking Hub or vendor SVG charts (the Carbon launch post exposed no chart aria-labels).
- **Long context:** Fiction.LiveBench, OpenAI MRCR v2 and AA's per-benchmark MLCR page not fetched (JS-only / acronym undocumented). MLCR-AA gap for Gemini 4 vs Claude is large and single-source.
- **Arena:** per-row Elo CI and vote counts, and Gemini 4 Vision rows beyond rank 15, not extracted; headless Chrome was blocked by Cloudflare, Firecrawl results gave page-level date/votes only.
- **Gemini 3.6 Flash, 3.7 Flash, 3.8 Flash, 3.1 Pro on AA v5:** not on the leaderboard — the catalog's 3.8 Flash AA/CAI cells cannot be re-verified. **Orchestrator:** no row on any board.
- **SWE-rebench newer windows and Scale post-2026-07 rows:** client-side or absent; METR frozen. Therefore no independent long-horizon (METR) or fresh-task (SWE-rebench) number for Gemini 4.
- **AA cost assumptions for Carbon/Argon** after the 2026-12-01 price step are unstated; CAI recompute vs list is within ±30% for Neon/Carbon/Hydrogen and −32% for Argon.
- **tbench.ai** does not publish a fallback-served share; AA is the only board that does. tbench run dates are 2026-02..11, so rows are not a same-day snapshot.
- Practitioner reports (X, Reddit, HN) are out of this lane's scope; Gemini 4 hands-on reliability in Antigravity is unverified here.
- No page instructed me to do anything; nothing was treated as an injection.

## Sources
- [S1] Artificial Analysis — https://artificialanalysis.ai/leaderboards/models and https://artificialanalysis.ai/agents/coding-agents (flight JSON, raw `.orchestrate/raw/t3-aa-models.json`, `t3-aa-agentrows.json`) — accessed 2026-12-01 — II v5.0.2 per-model scores/costs/speed; CAI rows with per-step cost, steps, fallback counts. Independent, re-check at every model release.
- [S2] Arena (arena.ai) — https://arena.ai/leaderboard/text , /leaderboard/webdev , /leaderboard/vision (Firecrawl, stealth) — accessed 2026-12-01 — Text 2026-11-22, WebDev 2026-11-23, Vision 2026-11-25 rows. Per-row CI absent. Re-check.
- [S3] tbench.ai — https://tbench.ai/leaderboard/terminal-bench/4.1 (raw `t3-tbench41-table.txt`) — 2026-12-01 — 67 rows, CI, cost, effort, dates. Re-check.
- [S5] Vals AI — https://www.vals.ai/benchmarks/vals_index , /terminal-bench-4 , /vibe-code , model page /models/google_gemini-4-neon — 2026-12-01 — Vals Index v2.2 (2026-11-25), TB 4.0 and Vibe Code (2026-11-19). Re-check.
- [S6] ARC Prize — https://arcprize.org/leaderboard (flight JSON, `t3-arc-table.txt`) — 2026-12-01 — v1/v2/v3 semi-private scores with cost. v3 scale undocumented.
- [S7] Scale Labs — https://labs.scale.com/leaderboard/swe_bench_pro (flight JSON) — 2026-12-01 — stale; no Gemini 4. `swe_bench_pro_commercial` 404.
- [S8] Google DeepMind model card — https://deepmind.google/models/model-cards/gemini-4-neon/ (search excerpt via Firecrawl) — 2026-12-01 — vendor table [V].
- [S9] Gemini API pricing — https://ai.google.dev/gemini-api/docs/pricing.md (Firecrawl query extraction, canonical aistudio.google.com/docs/pricing) — 2026-12-01 — list prices, dated steps. Re-check on 2026-12-31/2027-01-01.
- [S10] SWE-rebench — https://swe-rebench.com/ — 2026-12-01 — SSR window 2026-05-15..07-01, stale.
- [S11] METR — https://metr.org/time-horizons — 2026-12-01 — "no longer actively updated", last updated 2026-09-08.
- [S12] Bug Hunt Bench — https://github.com/phuryn/bug-hunt-bench (README raw, updated 2026-11-25) [B-c]; VulcanBench — https://github.com/morganlinton/VulcanBench `docs/results/swe-v4-gemini4-neon-2026-11/` (CSV + comparison.json) [B-c] — 2026-12-01.
- [S13] Epoch AI — https://epoch.ai/benchmarks — 2026-12-01 — no Gemini 4 hits.
- [S14] OSWorld — https://os-world.github.io/ — 2026-12-01 — paper site, no leaderboard data.
- [S15] llm-stats Gemini 4 Neon page (via Firecrawl search) — https://llm-stats.com/models/gemini-4-neon — 2026-12-01 — relays Google launch-post Vending-Bench 2 and model-card numbers; secondary.
- [S16] Plotly / Mindstudio / AA comparison snippets (Firecrawl search 2026-12-01): plotly.com/blog/gemini-4-neon-plotly-data-analytics-bench (43/43, vendor-run benchmark of a third party, not used for picks), artificialanalysis.ai/models/comparisons/gemini-4-neon-vs-gemini-4-carbon (AutomationBench-AA, TB 4.1 per effort).
