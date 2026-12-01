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

As of **2026-12-01** (Google / Antigravity refresh: `docs/research/model-selection/refresh-2026-12-01/`;
non-Google rows last re-checked 2026-10-13 — Fable 5.2 and GPT-6.2 have shipped since, a sweep is due).
Full evidence, grades and 90+ sources: `docs/research/model-selection/` in the skill repo. Grades: [V]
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

Cross-harness column = `harness · model · effort`. Claude-only = alias @ effort.

| Role | Posture | Cross-harness | Claude-only | Evidence |
|---|---|---|---|---|
| architect (rare, fresh context) | frontier | claude · opus-5-5 · max; 2nd opinion codex · gpt-6-astra · xhigh | opus @max | AA II top 58 at max [B]; Astra TB4 58.2, ARC-AGI-2 95 [B] |
| | balanced | claude · opus-5-5 · xhigh | opus @xhigh | AA 56 at $3.46 [B] |
| | economy | codex · gpt-6.1-sol · xhigh | opus @high | AA 51 at $0.39 [B] |
| orchestrator / planner (interactive) | frontier | claude · opus-5-5 · xhigh | opus @xhigh | default seat [P]; Fable 5.1 as architect/advisor over Opus workers on Reddit (3 threads, 2 bot-summarised); on X only as advisor, mostly templated posts [P] |
| | balanced | claude · opus-5-5 · high | opus @high | Anthropic knee: 54 at $1.82 [B] |
| | economy | codex · gpt-6.1-sol · high | opus @medium | 50 at $0.32 [B] |
| long-horizon worker (hours, clear spec) | frontier | claude · opus-5-5 · xhigh, or codex · gpt-6-astra · xhigh; or agy · gemini-4-neon · xhigh where the plan has it (Pro/Ultra) | opus @xhigh | FrontierSWE Astra 65.5 / Opus 5.5 62.3 [B]; tbench.ai TB4.0 Opus 5.5 64.8 (#1), Astra 58.2 [B]. Neon (12-01): CAI v2.1 58.6 at $6.86, #1, vs Opus 5.5 max 58.2 at $12.61 and Fable 5.2 high 58.2 at $7.51 — within noise at ~0.55× Opus [B]; "Opus-class, faster, verbose", stops early on under-specified work — give it a full spec [P, X + Reddit/HN] |
| | balanced | codex · gpt-6.1-sol · xhigh | opus @high | Coding Agent Index 63 at $1.04/task vs 66 at $13.0 [B]; Sol medium (61.4 at $0.70) is within noise — xhigh kept because a failed hours-long run costs more than the 1.5× premium (judgment) |
| | economy | codex · gpt-6.1-sol · medium | opus @medium | CAI Sol medium 61.4 at $0.70 ≥ high 60.1 at $0.89 [B] |
| standard worker | frontier | claude · opus-5-5 · high | opus @high | |
| | balanced | codex · gpt-6.1-sol · medium | opus @medium | CAI Sol medium 61.4 at $0.70; high 60.1 and xhigh 62.9 within noise at 1.3–1.5× (Codex default `low`: 57.2) [B]; Opus 5.5 low ≈ Sonnet 5.5 medium on AA II (42 vs 41), Sonnet medium now the cheaper ($0.48 vs $0.55) [B] |
| | economy | opencode · mimo-v2.6-pro · high, or deepseek-v4.1-flash · max | opus @low | AA 46 at $0.13 / 39 at $0.27 [B]; DeepSeek: stub secrets only — it used or tried to use an exposed key in two benchmarks [B, P] |
| cheap / mechanical worker | frontier | codex · gpt-6.1-sol · medium | opus @low | |
| | balanced | codex · gpt-6-luna · max | opus @low | Luna max 38 at $0.07 [B]; Haiku 5.5 xhigh ties Opus low — AA II 41.2 vs 42.3 at 0.22× the cost [B], CursorBench +0.6 at 0.48× [V] — but 79 s vs 12 s to first token; practitioner wins n≈1 [P] |
| | economy | codex · gpt-6-luna · high (max for code: VulcanBench 2/23 passes at high vs 12/23 at max [B, community-run]) | haiku @medium | Haiku 5.5: vendor default; AA 34.5 at $0.05, CAI 33.6 at $0.23 [V, B]; high for instruction-heavy edits, xhigh opt-in for offline code batches (CAI 41.4 at $0.61, 26 min/task) [B]; prompts < 100K [V]; Reddit + X tests [P] |
| grinder / bug hunt | frontier | claude · sonnet-5-5 · max | sonnet @max | CAI 68 at $14.2/task [B]; Bug Hunt Bench max 51.3 (#1), xhigh 36 [B, community-run] |
| | balanced | codex · gpt-6.1-sol · xhigh | opus @xhigh | CAI Sol xhigh 62.9 at $1.04 vs Opus 5.5 max 66.0 at $13.04 [B]; corroborated by Bug Hunt Bench 42.7 at $4.35 vs Opus xhigh 36 at $34.98 (different judges per arm; Sol 99 vs 42 min) [B, community-run]. Claude-only: Opus xhigh ties Sonnet xhigh there at about equal cost and leads it on AA II (56 vs 52) [B] |
| reviewer (lineage ≠ implementer) | frontier | claude · fable-5-1 · high, or codex · gpt-6-astra · high | fable @high | Opus 5.5 matched Fable on two real PRs at ~⅓ the price [P, X, n=2] |
| | balanced | codex · gpt-6.1-sol · high (Claude implementer) / claude · opus-5-5 · high (Codex implementer) | opus @high | GPT-6 Sol "best adversarial reviewer" [P, n=1]; 6.1: one controlled practitioner test (24 tasks, tool author) [P] |
| | economy | same split @ medium | opus @medium | open models catch 1/4–1/2 of Fable/Opus findings [P] |
| vision / computer use | any | claude · opus-5-5 · high; codex · gpt-6-astra · high as second run | opus @high | **conflict**: vendor OSWorld 2.1 Opus 5.5 81.8 vs practitioners' Astra [V, P]; independent vision: MMMU-Pro Opus 5.5 87.7 ≈ Astra 86.9, LMArena Vision Sol 1294 ≈ Opus 1293 [B] |
| long-context reader (≥300K) | any | claude · opus-5-5 · high (1M, flat price) | opus @high | GPT-6 bills 2× input >272K; Codex exposes 272K (872K max) [V, L] |
| peer (other lineage) | any | codex · gpt-6.1-sol · high; kimi · k3 · max; agy · gemini-4-hydrogen · high (every Antigravity plan) or gemini-4-neon · high (Pro/Ultra) | — | Hydrogen AA II v5 51.0 at $1.87, Neon high 59.8 at $3.74 [B]; Claude models served through agy are NOT a Gemini vote [V]; Gemini self-review in the same context is over-optimistic — fresh context [P]; Neon runs off-plan via opencode · opencode/gemini-4-neon · high (CAI measured agy only) |

Not placed: Grok 4.7 as a worker (AA 46 at $2.73, dominated [B]); Haiku 4.5 (legacy, AA 17 [B]); Haiku
5.5 for hard or long-horizon coding, research, review or architecture [B, P]; Qwen3.8 Max (worst
cost/quality [B]); Codex `ultra` and Claude `ultracode` (fan out — refused on lanes); Gemini 4 Carbon
(CAI v2.1 55.5 at $9.75, price basis unstated by AA — treat ±2×; $4 / $20 since 12-01 — Neon beats it on II, CAI and Vals
[B, V]); Gemini 4 Argon (CAI v2.1 45.5 at $9.46, dominated [B]); Gemini 3.x Flash and 3.1 Pro (TB 4.1 18.2 for 3.8 Flash;
superseded by Hydrogen; Enterprise-only in agy [B, V]); Hydrogen as a cheap worker (CAI v2.1 52.3 at $4.45 vs Codex
GPT-6.2 Sol xhigh 49.8 at $0.90 [B]). Watch: Antigravity Orchestrator (`gemini-pro-orchestrator-neon`: Neon plans,
Hydrogen executes; effort not adjustable; vendor-only evidence [V]) and Muse Wonder / Wonder Full (AA 52 / 56, CAI
63.5 / 68.0 [B]; day-1 reports, re-check after 7 days).

## Harness matrix

| Harness · id | Context in harness | $ in / out per MTok | AA II @effort ($/task) | CAI | Vision · CU |
|---|---|---|---|---|---|
| claude · `claude-opus-5-5` (alias `opus`) | 1M | 4 / 20 | 58 max ($5.98) · 54 high ($1.82) · 51 medium | 66 | yes · yes |
| claude · `claude-sonnet-5-5` (`sonnet`) | 1M | 2 / 10 (cache read 0.10 since 10-07) | 56 max ($5.46) · 47 high ($0.88) | 68 | yes · yes |
| claude · `claude-fable-5-1` (`fable`) | 1M | 10 / 50 | 53 xhigh = max · 51 high ($3.91) | 62 | yes · yes |
| claude · `claude-haiku-5-5` (`haiku` on the Anthropic API) | 1M (whole request ×5 above a 100K prompt) | 0.10 / 0.50 (0.50 / 2.50 >100K) | 43 max ($0.21) · 41 xhigh ($0.12) · 38 high ($0.08) | 41 (xhigh) | yes · yes [V] |
| claude · `claude-haiku-4-5` — legacy; retirement floor 2026-10-15, no deprecation notice as of 10-13 (`haiku` on Bedrock / Google / Foundry / AWS) | 200K | 1 / 5 | 17 ($0.28) | — | yes · yes |
| codex · `gpt-6-astra` | 272K (872K max) | 10 / 50 | 53 max ($3.26) · 46 low ($0.82) | 62 | yes · yes |
| codex · `gpt-6.1-sol` | 272K (872K max) | 2 / 10 | 52 max · 50 high ($0.32) | 63 | yes · yes |
| codex · `gpt-6-luna` | 272K (872K max) | 0.10 / 0.50 | 38 max ($0.07) | 41 | yes · yes |
| grok · `grok-4.7` (Grok Build CLI 2.x also serves third-party models, e.g. Claude and Gemini, per plan: a Grok vote only with a Grok `-m`; 2.0.6 ignores effort for Grok 4.7 [L]) | 500K | 2 / 6 (4 / 12 ≥200K) | 46 high = xhigh ($2.73) | 56 | yes · no |
| kimi · `k3` (also via Claude Code / Codex base URL) | 1M (256K on lower plans) | 3 / 15 | 44 max ($2.00) | 52 | yes · no |
| opencode · `glm-5.3` | 1M | 1.4 / 4.4 | 45 max ($2.01) | 54 | no · no |
| opencode · `deepseek-v4.1-flash` (vendor API id `deepseek-flash`) | 1M | 0.15–0.30 / 0.60–1.20 | 39 max ($0.27) | — | yes · no |
| opencode · `mimo-v2.6-pro` | 1M | 0.435 / 0.87 | 46 ($0.13) | — | yes · no |
| agy · `gemini-4-neon` + `--effort` low–xhigh (Pro/Ultra/Enterprise; opencode `opencode/gemini-4-neon --variant`) | 512K in agy (1M API) | 3 / 15 | v5: 61.5 xhigh ($6.44) · 59.8 high ($3.74) · 54.9 medium | v2.1: 58.6 xhigh ($6.86) | yes · yes [V] |
| agy · `gemini-4-hydrogen` + `--effort` low–xhigh (every plan; free API tier) | 1M API (agy not stated) | 1.50 / 7.50 | v5: 54.1 xhigh ($3.16) · 51.0 high ($1.87) · 26.9 low | v2.1: 52.3 xhigh ($4.45) | yes · yes [V] |
| agy · `gemini-4-carbon` + `--effort` low–high (Pro/Ultra/Enterprise; opencode `opencode/gemini-4-carbon`) — not placed | 1M API (agy not stated) | 4 / 20 (2 / 10 until 11-30) | v5: 60.1 high ($7.76) · 58.4 medium ($6.59) | v2.1: 55.5 high ($9.75; price basis unstated) | yes · yes [V] |
| agy · `gemini-4-argon` + `--effort` medium–high (Enterprise only; opencode `opencode/gemini-4-argon`) — not placed | 1M API | 4 / 20 (2 / 10 until 11-30) | v5: 50.5 high ($7.06) · 47.7 medium ($8.63) | v2.1: 45.5 high ($9.46) | yes · unconfirmed |
| opencode / agy · `gemini-3.8-flash` — previous generation (agy: Enterprise only) | 1M | 0.75 / 3.75 to 2026-12-31, 1.50 / 7.50 after (Zen route 2× — unconfirmed, metadata shows 1×) | 41 high ($1.24); v5 page 30.7 high ($3.02) | 42 | yes · unconfirmed |

AA II = Artificial Analysis Intelligence Index v4.3.2; CAI = AA Coding Agent Index v1.5 (harness +
model — the same model moves 15–20 points between harnesses, so compare rows, not models). Cells marked
`v5` / `v2.1` (Gemini 4, 2026-12-01) are on the re-based II v5.0.2 / CAI v2.1 — Opus 5.5 max reads 59.1 / 58.2
there — so never compare them with unmarked cells. Gemini 4 Carbon / Argon ($4 / $20 from 12-01) are not placed.

**Gemini 4 tier map** (2026-12-01; agy harness; same-index comparisons only) [B, V]:
- **Neon** sits at the Fable 5.2 / Opus 5.5 level. CAI v2.1: Neon xhigh 58.6 ($6.86) vs Fable 5.2 high 58.2 ($7.51) and
  Opus 5.5 max 58.2 ($12.61). II v5: Neon xhigh 61.5 vs Fable 5.2 high 61.9.
- **Carbon** sits at the Sonnet 5.5 max level on agent work. CAI 55.5 ($9.75) vs 56.3 ($11.40); TB 4.0 63.1 vs 64.1;
  WebDev 1769 vs 1773 (Sonnet xhigh); Vals 68.8 vs 69.5. It is above Sonnet on II v5 (60.1 vs 54.7). Google's own card puts it against
  Opus 5.5 and Astra. Neon beats it at a lower cost.
- **Hydrogen** is the class Google pits against Sonnet 5.5 and GPT-6.1 Terra on its card. Independently it sits below
  Sonnet 5.5 max: CAI 52.3 vs 56.3. Terra has no independent number in this run.
- **Argon** is Google's "efficient" model, one step below Carbon, not Fable-class. CAI 45.5 and II 50.5, 11–13
  points under Fable 5.2. It is close only on Vals knowledge work (67.4 vs 70.1).

Grok's 2M-context model (`grok-4-1-fast`) was retired 2026-05-15. Meta's `muse` CLI (Muse Spark 1.3, AA
48 at $1.60) is installed-candidate, not yet an engine block. AA's Intelligence Index prices Haiku 5.5
at the ≤100K tier only; agent loops average 70–106K tokens per step, and its CAI costs sit 2.4–3.5×
above a ≤100K reconstruction (tier handling undocumented) [B]. After a safety refusal Claude Code may
hand the turn to an older Opus (Opus 4.8 on AA's Opus / Sonnet 5.5 rows; Opus 5 on 3 of 198 Haiku 5.5
max Terminal-Bench attempts in AA's CAI) or end with no output; AA labels the Opus, Sonnet and Fable
rows "with fallback", not Haiku 5.5 — the receipt names the model that served [B].

## Effort

Value lives in low → high (→ xhigh for Haiku and Sonnet 5.5); xhigh/max buy 0–5 points at 1.2–2.7× cost
per step and minutes of latency (113–692 s to first output at max). Per model: **Opus 5.5** knee high,
peak max (workers ≤ high, xhigh for long terminal work, max only architect / final gate) · **Sonnet
5.5** weak at high, use xhigh/max or Opus instead · **Fable 5.1** xhigh = max, low can skip reasoning —
medium–xhigh · **Haiku 5.5** medium by default, high for instruction-heavy edits, xhigh (its AA knee)
for offline code batches; max below xhigh in agent loops (CAI 36.5 vs 41.4 at 4.2×); `low` skips checks
· **Astra** knee medium · **6.1 Sol** medium for implementation (CAI 61.4 at $0.70; high, xhigh and max
within noise — AA II and VulcanBench put the knee at high), xhigh for audit and bug hunts (Bug Hunt
rises to max); AA II peaks at max (+0.8 over xhigh for 1.84×) · **Luna** high–max · **Grok 4.7** high =
xhigh → high · **K3** max · **Gemini 4 Neon** knee high, peak xhigh (+1.7 II for 1.72×; xhigh only for long agent loops) · **Hydrogen**
knee high, never low or medium in agent/tool loops (TB 4.1 6.6 / 28.3), xhigh no gain on TB · **Carbon** medium (low costs more). `agy models`
prints effort-suffixed slugs (`gemini-4-neon-high`), but lanes pass the base id + `--effort`; the Gemini API defaults to high, Antigravity docs say medium. Defaults differ by surface — Claude Code runs Opus, Sonnet and Haiku 5.5 at
medium, Codex runs 6.1 Sol and Astra at low — so pass effort explicitly. Never carry an effort level
across models.

## Thin evidence — re-check before trusting

No independent vision number for Haiku 5.5 (MMMU-Pro not run for Haiku or Sonnet 5.5; Sonnet 5.5 has only
LMArena Vision, 1266), and no independent
computer-use or >100K-context number for the 5.5 / GPT-6 generation (Haiku 5.5's computer use is
vendor-run only); METR and OSWorld lack them, Terminal-Bench now covers Opus 5.5, Sonnet 5.5, GPT-6.1 Sol
and Luna; GPT-6.1 Sol in Codex: 500K default per OpenAI's Codex lead since 10-11 [V via X] vs the local
catalog's 272K (872K max) [L] — unresolved; Haiku 5.5 practitioner reports are under 7 days old; Cursor became Grok Build
(announced 2026-11-30 — the-decoder.com, explainx.ai; X @build): its roster is now `grok models` on the 2.x CLI (this account: `grok-4.7` only [L]); Pi is missing here. Gemini 4 (12-01): no independent number for the Orchestrator
pair, computer use or long context — Google's GraphWalks (Neon 95.2 on its card vs Opus 5.5 66.8 on the Carbon card, vendor-run) contradicts AA
MLCR (Neon xhigh 0.317 vs Fable 5.2 max 0.439), so the long-context pick stays; CAI measured Gemini only in the
Antigravity harness, not opencode or Pi; the agy roster is plan-gated (`agy models` per account).

## Keeping it current

A new model: identify (vendor + the harness's own list: `grok models`, `~/.codex/models_cache.json`,
`opencode models --verbose`, `pi --list-models`, `agy models`) → probe availability → price and limits → AA (index
version!), then Terminal-Bench / SWE-bench Pro / FrontierSWE, then METR / OSWorld → practitioners after 7
days (X via `xrelay`, HN API, Reddit `search.rss`) → enter a role only above the incumbent minus the CI
→ one row per harness → date every cell. Superseded models stay 30 days.
