# Model catalog — harness × model × effort, per role and posture

Purpose: Pick a concrete harness, model and effort for every role from dated evidence, not memory.

Read when:
- Resolving `models=` / `posture=`, rendering the flight plan, or escalating a model.

Skip when:
- The user pinned every role's model explicitly.

Inputs:
- The role, the posture, the harnesses installed and authed, modality and context needs.

Produces:
- One (harness · model · effort) per role, with the evidence behind it.

## Contents

- How to pick · Role table · Harness matrix · Effort · Thin evidence · Keeping it current

As of **2026-12-01**: Google / Antigravity rows from `docs/research/model-selection/refresh-2026-12-01/`, every
other row from the same-day sweep `docs/research/model-selection/refresh-2026-12-01-sweep/` (decisions in its
`SYNTHESIS.md`). Full evidence, grades and sources: `docs/research/model-selection/` in the skill repo. Grades: [V]
vendor · [B] independent benchmark · [P] practitioner · [L] local probe.

## How to pick

1. Filter: harness installed + authed, model in its catalog (`board version`-era CLIs drift — probe),
   modality, context that fits **in that harness**, plan quota, data policy.
2. Posture — the flight plan asks, the user overrides (`board set posture=…`): **frontier** (quality
   first; architecture you cannot gamble on) · **balanced** (default) · **economy** (volume, budget).
3. Take the role's row below; the Claude-only column when the run's engine is `claude`. Native
   subagents take the aliases `opus`/`sonnet`/`fable`/`haiku` and, on Claude Code ≥ 2.1.292, their own
   effort (agent `effort` frontmatter or the per-invocation parameter; `CLAUDE_CODE_EFFORT_LEVEL`
   outranks both). `haiku` = Haiku 5.5 on the Anthropic API but Haiku 4.5 on Bedrock, Google Cloud,
   Foundry and Claude Platform on AWS — pin the provider's Haiku 5.5 id there (Bedrock
   `anthropic.claude-haiku-5-5`) or set `ANTHROPIC_DEFAULT_HAIKU_MODEL`.
4. Reviewer lineage ≠ implementer lineage when a second harness exists.
5. Pin the full model id on lanes; the receipt records what served it.

## Role table

Cross-harness column = `harness · model · effort`. Claude-only = alias @ effort. Scores: AA II v5.0.2 (`II`) and
CAI v2.1 (`CAI`), $ per task.

