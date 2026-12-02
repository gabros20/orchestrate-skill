# Synthesis: non-Google catalog sweep, 2026-12-01

Trigger: a **sweep**. The non-Google rows dated from 2026-10-13 and are seven weeks old. Since then:
- Fable 5.2, GPT-6.2 Astra/Sol and GPT-6.1 Terra shipped, plus Kimi K3.1 Pro and Muse Ember.
- Cursor became Grok Build.
- Artificial Analysis re-based its indexes to II v5.0.2 and CAI v2.1.

All 7 lanes returned. Lane 4 (X) died on a network error and was re-run from its saved corpus of 1,803 posts (1,599 from 2026-10-02 on), with no new X calls. Google rows come from `../refresh-2026-12-01/` and are unchanged here.

Grades: [V] vendor, [B] independent benchmark, [P] practitioner, [L] local probe. **Every score in this file is on II v5.0.2 or CAI v2.1** (harness + model + effort). Old v4.3.2 cells are replaced, never compared.

**Final gate:** ran three rounds, Opus, fresh context (`.orchestrate/review-task9-final-r{1,2,3}.md`).
- r1 failed with 1 high (the grinder pick), plus medium and low findings; all 14 were fixed.
- r2 failed with 1 medium (the Kimi peer id) and 7 low; all fixed.
- r3 passed.

## Changes vs catalog

