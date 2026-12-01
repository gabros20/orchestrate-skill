# 08 — Gemini 4 × harness routes (research-8, 2026-12-01)

Scope per run note: Google only (Gemini 4 Neon/Carbon/Hydrogen/Argon, 3.8/3.7/3.6 Flash, 3.1 Pro, Antigravity Orchestrator). Other labs (Kimi, MiniMax, DeepSeek, Qwen, GLM, Meta) were out of scope for this run. Benchmarks are lane 3's; I cite its table rather than re-run it.

## Summary

**Changes vs catalog** (catalog = shared-model-catalog.md as of 2026-10-13):
- Catalog "Watch: Gemini 4 Argon … no harness here" → now stale. Four Gemini 4 models exist; each is runnable in this machine's opencode (3 routes), and Hydrogen in agy [L1, L2]. Argon has the lowest CAI of the four (45.5) and is dominated by Neon/Hydrogen [B, lane 3]. No role pick for Argon.
- Catalog row `opencode / agy · gemini-3.8-flash … (Zen route 2×)` → opencode 1.18.27's own cost metadata now shows `opencode/gemini-3.8-flash` at 0.75 / 3.75, equal to first-party and OpenRouter [L1]. The 2× Zen premium is no longer visible in the local metadata. Metadata is not billing: confirm on the Zen console before dropping the 2× note. Unchanged: 1,048,576 context, 65,536 output [L1], first-party 0.75/3.75 to 2026-12-31 then 1.50/7.50 [V S3].
- Carbon and Argon introductory price ended 2026-11-30: now **$4 in / $20 out** (cache read $0.20) on AI Studio, Vertex and OpenRouter [V S3, S5]. Neon $3/$15 and Hydrogen $1.50/$7.50 unchanged. Local opencode/OpenRouter metadata, Cursor's table and Pi's catalog still show Carbon/Argon at $2/$10; they are stale [L1, V S6, S8].
- "Antigravity and Pi rosters unverified locally" → agy roster verified: this account sees only `gemini-4-hydrogen-{low,medium,high,xhigh}` [L2]. Pi, cursor-agent are not installed here (see below); Pi's roster is verified from pi.dev only [S8].

**What matters for selection**
1. Bare ids are uniform everywhere: `gemini-4-neon`, `gemini-4-carbon`, `gemini-4-hydrogen`, `gemini-4-argon` (AI Studio, Vertex, Cursor, Pi, opencode Zen); OpenRouter uses `google/gemini-4-*`; only agy uses the effort-suffixed slugs [V S1, S2, S4, L1].
2. Effort ladder differs by model: Neon and Hydrogen take `low|medium|high|xhigh`; Carbon and Argon take `low|medium|high` only. Direct API test: Argon returns HTTP 400 on `xhigh`; Hydrogen returns 200 for `xhigh` [P S12]. `minimal` is rejected on Gemini 4 [P S12, L3].
3. Cheapest route to run Neon with a flat fee is agy on a Google AI Pro/Ultra plan (not available on this account); otherwise API per token, identical $3/$15 on Gemini API, Vertex, OpenRouter, opencode Zen, Cursor [V S3, S4, S6; L1].
4. Harness caveats: Pi (1.7.0, 2026-11-27) errors on `xhigh` for Neon/Hydrogen (`Unsupported Google thinking level mapping for google/gemini-4-neon: xhigh -> xhigh`) [P S9]; local Hermes (build 2026.9.24) predates Neon/Hydrogen/Carbon and only lists Argon, with a low/medium/high effort set [L3]; gateways that re-map OpenAI effort to Gemini clamp or drop `xhigh` [P S12].
5. Multi-turn tool use needs `thoughtSignature` returned verbatim; switching model or route mid-conversation invalidates signatures (HTTP 400 `Invalid thought signature`). Do not hand a Gemini session to a different route/model [P S11] — relevant to orchestrate fallbacks.
6. Orchestrator (`gemini-pro-orchestrator`, "Orchestrator (Neon)" / "Orchestrator (Carbon)") is a planner+executor pair inside agy/Antigravity; effort is not adjustable via `--effort`; Enterprise fixes it to Carbon High + Hydrogen High [V S1, S7]. It is gated off on this account [L2]. No independent benchmark of the pair exists in lane 3's table.

## Findings

### 1. Spec table (Google first-party; dates seen 2026-12-01)

