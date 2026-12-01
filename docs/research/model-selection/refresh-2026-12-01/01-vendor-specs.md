# 01 Vendor specs: Google Gemini 4 family, 3.x Flash, 3.1 Pro, Antigravity Orchestrator

Lane 1, researcher research-1, accessed 2026-12-01. Every number is [V] vendor-official unless tagged otherwise: [S..] ids point to `## Sources`. Benchmarks quoted from Google model cards are vendor-reported, not independent [V, vendor-run]. [OR] = OpenRouter secondary cross-check. [L] = local probe handed over in the brief (not re-run by this lane).

## Summary

**Changes vs catalog** (`skills/orchestrate/references/shared-model-catalog.md`, dated 2026-10-13):
- **Gemini 4 Argon price doubled on 2026-12-01.** The introductory $2 / $10 ended 2026-11-30. Now $4 / $20 per MTok, cache read $0.20 [V S2, S3, S6]. The catalog "Watch" line (AA 53 high at $1.99, CAI 63.8) was measured at the intro price. Cost per task roughly doubles at equal tokens. Re-derive any $/task before using it.
- **Carbon is not a cheaper Argon.** Carbon and Argon cost the same ($4 / $20 from 12-01). Carbon is at the same list price as Opus 5.5 (4 / 20 in the catalog), with 1M context and no long-context surcharge on any Gemini 4 page [V S2, S4].
- **Gemini 4 Neon** (released 2026-11-18): `gemini-4-neon`, $3 / $15, cache read $0.15. API default thinking is `high`; levels low/medium/high/xhigh [V S2, S7, S9]. New row.
- **Gemini 4 Hydrogen** (2026-11-12): `gemini-4-hydrogen`, $1.50 / $7.50, cache read $0.075, and a **free API tier** (free of charge in AI Studio and on the free API tier) [V S2, S8]. API default `high`; levels low/medium/high/xhigh. The only Gemini 4 model on every Antigravity plan including free [V S1]. New row.
- **Gemini 4 Carbon** (GA 2026-11-10): thinking low/medium(default)/high only, no xhigh [V S4, S5]. Neon and Hydrogen have xhigh; Carbon and Argon do not.
- **Gemini 3.8 Flash row: price, 1M context and 64K output unchanged** ($0.75 / $3.75 to 2026-12-31, then $1.50 / $7.50 from 2027-01-01) [V S2, S10]. **Status changed**: AI Studio now calls it "Our previous-generation Flash model" and recommends `gemini-4-hydrogen` as the upgrade [V S11, S12]. Its computer-use cell ("preview" in the catalog) is not confirmed by any vendor page I could extract (see Gaps).
- **`gemini-3.7-flash`: effectively retired.** "No longer available in Google AI Studio"; the endpoint "automatically routes API requests to `gemini-3.8-flash`" [V S13]. Antigravity Enterprise docs still list the slug [V S14]. Treat any 3.7 result as 3.8 on the API.
- **Antigravity Orchestrator** (`gemini-pro-orchestrator` = Carbon High planner + Hydrogen High executor in Enterprise; `gemini-pro-orchestrator-neon` on Pro/Ultra): its effort is not adjustable with `--effort`; planner/executor efforts are set in `/model` [V S1].
- **Effort default differs by surface.** The Gemini API defaults Neon and Hydrogen to `high` and Carbon to `medium`. Antigravity docs say "Most adjustable Gemini models offer Low, Medium (default), and High" [V S1, S5, S9]. Pass `--effort` explicitly in `agy`.
- **New incumbent names in Google's comparison tables that are not in the catalog:** "GPT-6.1 Terra" (Hydrogen card) and "GPT-6.2 Sol" (Neon card), plus Artificial Analysis Index v5.0 / v5.0.1 and Terminal-Bench 4.0 / 4.1 [V S15, S16]. The catalog uses AA Index v4.3.2. Controller: other lanes should check whether these models and index versions exist on the harnesses in scope.
- **Re-checked and unchanged:** 3.8 Flash price, context, max output, batch (50% of standard). Gemini 3.1 Pro preview price/context ($2 / $12 at <=200k, $4 / $18 above) and its 2026-02-19 release.