| Row | Old → new | Grade | Lane |
|---|---|---|---|
| Index base | Non-Google cells re-based to II v5.0.2 / CAI v2.1. The "unmarked = v4.3.2" note goes away. | [B] | 3, 7 |
| `claude-fable-5-1` | **→ `claude-fable-5-2`** (2026-11-09; the `fable` alias in Claude Code 2.1.333).<br>Price $10/$50 → **$8/$40**.<br>II 64.8 max / 62.2 xhigh / **61.9 high ($9.08)** / 56.3 medium ($3.80).<br>CAI xhigh 58.5 ($15.47), **high 58.2 ($7.51)**, max 55.7 ($44.22): **max regresses**.<br>Forced tool use now returns 400.<br>Defaults: API high, Claude Code medium. | [V] [B] [L] | 1, 2, 3, 7 |
| `claude-opus-5-5` | Price unchanged ($4/$20).<br>II 59.1 max ($10.04) / 57.5 xhigh ($6.05) / 51.8 high ($3.46) / 48.3 medium.<br>CAI max 58.2 ($12.61), the only CAI row.<br>Claude Code default medium.<br>The "nerf after 11-03" claim is contested: a tracker and one eval show no regression. | [B] [V] [P] | 3, 5, 7 |
| `claude-sonnet-5-5` | II 54.7 max ($10.02) / 49.9 xhigh ($4.09) / 41.5 high / 30.9 medium.<br>CAI max 56.3 ($11.40).<br>Medium collapses (FrontierCode 11.0). | [B] | 3, 7 |
| `claude-haiku-5-5` | II 36.5 max ($0.41) / 34.6 xhigh ($0.25) / 30.0 high ($0.16) / 24.6 medium ($0.09).<br>CAI max 29.6 ($2.25 tiered).<br>Haiku 4.5 is still Active; Opus 4.5 is Deprecated. | [B] [V] | 1, 3, 7 |
| `gpt-6-astra` | **→ `gpt-6.2-astra`**. Codex labels 6-astra "Previous generation".<br>Price $10/$50 → **$8/$40**; above 272K input, 2× input and 1.5× output.<br>Context: 272K in Codex.<br>II 62.2 max / 61.8 xhigh ($2.52) / **60.3 high ($2.07)** / 57.0 medium ($1.62).<br>CAI 53.5 max / 53.1 xhigh ($3.20) / 52.3 high ($2.37). | [V] [L] [B] | 1, 2, 3, 7 |
| `gpt-6.1-sol` | **→ `gpt-6.2-sol`** ("Previous generation").<br>Price $2/$10; same >272K billing.<br>Codex context **500K** [L] (closes the 272K-vs-500K question).<br>II 57.3 max / 55.6 xhigh ($0.65) / 54.8 high ($0.56) / **52.4 medium ($0.41)** / 40.6 low ($0.18).<br>CAI **xhigh 49.8 ($0.90)** / max 48.6 (regresses) / high 47.5 / medium 45.4 ($0.57). | [V] [L] [B] | 1, 2, 3, 7 |
| `gpt-6.1-terra` | absent → new row: "visual understanding and computer use" [V].<br>II 51.4 max ($0.96) / 42.5 high ($0.26) / 38.1 medium ($0.17).<br>CAI max 48.6 ($1.53, 105 steps).<br>**Dominated by Sol as a worker.** Vision/CU niche only. | [V] [B] | 1, 3, 7 |
| `gpt-6-luna` | II 27.9 max ($0.15); CAI max 25.9 ($0.19).<br>**Dominated by Sol low** (II 40.6 at $0.18). | [B] | 3, 7 |
| Codex efforts | The 6.2 and Terra models default to `low` in Codex; Luna defaults to medium. `ultra` = auto-delegation (refused on lanes).<br>gpt-5.6-sol/-terra retire 2026-12-23 [L; not on OpenAI's deprecation page]. | [L] [V] | 1, 2 |
| `grok-4.7` | AA 46 → **II 35.4 xhigh ($7.77)**.<br>CAI (Grok Build) 41.6 at **$15.35**; tbench 38.8; Vals 56.5.<br>No positive HN coding report; one Reddit dissent [P]. Not placed. | [B] [P] | 3, 5 |
| `k3` → `kimi-k3.1-pro` | Price $3/$15 → **$2/$10**; 1M context; open weights; effort low/high/max (default max).<br>II 46.6 ($3.68).<br>CAI **48.6 ($2.94)** in Kimi Code CLI.<br>TB 4.1 59.7% (vs K3's 23.0%); FrontierCode weak (22.0).<br>The main complaint is subscription limits [P]. | [V] [B] [P] | 1, 3, 5, 8 |
| `glm-5.3` | II 45 → 31.6 ($5.01); CAI 40.1 at $5.41. **`glm-5.3-flash`** scores CAI 38.5 at $0.60 (OpenCode) and 38.9 (Claude Code). | [B] | 3, 8 |
| `deepseek-v4.1-flash` | II 39 → 32.4 max ($0.60).<br>CAI 36.8 at $0.32 (DeepSeek harness only).<br>Peak/off-peak price $0.30/$1.20 vs $0.15/$0.60.<br>The stub-secrets warning stays. | [B] [V] | 1, 3, 8 |
| `mimo-v2.6-pro` | II 46 → **29.9** ($0.26); no CAI row. **Dropped from the economy pick.** | [B] | 3, 8 |
| `muse-ember-1.0` | absent → watch. $0.10/$0.50; CAI 39.7 at $0.22 (Muse Code only); II 36.1.<br>Not runnable here (no Meta login). Avoid Muse `-contributor` ids (e.g. `muse-spark-1.3-contributor`): Meta trains on those prompts. | [B] [V] [L] | 8 |
| Muse Wonder / Full | II 43.7 max ($6.95) / 49.9; CAI 44.5 ($7.59) / 54.5 (no price). Wonder is $4/$20, preview. Not placed. | [B] [V] | 1, 3 |
| Qwen4 Max, MiniMax M3, GLM-5.4, Composer 2.5 | Not placed:<br>Qwen4 Max II 42.8, no CAI.<br>MiniMax M3 TB 7.6%.<br>GLM-5.4: no API.<br>Composer 2.5: vendor-only, plan-gated, not on this account. | [B] [V] [L] | 1, 3, 8 |
| X practitioner check (lane 4) | Nothing here moves a pick; it corroborates the reviewer and planner picks.<br>**"Opus 5.6" is not a released model**: it is a rumor and a "stealth-routed" demo wave from 11-24, with no Anthropic post. No row added.<br>**Muse Wonder Full exists** (used for orchestration and writing rather than coding [P]; CAI 54.5 [B]).<br>GPT-6.2 Astra and Sol are the **reviewer** consensus, not drop-in builders.<br>OpenAI staff: plan limits are hit 40% faster on Astra and 25% faster on Sol after a billing fix [V via X].<br>Fable 5.2 as oracle/planner over Opus 5.5 executors. One 52-task relay found Fable at 2.8× the cost per solved task for no gain (n=1).<br>The Opus 5.5 "nerf" wave is contested: a 67k-message log shows no change.<br>GLM-5.4 shipped 11-23 (vendor evidence + one Bug Hunt run, 28.0) → not placed (no API).<br>Grok 4.7 has a negative coding reputation (3 users).<br>An advisor-template wave is counted once (34 posts, 19 accounts). | [P] | 4 |
| Harness spread | The same model moves up to 11 CAI points by harness (GLM-5.3-Flash: Claude Code 38.9, Pi 29.8, Codex 27.8). The "compare rows, not models" rule stands. | [B] | 8 |

## Role picks: what moves

Each cell shows **cross-harness** · Claude-only. Picks change only where the incumbent is retired or clearly beaten on the same index.

| Role · posture | Old | New | Why |
|---|---|---|---|
| architect · frontier | opus-5-5 max (+ gpt-6-astra xhigh) · opus @max | **claude · fable-5-2 · high** (+ codex · gpt-6.2-astra · xhigh) · **fable @high** | Fable high is II 61.9 at $9.08, against Opus max 59.1 at $10.04. Fable max regresses in agent loops. HLE-D: 73.8 vs 67.9 [B] |
| architect · balanced | opus-5-5 xhigh · opus @xhigh | **codex · gpt-6.2-astra · high** · opus @xhigh | Astra high is II 60.3 at $2.07, against Opus xhigh 57.5 at $6.05 [B] |
| architect · economy | gpt-6.1-sol xhigh · opus @high | codex · **gpt-6.2-sol** · xhigh · opus @high | 6.1 Sol is retired. 6.2 Sol xhigh is II 55.6 at $0.65 [B] |
| orchestrator · economy | gpt-6.1-sol high · opus @medium | codex · **gpt-6.2-sol** · high · same | 6.1 Sol is retired. II 54.8 at $0.56 |
| long-horizon · frontier | opus-5-5 xhigh / gpt-6-astra xhigh / agy neon xhigh · opus @xhigh | **claude · fable-5-2 · high**, or codex · gpt-6.2-astra · xhigh, or agy · gemini-4-neon · xhigh · **fable @high** | CAI: Fable 5.2 high 58.2 at $7.51 = Opus max 58.2 at $12.61. Opus xhigh has no CAI row. Practitioners use Fable 5.2 as architect over Opus workers [B, P] |
| long-horizon · balanced / economy | gpt-6.1-sol xhigh / medium | **gpt-6.2-sol** xhigh / medium | CAI 49.8 at $0.90 / 45.4 at $0.57. Max regresses [B] |
| standard worker · balanced | gpt-6.1-sol medium | **gpt-6.2-sol** medium | II 52.4 at $0.41 |
| standard worker · economy | opencode · mimo-v2.6-pro · high / deepseek-v4.1-flash · max | **opencode · glm-5.3-flash · max**, or deepseek-v4.1-flash · max | MiMo falls to II 29.9 with no CAI row. GLM-5.3-Flash is CAI 38.5 at $0.60; DeepSeek is 36.8 at $0.32 [B] |
| cheap · frontier | gpt-6.1-sol medium | **gpt-6.2-sol** medium | retirement |
| cheap · balanced | gpt-6-luna max · opus @low | **codex · gpt-6.2-sol · low** · opus @low | Sol low is II 40.6 at $0.18; Luna max is 27.9 at $0.15. Luna is dominated [B] |
| cheap · economy | gpt-6-luna high · haiku @medium | **codex · gpt-6.2-sol · low** · haiku @medium | same |
| grinder · frontier | sonnet-5-5 max · sonnet @max | **codex · gpt-6.2-astra · max** · **fable @high** | Bug Hunt Bench max: Astra 6.2 62.7 ($28), Fable 5.2 58.0, Sol 6.2 54.7 ($7), Sonnet 5.5 51.3 ($154). CAI: Fable 5.2 high 58.2 at $7.51 > Sonnet max 56.3 at $11.40 [B, lane 3] |
| grinder · balanced | gpt-6.1-sol xhigh | **gpt-6.2-sol** xhigh | retirement. CAI 49.8 at $0.90; Bug Hunt Sol max 54.7 ($7) |
| reviewer · frontier | fable-5-1 high, or gpt-6-astra high · fable @high | **fable-5-2** high, or **gpt-6.2-astra · xhigh** · fable @high | 5.1 is replaced. OpenAI lists xhigh for code review [V]. Practitioners: Fable 5.2 as reviewer [P] |
| reviewer · balanced / economy | gpt-6.1-sol high / medium | **gpt-6.2-sol** high / medium | retirement. Practitioners report laziness and early stops on 6.2: always give it a fresh context [P] |
| vision / CU | opus-5-5 high; gpt-6-astra high 2nd | opus-5-5 high; **gpt-6.2-astra** high 2nd; **gpt-6.1-terra · high** as the cheap vision/CU option | Terra's vendor positioning; AutomationBench is flat across effort [V, B]. No independent CU number |
| peer | gpt-6.1-sol high; kimi k3 max | **gpt-6.2-sol** high; **kimi · kimi-code/k3.1-pro · max** (managed plan alias; `kimi-k3.1-pro` via the moonshotai provider) | retirements. K3.1 is CAI 48.6 at $2.94 [B] |

**Unchanged** (not beaten beyond noise, or kept on practitioner judgment):
- orchestrator frontier and balanced (Opus 5.5 xhigh / high) and standard worker frontier (Opus high). GPT-6.2 leads these on II v5 (Astra high 60.3 at $2.07 vs Opus high 51.8 at $3.46) [B], so the Opus seats rest on practitioner judgment: Opus has the better design and scope instinct, and GPT-6.2 over-engineers or stops early [P, consensus, lane 5]. Opus has no CAI row below max.
- long-context reader (Opus 5.5, 1M, flat price);
- every Google row.

## Effort (II v5 / CAI v2.1)

| Model | Knee | Notes |
|---|---|---|
| Fable 5.2 | high | xhigh +0.3 for 1.6×; **max regresses** (CAI 55.7 vs 58.5 xhigh). Medium (56.3, $3.80) for cost |
| Opus 5.5 | xhigh for hard work | medium → xhigh is +9.2 II for 2.5×; low −13.5 |
| Sonnet 5.5 | xhigh or max only | high 41.5; medium collapses |
| Haiku 5.5 | medium–high | II 24.6 / 30.0; xhigh (34.6, $0.25) for offline code batches |
| Astra 6.2 | medium; high/xhigh when quality matters | max +0.4 for 1.6×, and 5.5× the output tokens of medium |
| Sol 6.2 | medium; xhigh for agent loops | **max regresses** on CAI (48.6 < 49.8) |
| Terra | medium–high | |
| Luna | — | dominated |

Defaults per surface: Claude Code runs Fable 5.2 and the 5.5 models at **medium**. The API defaults Fable 5.2 and Sonnet to high. Codex runs the 6.2 models and Terra at **low**. Always pass effort explicitly.

## Gaps

- **No independent number:**
  - Composer 2.5 (vendor-only, plan-gated);
  - computer use and vision for the 6.2 models, Terra and Fable 5.2;
  - long context beyond AA's MLCR;
  - Codex `ultra`;
  - Opus, Sonnet and Haiku on CAI below max.
- **Reddit** is excerpt-only: RSS 404s from this IP, and Firecrawl can't scrape reddit.com.
- **Vendor-page release dates** are missing for GPT-6.2 (the Codex cache says 11-17), Composer 2.5 and Grok 4.7.
- **gpt-5.6 retirement** comes only from Codex's local cache.
- **Not run here:** Muse Ember and Muse Wonder Full (no Meta login), Kimi CLI (no provider) and Pi (not installed).