| Model | API id | Released | Context | Max output | Modalities in | Thinking levels | Open weights |
|---|---|---|---|---|---|---|---|
| Gemini 4 Neon | `gemini-4-neon` | 2026-11-18 [L1] | 1,048,576 (agy shows 512K) [V S2; V S1] | 64K per request, up to 1M via long decode [V S2] | text, image, audio, video, PDF [V S2] | low, medium, high, xhigh [V S10] | no |
| Gemini 4 Carbon | `gemini-4-carbon` | 2026-11-10 [L1] | 1,048,576 [V S2] | 64K / 1M [V S2] | same [V S2] | low, medium (default), high [V S10] | no |
| Gemini 4 Hydrogen | `gemini-4-hydrogen` | 2026-11-12 [L1] | 1,048,576 [V S2] | 64K / 1M [V S2] | same [V S2] | low, medium, high, xhigh [V S10] | no |
| Gemini 4 Argon | `gemini-4-argon` | 2026-10-13 [L1] | 1,048,576 [V S2] | 64K / 1M [V S2] | same [V S2] | low, medium (default), high [V S10] | no |
| Gemini 3.8 Flash | `gemini-3.8-flash` | 2026-09-02 [L1] | 1,048,576 [L1] | 65,536 [L1] | text, image, audio, video, PDF [L1] | low, medium, high [L1] | no |
| Gemini 3.7 Flash | `gemini-3.7-flash` | 2026-08-13 [L1] | 1,048,576 [L1] | 65,536 [L1] | same [L1] | low, medium, high [L1] | no. API routes it to 3.8 Flash [lane 1] |
| Gemini 3.6 Flash | `gemini-3.6-flash` | 2026-07-21 [L1] | 1,048,576 [L1] | 65,536 [L1] | same [L1] | minimal, low, medium, high [L1] | no |
| Gemini 3.1 Pro | `gemini-3.1-pro-preview` (agy slug `gemini-3.1-pro-high`) | 2026-02-19 [L1] | 1,048,576 [L1] | 65,536 [L1] | same [L1] | low, medium, high [L1] | no |
| Orchestrator | `gemini-pro-orchestrator` (Enterprise); agy name "Orchestrator (Neon)" / "Orchestrator (Carbon)" | n/a | planner/executor's own | n/a | n/a | planner/executor effort set in `/model`; `--effort` not applicable [V S1] | no |

Cursor documents `gemini-4-neon` at 200K default context, 1M max context [P S6, search excerpt]. Gemini 4 ignores temperature/top_p/top_k and supports implicit caching only (≥4,096 tokens) [lane 1 note].

### 2. Price per MTok by route (input / output; cache read) — seen 2026-12-01

| Model | Gemini API (AI Studio) | Vertex global | OpenRouter | opencode Zen (`opencode/`) | Cursor |
|---|---|---|---|---|---|
| Neon | 3 / 15; 0.15 [V S3] | 3 / 15; 0.15; non-global 3.30 / 16.50 [V S5] | 3 / 15; 0.15, providers Google AI Studio + Vertex [V S4] | 3 / 15 [L1] | 3 / 15; 0.15 [V S6] |
| Carbon | **4 / 20**; 0.20 (was 2/10 to 11-30) [V S3] | **4 / 20**; 0.20 [V S5] | **4 / 20** standard, Flex 2 / 10, Priority 7.20 / 36, US/EU regional 4.40 / 22 [V S4b] | 2 / 10 in local metadata, stale [L1] | table 2 / 10 with footnote "From December 1, 2026: $4 input … $20 output" [V S6] |
| Hydrogen | 1.50 / 7.50; 0.075; free tier exists [V S3] | 1.50 / 7.50 [V S5] | 1.50 / 7.50 [P typingmind S4c] | 1.50 / 7.50 [L1] | 1.50 / 7.50 [V S6] |
| Argon | **4 / 20** from 12-01 [V S3] | 4 / 20 [V S5] | 2 / 10 in local metadata, likely stale [L1] | 2 / 10 stale; also `opencode-go/gemini-4-argon` [L1] | 2 / 10 stale [V S6] |
| 3.8 Flash | 0.75 / 3.75 to 12-31, then 1.50 / 7.50 [V S5] | same [V S5] | 0.75 / 3.75 [V S4] | 0.75 / 3.75 [L1] | 0.75 / 3.75 [V S6] |
| 3.7 Flash | 0.75 / 3.75 [V S5] | 0.75 / 3.75 [V S5] | 0.75 / 3.75 [V S4] | 0.75 / 3.75 [L1] | 0.75 / 3.75 [V S6] |
| 3.6 Flash | 0.75 / 3.75 to 12-31 [V S3] | n/a seen | 0.75 / 3.75 [V S4] | 0.75 / 3.75 [L1] | 1.50 / 7.50 [V S6] |
| 3.1 Pro | 2 / 12 to 200K, 4 / 18 above [lane 1] | 2 / 12 [V S5] | 2 / 12 (tier 4 / 18 above 200K) [L1] | not listed [L1] | 2 / 12 [V S6] |