**What matters for selection (vendor claims, not independent):**
- Neon positions as the Carbon-class quality at lower cost and faster: "matched or exceeded Gemini 4 Carbon on overall quality at 3x the speed and 60% of the cost" [V S17]. Vendor-run, early evals.
- Vendor-reported long-context gap: GraphWalks 256k to 1M BFS F1: Carbon 96.2, Neon 95.2, Argon 84.2 vs Opus 5.5 66.8, GPT-6 Astra 71.8, GPT-6.2 Sol 80.1 [V S15, S16]. If an independent run confirms it, the catalog's long-context reader pick (Opus 5.5 high) could move to Neon (cheaper) or Carbon. Not independently checked.
- Vendor-reported computer use is mixed, not a clear win: OSWorld-2.1 offline subset Carbon 81.5 vs Opus 5.5 87.2 and Astra 80.9; Hydrogen 77.6 vs Sonnet 5.5 83.9 [V S15, S26]. The catalog's vision/CU pick (Opus 5.5 high) is not contradicted.
- Hydrogen is the cheap-worker candidate inside Google's stack: $1.50 / $7.50, free tier, "batches read and search tool calls in parallel", but it is 15x the catalog's Haiku 5.5 / Luna input price ($0.10), so it competes with Sonnet-class and Flash-class workers, not the mechanical-economy slot [V S8; prices from catalog].
- Orchestrator numbers (vendor): "near-Carbon task success rates while, on average, consuming 24% less quota and completing 19% faster" on Terminal-Bench (4.0 in the Google blog, 4.1 in the Antigravity blog) [V S8, S19].
- Speed: Google publishes **no tokens/s** for any model in scope. Only relative claims (Neon 3x Carbon; Hydrogen "2.5 times faster" than 3.8 Flash at high; Argon "faster responses" than Carbon).
- This account (per brief) only sees `gemini-4-hydrogen-{low,medium,high,xhigh}` in `agy models` [L]. Neon, Carbon, Orchestrator and Claude-in-Antigravity are plan-gated (Pro/Ultra); Argon, 3.8/3.7/3.6 Flash, 3.1 Pro are Enterprise-only in Antigravity [V S1].

## Findings

### Table 1: one row per model, numeric fields

Prices are USD per 1M tokens, **Standard** tier unless noted. "Thinking" = levels the model accepts; default is the API default. Thinking cannot be switched off on any of these: `minimal` is rejected with an error on Gemini 4 and on 3.8 Flash [V S9, S10, S20].