| Role | Posture | Cross-harness | Claude-only | Evidence |
|---|---|---|---|---|
| architect (rare, fresh context) | frontier | claude · fable-5-2 · high; 2nd opinion codex · gpt-6.2-astra · xhigh | fable @high | II v5 Fable 5.2 high 61.9 ($9.08) vs Opus 5.5 max 59.1 ($10.04); Fable max regresses in agent loops (CAI 55.7 vs 58.5 xhigh); HLE-D 73.8 vs 67.9 [B] |
| | balanced | codex · gpt-6.2-astra · high | opus @xhigh | II v5 Astra high 60.3 ($2.07) vs Opus xhigh 57.5 ($6.05) [B] |
| | economy | codex · gpt-6.2-sol · xhigh | opus @high | II v5 55.6 ($0.65) [B] |
| orchestrator / planner (interactive) | frontier | claude · opus-5-5 · xhigh | opus @xhigh | default seat [P]; II v5 57.5 ($6.05) [B]; practitioners put Fable 5.2 as architect/advisor over Opus workers [P] |
| | balanced | claude · opus-5-5 · high | opus @high | II v5 51.8 ($3.46); xhigh is +5.7 for 1.7× [B]. Astra high leads (60.3 at $2.07) [B]; the Opus seat rests on practitioner judgment for interactive planning [P] |
| | economy | codex · gpt-6.2-sol · high | opus @medium | II v5 54.8 ($0.56) [B] |
| long-horizon worker (hours, clear spec) | frontier | claude · fable-5-2 · high, or codex · gpt-6.2-astra · xhigh; or agy · gemini-4-neon · xhigh where the plan has it (Pro/Ultra) | fable @high | CAI v2.1 Fable 5.2 high 58.2 ($7.51) = Opus 5.5 max 58.2 ($12.61); Opus xhigh has no CAI row; Astra xhigh 53.1 ($3.20) [B]. Neon xhigh 58.6 ($6.86), within noise of Fable at ~0.9× its cost; "Opus-class, faster, verbose", stops early on under-specified work — give it a full spec [B; P, X + Reddit/HN] |
| | balanced | codex · gpt-6.2-sol · xhigh | opus @high | CAI v2.1 49.8 ($0.90); max regresses (48.6) [B] |
| | economy | codex · gpt-6.2-sol · medium | opus @medium | CAI v2.1 45.4 ($0.57) [B] |
| standard worker | frontier | claude · opus-5-5 · high | opus @high | GPT-6.2 leads on II v5 (Astra medium 57.0 at $1.62 vs Opus high 51.8 at $3.46 [B]); Opus kept on practitioner judgment: better design/scope instinct, GPT-6.2 over-engineers or stops early [P, consensus]; Opus has no CAI row below max |
| | balanced | codex · gpt-6.2-sol · medium | opus @medium | II v5 52.4 ($0.41); Codex default `low` is 40.6 — pass effort [B, L] |
| | economy | opencode · glm-5.3-flash · max, or deepseek-v4.1-flash · max | opus @low | CAI v2.1 GLM-5.3-Flash 38.5 ($0.60, OpenCode) / DeepSeek 36.8 ($0.32, DeepSeek harness only) [B]; DeepSeek: stub secrets only — it used or tried to use an exposed key in two benchmarks [B, P] |
| cheap / mechanical worker | frontier | codex · gpt-6.2-sol · medium | opus @low | II v5 52.4 ($0.41) [B] |
| | balanced | codex · gpt-6.2-sol · low | opus @low | II v5 Sol low 40.6 ($0.18) vs Luna max 27.9 ($0.15): Luna dominated [B] |
| | economy | codex · gpt-6.2-sol · low | haiku @medium | as above; Haiku 5.5 medium II v5 24.6 ($0.09), xhigh 34.6 ($0.25) for offline code batches; prompts < 100K [V, B] |
| grinder / bug hunt | frontier | codex · gpt-6.2-astra · max | fable @high | Bug Hunt Bench max: Astra 6.2 62.7 ($28), Fable 5.2 58.0 ($140), Sol 6.2 54.7 ($7), Sonnet 5.5 51.3 ($154) [B, community-run]; CAI v2.1 Fable 5.2 high 58.2 ($7.51) > Sonnet max 56.3 ($11.40) [B]. Astra's 4.7-pt lead over Fable is inside Bug Hunt's 9-pt run spread, its OpenAI arms are judged by Grok, and CAI ranks Fable high above Astra max (58.2 vs 53.5): Astra wins on cost |
| | balanced | codex · gpt-6.2-sol · xhigh | opus @xhigh | CAI v2.1 49.8 ($0.90) [B]; Claude-only: Opus xhigh II v5 57.5 vs Sonnet xhigh 49.9 [B] |
| reviewer (lineage ≠ implementer) | frontier | claude · fable-5-2 · high, or codex · gpt-6.2-astra · xhigh | fable @high | OpenAI lists xhigh for code review [V]; Fable 5.2 as reviewer [P] |
| | balanced | codex · gpt-6.2-sol · high (Claude implementer) / claude · opus-5-5 · high (Codex implementer) | opus @high | II v5 Sol high 54.8 ($0.56) [B]; 6.2 reported lazy, stops early — always a fresh context [P] |
| | economy | same split @ medium | opus @medium | open models catch 1/4–1/2 of Fable/Opus findings [P] |
| vision / computer use | any | claude · opus-5-5 · high; codex · gpt-6.2-astra · high as second run; codex · gpt-6.1-terra · high as the cheap vision/CU option | opus @high | vendor OSWorld 2.1 Opus 5.5 81.8 [V]; Terra positioned for "visual understanding and computer use", MMMU-Pro 0.847 at max, AutomationBench flat across effort [V, B]; no independent CU number for 6.2 / Terra / Fable 5.2 |
| long-context reader (≥300K) | any | claude · opus-5-5 · high (1M, flat price) | opus @high | GPT-6.2 bills 2× input / 1.5× output above 272K; Codex exposes Astra 272K, Sol 500K [V, L] |
| peer (other lineage) | any | codex · gpt-6.2-sol · high; kimi · kimi-code/k3.1-pro · max (managed plan; else opencode `opencode-go/kimi-k3.1-pro`); agy · gemini-4-hydrogen · high (every Antigravity plan) or gemini-4-neon · high (Pro/Ultra) | — | K3.1 Pro CAI v2.1 48.6 ($2.94, Kimi Code CLI) [B]; Hydrogen II v5 51.0 at $1.87, Neon high 59.8 at $3.74 [B]; Claude models served through agy are NOT a Gemini vote [V]; Gemini self-review in the same context is over-optimistic — fresh context [P]; Neon runs off-plan via opencode · opencode/gemini-4-neon · high (CAI measured agy only) |

