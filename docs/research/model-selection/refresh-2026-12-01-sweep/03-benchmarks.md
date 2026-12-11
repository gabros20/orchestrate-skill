# Sweep lane 3 — independent benchmarks, non-Google rows re-based on AA II v5.0.2 / CAI v2.1 — fetched 2026-12-01

Grades: [B] independent benchmark · [B-c] single-author community-run · [V] vendor (private/self-run) · [D] derived by me from cited numbers · [L] local.
Scope: every non-Google catalog row plus the sweep trigger ids. Google rows are not re-researched: see `docs/research/model-selection/refresh-2026-12-01/03-benchmarks.md` (lane 3) and `07-effort-curves.md` (same-day, same AA snapshot). Raw extracts: `.orchestrate/raw/t3s/` (`agents_coding-agents.html.flight`, `leaderboards_models.html.flight`, `tb41.flight`, `vals_*.html`, `arc.flight`, `bughunt.md`, parsers `parse_cai.py`, `parse_ii.py`, `vals_parse.py`, `ii_all.tsv`). AA, tbench.ai, Vals, ARC and the BugHunt README are server-rendered/embedded JSON, so no screenshots were needed; Arena and cursor.com were read through Firecrawl.

## Summary

- **Index versions: every score here is AA Intelligence Index v5.0.2 (II) or AA Coding Agent Index (CAI) as shown 2026-12-01 (the page carries agent v1.5.8 runs, 966 attempts per row, 3 evals: FrontierCode 2.0 + SWE-Atlas QnA + Terminal-Bench v4).** The catalog's AA cells are from the old index (II ~v4.3) and are 8–25 points too high for non-frontier rows; do not mix.
- **GPT-6.1 Terra is now measured: Codex max CAI 48.6 at $1.53/task (28 min, 105 steps), 0/966 fallback** [B, AA CAI]; AA II 51.4 max ($0.96) · 45.3 xhigh ($0.40) · 42.5 high ($0.26) · 38.1 medium ($0.17) · 29.4 low ($0.07), flat 1/5 per MTok [B, AA]. It ties Kimi K3.1 and GPT-6.2 Sol max on CAI but is dominated by **GPT-6.2 Sol xhigh (49.8 at $0.90, 43 steps)**; Terra's cost is steps (105 vs 43). tbench.ai TB 4.1 Codex Terra max 53.33 ± 3.1 vs Sol max 61.52 [B]. Terra is the cheaper *token* tier, not the cheaper *loop*.
- **Kimi K3.1 Pro (Kimi Code CLI, single effort) CAI 48.6 at $2.94 (42 min, 185 steps), 0/966 fallback** [B, AA]; II 46.6 at $3.68 (2/10 per MTok, 35 tok/s, TTFT 147 s) [B]. Its Terminal-Bench v4 component is the best of any CAI row (67.2) but FrontierCode 2.0 is the weakest of the 48+ group (22.0). tbench.ai 59.70 ± 4.2 in **Claude Code** (not Kimi's own CLI) [B]; Vals TB4 (mini-SWE-agent) 63.64 at $4.57. Practitioner-grade fit: terminal/ops work, not hard feature coding.
- **Composer 2.5 has no independent number anywhere** (AA II/CAI, tbench 4.1, Vals, Arena: absent) [B]. Only vendor/relayed: CursorBench v3.1 63.2%, CursorBench 4.0 27.7%, Terminal-Bench 2.0 69.3%, SWE-bench Pro 54% (DataCamp, aireleasetracker, a Cursor forum post — all secondary) [V]. cursor.com/cursorbench is now CursorBench 4.1 and **does not list Composer 2.5** (53 rows; top Gemini 4 Neon xhigh 65.4%) [V]. Treat Composer as unmeasured; the Grok Build rename (cursor.com banner "Cursor is now Grok Build") means the only Grok-Build-harness AA row is **Grok Build - Grok 4.7 (xhigh): CAI 41.6 at $15.35, 174 steps** [B] — and the same harness hosts Luna (24.8) and GLM-5.3-Flash (35.4) rows.
- **Grok 4.7 is dominated:** AA II 35.4 xhigh at $7.77 (2/6 per MTok) / 35.2 high ($6.18) / 31.1 low ($2.92); CAI 41.6 at $15.35 (37 min); tbench Grok Build 38.79 ± 3.6 at $11.16/trial; BugHunt 29.0 [B, B-c]. For the same CAI, GLM-5.3 Max is $5.41, Mistral Large 4 high $1.34. Catalog "AA 46 at $2.73" is stale (v4 index) [B].
- **Cheap-end CAI (all 0/966 fallback):** DeepSeek V4.1 Flash 1017 (max) 36.8 at **$0.32** (31 min, 99 steps; 115 CAI pts/$); Muse Ember (max) 39.7 at $0.22 (20 min, 225 steps; 180 pts/$); GLM-5.3-Flash (max) 38.5–38.9 at $0.58–0.60 (68–73 min — slow); GPT-6.2 Sol medium 45.4 at $0.57 in 8 min is still the best value above 45 [B].
- **GLM-5.3 (full) is weak and slow:** OpenCode GLM-5.3 (max) CAI 40.1 at $5.41 (53 min); II 31.6 max ($5.01) / 23.1 low ($1.57); tbench Claude Code 41.21 ± 3.3; Vals Index 58.40 ($8.52). Dominated by GLM-5.3-Flash on cost. A **GLM-5.4** appeared on BugHunt (28/105, 1 run, 2026-11-24) but is on no AA/Vals/tbench board yet [B-c] — watchlist.
- **MiMo V2.6 Pro:** AA II 29.9 at **$0.26** (0.435/0.87 per MTok; 45.8 tok/s; TTFT 48 s) [B]; Vals Index 55.32 at $0.43/test (73 min); Vals TB4 31.31; tbench mini-SWE-agent 26.97; BugHunt 22.7 (3 runs); Arena Text 1481 ("Daily Driver", $0.01/task); **no CAI row**. A cheap chat/vision-light model, not an agent loop [B].
- **Muse (Meta):** Muse Code harness CAI — Wonder Full (max) 54.5 (cost n/a, 34 min, 202 steps), Wonder (max) 44.5 at $7.59, Spark 1.3 (max) 36.8 at $4.34, Ember 39.7 at $0.22. AA II Wonder 43.7 max ($6.95) / 40.5 high ($4.56), Wonder Full 49.9 (no price), Spark 1.3 **no II** (only Spark Open xhigh 24.9). Arena Text Wonder 1512 (#4), Spark 1.3 1498 (#12). Vals Index Wonder Full 64.67, Wonder 62.92. **Weak long-context and reliability: BugHunt Wonder Full 42.0 (2 runs), Spark 1.3 32.2** [B, B-c].
- **Qwen4 Max:** AA II 42.8 at $3.27 (1.5/4.5; 984K ctx) [B]; Vals Index 61.66; Vals TB4 48.48; Arena WebDev xhigh 1752 (#9) [B]; **no CAI, no tbench 4.1 row** (the CAI Qwen row is Qwen3.8 Max in Claude Code, 32.7 at $4.03). Not usable as an agent-loop pick without an independent harness row.

## Changes vs catalog (baseline: `skills/orchestrate/references/shared-model-catalog.md`, 2026-12-01 working copy)

| Row | Catalog | Now | Grade, source |
|---|---|---|---|
| grok · grok-4.7 | AA 46 high = xhigh ($2.73) | AA II v5.0.2 **35.4 xhigh ($7.77) · 35.2 high ($6.18) · 31.1 low ($2.92)**; CAI (Grok Build) **41.6 at $15.35**; tbench 38.79 ($11.16/trial); Vals Index 56.53 ($11.63) | [B] AA II/CAI, tbench 4.1, Vals |
| kimi · k3 | AA 44 max ($2.00); price 3/15 | **Kimi K3.1 Pro** (AA price 2/10): II 46.6 ($3.68); CAI 48.6 ($2.94); tbench (Claude Code) 59.70; Vals Index 60.88 ($6.44). K3 (old) tbench 23.03, Vals 50.95 | [B] |
| opencode · glm-5.3 | AA 45 max ($2.01) | II 31.6 max ($5.01); CAI 40.1 at $5.41 (53 min); price 1.4/4.4 unchanged | [B] |
| opencode · deepseek-v4.1-flash | AA 39 max ($0.27) | II **32.4 max ($0.60)** · 28.7 high · 18.5 none; CAI 36.8 at $0.32; Vals Index 59.66 ($0.66); price 0.3/1.2 | [B] |
| opencode · mimo-v2.6-pro | AA 46 ($0.13) | II **29.9 ($0.26)**; no CAI; Vals 55.32 | [B] |
| GPT-6.1 Terra | "no independent number" | **Measured:** CAI 48.6 ($1.53), II 51.4 max / 45.3 xhigh / 42.5 high; tbench 53.33; Vals 59.50 ($2.94); Arena WebDev max 1686 ($0.70) | [B] |
| GPT-6.2 Astra / Sol, Fable 5.2, Opus 5.5, Sonnet 5.5, Haiku 5.5, Luna | (re-based by lane 3 of the same day) | **Re-checked, unchanged** vs `refresh-2026-12-01/03-benchmarks.md` F1/F2 (CAI/II numbers identical on a second parse); added Opus 5.5 BugHunt max 41.7 / xhigh 36.0 / high 31.7 and Fable 5.2 medium–low rows | [B] |
| Muse Wonder / Wonder Full / Spark 1.3 | "AA 52 / 56, CAI …" | II 43.7 max ($6.95) / 49.9 (no price); CAI 44.5 ($7.59) / 54.5 (n/a) / 36.8 ($4.34) | [B] |
| Qwen3.8 Max / Qwen4 Max | worst CAI | Qwen3.8 Max CAI 32.7 ($4.03); **Qwen4 Max II 42.8 ($3.27)**, Vals 61.66, no CAI | [B] |
| Composer 2.5 | absent | no independent row; vendor only (above) | [V] |
| Cursor harness | row exists | CAI/tbench/AA show **Grok Build**, not Cursor; no "Cursor - Composer" row | [B] |

## Findings

### F1. AA Coding Agent Index — non-Google rows, all rows on the page (agent-loop cost truth)
Source `artificialanalysis.ai/agents/coding-agents` (embedded flight JSON, fetched 2026-12-01; 66 rows, 966 attempts each). Per-step = $/task ÷ steps. pts/$ = CAI ÷ $/task. FC = FrontierCode 2.0 · SW = SWE-Atlas QnA · TB = Terminal-Bench v4. Fallback = fallback-served attempts / attempts (only Claude Code rows carry non-zero). Cost basis = each model's API list price (flat; **only the Haiku 5.5 row has `hasTieredPricing=true`**: the $2.25 uses its >100K ×5 tier on a majority of tokens, ≤100K recompute ≈ $0.64, see the Google lane F3).

| harness - model (effort) | CAI | $/task | min | steps | $/step | FC | SW | TB | fallback | pts/$ |
|---|---|---|---|---|---|---|---|---|---|---|
| Claude Code - Fable 5.2 (xhigh) | 58.5 | 15.47 | 53 | 95 | 0.163 | 49.2 | 62.1 | 64.1 | 55/966 | 3.8 |
| Claude Code - Fable 5.2 (high) | 58.2 | 7.51 | 31 | 55 | 0.138 | 48.7 | 61.8 | 64.1 | 51/966 | 7.8 |
| Claude Code - Opus 5.5 (max) | 58.2 | 12.61 | 65 | 159 | 0.079 | 44.0 | 65.9 | 64.6 | 77/966 | 4.6 |
| Devin Fusion CLI - Opus 5.5 max + GPT-6 Luna high | 58.4 | 8.75 | 55 | 111 | 0.079 | 44.3 | 68.3 | 62.6 | 83/966 | 6.7 |
| Claude Code - Sonnet 5.5 (max) | 56.3 | 11.40 | 87 | 249 | 0.046 | 39.1 | 64.2 | 65.7 | 45/966 | 4.9 |
| Claude Code - Fable 5.2 (max / medium / low) | 55.7 / 53.0 / 48.0 | 44.22 / 2.89 / 2.49 | 129 / 15 / 13 | 214 / 26 / 22 | | | | | 63 / 44 / 45 | 1.3 / 18.4 / 19.3 |
| Muse Code - Muse Wonder Full (max) | 54.5 | n/a | 34 | 202 | n/a | 35.0 | 68.8 | 59.6 | 0/966 | n/a |
| Codex - GPT-6.2 Astra (max / xhigh / high / medium / low) | 53.5 / 53.1 / 52.3 / 49.1 / 35.6 | 5.12 / 3.20 / 2.37 / 1.20 / 0.70 | 25 / 17 / 16 / 12 / 8 | 51 / 45 / 40 / 30 / 24 | | | | | 0 | 10.4 / 16.6 / 22.0 / 40.8 / 50.9 |
| Codex - GPT-6 Astra (max) | 53.1 | 7.63 | 26 | 41 | 0.186 | 42.6 | 59.1 | 57.6 | n/a | 7.0 |
| Codex - GPT-6.1 Sol (max) | 52.2 | 1.51 | 22 | 43 | 0.035 | 42.5 | 59.9 | 54.0 | n/a | 34.6 |
| Codex - GPT-6.2 Sol (xhigh / max / high / medium / low) | 49.8 / 48.6 / 47.5 / 45.4 / 37.2 | 0.90 / 1.22 / 0.76 / 0.57 / 0.33 | 13 / 18 / 11 / 8 / 7 | 43 / 45 / 42 / 40 / 34 | 0.021 / 0.027 / 0.018 / 0.014 / 0.010 | 40.4 / 41.5 / 38.3 / 36.3 / 28.1 | 51.3 / 46.2 / 50.5 / 50.3 / 42.5 | 57.6 / 58.1 / 53.5 / 49.5 / 40.9 | 0 | 55 / 40 / 62 / 79 / 114 |
| **Codex - GPT-6.1 Terra (max)** | **48.6** | **1.53** | 28 | 105 | 0.0146 | 41.4 | 54.0 | 50.5 | 0/966 | **31.8** |
| **Kimi Code CLI - Kimi K3.1 Pro (single effort)** | **48.6** | **2.94** | 42 | 185 | 0.0159 | 22.0 | 56.7 | **67.2** | 0/966 | 16.5 |
| **Muse Code - Muse Wonder (max)** | 44.5 | 7.59 | 27 | 201 | 0.038 | 24.4 | 61.6 | 47.5 | 0/966 | 5.9 |
| **Grok Build - Grok 4.7 (xhigh)** | 41.6 | 15.35 | 37 | 174 | 0.088 | 29.7 | 62.9 | 32.3 | 0/966 | 2.7 |
| Mistral Vibe - Mistral Large 4 (high) | 40.6 | 1.34 | 49 | 107 | 0.013 | 20.5 | 58.9 | 42.4 | 0/965 | 30.3 |
| **OpenCode - GLM-5.3 (max)** | 40.1 | 5.41 | 53 | 114 | 0.047 | 21.3 | 58.6 | 40.4 | 0/966 | 7.4 |
| Muse Code - Muse Ember (max) | 39.7 | 0.22 | 20 | 225 | 0.001 | 20.8 | 54.8 | 43.4 | 0/966 | 180 |
| GLM-5.3-Flash (max): OpenCode / Claude Code / mini-swe-agent / Kimi CLI / DeepSeek Harness / ZCode | 38.5 / 38.9 / 37.9 / 37.5 / 37.4 / 36.8 | 0.60 / 0.58 / 0.65 / 0.56 / 0.70 / 0.54 | 73 / 68 / 96 / 74 / 64 / 46 | 117 / 170 / 136 / 265 / 135 / 105 | | | | | 0 | 64 / 67 / 58 / 67 / 53 / 68 |
| **DeepSeek Harness - DeepSeek V4.1 Flash 1017 (max)** | 36.8 | **0.32** | 31 | 99 | 0.0032 | 20.7 | 61.6 | 28.3 | 0/966 | **115** |
| **Muse Code - Muse Spark 1.3 (max)** | 36.8 | 4.34 | 24 | 215 | 0.020 | 21.9 | 58.6 | 29.8 | 0/966 | 8.5 |
| Claude Code - Qwen3.8 Max | 32.7 | 4.03 | 81 | 119 | 0.034 | 24.8 | 56.2 | 17.2 | 0/965 | 8.1 |
| Claude Code - Haiku 5.5 (max) | 29.6 | 2.25 (tiered) | 77 | 109 | 0.021 | 23.1 | 33.9 | 31.8 | 3/966 | 13.1 |
| Codex - GPT-6 Luna (max) | 25.9 | 0.19 | 24 | 89 | 0.002 | 24.1 | 38.4 | 15.2 | 0/966 | 135 |

Notes. (a) **Not on CAI: Composer 2.5, Qwen4 Max, MiMo V2.6 Pro, Muse Spark 1.3 as a model on AA II, DeepSeek V4 Pro, any Cursor-harness row** (checked: no displayLabel contains Cursor/Composer/MiMo/Qwen4). (b) Harness spread is large for one model: GPT-6 Luna max scores 25.9 in Codex but 17.2–25.1 elsewhere; GLM-5.3-Flash 27.8 (Codex) to 38.9 (Claude Code). Compare rows, not models. (c) Muse Wonder Full has no cost: its API price is unlisted on AA. (d) Per-step $ column explains cost: Terra and Kimi spend ~$0.015/step but take 105–185 steps; Sol spends $0.02/step but 43 steps. (e) CAI scores of Grok Build / Muse / Kimi / OpenCode rows are not subject to Claude's refusal-fallback (0/966); Claude Code rows are partly served by an older Opus (45–83/966 = 5–9%) — the only board that shows this.

### F2. AA Intelligence Index v5.0.2 — non-Google models (cost = AA `intelligenceIndexCostPerTask`; $in/$out per MTok as AA lists on 2026-12-01)

| model (effort) | II | cost per index task | $in/$out | tok/s | TTFT s (answer) | ctx |
|---|---|---|---|---|---|---|
| GPT-6.1 Terra max / xhigh / high / medium / low / none | 51.4 / 45.3 / 42.5 / 38.1 / 29.4 / 30.5 | 0.96 / 0.40 / 0.26 / 0.17 / 0.07 / 0.23 | 1 / 5 (flat) | 58–64 | 189 / 37 / 12 / 5.3 / 3.1 / 2.1 | 1M |
| Kimi K3.1 Pro | 46.6 | 3.68 | 2 / 10 | 35 | 147 | 1M |
| Qwen4 Max | 42.8 | 3.27 | 1.5 / 4.5 | 84 | 71 | 984K |
| Muse Wonder Full (max) | 49.9 | n/a | n/a | n/a | n/a | 1M |
| Muse Wonder max / high | 43.7 / 40.5 | 6.95 / 4.56 | 4 / 20 | 81 | 32 / 14 | 1.05M |
| Muse Ember max / xhigh | 36.1 / 34.2 | 0.14 / 0.12 | 0.1 / 0.5 | 347–353 | 6.2 / 4.5 | 1.05M |
| Grok 4.7 xhigh / high / low | 35.4 / 35.2 / 31.1 | 7.77 / 6.18 / 2.92 | 2 / 6 | 75–80 | 49 / 30 / 8.4 | 500K |
| DeepSeek V4.1 Flash 1017 max / high / none | 32.4 / 28.7 / 18.5 | 0.60 / 0.46 / 0.43 | 0.3 / 1.2 | 155–172 | 46 / 19.5 / 1.0 | 1M |
| GLM-5.3 max / low | 31.6 / 23.1 | 5.01 / 1.57 | 1.4 / 4.4 | 75–80 | 70 / 5.3 | 1M |
| MiMo V2.6 Pro | 29.9 | 0.26 | 0.435 / 0.87 | 46 | 48 | 1M |
| GLM-5.3-Flash max | 27.7 | 0.58 | 0.15 / 0.5 | 53 | 99 | 1M |
| MiMo V2.6 Flash | 26.8 | 0.13 | 0.14 / 0.28 | 38 | 37 | 1M |
| DeepSeek V4 Pro 0813 max / high | 23.1 / 20.8 | 1.77 / 0.85 | 1.32 / 3.96 | 75–78 | 73 / 59 | 1M |
| Muse Spark Open xhigh (Spark 1.3 itself: **no II**) | 24.9 | 1.77 | 1.25 / 4.25 | 203 | 10 | 1.05M |

Incumbents (same snapshot, from the Google lane F2, re-parsed identically): Fable 5.2 max/xhigh/high 64.8/62.2/61.9 ($26.54/14.83/9.08); Astra 62.2/61.8/60.3/57.0 ($4.00/2.52/2.07/1.62); Opus 5.5 59.1/57.5/51.8/48.3 ($10.04/6.05/3.46/2.45; AA lists 4/20); Sol 6.2 57.3/55.6/54.8/52.4 ($1.01/0.65/0.56/0.41); Sonnet 5.5 54.7/49.9/41.5 ($10.02/4.09/1.64); Haiku 5.5 36.5/34.6/30.0 ($0.41/0.25/0.16, **≤100K tier**); Luna max 27.9 ($0.15). **Sol medium (52.4 at $0.41) beats Terra xhigh (45.3 at $0.40) by 7 II points at the same cost** [B, D]. Terra at max (51.4, $0.96) ≈ Sol medium (52.4, $0.41): Terra is dominated on II per dollar at every effort.

Component sub-scores of interest (AA v5.0.2, %): TB 4.1 — Kimi K3.1 Pro 68.2, Wonder Full 55.6, Wonder max 53.5, Terra max 56.6, Terra xhigh 46.5, Qwen4 Max 47.5, GLM-5.3 max 40.9, Grok 4.7 xhigh 24.2; FrontierCode-AA 2.0 — Terra max 42.1, Wonder Full 37.8, Qwen4 Max 26.5, Kimi 25.5, GLM-5.3 max 21.6; AutomationBench-AA — Kimi 73.3, Qwen4 Max 72.6, Wonder Full 71.3; HLE-Diamond — Terra max 47.3, Wonder Full 48.5, Qwen4 Max 44.9, Kimi 37.3; MLCR-AA (long-context reasoning) — Kimi 0.383, Terra max 0.306, Wonder 0.222, Qwen4 Max 0.194, GLM-5.3 max 0.172, MiMo Pro 0.128; MMMU-Pro — Terra max 0.847, Kimi 0.839, Wonder high 0.838, DeepSeek V4.1 Flash max 0.806; GDPval-AA normalised — Kimi 1858, Wonder Full 1857, Qwen4 Max 1806, Grok 4.7 1716, MiMo Pro 1690 [B, AA].

### F3. Price tiers — what each cost assumes
- **Haiku 5.5** (0.10/0.50 per MTok ≤100K; whole request ×5 above 100K): AA II cost ($0.41 max) uses ≤100K only; CAI $2.25 is a tiered row with 106K tokens per step on average. Plan **$0.006/step for loops under 100K context, ~$0.02–0.03/step above** [D, from Google lane F3].
- **Kimi K3.1 Pro**: AA lists 2/10 flat (cache-read 0.2); the catalog's 3/15 is the old K3 price. Re-check before changing the catalog; practitioner Vals cost for K3.1 is $6.44/test [B].
- **Terra** 1/5 flat, cache-read 0.05, no tier (AA, same fields as Sol) [B]. **Grok 4.7** AA lists 2/6 (catalog adds 4/12 ≥200K — not reflected in AA; a long-context Grok loop costs more than AA shows) [B, V].
- **Qwen4 Max** 1.5/4.5, cache 0.075; **MiMo V2.6 Pro** 0.435/0.87, cache 0.0036; **GLM-5.3** 1.4/4.4; **DeepSeek V4.1 Flash** 0.3/1.2 (cache 0.006) — all flat on AA [B]. CursorBench dollar figures apply "published per-million-token pricing (input, cache read, cache write, output)" [V].
- No dollar figure in AA CAI is stated per tier except the Haiku flag; AA does not show a cost assumption per row.

### F4. tbench.ai Terminal-Bench 4.1 — non-Google rows (current version; 330 trials per row; ± 95% CI half-width; fetched 2026-12-01)
Source `tbench.ai/leaderboard/terminal-bench/4.1` (flight JSON). Runs are submitted per (agent, model, effort); no fallback share shown; $/trial = total cost ÷ 330. **Note the harness differs from the AA/Vals harness for the same model** (Kimi and Haiku/GLM/DeepSeek/Hy4 rows run in Claude Code or mini-SWE-agent).

| rank | harness | model | effort | acc % ± CI | $/trial | run date |
|---|---|---|---|---|---|---|
| 1 | GitHub Copilot | Copilot Fusion | max | 71.21 ± 2.88 | 6.02 | 2026-11-17 |
| 2 | Claude Code | Opus 5.5 | max | 65.76 ± 3.11 | 14.30 | 2026-09-22 |
| 3 | Claude Code | Fable 5.2 | max | 65.76 ± 2.85 | 49.98 | 2026-11-09 |
| 5 | Claude Code | Sonnet 5.5 | max | 63.94 ± 3.00 | 22.22 | 2026-09-28 |
| 6 / 7 | Codex | GPT-6.2 Astra / Sol | max | 62.12 ± 2.30 / 61.52 ± 2.75 | 4.27 / 1.06 | 2026-11-17 |
| 9 | Codex | GPT-6.1 Sol | max | 60.91 ± 2.97 | 1.92 | 2026-09-29 |
| 10–12, 18, 24 | Codex | GPT-6 Astra max / high / xhigh / medium / low | | 60.3 / 60.0 / 59.7 / 55.15 / 50.91 | 9.90–4.72 | 2026-09-03 |
| 13 | Claude Code | **Kimi K3.1 Pro** | max | **59.70 ± 4.18** | 3.29 | 2026-10-24 |
| 22 | Codex | **GPT-6.1 Terra** | max | **53.33 ± 3.09** | 2.65 | 2026-10-26 |
| 27 | Muse Code | **Muse Wonder** | xhigh | 46.97 ± 3.78 | 7.43 | 2026-10-12 |
| 31 | Claude Code | **GLM-5.3** | max | 41.21 ± 3.28 | 8.27 | 2026-08-14 |
| 32 | Claude Code | Haiku 5.5 | max | 40.00 ± 3.61 | 2.89 | 2026-10-07 |
| 33 | Grok Build | **Grok 4.7** | xhigh | 38.79 ± 3.59 | 11.16 | 2026-09-21 |
| 35 | Claude Code | **DeepSeek V4.1 Flash 1017** | max | 38.48 ± 3.76 | 0.56 | 2026-10-17 |
| 37–38 | Claude Code | GLM-5.3-Flash | max / none | 36.97 / 35.45 | 1.14 / 0.36 | 2026-08-26 |
| 40 | Muse Code | Muse Ember | xhigh | 30.61 ± 3.0 | 0.48 | 2026-11-09 |
| 42 | Claude Code | Qwen3.8-Max-0902 | max | 26.97 ± 3.87 | 14.05 | 2026-09-02 |
| 43 | mini-swe-agent | **MiMo V2.6 Pro** | none | 26.97 ± 3.61 | 0.86 | 2026-09-22 |
| 53 | Codex | GPT-6 Luna | max | 15.15 | 0.22 | 2026-09-22 |
| 54 | Muse Code | **Muse Spark 1.3** | xhigh | 14.85 ± 3.0 | 0.00 (not billed) | 2026-09-02 |
| 61 | Claude Code | DeepSeek V4 Pro 0813 | max | 6.67 | 2.20 | 2026-08-13 |

**Not on tbench 4.1: Composer 2.5, Qwen4 Max, Kimi K3.1 in its own CLI, Muse Wonder Full, any Cursor row** [B]. CI columns for new rows: my regex was off by one row on the first pass and corrected (true CI(k) = parsed CI(k+1)); verify against `.orchestrate/raw/t3s/tb41.flight` before quoting a CI to two decimals.

### F5. Vals AI — non-Google rows (private/proprietary sets; Vals Index v2.2 updated 2026-11-25; TB4 and Vibe Code updated 2026-11-19) [B]
| model | Vals Index (cost/test, min) | Vals TB 4.0, mini-SWE-agent ($) | Vibe Code v1.1, OpenHands ($) |
|---|---|---|---|
| Fable 5.2 | 70.06 ($17.94, 44) | 65.15 (14.56) | 93.77 (22.13) |
| Sonnet 5.5 | 69.45 ($16.18, 86) | 64.14 (10.75) | 92.39 (19.73) |
| Opus 5.5 | 68.70 ($24.77, 85) | 65.15 (12.04) | 90.29 (35.77) |
| GPT-6.2 Astra / Sol | 66.36 ($10.68) / 65.07 ($3.18, 42) | 63.13 (4.69) / 60.61 (1.13) | 89.90 (7.92) / 87.62 (3.23) |
| **Muse Wonder Full / Wonder** | **64.67 ($6.81, 59) / 62.92 ($10.65, 35)** | 58.08 (10.53) / 49.49 (14.66) | 86.00 (2.29) / 83.09 (1.80) |
| GPT-6.1 Sol | 62.26 ($3.61, 44) | 55.05 (1.72) | 88.93 (6.23) |
| **Qwen 4 Max** | **61.66 ($9.33, 65)** | 48.48 (3.90) | 86.66 (41.40) |
| **Kimi K3.1 Pro** | **60.88 ($6.44, 64)** | **63.64 (4.57)** | 84.89 (7.49) |
| **DeepSeek V4.1 Flash 1017** | **59.66 ($0.66, 40)** | 31.82 (0.54) | 87.73 (0.58) |
| **GPT-6.1 Terra** | **59.50 ($2.94, 40)** | 49.49 (2.16) | 84.00 (6.00) |
| **GLM 5.3** | 58.40 ($8.52, 64) | 38.89 (9.37) | 78.13 (12.45) |
| Muse Ember | 58.07 ($0.15, 15) | 39.39 (0.22) | 83.70 (0.05) |
| Claude Haiku 5.5 | 57.04 ($3.17, 50) | 36.36 (3.12) | 90.44 (6.07) |
| **Grok 4.7** | 56.53 ($11.63, 34) | 28.79 (18.01) | 86.17 (15.83) |
| **MiMo V2.6 Pro** | 55.32 ($0.43, 73) | 31.31 (0.46) | 85.22 (1.04) |
| GLM 5.3 Flash | 49.48 ($2.05) | 37.37 (1.22) | n/a |
| GPT-6 Luna | 50.33 ($0.45, 32) | n/a | 81.65 (1.35) |
| Muse Spark 1.3 | not on Vals Index (Muse Spark Open 45.43) | 24.75 (6.65) | 85.86 (2.54) |

Reading: Vals Index is the only board where **DeepSeek V4.1 Flash ($0.66/test) comes within 10 points of Terra/GLM at 1/4–1/13 the cost**, but its Terminal-Bench 4.0 31.8 says it should not run terminal loops. Vals is most useful for non-coding knowledge work (finance, legal, tax). Vibe Code v1.1 is archived/saturated (>80 for almost everyone): do not use it to rank.

### F6. Arena (arena.ai; human preference) — non-Google rows [B]
- **Text** (2026-11-22; 9,241,799 votes; 428 models) [Firecrawl]: 4 Muse Wonder (Max) 1512 ($0.10/task) · 5 Opus 5.5 (High) 1507 ($0.08) · 8 Fable 5.2 (Max) 1502 ($0.24) · 12 **Muse Spark 1.3 (Max) 1498** ($0.02) · 15 Muse Spark 1.2 1493. Pareto frontier cheap tier: **MiMo-V2.6-Pro 1481** ($0.01), GLM-5.3-Flash 1476, Muse Ember (Max) 1471, DeepSeek-V4-Pro 1458, MiMo-V2.6-Flash 1448, DeepSeek-V4-Flash 1436. Qwen4 Max, Kimi K3.1, Terra, Grok 4.7, Composer not in the top-15 or Pareto list (rank not extracted). Per-row CI and votes not exposed in the extracted view.
- **WebDev (Code Arena)** (2026-11-23; 1,047,754 votes; 164 models): 1 Fable 5.2 (xHigh) 1822 · 2 Opus 5.5 (Max) 1820 · 3 Sonnet 5.5 (xHigh) 1773 ($3.04) · 6 GPT-6 Astra 1764 · 7 GPT-6.2 Astra (Max) 1761 ($5.49) · 8 GPT-6.2 Sol (Max) 1755 ($1.49) · **9 Qwen4-Max (xHigh) 1752 ($3.77)** · 10 GPT-6.1 Sol 1745 · **12 Muse Wonder Full (Max) 1724** · 14 Sonnet 5.5 high 1715. Pareto: **GPT-6.1 Terra (Max) 1686 ($0.70)** · **DeepSeek-V4.1-Flash-1017 (Max) 1659 ($0.11)** · **MiMo-V2.6-Flash 1637 ($0.05)** · Muse Ember (Max) 1607 ($0.03). Kimi K3.1 Pro (Max) appears in the pairwise plot (rank not given). "Daily Driver: GPT-6.1 Terra (Max); Efficient: DeepSeek-V4.1-Flash" are Arena's own labels.
- Vision / Copilot arena: not re-read (Google lane: Vision top is Fable 5/5.2; no Composer/Qwen4/Kimi K3.1 data).

### F7. ARC Prize semi-private (fetched 2026-12-01; v1 / v2 percent and $/task) [B]
Non-Google additions: **DeepSeek V4.1 Flash 1017 max 93.5 / 78.1 at $0.06 / $0.16** · Grok 4.7 xhigh 89.5 / 61.4 ($0.78 / $2.01) · Muse Spark Open xhigh 89.0 / 57.5 · GLM-5.3-Flash max 91.0 / 65.8 · Kimi **K3** max 94.5 / 60.4 ($0.77 / $1.59) (K3.1 not scored) · Haiku 5.5 max 89.0 / 61.3 ($0.05 / $0.08) · Sonnet 5.5 xhigh 96.5 / 83.9 ($0.14 / $0.55) · GPT-6.2 Sol max 97.5 / 85.8 ($0.11 / $0.26) · Astra max 98.5 / 95.8 ($0.35 / $0.97) · Fable 5.2 xhigh 98.5 / 93.8 ($0.36 / $0.98) · Opus 5.5 high 98.5 / 93.3 ($0.16 / $0.41) · GPT-5.6 Terra max 96.5 / 82.5. **No GPT-6.1 Terra, Kimi K3.1, GLM-5.3 (full), MiMo, Qwen4, Composer or Muse Wonder rows.** Fluid reasoning is not the bottleneck for agent loops; DeepSeek V4.1 Flash's ARC-AGI-2 78% at $0.16 is notable.

### F8. CursorBench 4.1 (vendor-run, private Cursor codebase; cursor.com/cursorbench, changelog last entry 2026-11-18) [V]
Not independent (Cursor/Grok Build runs it on its own tasks; the HN thread notes held-out private repos). Rows relevant here (score, cost/task, steps/task): Neon xhigh 65.4% ($10.67, 73) · Neon high 63.7% ($6.54, 56) · Hydrogen xhigh 61.4% · **Fable 5.2 max 61.3% ($48.11, 295)** · Fable xhigh 58.8% ($17.84) · **Opus 5.5 max 58.1% ($11.88, 144)** · Opus xhigh 56.7% ($6.54) · Fable high 56.5% ($10.51, 77) · Opus high 54.5% ($3.87, 64) · Sonnet 5.5 max 54.4% ($8.63, 199) · Fable medium 54.2% ($5.01, 40) · Opus medium 50.0% ($2.85) · Sonnet xhigh 49.9% ($3.13) · **Grok 4.7 xhigh 48.6% ($10.19, 110)** · **Haiku 5.5 max 48.4% ($1.14, 166)** · Haiku xhigh 45.2% ($0.56) · Sonnet high 43.8% ($1.41) · **Muse Spark 1.3 max 41.9% ($2.89)** · GPT-5.6 Sol max 40.9% ($7.60). **Not listed: Composer 2.5, GPT-6.x, Kimi, GLM, Qwen4, DeepSeek.** Composer 2.5 on the earlier v3.1/4.0: 63.2% / 27.7% (forum post by Colin, Oct 24; DataCamp) [V, relayed].

### F9. Single-author open benchmarks [B-c] — corroboration only
- **Bug Hunt Bench** (phuryn/bug-hunt-bench, README updated 2026-11-25; 226 rows, 353 scored runs, 56 models; 105 planted bugs in two withheld repos; each model in its own first-party CLI; judge blind: **GPT-5.5 via Codex for non-OpenAI arms, Grok for OpenAI arms**; runs per row 1–7; the README says one configuration spread 9 points of 105, so rows with 1 run are not measurements; cost kinds mixed: bill / list / floor). Non-Google fixed /105 (runs): Astra 6.2 max 62.7 (3, $28.35, 122 min) · Fable 5.2 max 58.0 (3, $139.65) · Sol 6.2 max 54.7 (3, $7.00) · Sonnet 5.5 max 51.3 (3, $154.03) · **DeepSeek V4.1 Flash 1017 max 42.7 (7, $1.84, 62 min)** · **Muse Wonder Full max 42.0 (2)** · Opus 5.5 max 41.7 (3, $58.53) · **GPT-6.1 Terra max 40.7 (3, $3.88, 37 min)** · DS V4.1 Flash high 39.2 (5, $1.27) · **Kimi K3.1 Pro max 36.0 (3, $13.76, 65 min; Claude Code)** · Opus xhigh 36.0 · Opus high 31.7 · **Muse Spark 1.3 max 32.2 (5, $18.11)** · **Grok 4.7 xhigh 29.0 (5, $22.96 floor, Grok Build CLI)** · **GLM-5.4 max 28.0 (1 run, 2026-11-24)** · MiMo-V2.6-Pro enabled 18.0 (1) / default 22.7 (3) · Haiku 5.5 max 21.5 (2, $5.83) · GPT-6 Luna max 18.3 (3). No Composer row.
- VulcanBench has only Neon / Opus 5.5 / Sol rows (Google lane F8): nothing for the new non-Google ids.

### F10. Stale, partial or absent boards (checked or carried from the same-day Google lane)
- **Scale SWE-Bench Pro:** newest row Muse Spark 1.1 (2026-07-09); no 5.5/6.x/Kimi K3.1/Terra row [B, carried; not refetched]. Composer 2.5 SWE-Bench Pro 54% is vendor-only (aireleasetracker) [V].
- **SWE-rebench:** SSR window 2026-05-15..07-01; no new-generation rows [B, carried]. **METR time horizon:** frozen 2026-09-08, no 5.x/6.x rows [B, carried]. **Vals SWE-bench Verified / MMMU-Pro:** archived (saturated); SWE-bench Verified is used for no pick.
- **OSWorld-Verified, ScreenSpot-Pro, Fiction.LiveBench, OpenAI MRCR v2, tau2/BrowseComp/Vending-Bench:** no independent board with these ids found today. AA's own tau2/tau3 fields are partial (e.g. Qwen3.8 27B tau2 present, 5.x frontier empty). AA's **MLCR-AA** is the only independent long-context score and is single-source.

## Matrix — non-Google model × benchmark (best listed effort; dates = fetch 2026-12-01 unless noted)

| model | AA II v5.0.2 ($/task) | AA CAI ($/task, harness) | tbench.ai 4.1 (harness) | Vals Index | Vals TB4.0 | Arena Text | Arena WebDev | ARC-AGI-2 ($) | BugHunt /105 (runs) |
|---|---|---|---|---|---|---|---|---|---|
| Fable 5.2 | 64.8 max (26.54) · 61.9 h (9.08) | 58.5 xh (15.47) · 58.2 h (7.51) Claude Code | 65.76 max (Claude Code) | 70.06 | 65.15 | 1502 max | 1822 xh | 93.8 xh (0.98) | 58.0 max (3) |
| Opus 5.5 | 59.1 max (10.04) · 57.5 xh (6.05) | 58.2 max (12.61) Claude Code | 65.76 max | 68.70 | 65.15 | 1507 h | 1820 max | 93.3 h (0.41) | 41.7 max (3) |
| Sonnet 5.5 | 54.7 max (10.02) · 49.9 xh (4.09) | 56.3 max (11.40) | 63.94 max | 69.45 | 64.14 | n/a | 1773 xh | 83.9 xh (0.55) | 51.3 max (3) |
| Haiku 5.5 | 36.5 max (0.41, ≤100K) | 29.6 max (2.25 tiered) | 40.00 max | 57.04 | 36.36 | n/a | n/a | 61.3 xh | 21.5 max (2) |
| GPT-6.2 Astra | 62.2 max (4.00) · 60.3 h (2.07) | 53.5 max (5.12) · 52.3 h (2.37) Codex | 62.12 max | 66.36 | 63.13 | n/a | 1761 max | 95.8 max (0.97) | 62.7 max (3) |
| GPT-6.2 Sol | 57.3 max (1.01) · 54.8 h (0.56) | 49.8 xh (0.90) · 47.5 h (0.76) | 61.52 max | 65.07 | 60.61 | n/a | 1755 max | 85.8 max (0.26) | 54.7 max (3) |
| **GPT-6.1 Terra** | 51.4 max (0.96) · 42.5 h (0.26) | 48.6 max (1.53) Codex | 53.33 max | 59.50 | 49.49 | n/a | 1686 max | n/a (5.6 Terra: 82.5) | 40.7 max (3) |
| GPT-6 Luna | 27.9 max (0.15) | 25.9 max (0.19) | 15.15 max | 50.33 | n/a | n/a | n/a | 59.3 max | 18.3 max (3) |
| **Kimi K3.1 Pro** | 46.6 (3.68) | 48.6 (2.94) Kimi CLI | 59.70 max (Claude Code) | 60.88 | 63.64 | n/a | n/a (in plot) | n/a (K3: 60.4) | 36.0 max (3) |
| **Composer 2.5** | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a (vendor CursorBench 4.0 27.7%) |
| **Grok 4.7** | 35.4 xh (7.77) | 41.6 xh (15.35) Grok Build | 38.79 xh | 56.53 | 28.79 | n/a | n/a | 61.4 xh (2.01) | 29.0 xh (5) |
| **GLM-5.3** | 31.6 max (5.01) | 40.1 max (5.41) OpenCode | 41.21 max (Claude Code) | 58.40 | 38.89 | n/a (Flash 1476) | n/a | n/a (Flash 65.8) | 19.0 max (1) |
| **DeepSeek V4.1 Flash 1017** | 32.4 max (0.60) | 36.8 max (0.32) DeepSeek Harness | 38.48 max (Claude Code) | 59.66 | 31.82 | n/a (V4-Flash 1436) | 1659 max | 78.1 max (0.16) | 42.7 max (7) |
| **MiMo V2.6 Pro** | 29.9 (0.26) | n/a | 26.97 none (mini-SWE) | 55.32 | 31.31 | 1481 | n/a (Flash 1637) | n/a | 22.7 default (3) |
| **Muse Wonder Full / Wonder** | 49.9 (n/a) / 43.7 max (6.95) | 54.5 (n/a) / 44.5 (7.59) Muse Code | 46.97 xh (Wonder) | 64.67 / 62.92 | 58.08 / 49.49 | 1512 (Wonder max) | 1724 (Full) | n/a | 42.0 (2) |
| **Muse Spark 1.3** | n/a (Open 24.9) | 36.8 max (4.34) Muse Code | 14.85 xh | n/a | 24.75 | 1498 max | n/a | n/a | 32.2 max (5) |
| **Qwen4 Max** | 42.8 (3.27) | n/a (Qwen3.8 Max 32.7) | n/a (Qwen3.8-Max 26.97) | 61.66 | 48.48 | n/a | 1752 xh | n/a | n/a (Qwen3.8 Max 25.7) |

## Per-capability rankings (non-Google; ties within CI)
1. **Reasoning / architecture (AA II, HLE-Diamond, ARC-AGI-2):** Fable 5.2 max 64.8 > Astra max 62.2 > Opus 5.5 max 59.1 > Sol max 57.3 > Sonnet max 54.7 > **Terra max 51.4** > Muse Wonder Full 49.9 > **Kimi K3.1 46.6** > Wonder 43.7 > **Qwen4 Max 42.8** > Grok 4.7 35.4. Cheap reasoning: DeepSeek V4.1 Flash max 32.4 ($0.60) and GPT-6.2 Sol (the cheapest ≥50 II, $0.41 at medium).
2. **Long-horizon agentic coding (CAI + tbench + BugHunt):** Claude Fable 5.2 high/xhigh and Opus 5.5 max (CAI 58.2–58.5) > Sonnet 5.5 max 56.3 > Muse Wonder Full 54.5 > Astra 6.2 (53.5) > GPT-6.1 Sol 52.2 > Sol 6.2 49.8 > **Terra / Kimi K3.1 48.6** > Wonder 44.5 > Grok 4.7 41.6 > GLM-5.3 40.1. Fallback transparency: only Claude rows are 5–9% fallback-served.
3. **Terminal work (TB v4 in CAI; tbench 4.1; Vals TB4):** Claude Opus/Fable max 65.8 ≈ Sonnet max 63.9; **Kimi K3.1 Pro leads CAI's TB component (67.2) and is 59.7 ± 4.2 on tbench / 63.64 on Vals TB4** (tbench: Astra 62.1 and Sol 61.5 are within CI of Kimi's 59.7); Astra 62.1; Sol 61.5; Terra 53.3 / 49.5; Grok 4.7 38.8 / 28.8; GLM-5.3 41.2; DeepSeek V4.1 Flash 38.5 / 31.8.
4. **Cost-efficiency (CAI pts per $/task, rows ≥ 36):** Luna max 135 (25.9, don't use) · Muse Ember 180 (39.7) · DeepSeek V4.1 Flash 115 (36.8) · Sol low 114 (37.2) · Sol medium 79 (45.4) · Sol high 62 · Sol xhigh 55 · Astra medium 41 · **Terra 31.8 (48.6)** · Mistral Large 4 30 · Kimi K3.1 16.5 · Astra xhigh 16.6 · Fable high 7.8 · GLM-5.3 7.4 · Grok 4.7 2.7. **Best value at CAI ≥ 45: GPT-6.2 Sol medium/high/xhigh; Terra and Kimi are 2–3× worse per CAI point.**
5. **Vision (AA MMMU-Pro):** Astra max 0.895 · Terra max 0.847 · Kimi K3.1 0.839 · Wonder high 0.838 · Opus max 0.877 (Google lane) · Qwen3.8 27B 0.70–0.76 · DeepSeek V4.1 Flash max 0.806 · Grok 4.7 low 0.78. Arena Vision (Google lane): no non-Google 5.x row displaced Fable's top.
6. **Long context (AA MLCR-AA):** Fable max 0.439 · Sonnet max 0.417 · Astra max 0.394 · Kimi K3.1 0.383 · Sol max 0.372 · Terra max 0.306 · Grok 4.7 xhigh 0.200 · Wonder 0.222 · Qwen4 Max 0.194 · GLM-5.3 0.172 · MiMo Pro 0.128. Single-source; no Fiction.LiveBench/MRCR.
7. **Computer use / METR / OSWorld:** no independent number for any non-Google row in scope. Gap.
8. **Knowledge work (Vals Index, AA GDPval-AA, AutomationBench-AA):** Fable 70.1 · Sonnet 69.5 · Opus 68.7 · Astra 66.4 · Sol 65.1 · Wonder Full 64.7 · Qwen4 Max 61.7 · Kimi K3.1 60.9 · DeepSeek V4.1 Flash 59.7 · Terra 59.5 · GLM-5.3 58.4. AA GDPval-AA: Kimi 1858, Wonder Full 1857, Qwen4 Max 1806, Grok 4.7 1716, MiMo Pro 1690, Terra max 1475.

## Benchmark profiles and gaming-resistance rating (my rating [D])
| benchmark | who runs it | cadence seen | contamination / gaming resistance | isolates | numbers dated |
|---|---|---|---|---|---|
| AA Intelligence Index v5.0.2 | Artificial Analysis (independent) | v5.0.1 → v5.0.2 around 2026-11 | **Medium-High**: mix of private components (AA-Briefcase, GDP.pdf, Omniscience) and public ones (TB 4.1, HLE-Diamond) | general intelligence + knowledge work | 2026-12-01 |
| AA Coding Agent Index | AA | agent v1.5.8; rows 2026-09..12 | **Medium-High**: 3 evals, 966 attempts per row, reward-hack audit (judge "sonnet", ≈1% flagged per eval), refusal-fallback counts disclosed | harness+model+effort cost/steps/time | 2026-12-01 |
| tbench.ai TB 4.1 | Laude Institute / Stanford | per submission | **Medium**: public tasks with canary; cost/effort submitter-reported; harness differs per row | terminal tasks | 2026-02..11 runs |
| Vals AI | Vals (independent) | 2026-11-19..25 | **High** for proprietary sets; Vibe Code and SWE-bench are saturated | finance/legal/tax/coding | 2026-11 |
| Arena Text / WebDev | Arena (ex-LMArena) | pages dated 2026-11-22/23 | **Medium**: preference, style effects | preference | 2026-11 |
| ARC Prize semi-private | ARC Prize Foundation | per release | **High** | fluid reasoning | 2026-12-01 |
| CursorBench 4.1 | Cursor / Grok Build (vendor) | changelog 2026-11-18 | **Low-Medium**: private codebase, held out (vendor assurance), vendor-run | long-horizon edit/refactor/review | 2026-11 |
| Bug Hunt Bench | single author | 2026-11-25 | **Medium-Low**: 105 bugs, 1–7 runs, judge is a model, cost kinds mixed | bug finding in own CLI | 2026-11-25 |
| Model-card / vendor tables | vendor | launch | **Not independent** | whatever the vendor picks | — |

## Gaps
- **Composer 2.5:** no independent score on any board; its own CLI is now Grok Build. A probe would need the account's Grok Build plan; none attempted (no prompts sent). Needs a CursorBench/tbench row or an AA CAI entry for Grok Build + Composer.
- **No CAI row** for Qwen4 Max, MiMo V2.6 Pro, Muse Spark 1.3 as an AA model (only Muse Code harness row), DeepSeek V4 Pro (the CAI DeepSeek row is V4.1 Flash), GLM-5.4, Kimi K3.1 in any harness other than Kimi Code CLI.
- **Effort curves** for Kimi K3.1 Pro, Qwen4 Max, MiMo Pro: AA lists a single effort. For Terra we have II per effort but CAI only at max.
- **Fallback share on tbench/Vals:** not displayed. Kimi, GLM, DeepSeek and Muse CAI rows are 0/966.
- **Arena per-row Elo CI/votes, Vision rows and Kimi K3.1 / Terra Text ranks:** not extracted (Firecrawl page markdown lists the top 15 only).
- **Scale SWE-Bench Pro, SWE-rebench newer windows, METR, OSWorld-Verified, ScreenSpot-Pro, Fiction.LiveBench, MRCR v2, tau2, BrowseComp, Vending-Bench, GDPval (OpenAI):** not re-fetched or absent; stale per the Google lane the same morning. No independent computer-use or vision-grounding data for any non-Google row.
- **tbench CI to two decimals for the new rows** depends on a parse I had to shift by one row; use the raw file before quoting.
- **Terra price assumptions:** AA's flat 1/5 equals what the catalog should hold; vendor spec lane owns the check against OpenAI's page.
- No fetched page instructed me to do anything; nothing was treated as an injection.

## Sources
- [S1] Artificial Analysis — https://artificialanalysis.ai/agents/coding-agents and https://artificialanalysis.ai/leaderboards/models (flight JSON; `.orchestrate/raw/t3s/agents_coding-agents.html.flight`, `leaderboards_models.html.flight`, parsers `parse_cai.py`, `parse_ii.py`, `ii_all.tsv`) — accessed 2026-12-01 — CAI (66 rows) and II v5.0.2 (128 scored models) with costs, steps, fallback counts, sub-scores. Independent. Re-check at every model release.
- [S2] tbench.ai Terminal-Bench 4.1 — https://tbench.ai/leaderboard/terminal-bench/4.1 (`tb41.flight`) — 2026-12-01 — 67 rows, accuracy, cost, effort, run dates. Independent host; submitter-reported effort. Re-check.
- [S3] Vals AI — https://www.vals.ai/benchmarks/vals_index (updated 11/25/2026), /terminal-bench-4 and /vibe-code (updated 11/19/2026) — 2026-12-01 — tables parsed into `vals_*.html`. Independent.
- [S4] Arena — https://arena.ai/leaderboard/text (2026-11-22, 9,241,799 votes) and /leaderboard/webdev (2026-11-23, 1,047,754 votes) via Firecrawl (cache 2026-12-01) — ranks, cost per task. Per-row CI not exposed.
- [S5] ARC Prize — https://arcprize.org/leaderboard (`arc.flight`) — 2026-12-01 — v1/v2 semi-private scores and $/task per effort.
- [S6] Bug Hunt Bench — https://github.com/phuryn/bug-hunt-bench README (`bughunt.md`; updated 2026-11-25) — 2026-12-01 — rows, runs, judge policy. Single author [B-c].
- [S7] CursorBench — https://cursor.com/cursorbench (CursorBench 4.1; changelog to 2026-11-18) via Firecrawl, 2026-12-01 — vendor-run [V]. Composer 2.5 pre-4.1 numbers: https://www.datacamp.com/blog/composer-2-5 , https://aireleasetracker.com/model/xai/composer-2.5 , https://forum.cursor.com/t/is-continuous-rl-good-anymore/176011 (Firecrawl search excerpts, relayed vendor numbers; secondary).
- [S8] Same-day Google lane — `docs/research/model-selection/refresh-2026-12-01/03-benchmarks.md` and `07-effort-curves.md` — reused for Scale, SWE-rebench, METR, Epoch, OSWorld status, price-tier recompute (Haiku), Gemini rows (not re-researched).
Re-check on any Claude/GPT/Kimi/Grok Build release: S1, S2, S3, S7.