| Model | API id (Gemini API / AI Studio) | Agent Platform (ex-Vertex) id | agy slugs (Antigravity CLI) | Released | Context | Max output | In / Out | Cache read | Batch / Flex (in / out) | Priority (in / out) | Thinking levels (API default) | Knowledge cutoff | Status / availability |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Gemini 4 Carbon | `gemini-4-carbon` [V S4] | `gemini-4-carbon` (global, us, eu; "Verified enterprise customers in select regions"); cyber variant `gemini-4-carbon-cyber-permissive`, allowlist [V S21] | `gemini-4-carbon-{low,medium,high}` [V S1] | Fairwind-only ~2026-10-27; GA 2026-11-10 [V S3] | 1,048,576 unified (input + thinking + output) [V S4] | 65,536 sync / 1,048,576 with background long decode [V S4, S5] | **4.00 / 20.00** from 2026-12-01 (2.00 / 10.00 through 2026-11-30) [V S2, S3, S4] | 0.20 (0.10 through 11-30); implicit only, no explicit caching [V S2, S4] | 2.00 / 10.00 for both [V S4] | 7.20 / 36.00 (cache 0.36) [V S4] | low, medium (default), high; no xhigh [V S5, S22] | March 2026 [V S15] | Stable. Paid API tier only (no free tier). Antigravity: Google AI Ultra, paid Pro, Enterprise [V S1, S23]; the launch post says Ultra only [V S19]. Gemini Enterprise Agent Platform non-global regions cost +10% [V S24] |
| Gemini 4 Neon | `gemini-4-neon` [V S7] | not found in the pages read (the Agent Platform pages surfaced only Carbon) | `gemini-4-neon-{low,medium,high,xhigh}` [V S1] | 2026-11-18 [V S17] | 1,048,576 unified; Antigravity doc: "Up to 512K tokens" [V S1] | 65,536 / 1,048,576 [V S7] | **3.00 / 15.00**, no promo [V S2, S9] | 0.15 [V S7] | 1.50 / 7.50 [V S7] | 5.40 / 27.00 (cache 0.27) [V S7] | low, medium, **high (default)**, xhigh [V S9] | March 2026 [V S16] | Stable. Paid API tier. Antigravity: Pro (paid) and Ultra; default model for new Antigravity conversations; Enterprise [V S1, S25] |
| Gemini 4 Hydrogen | `gemini-4-hydrogen` [V S2, S8] | not found in the pages read | `gemini-4-hydrogen-{low,medium,high,xhigh}` [V S1] | 2026-11-12 [V S8] | 1,048,576 unified, "priced flat across its entire 1 million-token context window" [V S8] | 65,536 / 1,048,576 [V S2, S8] | **1.50 / 7.50**; free of charge on the free tier (content used to improve products) [V S2] | 0.075 [V S2] | 0.75 / 3.75 [OR only; the vendor Batch/Flex tab was not extracted] | unknown | low, medium, **high (default)**, xhigh [V S8, S22] | March 2026 [V S26] | Stable. Free API tier; all Antigravity plans incl. Free/Plus; default on Free, Plus and Pro-trial; default Antigravity Managed Agent model [V S1, S22, S23] |
| Gemini 4 Argon | `gemini-4-argon` [V S2] | not found in the pages read (the Argon launch post links an Agent Platform studio page for `gemini-4-argon`) [V S27] | `gemini-4-argon-{medium,high}` only on agy [V S1]; API accepts low too | Fairwind-only 2026-09-30; GA 2026-10-13 [V S27, S28] | 1,048,576 unified [V S2] | 65,536 / 1,048,576 [V S2] | **4.00 / 20.00** from 2026-12-01 (2.00 / 10.00 through 11-30) [V S2, S3, S27] | 0.20 (0.10 through 11-30) [V S2] | 2.00 / 10.00 [V S2] | 7.20 / 36.00 (cache 0.36); also an invite-only "Contributor" tier 1.00 / 5.00 (data used for training) [V S2] | low, medium, high; default not stated on the page read (Carbon is medium) | March 2026 [V S28] | Stable. Paid API tier. Antigravity: Enterprise only [V S1]; Argon was the Ultra model before Carbon [V S27] |
| Gemini 3.8 Flash | `gemini-3.8-flash` [V S11] | `gemini-3.8-flash` (Antigravity Enterprise slug) [V S14] | `gemini-3.8-flash-{medium,high}` [V S1] | 2026-09-02 [V S13] | 1,048,576 input, separate 65,536 output [V S10, S20] | 65,536 [V S10] | **0.75 / 3.75** through 2026-12-31; **1.50 / 7.50** from 2027-01-01 [V S2, S10] | 0.075, then 0.15 from 2027-01-01; explicit-cache storage 0.50, then 1.00 per MTok-hour [V S10] | 0.375 / 1.875 through 2026-12-31, then 0.75 / 3.75 [V S10] | 1.35 / 6.75 through 2026-12-31, then 2.70 / 13.50 [V S10] | low, **medium (default)**, high [V S10, S20] | unknown (not on pages read) | "previous-generation"; no shutdown date announced [V S11, S13]. Free API tier. Antigravity: Enterprise only [V S1] |
| Gemini 3.7 Flash | `gemini-3.7-flash` | `gemini-3.7-flash` (Enterprise slug) [V S14] | `gemini-3.7-flash-{medium,high}` [V S1] | 2026-08-13 [V S13] | 1,048,576 [OR] | 65,536 [OR] | no vendor pricing page; 0.75 / 3.75 [OR] | 0.075 [OR] | 0.375 / 1.875 [OR] | unknown | unknown | unknown | "no longer available in Google AI Studio"; API requests auto-route to `gemini-3.8-flash` [V S13] |
| Gemini 3.6 Flash | `gemini-3.6-flash` [V S11] | `gemini-3.6-flash` [V S14] | `gemini-3.6-flash-{medium,high}` [V S1] | 2026-07-21 [V S13] | 1,048,576 input, 65,536 output [V S12] | 65,536 [V S12] | 0.75 / 3.75 through 2026-12-31, then 1.50 / 7.50 [V S2, S12] | 0.075, then 0.15 [V S12] | 0.375 / 1.875, then 0.75 / 3.75 [V S12] | 1.35 / 6.75, then 2.70 / 13.50 [V S12] | thinking supported; level list not extracted | unknown | "remains available for production use"; no shutdown date [V S12, S13] |
| Gemini 3.1 Pro (preview) | `gemini-3.1-pro-preview` and `gemini-3.1-pro-preview-customtools` [V S29] | `gemini-3.1-pro-preview` (Enterprise slug) [V S14] | `gemini-3.1-pro-high` [V S1] | 2026-02-19 [V S13] | 1,048,576 input [V S29] | 65,536 [V S29] | **2.00 / 12.00** for prompts <= 200K; **4.00 / 18.00** above [V S2, S29] | 0.20 / 0.40 (<= / > 200K); storage 4.50 per MTok-hour [V S29] | 1.00 / 6.00 (<= 200K), 2.00 / 9.00 (> 200K) [V S29] | 3.60 / 21.60 (<= 200K), 7.20 / 32.40 (> 200K); cache 0.36 / 0.72 [V S29] | thinking supported; levels not extracted | unknown | Still "Preview" (the only model here with a long-context price tier); no shutdown date. Paid API only. Antigravity: Enterprise only [V S1, S13] |
| Antigravity Orchestrator | not an API model; slugs `gemini-pro-orchestrator-neon` ("Orchestrator (Neon)"), `gemini-pro-orchestrator` ("Orchestrator (Carbon)") [V S1, brief] | n/a | as at left | rolled out 2026-11-12 with Hydrogen; Neon pairing 2026-11-18 [V S19, S25] | planner and executor contexts; Neon 512K in Antigravity | n/a | no separate price; draws quota of both models | n/a | n/a | n/a | planner and executor efforts set in `/model`; standalone `--effort` and `/effort` do not apply [V S1] | n/a | Ultra and paid Pro: planner Neon (default) / Carbon / Claude Opus 5.5, executor Hydrogen (default) / Neon / Claude Sonnet 5.5. Enterprise: fixed Carbon High + Hydrogen High [V S1, S14] |

