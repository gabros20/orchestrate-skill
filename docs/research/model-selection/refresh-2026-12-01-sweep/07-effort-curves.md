# 07 — Effort curves, non-Google scope — refresh sweep 2026-12-01

Scope: every non-Google row of the catalog. Gemini 4 curves are in `../refresh-2026-12-01/07-effort-curves.md` and are not repeated. Index version for every score here: **Artificial Analysis Intelligence Index v5.0.2 (II)** and **Coding Agent Index v2.1 (CAI)**, read 2026-12-01 from the live pages' embedded JSON (`https://artificialanalysis.ai/models/<slug>` and `/agents/coding-agents`; raw extracts in `.orchestrate/raw/t7/`: `all.txt`, `other.txt`, `cai.txt`, `matrix_clean.md`) [B][S1][S2]. Grades: [V] vendor, [B] independent benchmark, [P] practitioner, [L] local. No model was run; no xrelay.

## Summary

- **Changes vs catalog / vs the earlier lane file:** (1) **GPT-6.1 Terra now has a full curve** (low 29.4 / medium 38.1 / high 42.5 / xhigh 45.3 / max 51.4 II; $0.07 / $0.17 / $0.26 / $0.40 / $0.96) and a Codex CAI row (max 48.6, $1.53, 105 steps) [B][S1][S2]. (2) Fable 5.2, Opus/Sonnet/Haiku 5.5, Astra/Sol 6.2, Luna numbers re-read and **unchanged** vs the earlier lane's incumbents table; this file adds output-token counts, minutes per task, sub-scores and step costs. (3) AA's default effort per model matches the API defaults: Fable high, Opus medium, Sonnet high, Haiku medium, Astra/Sol/Terra/Luna medium, Grok high [B][S1][V][S3][S5]. (4) Kimi K3.1 Pro, GLM-5.3, DeepSeek V4.1 Flash, MiMo, Qwen4 Max, Muse have **no usable effort curve** (one or two AA rows); stated in the table and Gaps. No price changed.
- **GPT-6.2 is the efficiency frontier at every effort.** Astra medium II 57.0 at $1.62 beats Opus 5.5 xhigh (57.5, $6.05) and sits within 2 points of Fable 5.2 low (53.9, $3.10) at about half its cost; Sol medium (52.4, $0.41) beats Opus 5.5 medium (48.3, $2.45) at one sixth the cost [B][S1].
- **Knee = the vendor default for OpenAI, one step lower for Claude.** Astra and Sol: `medium` is the knee ($0.08/pt and $0.02/pt for the step up from low), `high` adds 3.3 / 2.4 pt for +$0.45 / +$0.15, `xhigh` and `max` are poor (Astra max +0.4 II for +$1.48, 5.5x the medium output tokens) [B][S1]. Fable 5.2: `high` default is the knee; `xhigh` buys +0.3 II for +$5.75 per index task; `max` +2.6 II for +$11.71 and is **worse** than xhigh/high on the agent index (55.7 vs 58.5 / 58.2) [B][S1][S2].
- **Real degradation above a level (measured):** Fable 5.2 max < xhigh in Claude Code CAI (55.7 vs 58.5, $44.22 vs $15.47, 214 vs 95 steps); Codex Sol max < xhigh (48.6 vs 49.8); Astra max ≈ xhigh (+0.4 for 1.6x cost); Astra xhigh beats max on Terminal-Bench 4.1 and FrontierCode 2.0 inside the index (66.2 vs 64.6, 49.0 vs 45.4); Sol xhigh below Sol high on TB4.1 (55.1 vs 58.1) [B][S1][S2]. Anthropic's own docs say `max` is "prone to overthinking" and costs "often for only a small gain" [V][S3][S4].
- **Sonnet 5.5 is a steep curve with a low floor.** II 25.6 / 30.9 / 41.5 / 49.9 / 54.7; default `high` is below Sol low-to-medium territory at 3x the price. `medium` (30.9) collapses on FrontierCode (11.0) and Terminal-Bench 4.1 (30.3). Avoid below high for agent work; Sonnet max wins Terminal-Bench 4.1 inside the index (65.2, highest of any model in this sample) at $10.02 [B][S1].
- **Haiku 5.5 effort is cheap in dollars but expensive in tokens:** max uses 298M output tokens (5.6x medium) for +11.9 II, yet the whole curve costs $0.04 to $0.41 per index task. Anthropic says `medium` default, `low` skips searches and checks in long agent prompts [B][S1][V][S3]. In Claude Code CAI Haiku max scores 29.6 at $2.25 (tiered long-context price), below Terra and Sol low-to-medium rows [B][S2].
- **Luna: effort is a quality switch, not a cost switch.** low is unusable (II 9.7, TB4.1 0.0); medium 18.5; max 27.9 for $0.15. Terminal-Bench 4.1 never exceeds 12.6; Luna is for extraction/summarisation, not tool loops [B][S1][S2].
- **Grok 4.7 has nearly no effort curve that pays:** low 31.1 ($2.92) / high 35.2 ($6.18) / xhigh 35.4 ($7.77); xhigh adds +0.2 II for +$1.59. In Grok Build CAI xhigh scores 41.6 at $15.35 per task [B][S1][S2]. Per the run note, grok 2.x ignores effort for 4.7, so this is moot for the harness [L-by-note].

## Findings

### (a) Model × effort matrix [B][S1] (AA, v5.0.2, 2026-12-01)