Other tiers: Batch and Flex are half price (Neon 1.50 / 7.50; Hydrogen 0.75 / 3.75); OpenRouter exposes them as `google/gemini-4-neon:batch` etc. [V S4]. Priority Neon 5.40 / 27, Hydrogen 2.70 / 13.50, Carbon/Argon 7.20 / 36 [V S5]. Vertex also lists "Cyber" and "Cyber Permissive" SKUs for Neon/Carbon/Argon [V S5]; irrelevant to ordinary coding roles.
Cursor: third-party models only on Premium and above, billed from prepaid credit at API list price; Free and Plus have none [V S6]. On team plans Cursor adds a $0.25/MTok Token Rate on top [P S13].

### 3. Model × harness availability (the key table)

"Local" = verified on this machine 2026-12-01. "Docs" = documented but not run here.

| Harness | Route (auth) | Neon | Carbon | Hydrogen | Argon | 3.8 Flash | 3.1 Pro | Orchestrator |
|---|---|---|---|---|---|---|---|---|
| **agy** 1.5.21 | Google account (plan-gated) | `gemini-4-neon-{low,medium,high,xhigh}` — Pro/Ultra/Enterprise; **not on this account** [V S1; L2] | `gemini-4-carbon-{low,medium,high}` — Pro/Ultra/Ent; **not here** [V S1; L2] | `gemini-4-hydrogen-{low,medium,high,xhigh}` — all plans; **local: listed** [L2] | `gemini-4-argon-{medium,high}` — Enterprise only [V S1] | `gemini-3.8-flash-{medium,high}` — Enterprise only [V S1] | `gemini-3.1-pro-high` — Enterprise only [V S1] | `gemini-pro-orchestrator-neon`, `gemini-pro-orchestrator` — Pro/Ultra/Ent; **not here** [V S1] |
| agy | Gemini API key: `modelProvider: gemini` in `~/.gemini/antigravity-cli/settings.json` + `GEMINI_API_KEY`; billed at API price [V S7] | base id + `--effort`, e.g. `--model gemini-4-neon --effort xhigh` [V S7] (roster under key unverified) | same | same | same | same | `gemini-3.1-pro-preview` [V S7] | `gemini-pro-orchestrator` (Enterprise form) |
| agy | Enterprise / ADC: `AGY_ADC_AUTH=true`, Vertex endpoint [V S7] | `gemini-4-neon` | `gemini-4-carbon` | `gemini-4-hydrogen` | `gemini-4-argon` | `gemini-3.8-flash` | `gemini-3.1-pro-preview` | `gemini-pro-orchestrator` = Carbon High + Hydrogen High only [V S7] |
| **opencode** 1.18.27 | `opencode` Zen (API key, provider connected locally) | `opencode/gemini-4-neon` + `--variant low\|medium\|high\|xhigh` [L1] | `opencode/gemini-4-carbon` variants low/medium/high [L1] | `opencode/gemini-4-hydrogen` variants incl. xhigh [L1] | `opencode/gemini-4-argon`, also `opencode-go/gemini-4-argon` [L1] | `opencode/gemini-3.8-flash` variants low/medium/high [L1] | none under `opencode/`; `openrouter/google/gemini-3.1-pro-preview` [L1] | no |
| opencode | `openrouter` (API key, connected locally) | `openrouter/google/gemini-4-neon` [L1] | `openrouter/google/gemini-4-carbon` [L1] | `openrouter/google/gemini-4-hydrogen` [L1] | `openrouter/google/gemini-4-argon` [L1] | `openrouter/google/gemini-3.8-flash` [L1] | `openrouter/google/gemini-3.1-pro-preview` (+ `-customtools`) [L1] | no |
| opencode | `google-vertex/<model>` via ADC (`GOOGLE_VERTEX_PROJECT`, `GOOGLE_CLOUD_LOCATION`, `gcloud auth application-default login`); `google` provider with Gemini API key [V S14] | `google-vertex/gemini-4-neon` (unverified, not connected here) | same pattern | same pattern | same pattern | same pattern | same pattern | no |
| **Pi** (not installed locally; docs only) | `google` (Gemini API key), `google-vertex` (ADC), `opencode`, `github-copilot`, `vercel-ai-gateway` all list Gemini 4 [P S8] | `pi --model google/gemini-4-neon:high`; `xhigh` fails in 1.7.0 [P S8, S9] | `google/gemini-4-carbon`, thinkingLevelMap xhigh = null; catalog max tokens 32,768 and cost 2 / 10 stale [P S8] | `google/gemini-4-hydrogen` | `google/gemini-4-argon` (assumed same family; not fetched) | not fetched | not fetched | no |
| **Hermes** 0.23.1 (2026-09-24 build) | `--provider gemini` (Google AI Studio; `GOOGLE_API_KEY` or `GEMINI_API_KEY`, native endpoint `https://generativelanguage.googleapis.com/v1beta`), `vertex`, or `openrouter` [L3] | not in static catalog; free-form `-m gemini-4-neon` unverified | not in catalog | not in catalog | in catalog as `gemini-4-argon` / `google/gemini-4-argon` [L3] | catalog default `gemini-3.8-flash` [L3] | `gemini-3.1-pro-preview` listed [L3] | no |
| **Cursor CLI** (`cursor-agent` is a dangling symlink here: no binary) | Cursor Premium+ prepaid credit [V S6] | model id `gemini-4-neon` [V S6] | `gemini-4-carbon` [V S6] | `gemini-4-hydrogen` [V S6] | `gemini-4-argon` [V S6] | listed as "Gemini 3.8 Flash" [V S6] | "Gemini 3.1 Pro" [V S6] | no |
| **Kimi CLI** | Moonshot models only | no | no | no | no | no | no | no [inference] |
| claude / codex / grok CLIs | Vendor models only by default. grok docs describe "Custom Models … through `~/.grok/config.toml`" [V S15]; whether it speaks to Gemini endpoints was not tested | unverified | unverified | unverified | unverified | unverified | unverified | no |