Speed (tokens per second): **unknown for every model**; Google publishes none. Relative claims only: Neon "3x the speed" of Carbon at "60% of the cost" [V S17]; Hydrogen "finishing tasks 2.5 times faster at its high default setting" than 3.8 Flash [V S8]; Hydrogen partners saw "2x to 2.8x faster while reducing token usage by 12% to 23%" vs 3.8 Flash [V S8]; the API page labels speed Carbon "Deliberate", Neon "Moderate", Hydrogen "Fast", Flash-Lite "Fastest" [V S22].

Rate and usage limits:
- API: spend-rate tiers per 10 minutes: Free N/A, Tier 1 $10, Tier 2 $200, Tier 3 $200 [V S30]. Tier 1 batch enqueued tokens: Carbon, Argon, Neon 5,000,000; Hydrogen and 3.8 Flash 3,000,000 [V S30]. Per-model RPM, TPM and RPD for these models were not extracted (see Gaps).
- Antigravity: Ultra "highest, most generous quota, refreshed every five hours" plus highest weekly cap; paid Pro "high, generous quota, refreshed every five hours until the weekly limit is reached", with Neon, Carbon and Hydrogen in the shared Gemini quota; Pro trial: lower quota and a smaller model set (Hydrogen); Free and Plus: "meaningful quota, refreshed weekly", Hydrogen only [V S23]. AI credits cover overage on Pro and Ultra [V S23].
- `/swarm` (preview, Carbon): "parallel multi-agent systems consume quota much faster than a standard chat" [V S19].
- Gemini Enterprise: first-party Gemini models draw from "pooled edition seat credits ($10/month Standard, $15/month Plus)"; Claude models in Antigravity Enterprise need admin opt-in and are billed per token [V S14].

### Table 2: modalities and computer use

All six Gemini models take text, image, video, audio and PDF input and return text only [V S4, S7, S2, S10, S12, S29]. Image generation, audio generation and Live API are "not supported" on Carbon, Neon and 3.1 Pro [V S4, S7, S29].

