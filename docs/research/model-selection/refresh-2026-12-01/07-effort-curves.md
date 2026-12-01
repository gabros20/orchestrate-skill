# 07 — Effort curves (Google scope) — refresh 2026-12-01

All AA numbers: Artificial Analysis Intelligence Index **v5.0.2** (includes AA-Briefcase v1.1, AutomationBench-AA, Terminal-Bench 4.1, FrontierCode-AA 2.0, AA-Omniscience v1.1, GDP.pdf, HLE-Diamond, CritPt v2, Terminal-Bench-Science 0.1), read from the live per-model pages' embedded JSON on 2026-12-01 [B][S1]. Grades: [V] vendor, [B] independent benchmark, [P] practitioner, [L] local. `II` = Intelligence Index. `cost/task` = AA "cost per Intelligence Index task" (list price x measured input, cache, reasoning and answer tokens, weighted over the index). Carbon and Argon are priced at **$4 / $20 per 1M tokens** in AA from 2026-12-01 (was $2 / $10 through 2026-11-30 [V][S5]); older blog numbers for them are at the old price.

## Summary

- **Changes vs catalog:** the catalog (2026-10-13) predates Gemini 4. New rows: Neon, Carbon, Hydrogen, Argon each get an effort map (below); `gemini-3.8-flash` is now dominated (Hydrogen medium: II 41.1 at $0.80 vs 3.8 Flash high: II 30.7 at $3.02 [B][S1]). Incumbent rows re-checked from AA: Opus 5.5, Sonnet 5.5, Haiku 5.5, GPT-6.2 Astra/Sol, GPT-6 Luna, Fable 5.2 (AA lists 5.2, the catalog seed says fable-5-1; not re-verified at 5.1). No catalog price changed; the Carbon/Argon price doubling on 2026-12-01 is new [V][S5].
- **Neon: `high` is the default and the knee; `xhigh` is a poor trade.** II 44.1 / 54.9 / 59.8 / 61.5 for low / medium / high / xhigh; cost/task $0.88 / $1.90 / $3.74 / $6.44. high to xhigh costs 1.72x and 2.30x the output tokens for +1.7 II points [B][S1]. Neon xhigh does lead AA's Coding Agent Index (58.6) but at $6.86 per task [B][S2].
- **Hydrogen: `high` is the knee, `low` collapses on agentic work.** II 26.9 / 41.1 / 51.0 / 54.1, cost $0.37 / $0.80 / $1.87 / $3.16. Terminal-Bench 4.1 sub-score: low 6.6%, medium 28.3%, high 56.1%, xhigh 55.1% (xhigh does not beat high) [B][S1]. Do not use Hydrogen `low` or `medium` for terminal or tool-loop work.
- **Carbon: do not use `low` to save money and do not use `high` by default.** Cost is not monotone in effort: low $7.19 > medium $6.59 < high $7.76, because lower effort makes more input-heavy turns (8.23B vs 6.45B input tokens) [B][S1]. II 54.2 / 58.4 / 60.1. `medium` (Google's default) is the best point.
- **Argon is dominated.** Only medium/high are on AA; high is both better (50.5 vs 47.7) and cheaper per index task ($7.06 vs $8.63) than medium. Hydrogen high (51.0 at $1.87) beats Argon high at about 4x lower cost [B][S1].
- **Google's own guidance matches the data on xhigh, not on medium.** Google says `high` for most tasks and `xhigh` "can cause overthinking on simpler prompts" [V][S6]; it recommends `medium` for interactive coding on Hydrogen, which AA contradicts (41.1 vs 51.0) [B][S1]. A practitioner test found Hydrogen medium reliable on small tasks [P][S9].
- **Cross-vendor: Google is not the cost leader at any equal-cost point on the index.** GPT-6.2 Sol high gets II 54.8 at $0.56; Astra medium 57.0 at $1.62; Neon medium 54.9 at $1.90 [B][S1]. On the Coding Agent Index Neon xhigh (58.6, $6.86) ties Claude Fable 5.2 high (58.2, $7.51) and beats Codex Astra max (53.5, $5.12) [B][S2].
- **Orchestrator has no per-effort data.** `/effort` reports "effort isn't adjustable" for it; Enterprise fixes Carbon (High) planner + Hydrogen (High) executor; Pro/Ultra lets you set planner and executor effort separately [V][S7]. AA has no Orchestrator entry (gap).

## Findings

### (a) Model x effort matrix — Gemini 4 family [B][S1] (AA live pages, 2026-12-01)

Cost multiplier = `cost/task(level) / cost/task(default level)`; token multiplier = canonical index output tokens (thinking + answer) ratio, same base. Default level per vendor [V][S5][S6]: Neon high, Hydrogen high, Carbon medium, Argon medium.

| Model | Effort | II | Cost/task | Cost x default | Output tokens (M, whole index) | Tokens x default | Min per index task | II per $ | Step cost (vs previous level) |
|---|---|---|---|---|---|---|---|---|---|
| Neon | low | 44.1 | $0.88 | 0.24 | 28 | 0.23 | 3.8 | 50.0 | |
| Neon | medium | 54.9 | $1.90 | 0.51 | 63 | 0.51 | 8.4 | 28.8 | +10.8 pt for 2.16x ($0.09/pt) |
| Neon | **high (default)** | 59.8 | $3.74 | 1.00 | 123 | 1.00 | 15.5 | 16.0 | +4.9 pt for 1.97x ($0.37/pt) |
| Neon | xhigh | 61.5 | $6.44 | 1.72 | 283 | 2.30 | 23.1 | 9.6 | +1.7 pt for 1.72x ($1.56/pt) |
| Hydrogen | low | 26.9 | $0.37 | 0.20 | 20 | 0.18 | 1.5 | 73.2 | |
| Hydrogen | medium | 41.1 | $0.80 | 0.43 | 54 | 0.49 | 4.0 | 51.5 | +14.2 pt for 2.17x ($0.03/pt) |
| Hydrogen | **high (default)** | 51.0 | $1.87 | 1.00 | 110 | 1.00 | 8.4 | 27.2 | +9.9 pt for 2.35x ($0.11/pt) |
| Hydrogen | xhigh | 54.1 | $3.16 | 1.69 | 304 | 2.75 | 15.2 | 17.1 | +3.1 pt for 1.69x ($0.42/pt) |
| Carbon | low | 54.2 | $7.19 | 1.09 | 84 | 0.68 | 28.6 | 7.5 | |
| Carbon | **medium (default)** | 58.4 | $6.59 | 1.00 | 124 | 1.00 | 26.2 | 8.9 | +4.2 pt, cost 0.92x (cheaper) |
| Carbon | high | 60.1 | $7.76 | 1.18 | 205 | 1.65 | 34.1 | 7.8 | +1.8 pt for 1.18x ($0.66/pt) |
| Argon | medium (default) | 47.7 | $8.63 | 1.00 | 82 | 1.00 | 23.0 | 5.5 | |
| Argon | high | 50.5 | $7.06 | 0.82 | 113 | 1.39 | 24.9 | 7.2 | +2.8 pt, cost 0.82x (cheaper) |
| Argon | low | not on AA | | | | | | | |

Per-benchmark sub-scores by effort (index components, %) [B][S1]:

| Model / effort | Terminal-Bench 4.1 | FrontierCode 2.0 | AutomationBench | HLE-Diamond | Omniscience (net) |
|---|---|---|---|---|---|
| Neon low / med / high / xhigh | 32.8 / 55.1 / 63.6 / 65.2 | 26.9 / 36.9 / 43.3 / 44.4 | 76.0 / 77.8 / 79.2 / 79.3 | 54.2 / 63.6 / 68.4 / 71.3 | 48.5 / 51.1 / 53.8 / 54.8 |
| Hydrogen low / med / high / xhigh | 6.6 / 28.3 / 56.1 / 55.1 | 9.3 / 31.5 / 36.3 / 39.0 | 60.5 / 72.0 / 74.4 / 76.1 | 32.2 / 47.7 / 54.9 / 58.8 | 36.1 / 41.9 / 43.7 / 46.3 |
| Carbon low / med / high | 62.1 / 61.6 / 66.2 | 29.6 / 39.5 / 40.6 | 63.5 / 77.6 / 77.8 | 61.9 / 67.4 / 69.1 | 39.2 / 46.8 / 53.5 |
| Argon med / high | 56.1 / 58.1 | 25.0 / 25.7 | 75.8 / 77.5 | 42.5 / 56.7 | 41.1 / 46.1 |

Latency / speed (Nov 19 AA snapshot via Valyu, so Dec 1 values may differ) [B][S8]: output speed Hydrogen 165 tok/s (high) and 170 (xhigh); Neon 101 (high) and 110 (xhigh); Argon 66 (high); Carbon 56 (high). Time to first answer token at high: Hydrogen 20.1 s, Neon 40.6 s, Argon 48.6 s, Carbon 72.9 s; xhigh adds to 45.2 s (Hydrogen) and 56.5 s (Neon). AA live page on 2026-12-01 gives Neon xhigh 68.0 s TTFT, 102 tok/s [B][S1]. Time per index task is in the table above.

### Coding Agent Index (Antigravity CLI harness) [B][S2] (AA, 2026-12-01)

AA publishes **one effort per Gemini 4 model** in the Antigravity harness (the effort is the model's top or default evaluated one), so there is no Gemini 4 effort curve for the agent index. The same page does give full curves for Claude Fable 5.2 (Claude Code) and GPT-6.2 Astra/Sol (Codex), useful as incumbents.

| Harness - model (effort) | Coding Agent Index | Mean cost/task | Mean wall time (s) | Steps |
|---|---|---|---|---|
| Antigravity CLI - Neon (xhigh) | 58.6 | $6.86 | 1829 | 177 |
| Antigravity CLI - Carbon (high) | 55.5 | $9.75 | 2015 | 186 |
| Antigravity CLI - Hydrogen (xhigh) | 52.3 | $4.45 | 1926 | 405 |
| Antigravity CLI - Argon (high) | 45.5 | $9.46 | 2264 | 171 |
| Claude Code - Fable 5.2 low / medium / high / xhigh / max | 48.0 / 53.0 / 58.2 / 58.5 / 55.7 | $2.49 / $2.89 / $7.51 / $15.47 / $44.22 | 801 / 908 / 1879 / 3195 / 7768 | 22 / 26 / 55 / 95 / 214 |
| Codex - GPT-6.2 Astra low / medium / high / xhigh / max | 35.6 / 49.1 / 52.3 / 53.1 / 53.5 | $0.70 / $1.20 / $2.37 / $3.20 / $5.12 | 469 / 695 / 947 / 992 / 1507 | 24 / 30 / 40 / 45 / 51 |
| Codex - GPT-6.2 Sol low / medium / high / xhigh / max | 37.2 / 45.4 / 47.5 / 49.8 / 48.6 | $0.33 / $0.57 / $0.76 / $0.90 / $1.22 | 432 / 506 / 635 / 756 / 1051 | 34 / 40 / 42 / 43 / 45 |

Observation: the Valyu article quotes Argon at $6.84 mean cost on Nov 19 [S8]; AA now shows $9.46 (Carbon/Argon price doubling is the likely cause, not verified). Hydrogen takes 405 steps, 2 to 8x the others, which is what makes it expensive per agent task despite cheap tokens.

### Incumbents on the same index (for role comparisons only) [B][S1]

| Model | low | medium | high | xhigh | max | Cost/task at those levels |
|---|---|---|---|---|---|---|
| Claude Opus 5.5 (II) | 34.8 | 48.3 | 51.8 | 57.5 | 59.1 | $0.98 / $2.45 / $3.46 / $6.05 / $10.04 |
| Claude Sonnet 5.5 | 25.6 | 30.9 | 41.5 | 49.9 | 54.7 | $0.51 / $0.78 / $1.64 / $4.09 / $10.02 |
| Claude Haiku 5.5 | 18.6 | 24.6 | 30.0 | 34.6 | 36.5 | $0.04 / $0.09 / $0.16 / $0.25 / $0.41 |
| Claude Fable 5.2 | 53.9 | 56.3 | 61.9 | 62.2 | 64.8 | $3.10 / $3.80 / $9.08 / $14.83 / $26.54 |
| GPT-6.2 Astra | 45.7 | 57.0 | 60.3 | 61.8 | 62.2 | $0.66 / $1.62 / $2.07 / $2.52 / $4.00 |
| GPT-6.2 Sol | 40.6 | 52.4 | 54.8 | 55.6 | 57.3 | $0.18 / $0.41 / $0.56 / $0.65 / $1.01 |
| GPT-6 Luna | 9.7 | 18.5 | 21.5 | 23.5 | 27.9 | $0.01 / $0.04 / $0.07 / $0.10 / $0.15 |
| Gemini 3.8 Flash | 22.5 | 30.1 | 30.7 | n/a | n/a | $1.14 / $2.61 / $3.02 |
| Grok 4.7 | 31.1 | n/a | 35.2 | 35.4 | n/a | $2.92 / n/a / $6.18 / $7.77 |

Gemini 3.8 Flash per-index output tokens: low 140M, medium 83M, high 125M canonical output tokens; low emits the most tokens of the three, which is why medium is its knee (high gains 0.6 II for 1.16x cost) [B][S1]. Gemini 3.7 Flash and 3.6 Flash have **no Intelligence Index value on v5.0.2** (null on their AA pages); only sparse sub-scores exist (3.7 Flash high Terminal-Bench 4.1 12.6%, 3.6 Flash high 7.1%; 3.8 Flash high 18.2%) [B][S1]. Gemini 3.1 Pro: AA page returns a stub with no data.

### (b) Per model: peak, knee, degradation

| Model | Quality peak | Knee (best score per dollar that is still useful) | Evidence of degradation above a level |
|---|---|---|---|
| Neon | xhigh (II 61.5) | **high** (II 59.8): xhigh costs +$2.70 per task for +1.7 pt; medium is the best II/$ above 50 | No score drop, but 2.3x output tokens and +7.6 min per task for 1.7 pt; AA labels Neon xhigh "very verbose" (283M tokens, rank 93/95) [B][S1]. Google: xhigh "increases latency and token use" [V][S6] |
| Hydrogen | xhigh (II 54.1) | **high** (II 51.0); medium has the best II/$ above 40 but fails agent work | Terminal-Bench 4.1: xhigh 55.1 < high 56.1 (within noise, no gain) at 2.75x tokens; AA "very verbose", 304M tokens [B][S1]. Google: xhigh "can cause overthinking on simpler prompts" [V][S3] |
| Carbon | high (II 60.1) | **medium** (II 58.4, cheaper than low and high) | Cost non-monotone: low costs more than medium ($7.19 vs $6.59) from more input-heavy turns; high adds 1.65x output tokens for +1.7 pt [B][S1]. Practitioner: Carbon low produced zero thinking tokens in 11 of 12 runs and made puzzle and change-log mistakes [P][S9] |
| Argon | high (II 50.5) | **high** (cheaper than medium on AA) | Medium is dominated by high on both score and cost [B][S1]. Practitioner: Argon medium skipped thinking in 34 of 36 runs and got logic puzzles wrong; Argon high got them right [P][S9] |
| Gemini 3.8 Flash | high (30.7) | **medium** (30.1) | high is +0.6 pt for +16% cost [B][S1]; superseded by Hydrogen [B] |
| Incumbents, for contrast | Fable 5.2 max (II 64.8) | Fable 5.2 high; Astra high | Claude Code Fable 5.2 on the Coding Agent Index: max 55.7 < xhigh 58.5 and high 58.2, at $44.22 vs $15.47 vs $7.51 per task. Real overthinking above xhigh [B][S2]. Codex Sol: xhigh 49.8 > max 48.6; Astra max gains 0.4 over xhigh for 1.6x cost [B][S2] |

### (c) Cross-model comparisons at equal cost

Index (II) at roughly equal cost per index task [B][S1]:

| Budget | Options (II, cost) |
|---|---|
| about $0.8 to 0.9 | Neon low (44.1, $0.88); Hydrogen medium (41.1, $0.80); Sol medium (52.4, $0.41), Sol xhigh (55.6, $0.65); Astra low (45.7, $0.66); Opus low (34.8, $0.98) |
| about $1.9 | Neon medium (54.9, $1.90); Hydrogen high (51.0, $1.87); Astra medium (57.0, $1.62); Astra high (60.3, $2.07); Opus medium (48.3, $2.45); Sonnet medium (30.9, $0.78) |
| about $3.2 to 3.8 | Neon high (59.8, $3.74); Hydrogen xhigh (54.1, $3.16); Fable 5.2 low (53.9, $3.10) and medium (56.3, $3.80); Opus high (51.8, $3.46); Astra max (62.2, $4.00) |
| about $6.4 to 7.8 | Neon xhigh (61.5, $6.44); Carbon medium (58.4, $6.59); Carbon high (60.1, $7.76); Argon high (50.5, $7.06); Opus xhigh (57.5, $6.05) |

Reading: at every budget a GPT-6.2 point is at or above the Google point on II; Neon medium and Hydrogen high sit near Opus-medium cost but ahead of it on II. Hydrogen xhigh (54.1, $3.16) matches Carbon low (54.2, $7.19) at 56% lower cost [B][S1]. Neon high (59.8, $3.74) matches Carbon high (60.1, $7.76) at 52% lower cost.

Coding Agent Index at roughly equal cost per task [B][S2]: about $2.4 to 3.2: Fable 5.2 medium 53.0 ($2.89) and Astra high 52.3 ($2.37) / xhigh 53.1 ($3.20); about $4.5 to 5.1: Hydrogen xhigh 52.3 ($4.45) vs Astra max 53.5 ($5.12); about $6.9 to 7.5: Neon xhigh 58.6 ($6.86) vs Fable 5.2 high 58.2 ($7.51). Neon matches Fable's best agent score at 9% lower cost; Codex Astra buys 52 to 53 at half the price of Hydrogen xhigh.

### (d) Recommended effort per role, per model

Roles from the contract: architect/reasoner, orchestrator/planner, long-horizon worker, reviewer, cheap/mechanical worker, vision/computer-use worker, peer. Each pick cites the row that justifies it. Anything not measured is marked "inferred".

| Role | Gemini 4 pick (harness `agy`) | Evidence |
|---|---|---|
| Architect / reasoner | **Neon high** by default, **Neon xhigh** only when high fails on a hard problem; Carbon medium when quality matters more than time and the budget allows (II 58.4, $6.59, 26 min per task) | Neon xhigh +1.7 II / +HLE 2.9 pt for 1.72x cost [B][S1]; Google: reserve xhigh "where high falls short" [V][S6]; Carbon is for deep debugging/architecture per Google [V][S4] but is 1.8x Neon high's cost for the same II |
| Orchestrator / planner | **Neon high** as planner, executor Hydrogen high (this is the `gemini-pro-orchestrator-neon` default; effort of Orchestrator is not user-adjustable in `agy`) | [V][S7]; Enterprise variant Carbon High + Hydrogen High; no AA data on the pair (gap) |
| Long-horizon worker | **Hydrogen high** (Terminal-Bench 4.1 56.1, II 51.0, $1.87); **Neon high** if the task is hard multi-file (TB 4.1 63.6, FrontierCode 43.3) | [B][S1]; Hydrogen takes 405 steps in AA's agent run, so budget turns [B][S2]; Carbon is slow (34 min per task at high) |
| Reviewer | **Neon high** (HLE 68.4, Omniscience 53.8); Carbon medium for security/adversarial review | [B][S1]; Google positions Carbon for security verification [V][S4]; no review-specific benchmark per effort (gap) |
| Cheap / mechanical worker | **Hydrogen medium** for single-file, non-agent edits only; **Hydrogen high** the moment it uses tools; never `low` | Hydrogen low: II 26.9, TB 4.1 6.6 [B][S1]; medium TB 4.1 28.3; practitioner: medium handled small tasks without error [P][S9]. For truly mechanical load, GPT-6.2 Sol medium (II 52.4 at $0.41) or Haiku 5.5 high ($0.16, II 30.0) are cheaper per point [B][S1] |
| Vision / computer-use worker | **Hydrogen high** (multimodal; Google markets agentic video understanding) | Capability claim [V][S3]; no per-effort vision/computer-use benchmark found (gap, inferred) |
| Peer (second opinion) | **Neon medium** (II 54.9, $1.90, 8.4 min) as a cheap independent opinion, **Neon high** when it must be binding | [B][S1] |

Do not pick: Argon at any effort (dominated by Hydrogen high on score and cost [B][S1]); Hydrogen `low` for anything agentic; Carbon `low` (more expensive than medium, weaker, skips thinking [B][S1][P][S9]); Neon/Hydrogen `xhigh` as a default (token cost 2.3x to 2.75x for 1.7 to 3.1 points).

Cost-multiplier cheat sheet, same table base (cost x vs the model's default): Neon low 0.24 / medium 0.51 / high 1.00 / xhigh 1.72; Hydrogen 0.20 / 0.43 / 1.00 / 1.69; Carbon 1.09 / 1.00 / 1.18; Argon 1.00 / 0.82 [B][S1]. Formula: `cost(level) / cost(default)` with cost = AA cost per Intelligence Index task = sum over tasks of (uncached input, cache read, cache write, reasoning, answer tokens) x list price, weighted by index weight [S1]. Input tokens are 55 to 65% of the Neon bill (Neon high: input $2.39 of $3.74 per task), so cost does not scale with reasoning tokens alone.

## Dissent

- Google recommends Hydrogen `medium` for interactive coding and Neon/Carbon medium or lower in places [V][S3]; AA scores say `medium` on Hydrogen is 10 points below high (41.1 vs 51.0) [B][S1], and AIHubMix calls it "a latency setting, not a quality setting" [P][S10]. The practitioner test in [S9] (small sample, 3 runs per setting, six settings) found Hydrogen medium got every run right and recommends Hydrogen medium for everyday code and Neon low or medium when someone is waiting; it also found Argon medium and Carbon low skipped thinking. These are small-task results; AA measures hard agentic tasks. Both can be true.
- AIHubMix says "start at high, reserve xhigh" [S10]; its "hard debugging: xhigh or Carbon" line is the opposite of the cost data above for Carbon (Neon high matches Carbon on II at half the cost).
- Valyu (Nov 19 snapshot, old Carbon/Argon price) shows Argon high at $6.84 per coding-agent task and Carbon high at $9.75 [S8]; AA now shows Argon $9.46 [S2]. The ranking holds, the absolute dollars move with price and snapshot.

## Gaps

- **Argon low** is not on AA, and the abuango test found Argon low and medium skip thinking, so Argon effort data is thin.
- **Coding Agent Index per Gemini 4 effort** does not exist (one effort per model). No Gemini 4 effort curve on Terminal-Bench leaderboards or SWE-rebench was found; the AA sub-score TB 4.1 per effort above is the closest.
- **Orchestrator (Neon / Carbon)** has no AA entry and no per-effort data; `/effort` reports it non-adjustable. Planner+executor pair cost and quality are unmeasured; only Google's description exists [V][S7].
- **Gemini 3.7 / 3.6 Flash and 3.1 Pro**: no Intelligence Index on v5.0.2 (3.7/3.6 null, 3.1 Pro page empty). Not usable for effort selection.
- **Vendor effort charts**: Google's launch posts state numbers in text (Hydrogen "51 vs. 50 ... 54 at xhigh" [V][S3]; Neon "32% lower cost per task than Carbon" [S11]) but I did not extract a plotted effort-vs-cost chart; no points were transcribed from images. A Neon launch-chart transcription would be a follow-up.
- **Latency**: only the Nov 19 snapshot has TTFT and tok/s for non-xhigh levels; AA Dec 1 live page showed the top level only for Neon. Medium and low latency per level are not measured by me [L not run; `agy models` lists only Hydrogen on this account and no prompts were sent].
- **Reviewer, vision and computer-use roles** have no per-effort benchmark; those picks are inferred.
- **LMArena, SWE-rebench, Terminal-Bench leaderboard** entries naming effort for Gemini 4: not checked within the call budget.
- Index version moved v5.0.1 (Nov 13) to v5.0.2 (Dec 1); Neon xhigh II 61 to 61.5, so per-point comparisons across snapshots can differ by 1 point.

## Sources

- [S1] Artificial Analysis per-model pages (embedded JSON: intelligenceIndex, intelligenceIndexCostPerTask, canonicalIntelligenceIndexTokenCount, per-benchmark scores) — https://artificialanalysis.ai/models/gemini-4-neon , /gemini-4-hydrogen , /gemini-4-carbon , /gemini-4-argon , /gemini-3-8-flash , /claude-opus-5-5 , /claude-sonnet-5-5 , /claude-haiku-5-5 , /claude-fable-5-2 , /gpt-6-2-astra , /gpt-6-2-sol , /gpt-6-luna , /grok-4-7 — accessed 2026-12-01 — all numbers in the matrices. Reliable, independent; live page, will change. Re-check whenever a model ships.
- [S2] Artificial Analysis Coding Agent Index — https://artificialanalysis.ai/agents/coding — accessed 2026-12-01 — indexScore, costUsd, wall time, steps per harness+model+effort. Independent; per-entry values are means over three datasets (SWE-Atlas QnA, FrontierCode 2.0, Terminal-Bench v4).
- [S3] Google, "Introducing Gemini 4 Hydrogen" — https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/ — accessed 2026-12-01 — "51 vs. 50, and reaching 54 at xhigh". Vendor; and Google AI Studio "What's new in Gemini 4 Hydrogen" — https://ai.google.dev/gemini-api/docs/whats-new-gemini-4-hydrogen — accessed 2026-12-01 — levels table, "can cause overthinking on simpler prompts", $1.50/$7.50.
- [S4] Google AI Studio "What's new in Gemini 4 Carbon" — https://ai.google.dev/gemini-api/docs/whats-new-gemini-4-carbon — accessed 2026-12-01 — default medium; low "Quality can drop on hard tasks"; price rises to $4/$20 on 2026-12-01.
- [S5] Google AI Studio "What's new in Gemini 4 Argon" / "Neon" — https://ai.google.dev/gemini-api/docs/whats-new-gemini-4-argon , /whats-new-gemini-4-neon — accessed 2026-12-01 — level tables; Neon default high with xhigh; Argon default medium; Neon $3/$15. Vendor (query-extracted by Firecrawl).
- [S6] Google AI Studio Neon page, thinking-level paragraph — same URL as S5 — "Start with high ... reserve xhigh ... Using xhigh increases latency and token use."
- [S7] Antigravity docs `models.md` and `cli/commands/effort.md` (local copies in `antigravity-docs/`, scraped 2026-12-01) — Orchestrator roles, planner/executor choices, Enterprise fixed Carbon High + Hydrogen High, `/effort` not adjustable for Orchestrator, `--effort` values. Vendor.
- [S8] Valyu "Gemini 4 Compared" — https://www.valyu.ai/blogs/gemini-4-neon-vs-carbon-vs-hydrogen-vs-argon — accessed 2026-12-01 (published 2026-11-19) — AA Nov 19 snapshots (speed, TTFT, Coding Agent Index). Secondary summary of AA; a vendor of search APIs, mild commercial interest.
- [S9] abuango.me "Choosing between Gemini 4 models" — https://abuango.me/blog/choosing-between-gemini-4-models/ — accessed 2026-12-01 — practitioner tests (3 runs x 6 settings), thinking-token counts per level. Single author, small sample.
- [S10] AIHubMix "Gemini 4 Hydrogen Thinking Levels" — https://aihubmix.com/blog/gemini-4-hydrogen-thinking-levels-low-medium-high-xhigh — accessed 2026-12-01 (published 2026-11-13) — AA v5.0.1 snapshot restated with commentary. Gateway vendor; restates AA, adds interpretation.
- [S11] NYU Shanghai RITS, "Gemini 4 Neon beats Carbon on the index at lower cost per task" — https://rits.shanghai.nyu.edu/ai/gemini-4-neon-beats-carbon-on-the-index-at-lower-cost-per-task/ — accessed 2026-12-01 (search excerpt only) — Neon 61 at xhigh; Google claim "32% lower cost per task than Carbon at its own default". Secondary.
- Re-check on next Gemini or incumbent release: S1, S2, S4 (price date), S7.