Effort-per-harness (exact flags):
- agy: `agy -p "…" --model gemini-4-neon-xhigh` or `--model gemini-4-neon --effort xhigh` [V S1, S7]; headless pins fail loudly on unknown model (non-zero exit, `ERROR`) [V S7 headless]; `agy models` lists what the account has [L2].
- opencode: `opencode run -m opencode/gemini-4-neon --variant xhigh "…"`; `--variant` is "provider-specific reasoning effort" [L1, `opencode run --help`].
- Pi: `--model provider/id` with optional `:<thinking>` suffix, or `--thinking <off|minimal|low|medium|high|xhigh>` [P S8b]; `minimal` maps to null for Gemini 4 [P S8].
- Hermes: `hermes chat --provider gemini -m <id> --reasoning <level>` [L3]. In source, Gemini 4 levels are low/medium/high; above high Hermes raises the output budget (xhigh 262,144, max/ultra 1,048,576) rather than a `xhigh` thinkingLevel [L3, reading `agent/gemini_long_decode.py`, `agent/reasoning_effort.py`]. Cost tracking in Hermes has a price row only for `gemini-4-argon` (2.00 / 10.00) [L3].

### 4. Benchmarks (lane 3's Artificial Analysis Coding Agent Index v2.1, 2026-12-01; copied from 03-benchmarks.md) [B]

| Harness · model (effort) | CAI idx | $/task | min/task | Terminal-Bench v4 | FrontierCode 2.0 | SWE-Atlas QnA |
|---|---|---|---|---|---|---|
| Antigravity CLI · Neon (xhigh) | 58.6 | 6.86 | 30 | 65.2 | 43.0 | 67.7 |
| Antigravity CLI · Carbon (high) | 55.5 | 9.75 | 34 | 64.6 | 38.0 | 63.7 |
| Antigravity CLI · Hydrogen (xhigh) | 52.3 | 4.45 | 32 | 60.1 | 36.6 | 60.2 |
| Antigravity CLI · Argon (high) | 45.5 | 9.46 | 38 | 56.6 | 24.8 | 55.1 |