| Model | Text | Single image | Multi-image | PDF | Audio in | Video in | Output | Computer use | Parallel tool calls | Forced tool use |
|---|---|---|---|---|---|---|---|---|---|---|
| 4 Carbon | yes | yes | accepted; per-request image cap not extracted | yes (<= 1,000 pages, 50 MB per file) | yes | yes, plus "agentic video understanding (defaults to static)" | text | **supported** [V S4]; not on the cyber variant [V S21]; vendor OSWorld-2.1 81.5 [V S15] | yes | yes |
| 4 Neon | yes | yes | same | yes | yes | yes | text | **supported** [V S7, S25]; OSWorld not reported on its card | yes | yes |
| 4 Hydrogen | yes | yes | same | yes | yes | yes | text | **supported** [V S8, S22]; vendor OSWorld-2.1 77.6 [V S26] | yes, "batches read and search tool calls in parallel" [V S8] | yes |
| 4 Argon | yes | yes | same | yes | yes | yes | text | the computer-use doc names `gemini-4-argon`, but the model-page badge could not be mapped [V S31]; vendor OSWorld-2.0 69.2 [V S28] | yes | yes |
| 3.8 Flash | yes | yes | same | yes | yes | yes | text | **not confirmed**: the badge could not be read, and the computer-use doc says "Gemini 4 and Gemini 3.x models" without a per-model list [V S31] | yes | yes |
| 3.7 Flash | n/a | n/a | n/a | n/a | n/a | n/a | n/a | unknown (retired from AI Studio) | n/a | n/a |
| 3.6 Flash | yes | yes | same | yes | yes | yes | text | **supported** (badge "Computer use: supported" on the model page) [V S12] | yes | yes |
| 3.1 Pro | yes | yes | same | yes | yes | yes | text | no badge on the model page; the older dedicated `gemini-2.5-computer-use-preview` is shut down [V S29, S11] | yes | yes |

Limits, applying to every Gemini model unless noted [V]: PDF up to 1,000 pages and 50 MB per file; Office files up to 2,000 pages or slides; PDF pages about 280 tokens at low, 560 default, 1,120 at high media resolution [S32]. Inline request bodies are capped at 20 MB [S33]. Image token cost: 258 tokens if both sides <= 384 px, else 768x768 tiles at 258 tokens each [S33].

Tool-use quirks (all [V S34, S9, S5] unless noted):
- `tool_choice` modes: `auto` (default), `any` ("constrained to always predict a function call"), `none`, `validated` ("ensures function schema adherence").
- `any` mode and complex schemas compile to a state machine; combined complexity over its limits returns `400 INVALID_ARGUMENT`. Reduce schema depth or branching to fix it.
- Parallel function calling and compositional (sequential) calling are supported; "Gemini 4 and Gemini 3 models can combine built-in tools with function calling out-of-the-box in Interactions".
- Thought signatures: return prior model turns and signatures unchanged; "Do not copy a thought signature across parallel `functionCall` parts" [S9]. Use `previous_interaction_id` for multi-turn and tool conversations on the Interactions API.
- Gemini 4 ignores `temperature`, `top_p`, `top_k` in range and returns `400` for out-of-range values; explicit caching (`cachedContents`) is unsupported; implicit caching applies at >= 4,096 prompt tokens with a 95% discount [S5, S9].
- Gemini 4 can spend much of `max_output_tokens` on thinking: "raise `max_output_tokens` to at least 32,768" (Carbon) and 65,536 in evals; hard prompts can take minutes, so HTTP timeouts should be >= 15 minutes [S5, S22].
- Responses past 64K need `background: true` plus a raised `max_output_tokens` (long decode runs server-side in 64K hops); without `max_output_tokens` the server stops at 65,536 [S5, S9].

### Table 3: vendor positioning, verbatim (<= 25 words)