Definitions. `$/task` = AA `intelligenceIndexCostPerTask.cost.total`: list price × measured uncached input, cache read/write, reasoning and answer tokens, averaged over index tasks. **Cost multiplier = cost/task(level) ÷ cost/task(model's default level)**; **token multiplier = canonical index output tokens (reasoning + answer) at the level ÷ the same at the default**. Default level = AA `release.defaultEffort`, which agrees with the vendor default for each model [S3][S5]. `$ per II pt` = (cost of this level − cost of the next lower level) ÷ (II gain); it is the marginal price of the step into this level. `min/task` = AA time per index task. Output tokens are in millions over the whole index (canonical count). Input tokens dominate the bill for every Claude and GPT row (e.g. Fable 5.2 max: $11,238 input vs $10,954 output over the index), so cost does not scale with reasoning tokens alone; AA index cost is a list-price figure and ignores subscription plans.

| Model | effort | II | $/task | cost x dflt | out tok M | tok x dflt | min/task | $ per II pt vs next lower | TB4.1 | FC2.0 | HLE-D |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Claude Fable 5.2 | max | 64.8 | $26.54 | 2.92 | 275.0 | 3.24 | 41.8 | +2.6 pt for +11.71 ($4.50/pt) | 61.6 | 48.8 | 80.2 |
| Claude Fable 5.2 | xhigh | 62.2 | $14.83 | 1.63 | 144.0 | 1.69 | 24.9 | +0.3 pt for +5.75 ($19.17/pt) | 61.6 | 47.6 | 75.8 |
| Claude Fable 5.2 | high (dflt) | 61.9 | $9.08 | 1.00 | 85.0 | 1.00 | 15.1 | +5.6 pt for +5.28 ($0.94/pt) | 60.1 | 49.1 | 73.8 |
| Claude Fable 5.2 | medium | 56.3 | $3.8 | 0.42 | 41.0 | 0.48 | 6.7 | +2.4 pt for +0.70 ($0.29/pt) | 54.5 | 41.3 | 66.3 |
| Claude Fable 5.2 | low | 53.9 | $3.1 | 0.34 | 35.0 | 0.41 | 5.5 | - | 54.5 | 38.4 | 60.8 |
| Claude Opus 5.5 | max | 59.1 | $10.04 | 4.10 | 218.0 | 5.07 | 25.1 | +1.6 pt for +3.99 ($2.49/pt) | 59.1 | 46.9 | 67.9 |
| Claude Opus 5.5 | xhigh | 57.5 | $6.05 | 2.47 | 101.0 | 2.35 | 16.0 | +5.7 pt for +2.59 ($0.45/pt) | 59.6 | 44.2 | 64.0 |
| Claude Opus 5.5 | high | 51.8 | $3.46 | 1.41 | 56.0 | 1.30 | 9.5 | +3.5 pt for +1.01 ($0.29/pt) | 56.1 | 35.9 | 55.6 |
| Claude Opus 5.5 | medium (dflt) | 48.3 | $2.45 | 1.00 | 43.0 | 1.00 | 7.2 | +13.5 pt for +1.47 ($0.11/pt) | 53.0 | 33.1 | 51.4 |
| Claude Opus 5.5 | low | 34.8 | $0.98 | 0.40 | 21.0 | 0.49 | 3.0 | - | 31.3 | 15.8 | 41.7 |
| Claude Sonnet 5.5 | max | 54.7 | $10.02 | 6.11 | 335.0 | 6.09 | 31.5 | +4.8 pt for +5.93 ($1.24/pt) | 65.2 | 41.9 | 53.3 |
| Claude Sonnet 5.5 | xhigh | 49.9 | $4.09 | 2.49 | 111.0 | 2.02 | 14.3 | +8.4 pt for +2.45 ($0.29/pt) | 56.6 | 35.6 | 44.1 |
| Claude Sonnet 5.5 | high (dflt) | 41.5 | $1.64 | 1.00 | 55.0 | 1.00 | 7.4 | +10.6 pt for +0.86 ($0.08/pt) | 43.9 | 25.5 | 33.8 |
| Claude Sonnet 5.5 | medium | 30.9 | $0.78 | 0.48 | 29.0 | 0.53 | 3.8 | +5.3 pt for +0.27 ($0.05/pt) | 30.3 | 11.0 | 23.8 |
| Claude Sonnet 5.5 | low | 25.6 | $0.51 | 0.31 | 21.0 | 0.38 | 2.6 | - | 20.2 | 7.1 | 20.6 |
| Claude Haiku 5.5 | max | 36.5 | $0.41 | 4.56 | 298.0 | 5.62 | 15.2 | +1.9 pt for +0.16 ($0.08/pt) | 33.3 | 34.9 | 29.6 |
| Claude Haiku 5.5 | xhigh | 34.6 | $0.25 | 2.78 | 151.0 | 2.85 | 10.1 | +4.6 pt for +0.09 ($0.02/pt) | 28.8 | 29.9 | 28.8 |
| Claude Haiku 5.5 | high | 30.0 | $0.16 | 1.78 | 90.0 | 1.70 | 6.7 | +5.4 pt for +0.07 ($0.01/pt) | 22.7 | 23.2 | 23.7 |
| Claude Haiku 5.5 | medium (dflt) | 24.6 | $0.09 | 1.00 | 53.0 | 1.00 | 4.2 | +6.0 pt for +0.05 ($0.01/pt) | 15.2 | 16.1 | 16.8 |
| Claude Haiku 5.5 | low | 18.6 | $0.04 | 0.44 | 30.0 | 0.57 | 2.3 | - | 12.6 | 8.0 | 14.1 |
| GPT-6.2 Astra | max | 62.2 | $4.0 | 2.47 | 66.0 | 5.50 | 17.0 | +0.4 pt for +1.48 ($3.70/pt) | 64.6 | 45.4 | 72.2 |
| GPT-6.2 Astra | xhigh | 61.8 | $2.52 | 1.56 | 27.0 | 2.25 | 9.5 | +1.5 pt for +0.45 ($0.30/pt) | 66.2 | 49.0 | 67.3 |
| GPT-6.2 Astra | high | 60.3 | $2.07 | 1.28 | 20.0 | 1.67 | 7.5 | +3.3 pt for +0.45 ($0.14/pt) | 62.1 | 47.1 | 65.9 |
| GPT-6.2 Astra | medium (dflt) | 57.0 | $1.62 | 1.00 | 12.0 | 1.00 | 5.5 | +11.3 pt for +0.96 ($0.08/pt) | 59.1 | 46.6 | 56.0 |
| GPT-6.2 Astra | low | 45.7 | $0.66 | 0.41 | 6.0 | 0.50 | 2.2 | - | 51.0 | 32.7 | 47.7 |
| GPT-6.2 Sol | max | 57.3 | $1.01 | 2.46 | 61.0 | 4.07 | 10.5 | +1.7 pt for +0.36 ($0.21/pt) | 60.1 | 44.4 | 64.0 |
| GPT-6.2 Sol | xhigh | 55.6 | $0.65 | 1.59 | 33.0 | 2.20 | 6.5 | +0.8 pt for +0.09 ($0.11/pt) | 55.1 | 42.8 | 61.8 |
| GPT-6.2 Sol | high | 54.8 | $0.56 | 1.37 | 23.0 | 1.53 | 5.6 | +2.4 pt for +0.15 ($0.06/pt) | 58.1 | 40.2 | 58.3 |
| GPT-6.2 Sol | medium (dflt) | 52.4 | $0.41 | 1.00 | 15.0 | 1.00 | 3.7 | +11.8 pt for +0.23 ($0.02/pt) | 53.5 | 41.4 | 50.7 |
| GPT-6.2 Sol | low | 40.6 | $0.18 | 0.44 | 7.0 | 0.47 | 1.7 | - | 37.9 | 31.4 | 34.5 |
| GPT-6.1 Terra | max | 51.4 | $0.96 | 5.65 | 99.0 | 7.07 | 15.6 | +6.1 pt for +0.56 ($0.09/pt) | 56.6 | 42.1 | 47.3 |
| GPT-6.1 Terra | xhigh | 45.3 | $0.4 | 2.35 | 35.0 | 2.50 | 6.8 | +2.8 pt for +0.14 ($0.05/pt) | 46.5 | 36.9 | 42.3 |
| GPT-6.1 Terra | high | 42.5 | $0.26 | 1.53 | 21.0 | 1.50 | 4.5 | +4.4 pt for +0.09 ($0.02/pt) | 42.9 | 37.5 | 35.4 |
| GPT-6.1 Terra | medium (dflt) | 38.1 | $0.17 | 1.00 | 14.0 | 1.00 | 3.0 | +8.7 pt for +0.10 ($0.01/pt) | 31.8 | 34.5 | 31.3 |
| GPT-6.1 Terra | low | 29.4 | $0.07 | 0.41 | 7.0 | 0.50 | 1.3 | - | 15.2 | 24.5 | 24.9 |
| GPT-6.1 Terra | non-reasoning | 30.5 | $0.23 | 1.35 | 10.0 | 0.71 | 2.7 | - | 26.3 | 33.4 | 14.5 |
| GPT-6 Luna | max | 27.9 | $0.15 | 3.75 | 110.0 | 4.40 | 9.0 | +4.4 pt for +0.05 ($0.01/pt) | 12.6 | 25.2 | 22.2 |
| GPT-6 Luna | xhigh | 23.5 | $0.1 | 2.50 | 56.0 | 2.24 | 5.8 | +2.0 pt for +0.03 ($0.01/pt) | 8.1 | 18.4 | 18.9 |
| GPT-6 Luna | high | 21.5 | $0.07 | 1.75 | 40.0 | 1.60 | 4.5 | +3.0 pt for +0.03 ($0.01/pt) | 5.1 | 18.6 | 15.6 |
| GPT-6 Luna | medium (dflt) | 18.5 | $0.04 | 1.00 | 25.0 | 1.00 | 2.8 | +8.8 pt for +0.03 ($0.00/pt) | 2.5 | 12.8 | 15.1 |
| GPT-6 Luna | low | 9.7 | $0.01 | 0.25 | 6.0 | 0.24 | 0.5 | - | 0 | 2.2 | 10.2 |
| GPT-6 Luna | non-reasoning | 9.4 | $0.07 | 1.75 | 9.0 | 0.36 | 1.6 | - | 1.5 | 1.6 | 6.3 |
| Grok 4.7 | xhigh | 35.4 | $7.77 | 1.26 | 148.0 | 1.20 | 22.3 | +0.2 pt for +1.59 ($7.95/pt) | 24.2 | 28.9 | 23.2 |
| Grok 4.7 | high (dflt) | 35.2 | $6.18 | 1.00 | 123.0 | 1.00 | 18.5 | +4.1 pt for +3.26 ($0.80/pt) | 24.7 | 27.5 | 23.6 |
| Grok 4.7 | low | 31.1 | $2.92 | 0.47 | 51.0 | 0.41 | 9.5 | - | 16.2 | 21.8 | 18.5 |
| GLM-5.3 | max (dflt) | 31.6 | $5.01 | 1.00 | 135.0 | 1.00 | 24.7 | +8.5 pt for +3.44 ($0.40/pt) | 40.9 | 21.6 | 17.9 |
| GLM-5.3 | low | 23.1 | $1.57 | 0.31 | 63.0 | 0.47 | 11.6 | - | 34.8 | 12.7 | 17.5 |
| DeepSeek V4.1 Flash 1017 | max | 32.4 | $0.6 | 1.30 | 174.0 | 1.30 | 13.9 | +3.7 pt for +0.14 ($0.04/pt) | 32.3 | 28.2 | 25.3 |
| DeepSeek V4.1 Flash 1017 | high (dflt) | 28.7 | $0.46 | 1.00 | 134.0 | 1.00 | 10.7 | +10.2 pt for +0.03 ($0.00/pt) | 29.8 | 16.8 | 20.8 |
| DeepSeek V4.1 Flash 1017 | non-reasoning | 18.5 | $0.43 | 0.93 | 51.0 | 0.38 | 7.0 | - | 9.1 | 6.1 | 7.1 |
| DeepSeek V4 Pro 0813 | max | 23.1 | $1.77 | 2.08 | 119.0 | 1.21 | 21.9 | +2.3 pt for +0.92 ($0.40/pt) | 14.1 | 17.1 | 19.5 |
| DeepSeek V4 Pro 0813 | high (dflt) | 20.8 | $0.85 | 1.00 | 98.0 | 1.00 | 15.1 | - | 6.1 | 16.7 | 20.5 |
| DeepSeek V4 Pro 0813 | non-reasoning | 12.6 | $0.98 | 1.15 | 58.0 | 0.59 | 16.3 | - | 1.5 | 10.3 | 7.2 |
| Muse Wonder | max | 43.7 | $6.95 | 1.52 | 113.0 | 1.55 | 19.8 | +3.2 pt for +2.39 ($0.75/pt) | 53.5 | 27.9 | 39.0 |
| Muse Wonder | high (dflt) | 40.5 | $4.56 | 1.00 | 73.0 | 1.00 | 14.0 | - | 38.4 | 26.6 | 34.5 |
| Muse Wonder Full | max | 49.9 | $None | - | 112.0 | - | None | - | 55.6 | 37.8 | 48.5 |
| Muse Spark 1.3 | max | 36.6 | $2.39 | - | 123.0 | - | 12.7 | - | 33.3 | 23.1 | 33.7 |
| Muse Ember | max (dflt) | 36.1 | $0.14 | 1.00 | 115.0 | 1.00 | 4.0 | +1.9 pt for +0.02 ($0.01/pt) | 41.9 | 27.0 | 25.1 |
| Muse Ember | xhigh | 34.2 | $0.12 | 0.86 | 90.0 | 0.78 | 3.5 | - | 35.9 | 22.0 | 23.6 |
| Kimi K3 (old gen, not K3.1) | low | 17.4 | $2.37 | n/a | 32 | n/a | 17.2 | AA lists only `low` with an II; `max` row has sub-scores only (TB4.1 12.6, HLE-D 26.9) | 12.6 | 10.9 | 14.0 |

Sub-score columns: TB4.1 = Terminal-Bench 4.1 %, FC2.0 = FrontierCode-AA 2.0 %, HLE-D = HLE-Diamond %, all inside the index, same version.

### Agent-loop view: AA Coding Agent Index v2.1, harness × model × effort [B][S2]

CAI cost is per task including every turn; it is the figure to budget with. Claude Code rows are AA "Default Fallback" rows (44 to 83 of 966 attempts served by an older Opus after a refusal), so they partly measure a fallback model [S2].

| Harness - model (effort) | CAI | $/task | min | steps |
|---|---|---|---|---|
| Claude Code - Fable 5.2 low / medium / high / xhigh / max | 48.0 / 53.0 / 58.2 / 58.5 / 55.7 | 2.49 / 2.89 / 7.51 / 15.47 / 44.22 | 13 / 15 / 31 / 53 / 129 | 22 / 26 / 55 / 95 / 214 |
| Claude Code - Opus 5.5 max (only effort listed) | 58.2 | 12.61 | 65 | 159 |
| Claude Code - Sonnet 5.5 max (only) | 56.3 | 11.40 | 87 | 249 |
| Claude Code - Haiku 5.5 max (only) | 29.6 | 2.25 (tiered) | 77 | 109 |
| Codex - Astra 6.2 low / medium / high / xhigh / max | 35.6 / 49.1 / 52.3 / 53.1 / 53.5 | 0.70 / 1.20 / 2.37 / 3.20 / 5.12 | 8 / 12 / 16 / 17 / 25 | 24 / 30 / 40 / 45 / 51 |
| Codex - Sol 6.2 low / medium / high / xhigh / max | 37.2 / 45.4 / 47.5 / 49.8 / 48.6 | 0.33 / 0.57 / 0.76 / 0.90 / 1.22 | 7 / 8 / 11 / 13 / 18 | 34 / 40 / 42 / 43 / 45 |
| Codex - GPT-6.1 Terra max (only) | 48.6 | 1.53 | 28 | 105 |
| Codex - GPT-6.1 Sol max / GPT-6 Astra max (previous gen) | 52.2 / 53.1 | 1.51 / 7.63 | 22 / 26 | 43 / 41 |
| Codex - Luna max (also in 9 other harnesses, 17.2 to 25.9) | 25.9 | 0.19 | 24 | 89 |
| Kimi Code CLI - Kimi K3.1 Pro (max) | 48.6 | 2.94 | 42 | 185 |
| Grok Build - Grok 4.7 (xhigh) | 41.6 | 15.35 | 37 | 174 |
| OpenCode - GLM-5.3 (max) | 40.1 | 5.41 | 53 | 114 |
| Muse Code - Muse Wonder Full (max) / Wonder (max) / Spark 1.3 (max) / Ember (max) | 54.5 / 44.5 / 36.8 / 39.7 | n/a / 7.59 / 4.34 / 0.22 | 34 / 27 / 24 / 20 | 202 / 201 / 215 / 225 |
| DeepSeek Harness - DeepSeek V4.1 Flash 1017 (max) | 36.8 | 0.32 | 31 | 99 |

Observations. Claude Code Fable 5.2: low to medium is +5.0 CAI for +$0.40, medium to high +5.2 for +$4.62, high to xhigh +0.3 for +$7.96, xhigh to max -2.8 for +$28.75 [B][S2]. Codex Astra: the CAI knee is `high` (52.3 at $2.37); xhigh +0.8 for +$0.83, max +0.4 for +$1.92. Codex Sol: knee `medium`/`high` (45.4 at $0.57, 47.5 at $0.76); `max` is below `xhigh`. Cost per CAI point: Sol medium $0.0126, Astra medium $0.0244, Fable 5.2 medium $0.0545, Fable high $0.129. Terra's 105 steps make it a long loop: it scores 48.6 at $1.53, only 3.2 points above Sol medium (45.4 at $0.57) for 2.7x the cost, so Terra max is not an agent-worker pick [B][S2].

### (b) Per model: peak, knee, degradation

| Model | Quality peak | Knee (best score per dollar still useful) | Evidence of degradation above a level |
|---|---|---|---|
| Fable 5.2 | max (II 64.8) on the index; xhigh/high on agent work | **high** (default; II 61.9, $9.08) for hard work; **medium** (56.3, $3.80) for cost-sensitive work; low II 53.9 is still above Opus 5.5 high | Claude Code CAI max 55.7 < xhigh 58.5 ≈ high 58.2 at 5.9x the cost of high [B][S2]. Index: xhigh 62.2 vs high 61.9 for 1.63x cost. TB4.1 xhigh = max = 61.6 [B][S1]. Anthropic: max "often for only a small gain" [V][S3]. |
| Opus 5.5 | max (59.1) | **medium** (default, 48.3, $2.45) up to **xhigh** (57.5, $6.05): the xhigh step is the efficient jump (+5.7 II for +$2.59) | CAI only max listed (58.2 at $12.61). Index max over xhigh: +1.6 II for +$3.99 and 2.2x tokens [B][S1]. Low collapses: II 34.8, FC2.0 15.8, TB4.1 31.3. |
| Sonnet 5.5 | max (54.7); TB4.1 peak 65.2 | **high** (default 41.5, $1.64) only if Claude is required; `xhigh` (49.9, $4.09) is the real quality step | Level `medium` below useful for code (FC2.0 11.0). max uses 335M output tokens, 6.1x high's cost for +13.2 II. Cost per II point is far worse than GPT-6.2 at every level [B][S1]. |
| Haiku 5.5 | max (36.5) | **medium** (default 24.6, $0.09) or **high** (30.0, $0.16) | max: 298M output tokens, 5.6x medium's, for +11.9 II; CAI max 29.6 at $2.25 over 77 minutes. Anthropic warns low skips searches/checks [V][S3]. |
| GPT-6.2 Astra | max (62.2) by II; **xhigh** by TB4.1, FC2.0 | **medium** (default, 57.0, $1.62); **high** (60.3, $2.07) when quality matters | max vs xhigh: +0.4 II for +$1.48; TB4.1 64.6 < 66.2 and FC2.0 45.4 < 49.0 at max; CAI max +0.4 over xhigh for 1.6x cost [B][S1][S2]. OpenAI: use xhigh "only when your evals show a clear benefit" [V][S5]. |
| GPT-6.2 Sol | max (57.3) by II | **medium** (52.4, $0.41); **high** (54.8, $0.56) | TB4.1 xhigh 55.1 < high 58.1 < max 60.1 (non-monotone); CAI xhigh 49.8 > max 48.6 [B][S1][S2]. low is 12 II below medium. |
| GPT-6.1 Terra | max (51.4) | **medium** (default 38.1, $0.17) → **xhigh** (45.3, $0.40) is the efficient jump (+7.2 for +$0.23); max costs $0.56 more for +6.1 II and 2.8x tokens | `low` (II 29.4) does not beat non-reasoning (30.5) and is worse on TB4.1 (15.2 vs 26.3), so never run Terra low for tool work. AutomationBench barely moves (56.2 to 60.2): effort does not help tool-form tasks [B][S1]. |
| GPT-6 Luna | max (27.9) | **medium** (18.5, $0.04) if it must run; the curve is cheap in dollars | low = II 9.7, TB4.1 0.0, AutomationBench 12.0 (broken); non-reasoning 9.4. Max costs 4.4x medium tokens. Hallucination floor: Omniscience -8.3 at max, -18.1 at low [B][S1]. |
| Grok 4.7 | xhigh (35.4), flat from high | **low** (31.1, $2.92) on price; high is the default | xhigh over high: +0.2 II for +$1.59; TB4.1 high 24.7 > xhigh 24.2 [B][S1]. |
| Kimi K3.1 Pro | single listed effort (max): II 46.6, TB4.1 68.2 (highest on AA), FC2.0 25.5 | unknown | No lower effort listed on AA. AA lists the older Kimi K3 only at `low` (II 17.4, $2.37, 17 min per task, token-hungry) [B][S1]. |
| GLM-5.3 | max (31.6) | unknown; low 23.1 at $1.57 vs max 31.6 at $5.01 ($0.40 per extra pt) | TB4.1 low 34.8 vs max 40.9 only +6. [B][S1] |
| DeepSeek V4.1 Flash 1017 | max (32.4) | **high** (28.7, $0.46) or max (+3.7 II for +$0.14) | Cheap either way; non-reasoning 18.5 at $0.43 shows reasoning is almost free there [B][S1]. |
| DeepSeek V4 Pro 0813 | max (23.1) | high (20.8) | Dominated by Flash 1017 on II at every level [B][S1]. |
| MiMo-V2.6-Pro, Qwen4 Max, Muse Spark 1.3, Muse Wonder | MiMo II 29.9 (no effort field); Qwen4 Max xhigh 42.8; Muse Wonder max 43.7 / high 40.5; Spark 1.3 max 36.6 | Muse Wonder high ($4.56) vs max ($6.95): +3.2 II for +$2.39 | Qwen4 Max and MiMo have one row only [B][S1]. |

### (c) Cross-model comparisons at equal cost (cost per index task, II v5.0.2) [B][S1]

| Budget | Options (II, $) | Winner |
|---|---|---|
| about $0.04 to 0.07 | Luna medium (18.5, $0.04); Haiku low (18.6, $0.04); Terra low (29.4, $0.07); Haiku medium (24.6, $0.09); Luna high (21.5, $0.07) | Terra low |
| about $0.15 to 0.18 | Luna max (27.9, $0.15); Haiku high (30.0, $0.16); Terra medium (38.1, $0.17); Sol low (40.6, $0.18) | Sol low, then Terra medium |
| about $0.4 | Sol medium (52.4, $0.41); Terra xhigh (45.3, $0.40); Haiku max (36.5, $0.41) | Sol medium |
| about $0.5 to 0.8 | Sol high (54.8, $0.56); Sol xhigh (55.6, $0.65); Astra low (45.7, $0.66); Sonnet low (25.6, $0.51); Sonnet medium (30.9, $0.78); Terra max (51.4, $0.96) | Sol high/xhigh |
| about $1.6 to 2.5 | Astra medium (57.0, $1.62) and high (60.3, $2.07); Sonnet high (41.5, $1.64); Opus medium (48.3, $2.45); Grok 4.7 low (31.1, $2.92) | Astra |
| about $3 to 4 | Fable low (53.9, $3.10) and medium (56.3, $3.80); Opus high (51.8, $3.46); Astra max (62.2, $4.00); Sonnet xhigh (49.9, $4.09); Kimi K3.1 Pro (46.6, $3.68) | Astra max by II; Fable medium by Claude |
| about $6 to 10 | Opus xhigh (57.5, $6.05); Fable high (61.9, $9.08); Opus max (59.1, $10.04); Sonnet max (54.7, $10.02) | Fable high |

Named comparisons from the brief. **Luna@max (27.9, $0.15) vs Sol@low (40.6, $0.18) vs Sonnet 5.5@medium (30.9, $0.78):** Sol low beats Luna max by 12.7 II at 1.2x the cost, and beats Sonnet medium by 9.7 II at 0.23x the cost [B][S1]. On agent loops Luna max is 25.9 CAI at $0.19, Sol low 37.2 at $0.33, so the order holds [B][S2]. **Opus 5.5@medium vs Astra@medium vs Sol@medium:** 48.3/$2.45 vs 57.0/$1.62 vs 52.4/$0.41. Equal-cost agent loops (CAI): Astra high 52.3 at $2.37 vs Fable 5.2 medium 53.0 at $2.89 vs Fable high 58.2 at $7.51; Sol xhigh 49.8 at $0.90 vs Terra max 48.6 at $1.53 vs Kimi K3.1 Pro 48.6 at $2.94 [B][S2]. Kimi K3.1 Pro has the best Terminal-Bench 4.1 on AA (68.2) but a weak FrontierCode 2.0 (25.5), so its index and agent scores understate terminal work and overstate nothing [B][S1].

### (d) Recommended effort per role, per model

Roles from the contract. "Inferred" means no per-effort benchmark exists for that role, the pick extends the nearest measured one.

| Role | Pick (harness · model · effort) | Evidence | Alternative |
|---|---|---|---|
| Architect / reasoner | Codex Astra **high** (II 60.3, $2.07, HLE-D 65.9); Claude Fable 5.2 **high** when Claude is required (II 61.9, HLE-D 73.8, Omniscience 64.0) | [B][S1]; Fable's lead on HLE-D (73.8 vs 65.9) and knowledge (64.0 vs 46.8) is the reason to pay 4.4x | Astra `xhigh` only if high fails; never Fable `max` (agent score drops) |
| Orchestrator / planner | Fable 5.2 **medium** (II 56.3, $3.80) or Astra **medium** ($1.62) | Planner turns are few and short; Fable medium costs 0.42x of default for -5.6 II; Anthropic "medium: balanced, agentic tasks" [B][S1][V][S3]. Inferred: no planner-only benchmark | Opus 5.5 default medium if the Claude-only seat is wanted |
| Long-horizon worker | Codex Astra **high** (CAI 52.3, $2.37, 16 min) or Sol **high** ($0.76, 47.5); Claude Code Fable 5.2 **high** (58.2, $7.51) when the best agent score matters | [B][S2]; Fable xhigh adds 0.3 at 2.1x cost | Kimi K3.1 Pro (max, 48.6, $2.94, 185 steps) for terminal-heavy work: TB4.1 68.2 [B][S1] |
| Reviewer | Astra **xhigh** (HLE-D 67.3, Omniscience 48.3, $2.52) for the single binding review; Fable **high** for knowledge-heavy review | OpenAI lists xhigh for "security and code review" [V][S5]; the index shows only +1.5 II over high, so use it for the binding pass only, not every pass. Review-specific benchmark: none (inferred) | Opus 5.5 xhigh (57.5, $6.05) as an independent-lab reviewer |
| Cheap / mechanical worker | Codex **Sol low or medium** (40.6 at $0.18; 52.4 at $0.41); **Terra medium** ($0.17) for writing/vision-adjacent chores; Haiku 5.5 **medium** ($0.09) if Claude is required | [B][S1]; Sol low beats Haiku max (36.5, $0.41) and Terra high (42.5) is within 2 II of Sol low at 1.4x cost. Haiku `low` skips checks per Anthropic [V][S3] | DeepSeek V4.1 Flash high (28.7, $0.46) as a non-US lane |
| Vision / computer-use worker | Terra **medium or high** (vendor: "visual understanding, and computer use" [V][S5]; AA MMMU-Pro 84.7 at max); Astra **high** for harder GUI work | No per-effort computer-use benchmark found (gap, inferred). Terra AutomationBench is flat across effort (56.2 to 60.2), so lower effort is fine for form-filling [B][S1] | Fable high (Claude computer-use tools) |
| Peer (second opinion) | A different lab's model than the author, at **medium**: Sol medium ($0.41) or Fable medium ($3.80); **high** when binding | [B][S1]; cheap independent opinion, same logic as the Gemini file | Grok 4.7 low (31.1, $2.92) is not cost-competitive; skip |

Do not pick: Luna low (II 9.7); Haiku/Sonnet `low` for agent loops; Fable `max` and Sol `max` as defaults; Astra `max` (5.5x the output tokens of medium); Grok 4.7 above `low` for cost (no gain), DeepSeek V4 Pro (dominated); Opus 5.5 `low` (-13.5 II vs medium).

Role effort cheat sheet (cost multiplier vs model default): Fable 5.2 low 0.34 / medium 0.42 / high 1.00 / xhigh 1.63 / max 2.92. Opus 5.5 0.40 / 1.00 / 1.41 / 2.47 / 4.10. Sonnet 5.5 0.31 / 0.48 / 1.00 / 2.49 / 6.11. Haiku 5.5 0.44 / 1.00 / 1.78 / 2.78 / 4.56. Astra 0.41 / 1.00 / 1.28 / 1.56 / 2.47. Sol 0.44 / 1.00 / 1.37 / 1.59 / 2.46. Terra 0.41 / 1.00 / 1.53 / 2.35 / 5.65. Luna 0.25 / 1.00 / 1.75 / 2.50 / 3.75. Grok 4.7 low 0.47 / high 1.00 / xhigh 1.26 [B][S1].

### Vendor guidance on effort [V]

- Anthropic effort page: Fable 5.2 "Start with `high`. Step up to `xhigh` ... where you've measured a gain"; "Reserve `max` for measuring the model's ceiling"; at max the model runs "slower and costs more than at `xhigh`, often for only a small gain". Opus 5.5 and Haiku 5.5 default `medium`, Opus 5 and Fable default `high`. Sonnet 5.5: `medium` for well-specified agentic coding, `high` for harder tasks; levels "calibrated differently" from Sonnet 5. Haiku 5.5: start with `medium`; `low` is more likely to "skip a search, stop early, or skip a check" [V][S3].
- Claude Code docs: `max` "may show diminishing returns and is prone to overthinking, so test before adopting it broadly"; "the same level name does not represent the same underlying value across models"; `medium` is the default on Fable 5.2, Opus 5.5, Sonnet 5.5 and Haiku 5.5 in Claude Code (note: this differs from the API default of `high` for Fable 5.2 and Sonnet 5.5) [V][S4]. Claude Code does not accept `max` in `effortLevel` or `modelSettings` for persistence [V][S4].
- OpenAI reasoning guide: `medium` is the default and "a well-balanced point on the pareto curve of latency, performance and cost"; `xhigh` "Only use when your evals show a clear benefit"; `max`: "If you are currently using `xhigh`, evaluate if `max` results in stronger performance" [V][S5]. Migration: start with `medium`; replace `none`/`minimal` with `low` [V][S5].
- Codex: Max "gives the selected model more time to reason about a single task"; **Ultra uses subagents to handle separate parts of a complex task in parallel** (automatic delegation, not deeper reasoning); "GPT-6 Luna supports reasoning efforts up to Max, but not Ultra" [V][S6]. AA does not rate Ultra; no cost or score data exists for it (gap).
- Anthropic Claude Code default `medium` combined with AA data: Opus 5.5 medium (48.3) vs xhigh (57.5) is a 9-point gap that costs 2.5x; for hard coding work set Opus `xhigh` explicitly; this matches Anthropic's older 4.7/4.8 advice ("Start with `xhigh` for coding and agentic use") [V][S3].

## Dissent

- Anthropic says Sonnet 5.5 `medium` suits "well-specified" agentic coding [V][S3]; AA scores Sonnet 5.5 medium at FrontierCode 2.0 11.0 and TB4.1 30.3 vs Sol medium 41.4 / 53.5 [B][S1]. "Well-specified" is doing the work in the vendor sentence; I did not measure a well-specified task set.
- OpenAI positions `xhigh` for code review and long runs; AA's Codex CAI says Astra xhigh is +0.8 over high for +$0.83 and Sol xhigh +2.3 over high for +$0.14 (Sol xhigh is efficient, Astra xhigh is mildly so) [B][S2][V][S5].
- Claude Code docs say `medium` is the CLI default for Fable 5.2 and Sonnet 5.5, while the API default and AA's default are `high` [S1][S3][S4]. A Claude Code session left at default therefore runs the CAI Fable medium row (53.0, $2.89), not the high row (58.2, $7.51); set effort explicitly for hard work.

## Gaps

- **Kimi K3.1 Pro, GLM-5.3, DeepSeek V4.1 Flash, V4 Pro, MiMo-V2.6-Pro, Qwen4 Max, Muse Spark/Wonder:** AA lists one to three efforts; no Kimi K3.1 curve, so no knee. Muse Spark 1.3 xhigh and Kimi K3 max rows have sub-scores only.
- **Vendor effort charts** (score vs cost plotted by effort in launch posts) were not extracted: the Anthropic and OpenAI launch posts were not opened within the call budget; no plotted values were transcribed. Follow-up: launch post for GPT-6.2 Astra/Sol (`openai.com/index/introducing-gpt-6-2-astra-sol/`) and Fable 5.2.
- **Terminal-Bench leaderboard, LMArena, SWE-rebench entries naming effort:** not re-checked here; `refresh-2026-12-01/03-benchmarks.md` holds tbench.ai and Vals rows with effort labels.
- **Codex Ultra** and Claude Code `ultracode`: no independent benchmark.
- **Overthinking in the qualitative sense** (over-engineering, scope creep) is not measured by AA; only token growth and non-monotone scores. No practitioner source was gathered (X lane owns it).
- **CAI per Opus/Sonnet/Haiku effort:** AA lists only max in Claude Code for those three; Fable 5.2 is the only Claude model with a full CAI curve. Index II and TB4.1 are the proxy.
- **Latency:** only AA minutes per index task (mean wall time) and not TTFT per effort for this file; see 03-benchmarks F2 for TTFT.
- AA numbers are a live page; Claude Code rows contain 5 to 9% fallback-served attempts.

## Sources

- [S1] Artificial Analysis per-model pages (embedded JSON: `intelligenceIndex`, `intelligenceIndexCostPerTask`, `canonicalIntelligenceIndexTokenCount`, `intelligenceIndexTimePerTask`, sub-scores, `release.defaultEffort`) — https://artificialanalysis.ai/models/{claude-fable-5-2, claude-opus-5-5, claude-sonnet-5-5, claude-haiku-5-5, gpt-6-2-astra, gpt-6-2-sol, gpt-6-1-terra, gpt-6-luna, grok-4-7, kimi-k3, kimi-k3-1-pro, glm-5-3, deepseek-v4-1-flash-1017, deepseek-v4-pro, mimo-v2-6-pro, qwen4-max, muse-wonder, muse-wonder-full, muse-spark-1-3, muse-ember} — accessed 2026-12-01 — all matrix numbers. Independent; live; re-check on every release.
- [S2] AA Coding Agent Index — https://artificialanalysis.ai/agents/coding-agents — accessed 2026-12-01 — 68 rows: index score, mean cost, wall time, steps, fallback counts per harness+model+effort. Independent; Claude rows partly fallback-served.
- [S3] Anthropic, Effort — https://platform.claude.com/docs/en/build-with-claude/effort — accessed 2026-12-01 — level table, per-model recommendations, defaults. Vendor.
- [S4] Claude Code, Model configuration — https://code.claude.com/docs/en/model-config — accessed 2026-12-01 — effort levels, Claude Code defaults, `max` overthinking warning. Vendor; excerpt via search.
- [S5] OpenAI, Reasoning models and Using GPT-6.2 — https://developers.openai.com/api/docs/guides/reasoning , https://developers.openai.com/api/docs/guides/latest-model — accessed 2026-12-01 — effort table and defaults. Vendor; excerpt via search.
- [S6] OpenAI Codex, Models — https://developers.openai.com/codex/models — accessed 2026-12-01 — Max vs Ultra, Luna efforts. Vendor; query-extracted by Firecrawl.
- Re-check on next model or CAI release: S1, S2, S4.