Caveats: these are Antigravity-harness runs, priced at the AA's measured token mix; Carbon/Argon $/task were likely measured at the introductory $2/$10, so at $4/$20 their cost doubles (Carbon ~$19, Argon ~$19 if token use is unchanged; my arithmetic, not AA's) [inference]. No Gemini row from OpenCode or Pi harnesses appears in the top 30; AA's page lists OpenCode and Pi as measured harnesses [B S16], so the Gemini-on-opencode number is unknown here. Gemini 3.8/3.7/3.6 Flash and Orchestrator rows were not in the top 30.
Other independent data on a different harness: Endor Labs ran Cursor + Neon (High) on its security benchmark in Nov 2026: SecPass 40.8%, FuncPass 82.1%, 845M tokens, $742, vs Cursor + Argon 27.4% / 77.7%, $765 [B S13]. Bito's own coding eval (practitioner vendor blog, n unspecified): Carbon 80.7% at $16.50/session, Neon 79.8% at $7.37, Hydrogen 77.6% at $4.37, Opus 5.5 86.9% at $18.38 [P S17, vendor-run].

### 5. Best role per model (evidence-limited)

| Model | Role it earns | Harness / route to use | Evidence |
|---|---|---|---|
| Neon (xhigh) | long-horizon worker; architect/reasoner second choice | agy `gemini-4-neon-xhigh` where the plan allows, else opencode `opencode/gemini-4-neon --variant xhigh` or OpenRouter (same $3/$15) | #1 CAI 58.6 at $6.86, ≈ Fable 5.2 high 58.2 at $7.51 [B lane 3]; 0/966 fallback-served attempts [B]; beats Argon on Cursor [B S13] |
| Carbon (high) | none in the catalog; only if a 1M-context deep-verification pass beats Neon on your task | opencode/OpenRouter | CAI 55.5 < Neon 58.6, and $4/$20 from Dec 1 means higher per-token and per-task cost [B, V S3]; Google positions it for "long-horizon work and deep verification" [P S4d, S10 summary] |
| Hydrogen (xhigh) | cheap/mechanical worker; executor | agy (only model available on this account) or opencode `opencode/gemini-4-hydrogen` | CAI 52.3 at $4.45 [B]; $1.50/$7.50; only Gemini 4 on all agy plans and on the free API tier [V S1, S3]; takes 405 steps/task vs Neon 177 [B] so latency per task is not better |
| Argon | no role | — | CAI 45.5 at $9.46 [B]; list price doubled [V S3] |
| 3.8 Flash | cheap/mechanical worker on a per-token budget; unchanged | opencode/OpenRouter 0.75/3.75 | price rows only; benchmark rows not re-checked this run (catalog: AA 41 high at $1.24) |
| 3.1 Pro | none | — | Enterprise-only in agy; older generation; no new data |
| Orchestrator | planner+executor pair, if the account has it | agy only | Vendor says planner reviews while executor edits [V S1]; no independent benchmark; unavailable here [L2] |

## Gaps