| Model | Quote | Source |
|---|---|---|
| Carbon | "Our strongest reasoning model, built for complex software engineering, multimodal knowledge work, scientific reasoning, and cybersecurity defense." | S4 (models page) |
| Carbon | "Built for long-horizon asynchronous work and deep verification." and "escalate to Carbon when Neon at `high` or `xhigh` thinking gets stuck." | S22 |
| Carbon | "Argon remains the ideal choice for the majority of software engineering and knowledge work, while Carbon is built for tasks that test the limits of a model's intelligence" | S3 |
| Neon | "Brings frontier-level intelligence with fast end-to-end task completion across complex software engineering, knowledge work, and science workflows." | S7 |
| Neon | "Choose it for multi-file refactoring, repository-wide debugging, and analytical tasks where a developer or coding agent is waiting on the response." | S22 |
| Neon | "hits the sweet spot between Gemini 4 Carbon for your deepest long-horizon projects and Gemini 4 Hydrogen for rapid everyday execution." | S25 |
| Neon | "acting as a fast, high-judgment Orchestrator directing parallel Hydrogen subagents in Google Antigravity" | S17 |
| Hydrogen | "Brings cutting-edge intelligence to everyone, with speed and efficiency for everyday coding and agentic workflows." | S2, S8 |
| Hydrogen | "Choose it for interactive web apps, routine code edits, multimodal document pipelines, and parallel worker subagents." | S22 |
| Hydrogen | "default general-purpose model for everyday coding, interactive web apps, tool-using agents, multimodal document workflows, and parallel subagent execution" | S8 (what's-new page) |
| Argon | "Our efficient Gemini 4 frontier reasoning model, delivering faster responses and lower token spend per turn compared to Gemini 4 Carbon" | S2 |
| Argon | "Argon excels at deep work in complex, real-world tasks across domains including coding, finance, legal, cybersecurity, and science." | S28 |
| 3.8 Flash | "Our most intelligent Flash model, engineered for long-horizon software engineering, autonomous agents, and complex enterprise workflows." (pricing page); models page later: "Our previous-generation Flash model" | S2, S11 |
| 3.6 Flash | "Our previous generation Flash model, balancing speed and multimodal capabilities across general agentic and everyday tasks." | S2, S11 |
| 3.1 Pro | "Our 3rd generation Pro model, built for multimodal understanding, agentic capabilities, and vibe-coding." | S2 |
| 3.7 Flash | none; retired from AI Studio | S13 |
| Orchestrator | "Orchestrator (recommended default)": "Most day-to-day development, such as feature work, bug fixes, refactoring, and multi-file debugging" | S1 |
| Orchestrator | "Orchestrator isn't a router that classifies your prompt upfront and sends the whole request to a single model." | S1 |
| Gemini 4 Neon or Carbon alone | "Work where every intermediate step needs maximum reasoning depth on a single model, such as designing complex distributed systems from scratch" | S1 |
| Hydrogen alone | "Fast, everyday coding and maintenance tasks where you don't need a separate planning phase" | S1 |

### Notes: vendor benchmark tables (vendor-run, not independent; columns as printed on the model cards)

| Benchmark | Carbon [S15] | Neon [S16] | Argon [S28, S15] | Hydrogen [S26] | Opponents named on the same card |
|---|---|---|---|---|---|
| AA Index v5.0 / v5.0.1 | 59 | 61 | 50 | 51 high, 54 xhigh [S8] | Neon card: Opus 5.5 59, GPT-6.2 Sol 57. Carbon card: Astra 57, Opus 5.5 58, Fable 5.1 49 |
| Terminal-Bench 4.0 / 4.1 | 65.2 (4.0 AA) | 65.2 (4.1) | 57.4 (4.0) | 57.0 (4.1) | Neon card: Opus 5.5 65.8, Sol 61.5. Hydrogen card: Sonnet 5.5 63.9. Carbon card: Opus 5.5 59.6, Astra 59.1. The Argon card prints Opus 5.5 66.4 for "Terminal-bench 4.0", which conflicts with the Carbon card's 59.6 for "Terminal-Bench 4.0 (AA)": different harness variants |
| FrontierSWE | 61.2 (v2) | 46.2 (FrontierCode 2.0) | 55.0 (v2) | n/a | Carbon card: Astra 65.5, Opus 5.5 62.3. The Neon figure is a different benchmark |
| OSWorld (offline subset) | 81.5 (2.1) | n/a | 69.2 (2.0) | 77.6 (2.1) | Carbon card: Astra 80.9, Opus 5.5 87.2. Hydrogen card: Sonnet 5.5 83.9, Terra 74.2 |
| GraphWalks 256k to 1M BFS F1 | 96.2 | 95.2 | 84.2 | n/a | Carbon card: Astra 71.8, Opus 5.5 66.8. Neon card: Sol 80.1 |
| CursorBench 4.1 | n/a | 65.4 | n/a | n/a | Neon card: Opus 5.5 58.1 |
| SWE-sweep | 9.6 | 39.0 (provider harness) / 12.8 (Mini-SWE) | n/a | 13.5 | Hydrogen card: Sonnet 5.5 3.1, Terra 5.8. Neon card: Opus 5.5 10.1 / 3.6, Sol 8.3 / 11.6 |

Numbers are as printed in Google's cards (my extraction dropped the "Notes" column, so I mapped by column order; recheck against the cards before quoting a single cell).

### Discrepancies inside vendor sources (the page that sets the price decides)

- `choosing-a-model` still shows Carbon "$2.00 / $10.00 (promo thru Nov 30)" in its table, but the same page's text and the pricing page say $4 / $20 from 2026-12-01 [S22 vs S2, S3].
- Antigravity Carbon launch post: "Starting today, Google AI Ultra subscribers can build with Gemini 4 Carbon"; docs/plans and docs/models (accessed today) show Carbon on paid Pro as well [S19 vs S1, S23]. Use docs (newer, 2026-11-30 cache).
- Hydrogen blog says Orchestrator was measured on Terminal-Bench "4.0"; the Antigravity post says "4.1" [S8 vs S19].
- OpenRouter lists `google/gemini-3.8-flash` at 0.825 / 4.125 (a 10% markup over the vendor's 0.75 / 3.75), and its `google/gemini-4-carbon` and `google/gemini-4-argon` at 4 / 20 (matches vendor from 12-01) [OR]. OpenRouter's `max_completion_tokens` for Gemini 4 reads 943,718, not the vendor's 65,536 sync / 1,048,576 long decode: it is a cap derived from the 1M window, not the sync cap [OR].
- Antigravity says Neon context is "Up to 512K tokens"; the API says 1,048,576 [S1 vs S7]. The harness limit is the one `agy` runs under; I did not probe it.

## Gaps

- **Tokens per second**: not published by Google for any model in scope. If the catalog needs speed, take it from Artificial Analysis or a local timing run (I sent no prompts).
- **Per-model API RPM, TPM, RPD** for Gemini 4 and 3.8 Flash: the rate-limits page extract returned only tier definitions and batch queue sizes.
- **Hydrogen Batch, Flex and Priority prices** (vendor tab not extracted; only the OpenRouter `:batch` price, 0.75 / 3.75, is available) and Argon's API default thinking level.
- **Agent Platform ids and regions** for Neon, Hydrogen and Argon: only Carbon's page surfaced. Argon's launch post links `model=gemini-4-argon` on the Agent Platform studio. Carbon's regions are `global`, `us`, `eu`.
- **Knowledge cutoff** for 3.8, 3.7, 3.6 Flash and 3.1 Pro: not on pages read.
- **Computer use for 3.8 Flash and Argon** (model-page badges unmappable in the extraction) and **max images per request** (the image-understanding extract returned only token math and the 20 MB inline cap).
- **Antigravity per-model quota size** is not stated (no tokens or request counts), only the refresh windows.
- **`agy` behavior**: the local probe (brief) lists only Hydrogen for this account; I ran no `agy` command, read no auth file, sent no prompt. Whether `agy` exposes `--effort max` for any Gemini model is unknown: the docs say only some models publish `max`, and no Gemini slug in the brief does.
- I used Firecrawl `query` mode (direct-quote) for several pages, so some extractions are fragmentary where the answer shows `{% badge %}` lines without labels. The affected cells are marked "not confirmed" above, not guessed.
- No injected instructions were found in the fetched pages.

## Sources

Accessed 2026-12-01. "Re-check" marks sources to reopen whenever a new Gemini model ships.

1. [S1] Antigravity, "Choose a model" — https://antigravity.google/docs/models.md — plan availability, agy thinking levels, Orchestrator pairings, Neon 512K — reliable (vendor docs, live scrape with maxAge 0). Re-check.
2. [S2] Gemini Developer API pricing — https://ai.google.dev/gemini-api/docs/pricing.md (served at https://aistudio.google.com/docs/pricing) — standard prices for every model here — reliable; its Batch/Flex/Priority tabs did not render in the scrape. Re-check.
3. [S3] Google blog, "Gemini 4 Carbon is now available" (2026-11-10) — https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/ — GA date, intro-price footnote ($4 / $20 after 2026-11-30), positioning vs Argon.
4. [S4] AI Studio model page, Carbon — https://aistudio.google.com/docs/models/gemini-4-carbon.md — context, output, capabilities badges, all four price tabs. Re-check.
5. [S5] What's new in Gemini 4 Carbon — https://aistudio.google.com/docs/whats-new-gemini-4-carbon.md — default thinking medium, long decode, migration quirks (query-extracted).
6. [S6] Agent Platform pricing — https://cloud.google.com/model-garden/pricing (search excerpt) — Carbon $4 / $20 from 12-01, non-global +10%.
7. [S7] AI Studio model page, Neon — https://aistudio.google.com/docs/models/gemini-4-neon.md — specs and four price tabs.
8. [S8] Google blog, "Introducing Gemini 4 Hydrogen" (2026-11-12) — https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/ and https://aistudio.google.com/docs/whats-new-gemini-4-hydrogen.md — price flat across 1M, AA 51 / 54, speed claims, default high (query-extracted).
9. [S9] What's new in Gemini 4 Neon — https://aistudio.google.com/docs/whats-new-gemini-4-neon.md — default high, xhigh, migration checklist, sampling-param and thought-signature quirks (query-extracted).
10. [S10] AI Studio model page, 3.8 Flash — https://aistudio.google.com/docs/models/gemini-3.8-flash.md — price tabs through and after 2026-12-31 (query-extracted; capability badges unlabeled).
11. [S11] All models page — https://ai.google.dev/gemini-api/docs/models.md (served at https://aistudio.google.com/docs/models) — ids, "previous-generation" labels, Gemini 4 ids and 2.5 retirements. Re-check.
12. [S12] AI Studio model page, 3.6 Flash — https://aistudio.google.com/docs/models/gemini-3.6-flash.md — specs, computer use supported, prices (query-extracted).
13. [S13] Gemini deprecations — https://aistudio.google.com/docs/deprecations.md — release dates for 3.8, 3.7, 3.6, 3.1 Pro; 3.7 Flash routes to 3.8 (query-extracted, cached 2026-11-30). Re-check.
14. [S14] Antigravity Enterprise docs — https://antigravity.google/docs/enterprise.md — Enterprise slugs, seat credits, Orchestrator fixed pair (query-extracted).
15. [S15] DeepMind model card, Carbon — https://deepmind.google/models/model-cards/gemini-4-carbon/ — knowledge cutoff and benchmark table (vendor-run; query-extracted).
16. [S16] DeepMind model card, Neon — https://deepmind.google/models/model-cards/gemini-4-neon/ (published 2026-11-18).
17. [S17] Google blog, "Introducing Gemini 4 Neon" (2026-11-18) — https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/ — price, 3x speed and 60% cost claim, positioning (query-extracted).
19. [S19] Antigravity blog, Carbon and /swarm (2026-11-10) — https://antigravity.google/blog/gemini-4-carbon-in-google-antigravity ; Hydrogen and Orchestrator (2026-11-12) — https://antigravity.google/blog/gemini-4-hydrogen-in-google-antigravity (Terminal-Bench 4.1, 24% less quota, 19% faster).
20. [S20] What's new in Gemini 3.8 — https://aistudio.google.com/docs/whats-new-gemini-3.8.md — default medium, `minimal` unsupported (query-extracted).
21. [S21] Agent Platform, Gemini 4 Carbon — https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/gemini/4-carbon — id, regions, cyber variant (search excerpt).
22. [S22] Choosing a model — https://aistudio.google.com/docs/choosing-a-model.md — speed labels, default thinking per model, role guidance, upgrade paths; contains the stale Carbon price. Re-check.
23. [S23] Antigravity plans — https://antigravity.google/docs/plans.md — quota structure (query-extracted).
24. [S24] Same as S6.
25. [S25] Antigravity blog, Neon (2026-11-18) — https://antigravity.google/blog/gemini-4-neon-in-google-antigravity (query-extracted; the "#1 on the Artificial Analysis Coding Agent Index at Extra High" fragment was truncated in extraction, so I did not use it as a number).
26. [S26] DeepMind model card, Hydrogen — https://deepmind.google/models/model-cards/gemini-4-hydrogen/ (published 2026-11-12).
27. [S27] Google blog, "Gemini 4 Argon" announcement (2026-09-30) — https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-argon/ — Fairwind-only launch, intro price.
28. [S28] Google blog, "Gemini 4 Argon is now available for everyone" (2026-10-13) — https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-argon/ ; DeepMind model card, Argon — https://deepmind.google/models/model-cards/gemini-4-argon/ (published 2026-10-13).
29. [S29] AI Studio model page, 3.1 Pro preview — https://aistudio.google.com/docs/models/gemini-3.1-pro-preview.md (query-extracted).
30. [S30] Gemini API rate limits — https://aistudio.google.com/docs/rate-limits.md (query-extracted; tier table and batch queue only).
31. [S31] Computer use guide — https://aistudio.google.com/docs/computer-use.md (query-extracted).
32. [S32] Document processing — https://aistudio.google.com/docs/document-processing.md (query-extracted).
33. [S33] Image understanding — https://aistudio.google.com/docs/image-understanding.md (query-extracted; fragmentary).
34. [S34] Function calling — https://aistudio.google.com/docs/function-calling.md (full markdown, grep-read).
- [OR] OpenRouter `/api/v1/models`, fetched 2026-12-01, raw at `.orchestrate/raw/or-models-lane1.json` — secondary cross-check only (release timestamps matched the vendor dates: Argon 2026-10-13, Carbon 11-10, Hydrogen 11-12, Neon about 11-17, 3.8 Flash 09-02, 3.7 Flash 08-13, 3.6 Flash 07-21).