Not placed: Grok 4.7 (II v5 35.4 xhigh at $7.77; CAI 41.6 at $15.35 in Grok Build; no positive HN coding report, one Reddit dissent [B,
P]); Muse Wonder (II v5 43.7 max at $6.95, CAI 44.5 at $7.59; preview, $4 / $20) and Wonder Full (II 49.9, CAI 54.5,
subscription-only, no price) [B, V]; Qwen4 Max (II v5 42.8, no CAI row [B]); MiniMax M3 (TB 7.6% [B]); GLM-5.4 (no
API [V]); GLM-5.3 full (CAI 40.1 at $5.41 — Flash scores 38.5 at $0.60 [B]); Composer 2.5 (vendor-only evidence,
plan-gated, not on this account [V, L]); MiMo-V2.6-Pro (II v5 29.9, no CAI row — dropped from the economy pick [B]);
GPT-6.1 Terra as a worker (CAI 48.6 at $1.53 and 105 steps vs Sol xhigh 49.8 at $0.90 and 43 steps [B]); GPT-6 Luna
(II v5 27.9 max, dominated by Sol low 40.6 at $0.18 [B]); Haiku 4.5 (legacy, still Active [V]); Haiku 5.5 for hard
or long-horizon coding, research, review or architecture [B, P]; Codex `ultra` and Claude `ultracode` (fan out —
refused on lanes); Gemini 4 Carbon (CAI v2.1 55.5 at $9.75, price basis unstated by AA — treat ±2×; $4 / $20 since
12-01 — Neon beats it on II, CAI and Vals [B, V]); Gemini 4 Argon (CAI v2.1 45.5 at $9.46, dominated [B]); Gemini
3.x Flash and 3.1 Pro (TB 4.1 18.2 for 3.8 Flash; superseded by Hydrogen; Enterprise-only in agy [B, V]); Hydrogen
as a cheap worker (CAI v2.1 52.3 at $4.45 vs Codex GPT-6.2 Sol xhigh 49.8 at $0.90 [B]). Watch: Muse Ember
(`muse-ember-1.0`, $0.10 / $0.50; CAI v2.1 39.7 at $0.22 in Muse Code only, II v5 36.1; needs a Meta login, not
runnable here [B, V, L]; Muse's `-contributor` ids (e.g. `muse-spark-1.3-contributor`) are discounted because Meta trains on the prompts — avoid them) and Antigravity Orchestrator
(`gemini-pro-orchestrator-neon`: Neon plans, Hydrogen executes; effort not adjustable; vendor-only evidence [V]).

## Harness matrix

| Harness · id | Context in harness | $ in / out per MTok | AA II v5 @effort ($/task) | CAI v2.1 | Vision · CU |
|---|---|---|---|---|---|
| claude · `claude-opus-5-5` (alias `opus`) | 1M | 4 / 20 | 59.1 max ($10.04) · 57.5 xhigh ($6.05) · 51.8 high ($3.46) · 48.3 medium ($2.45) | 58.2 max ($12.61) | yes · yes |
| claude · `claude-sonnet-5-5` (`sonnet`) | 1M | 2 / 10 (cache read 0.10) | 54.7 max ($10.02) · 49.9 xhigh ($4.09) · 41.5 high ($1.64) · 30.9 medium | 56.3 max ($11.40) | yes · yes |
| claude · `claude-fable-5-2` (`fable` on Claude Code 2.1.333; replaces `claude-fable-5-1`, $10 / $50, still selectable by id; forced tool use returns 400) | 1M | 8 / 40 | 64.8 max ($26.54) · 62.2 xhigh ($14.83) · 61.9 high ($9.08) · 56.3 medium ($3.80) | 58.5 xhigh ($15.47) · 58.2 high ($7.51) · 55.7 max ($44.22) | yes · yes |
| claude · `claude-haiku-5-5` (`haiku` on the Anthropic API) | 1M (whole request ×5 above a 100K prompt) | 0.10 / 0.50 (0.50 / 2.50 >100K) | 36.5 max ($0.41) · 34.6 xhigh ($0.25) · 30.0 high ($0.16) · 24.6 medium ($0.09) — ≤100K tier | 29.6 max ($2.25, tiered) | yes · yes [V] |
| claude · `claude-haiku-4-5` — legacy, still Active with no deprecation notice as of 12-01 (`haiku` on Bedrock / Google / Foundry / AWS) | 200K | 1 / 5 | — (not re-checked) | — | yes · yes |
| codex · `gpt-6.2-astra` (replaces `gpt-6-astra`, "previous generation") | 272K (872K max; API 1M) | 8 / 40 (2× in, 1.5× out above 272K) | 62.2 max ($4.00) · 61.8 xhigh ($2.52) · 60.3 high ($2.07) · 57.0 medium ($1.62) | 53.5 max · 53.1 xhigh ($3.20) · 52.3 high ($2.37) | yes · yes |
| codex · `gpt-6.2-sol` (replaces `gpt-6.1-sol`, "previous generation") | 500K [L] (872K max) | 2 / 10 (same >272K rule) | 57.3 max ($1.01) · 55.6 xhigh ($0.65) · 54.8 high ($0.56) · 52.4 medium ($0.41) · 40.6 low ($0.18) | 49.8 xhigh ($0.90) · 48.6 max · 47.5 high · 45.4 medium ($0.57) | yes · yes |
| codex · `gpt-6.1-terra` — vision / CU only | 500K (872K max) | 1 / 5 (same >272K rule [V]) | 51.4 max ($0.96) · 45.3 xhigh ($0.40) · 42.5 high ($0.26) · 38.1 medium ($0.17) | 48.6 max ($1.53, 105 steps) | yes · yes [V] |
| codex · `gpt-6-luna` — dominated by Sol low | 272K (872K max) | 0.10 / 0.50 | 27.9 max ($0.15) | 25.9 max ($0.19) | yes · yes |
| grok · `grok-4.7` (Grok Build CLI 2.x also serves third-party models, e.g. Claude and Gemini, per plan: a Grok vote only with a Grok `-m`; 2.0.6 ignores effort for Grok 4.7 [L]) — not placed | 256K (500K variant) | 2 / 6 (2× above 256K) | 35.4 xhigh ($7.77) · 35.2 high ($6.18) | 41.6 Grok Build ($15.35) | yes · no |
| kimi · `kimi-code/k3.1-pro` (`kimi-k3.1-pro` via the moonshotai provider; replaces `k3`; also via Claude Code / Codex base URL, or opencode `opencode-go/kimi-k3.1-pro`) | 1M | 2 / 10 | 46.6 ($3.68) | 48.6 Kimi Code CLI ($2.94) | yes · no |
| opencode · `glm-5.3-flash` (`opencode/glm-5.3-flash --variant max`) | 1M | 0.15 / 0.50 | 27.7 max ($0.58) | 38.5 OpenCode ($0.60) · 38.9 Claude Code · 27.8 Codex | yes · no |
| opencode · `glm-5.3` — not placed | 1M | 1.4 / 4.4 | 31.6 max ($5.01) | 40.1 OpenCode ($5.41) | no · no |
| opencode · `deepseek-v4.1-flash` (vendor API id `deepseek-flash`) | 1M | 0.15–0.30 / 0.60–1.20 (off-peak half) | 32.4 max ($0.60) | 36.8 DeepSeek harness ($0.32) | yes · no |
| opencode · `opencode-go/mimo-v2.6-pro` (no effort variants) — not placed | 1M | 0.435 / 0.87 | 29.9 ($0.26) | — | yes · no |
| agy · `gemini-4-neon` + `--effort` low–xhigh (Pro/Ultra/Enterprise; opencode `opencode/gemini-4-neon --variant`) | 512K in agy (1M API) | 3 / 15 | v5: 61.5 xhigh ($6.44) · 59.8 high ($3.74) · 54.9 medium | v2.1: 58.6 xhigh ($6.86) | yes · yes [V] |
| agy · `gemini-4-hydrogen` + `--effort` low–xhigh (every plan; free API tier) | 1M API (agy not stated) | 1.50 / 7.50 | v5: 54.1 xhigh ($3.16) · 51.0 high ($1.87) · 26.9 low | v2.1: 52.3 xhigh ($4.45) | yes · yes [V] |
| agy · `gemini-4-carbon` + `--effort` low–high (Pro/Ultra/Enterprise; opencode `opencode/gemini-4-carbon`) — not placed | 1M API (agy not stated) | 4 / 20 (2 / 10 until 11-30) | v5: 60.1 high ($7.76) · 58.4 medium ($6.59) | v2.1: 55.5 high ($9.75; price basis unstated) | yes · yes [V] |
| agy · `gemini-4-argon` + `--effort` medium–high (Enterprise only; opencode `opencode/gemini-4-argon`) — not placed | 1M API | 4 / 20 (2 / 10 until 11-30) | v5: 50.5 high ($7.06) · 47.7 medium ($8.63) | v2.1: 45.5 high ($9.46) | yes · unconfirmed |
| opencode / agy · `gemini-3.8-flash` — previous generation (agy: Enterprise only) | 1M | 0.75 / 3.75 to 2026-12-31, 1.50 / 7.50 after (Zen route 2× — unconfirmed, metadata shows 1×) | 41 high ($1.24); v5 page 30.7 high ($3.02) | 42 | yes · unconfirmed |

AA II = Artificial Analysis Intelligence Index v5.0.2; CAI = AA Coding Agent Index v2.1. Every score in this file is
on those versions (the Gemini rows still carry their `v5` / `v2.1` marks; only the previous-generation Gemini 3.8
Flash row's bare 41 / 42 predate the re-base). CAI scores harness + model — the same model
moves up to 11 points between harnesses (GLM-5.3-Flash: Claude Code 38.9, Pi 29.8, Codex 27.8) — so compare rows,
not models. Gemini 4 Carbon / Argon ($4 / $20 from 12-01) are not placed.

**Gemini 4 tier map** (2026-12-01; agy harness; same-index comparisons only) [B, V]:
- **Neon** sits at the Fable 5.2 / Opus 5.5 level. CAI v2.1: Neon xhigh 58.6 ($6.86) vs Fable 5.2 high 58.2 ($7.51) and
  Opus 5.5 max 58.2 ($12.61). II v5: Neon xhigh 61.5 vs Fable 5.2 high 61.9.
- **Carbon** sits at the Sonnet 5.5 max level on agent work. CAI 55.5 ($9.75) vs 56.3 ($11.40); TB 4.0 63.1 vs 64.1;
  WebDev 1769 vs 1773 (Sonnet xhigh); Vals 68.8 vs 69.5. It is above Sonnet on II v5 (60.1 vs 54.7). Google's own card puts it against
  Opus 5.5 and Astra. Neon beats it at a lower cost.
- **Hydrogen** is the class Google pits against Sonnet 5.5 and GPT-6.1 Terra on its card. Independently it sits below
  Sonnet 5.5 max: CAI 52.3 vs 56.3. Terra (sweep): CAI v2.1 48.6 at max ($1.53), so Hydrogen xhigh (52.3) sits above Terra and below Sonnet max.
- **Argon** is Google's "efficient" model, one step below Carbon, not Fable-class. CAI 45.5 and II 50.5, 11–13
  points under Fable 5.2. It is close only on Vals knowledge work (67.4 vs 70.1).

Grok's 2M-context model (`grok-4-1-fast`) was retired 2026-05-15. Meta's `muse` CLI is installed-candidate, not yet
an engine block (Muse Ember is on the watch list). AA's Intelligence Index prices Haiku 5.5 at the ≤100K tier only;
agent loops average 70–106K tokens per step, so its CAI costs sit well above a ≤100K reconstruction (tier handling
undocumented) [B]. After a safety refusal Claude Code may hand the turn to an older Opus or end with no output; on
CAI v2.1, 5–9% of the Fable / Opus / Sonnet Claude Code attempts were served by an older Opus, while Grok Build, Muse, Kimi and OpenCode rows
were not — the receipt names the model that served [B].

## Effort

Value lives in low → high (→ xhigh for Haiku and Sonnet 5.5); above the knee xhigh/max buy 0–6 points at 1.2–2.7×
cost per step and minutes of latency, and on CAI v2.1 max **regresses** for Fable 5.2 and GPT-6.2 Sol. Per model:
**Fable 5.2** knee high (xhigh +0.3 for 1.6×; max regresses, CAI 55.7 vs 58.5 xhigh); medium (II 56.3 at $3.80)
for cost · **Opus 5.5** xhigh for hard work (medium → xhigh is +9.2 II for 2.5×; low −13.5); workers ≤ high ·
**Sonnet 5.5** xhigh or max only (high 41.5; medium collapses) · **Haiku 5.5** knee medium–high (II 24.6 / 30.0), xhigh (34.6, $0.25) for offline code batches; `low`
skips checks · **Astra 6.2** medium, high/xhigh when quality matters (max for bug hunts — Bug Hunt rows are all max, CAI max 53.5 ≥ xhigh 53.1; otherwise max +0.4 for 1.6× and 5.5× the output tokens
of medium) · **Sol 6.2** medium, xhigh for agent loops; max regresses on CAI (48.6 < 49.8) · **Terra** medium–high
· **Luna** dominated · **Grok 4.7** high = xhigh → high · **K3.1 Pro** max (`low|high|max`, default max) · **Gemini
4 Neon** knee high, peak xhigh (+1.7 II for 1.72×; xhigh only for long agent loops) · **Hydrogen** knee high, never
low or medium in agent/tool loops (TB 4.1 6.6 / 28.3), xhigh no gain on TB · **Carbon** medium (low costs more).
`agy models` prints effort-suffixed slugs (`gemini-4-neon-high`), but lanes pass the base id + `--effort`; the
Gemini API defaults to high, Antigravity docs say medium. Defaults differ by surface — Claude Code runs Fable 5.2
and the 5.5 models at **medium**; the API defaults Fable 5.2 and Sonnet to high; Codex runs the 6.2 models and Terra
at **low** (Luna medium) — so pass effort explicitly. Never carry an effort level across models.

## Thin evidence — re-check before trusting

No independent number for: Composer 2.5 (vendor-only, plan-gated); computer use and vision for GPT-6.2, Terra and
Fable 5.2; long context beyond AA's MLCR; Codex `ultra`; Opus, Sonnet and Haiku 5.5 on CAI below max. Reddit
evidence is excerpt-only this sweep (RSS 404s, no scraper). No vendor-page release date for GPT-6.2 (Codex cache: 11-17),
Composer 2.5 or Grok 4.7. The `gpt-5.6-sol` / `-terra` retirement (2026-12-23) comes only from Codex's local cache, not OpenAI's
deprecation page. Not run here: Muse Ember and Muse Wonder Full (no Meta login), Kimi CLI (no provider configured —
use opencode) and Pi (not installed). Cursor became Grok Build (announced 2026-11-30): its roster is `grok models` on
the 2.x CLI (this account: `grok-4.7` only [L]). Gemini 4 (12-01): no independent number for the Orchestrator pair,
computer use or long context — Google's GraphWalks (Neon 95.2 on its card vs Opus 5.5 66.8 on the Carbon card,
vendor-run) contradicts AA MLCR (Neon xhigh 0.317 vs Fable 5.2 max 0.439), so the long-context pick stays; CAI
measured Gemini only in the Antigravity harness, not opencode or Pi; the agy roster is plan-gated (`agy models` per
account).

## Keeping it current

A new model: identify (vendor + the harness's own list: `grok models`, `~/.codex/models_cache.json`,
`opencode models --verbose`, `pi --list-models`, `agy models`) → probe availability → price and limits → AA (index
version!), then Terminal-Bench / SWE-bench Pro / FrontierSWE, then METR / OSWorld → practitioners after 7
days (X via `xrelay`, HN API, Reddit `search.rss`) → enter a role only above the incumbent minus the CI
→ one row per harness → date every cell. Superseded models stay 30 days.