- Cursor CLI model strings and effort suffixes: `cursor-agent` is a dead symlink on this machine and cursor.com docs now redirect to docs.grok.com; the CLI `--model` syntax was not verified. Only the model ids in Cursor's model pages (`gemini-4-neon` etc.) are [V].
- Pi: not installed; roster read from pi.dev only, not from a running `pi --list-models`. Pi 1.7.0 `xhigh` bug status after issue #12184 unknown.
- Hermes `-m gemini-4-neon` was not run (no prompts allowed); only source-read. The local Hermes build predates Neon/Hydrogen/Carbon; `hermes update` was not run.
- agy under a Gemini API key: which slugs appear in `agy models` is unknown; this account is plan-gated. Whether `--model gemini-4-neon-xhigh` works on that route is unverified.
- opencode `google` and `google-vertex` providers were not connected locally, so their Gemini 4 rosters were not listed; the id pattern is from docs [V S14].
- Zen route premium (catalog's "2×") not confirmed either way against billing; only metadata.
- Practitioner verdicts (HN/Reddit) not collected here; lanes 4 and 5 own them. Other labs from the original brief (Kimi, MiniMax, Meta, DeepSeek, Qwen, GLM) not covered, per the run note.
- Prompt-injection notes: none seen in fetched pages.

## Sources

[S1] Antigravity "Choose a model" — https://antigravity.google/docs/models.md — 2026-12-01 — plan matrix, agy slugs, Orchestrator, effort levels — vendor [V]; re-check on any new model.
[S2] Gemini API models page — https://ai.google.dev/gemini-api/docs/models.md.txt (redirects aistudio.google.com/docs/models.md) — 2026-12-01 — ids, context, output, modalities — [V]; Firecrawl cache dated 2026-11-30.
[S3] Gemini Developer API pricing — https://aistudio.google.com/docs/pricing — 2026-12-01 — Carbon/Argon $4/$20 from 12-01, Neon/Hydrogen prices, free tier — [V].
[S4] OpenRouter Gemini 4 Neon page — https://openrouter.ai/google/gemini-4-neon (and `:batch`, google author list) — 2026-12-01 — providers, prices, effort set, batch slugs — [V of reseller]. [S4b] https://openrouter.ai/google/gemini-4-carbon fetched live (maxAge 0): $4/$20. [S4c] typingmind listing for Hydrogen price — [P], secondary. [S4d] https://runelab.ai/en/blog/post/which-gemini-4-model-to-choose — 2026-11-21 secondary summary of Google's guide — [P].
[S5] Google Cloud Vertex pricing — https://cloud.google.com/model-garden/pricing — 2026-12-01 — Gemini 4 global/non-global, Cyber SKUs, Flash intro to 12-31 — [V].
[S6] Cursor models — https://cursor.com/docs/models-and-pricing(.md), https://cursor.com/docs/models/gemini-4-neon (mirror docs.grok.com) — 2026-12-01 — ids, prices, plan restriction — [V].
[S7] Antigravity docs mirrored in docs/research/model-selection/refresh-2026-12-01/antigravity-docs: enterprise.md (ADC, ids), install.md (Gemini API key), cli-headless.md, cli-commands-effort.md — scraped 2026-12-01 — [V].
[S8] Pi model pages — https://pi.dev/models/google/gemini-4-carbon, https://pi.dev/models/github-copilot/gemini-4-neon, https://pi.dev/models/opencode/gemini-4-neon; [S8b] CLI reference excerpt via npmjs @vandeepunk/pi-coding-agent (third-party fork README, older) — 2026-12-01 — [P]; the CLI flag text is from a fork's README, re-check on a real install.
[S9] Pi issue #12443 — https://github.com/earendil-works/pi/issues/12443 — 2026-11-23/24 — xhigh error text, closed as duplicate of #12184 — [P].
[S10] Lane 1 notes — docs/research/model-selection/refresh-2026-12-01/01-vendor-specs.md — thinking-level sets from aistudio.google.com/docs/choosing-a-model.md — [V via lane 1].
[S11] apiyi.com Gemini thoughtSignature FAQ — https://docs.apiyi.com/en/faq/gemini-thought-signature-missing — 2026-10-15 — [P], reseller doc; consistent with Google's published signature requirement as I understand it, not re-opened on Google's page.
[S12] new-api issue #8364 — https://github.com/QuantumNous/new-api/issues/8364 — 2026-11-17 — direct HTTP tests: Argon 400 on xhigh, Hydrogen 200 on xhigh/max, minimal 400 — [P], one reporter, reproducible curl.
[S13] Endor Labs, Gemini 4 Neon on Cursor — https://www.endorlabs.com/learn/gemini-4-neon-on-cursor-a-new-top-security-score-paid-for-in-time-and-tokens — Nov 2026 — [B] vendor-run independent security benchmark; one benchmark, one harness.
[S14] opencode providers docs — https://opencode.ai/docs/providers/ — 2026-12-01 — Vertex env vars, `google-vertex/<model>` — [V].
[S15] Grok Build docs (cursor.com/docs/cli/overview redirected here) — https://docs.grok.com/build/overview.md — 2026-12-01 — "Custom Models … ~/.grok/config.toml" — [V].
[S16] Artificial Analysis Coding Agents — https://artificialanalysis.ai/agents/coding-agents — 2026-12-01 — harness names list (Antigravity CLI, Claude Code, Codex, OpenCode, Pi, Hermes absent, …); numbers via lane 3 — [B].
[S17] Bito, Neon vs Carbon vs Hydrogen — https://bito.ai/blog/gemini-4-neon-vs-carbon-hydrogen/ — Nov 2026 — [P] vendor blog.
[L1] `opencode models --verbose` (opencode 1.18.27), saved at .orchestrate/raw/8-opencode-verbose.log; model list at .orchestrate/raw/8-opencode-models.log — 2026-12-01 — [L]; metadata comes from the models.dev snapshot shipped with opencode, so prices can lag.
[L2] `agy models`, `agy --version` (1.5.21) — 2026-12-01 — [L].
[L3] Hermes 0.23.1 source under ~/.hermes/hermes-agent (hermes_cli/auth.py, models_catalog_static.py, agent/reasoning_effort.py, agent/gemini_long_decode.py, agent/usage_pricing.py) and `hermes chat --help` — 2026-12-01 — [L].
Re-check on every Gemini release: S1, S3, S5, L1, L2, S9.
