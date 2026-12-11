# 01 Vendor specs: every non-Google catalog row (sweep 2026-12-01)

Lane 1, researcher research-1, all pages read 2026-12-01. Scope: Claude (Fable 5.2, Opus 5.5, Sonnet 5.5, Haiku 5.5, Haiku 4.5), OpenAI (GPT-6.2 Astra / Sol, 6.1 Terra, 6 Luna, plus 6.1 Sol and 6 Astra as previous generation), Grok 4.7, Composer 2.5, Kimi K3.1 Pro / K3, GLM-5.3, DeepSeek V4.1 Flash / V4 Pro, MiMo-V2.6-Pro, Meta Muse Wonder / Spark 1.3 / Ember, Qwen4-Max. Google rows were refreshed earlier today (`refresh-2026-12-01/01-vendor-specs.md`) and are not repeated.

Grades: [V] vendor-official (docs, pricing page, model card, launch post; vendor-run benchmark numbers are vendor-run, not independent) · [L] local probe (`~/.codex/models_cache.json`, read only; no prompts sent) · [P] practitioner or third-party aggregator, unverified against the vendor · [U] unverified. Source ids [S..] point to `## Sources`. No [B] independent benchmark appears in this lane. Unknown means unknown.

## Summary

**Changes vs catalog** (`skills/orchestrate/references/shared-model-catalog.md`, "as of 2026-12-01", non-Google rows last checked 2026-10-13):

- **Claude Fable 5.1 → 5.2** (released 2026-11-09): id `claude-fable-5-2`, price **$10 / $50 → $8 / $40**, cache read $0.25 → $0.20 (0.025x), 1M context, 128K output, adaptive thinking always on, API default effort `high` [V S1, S2, S3]. Claude Code resolves the `fable` alias to Fable 5.2 on v2.1.321+ and starts it at `medium` [V S6]. New breaking rules: forced tool use (`tool_choice` any / tool) returns 400; `computer_20251124` returns 400 except on Bedrock (use `computer_toolset_20260801`); an advisor executor on Fable 5.2 needs a Fable 5.2 / Mythos 5.2 advisor [V S3]. Fable 5.1 stays Active, retirement not sooner than 2027-09-01 [V S4].
- **Opus 5.5, Sonnet 5.5, Haiku 5.5: no change** in id, price, context, output, effort levels or defaults vs catalog (re-checked on overview, model pages, pricing page) [V S1, S2, S5]. Retirement floors: Opus 5.5 ≥ 2027-09-22, Sonnet 5.5 ≥ 2027-09-28, Haiku 5.5 ≥ 2027-10-07. **API default effort is `high` for Sonnet 5.5 and Fable 5.2, `medium` for Opus 5.5 and Haiku 5.5**; Claude Code starts all four at `medium` [V S2, S6].
- **Haiku 4.5**: still Active; floor 2026-10-15 passed with no deprecation notice [V S4]. Opus 4.5 is now Deprecated (retires 2027-01-22); Sonnet 4.5 retired 2026-11-30 on Anthropic platforms [V S4].
- **GPT-6 Astra → GPT-6.2 Astra** (`gpt-6.2-astra`): **$10 / $50 → $8 / $40**, cached $1 → $0.40, context 1,050,000 (max input 922,000), output 128K, knowledge cutoff 2026-05-18; rejects `reasoning.effort: none` [V S7, S8]. **GPT-6.2 Sol** (`gpt-6.2-sol`): $2 / $10 (same as 6.1 Sol), cutoff 2026-06-01. Both: long-context (>272K input) input and cache x2, output x1.5 for the whole request; no Flex tier; Fast x2, Ultrafast x3 until 2027-02-28 then x6 [V S7, S8].
- **Codex 0.172.0 [L]**: `gpt-6.2-astra` default context **272,000**; `gpt-6.2-sol`, `gpt-6.1-terra`, `gpt-6.1-sol` **500,000** (max 872,000); default effort **`low`** on all four plus `gpt-6-astra`; `gpt-6-luna` default `medium`; levels low–max plus `ultra`. This resolves the catalog's open "6.1 Sol 500K vs 272K" item: 500K is correct for Sol, 272K applies to Astra, Luna and legacy 6-Sol [L S9, V S10].
- **GPT-6.1 Terra** (`gpt-6.1-terra`, $1 / $5) and **GPT-6.1 Sol** and **GPT-6 Astra** are now labelled "Previous generation" in Codex [L]; the OpenAI API page for 6.1 Terra says "Latest" [V S8]. Retirement of `gpt-5.6-sol` / `-terra` on 2026-12-23 (controller note) is **not on OpenAI's deprecations page**; `gpt-5.6-*` is shown only as "Legacy" in Codex [V S11, L]. Treat as unverified.
- **Kimi K3 → K3.1 Pro** (`kimi-k3.1-pro`, API 2026-10-23/24): **$2 / $10** vs K3 $3 / $15; `kimi-k3.1-pro-highspeed` $4 / $20 at "about 2-3x the speed"; K3 stays available ("previous-generation flagship"). Effort `low` / `high` / `max`, default `max`, cannot be switched without invalidating the prefix cache [V S12, S13, S14]. Flagship models unlock only after a $1 top-up.
- **GLM-5.3**: price, 1M context and 128K output unchanged ($1.4 / $4.4, cache $0.26); effort `low` / `high` / `max`, default `max`, thinking cannot be disabled; text-only [V S15]. New siblings: **GLM-5.3-Flash** ($0.15 / $0.50, native image / video / file input, 320B total / 18B active) and **GLM-5.3-FlashX** ($0.37 / $1.25, "200 tokens/s") [V S15, S16].
- **DeepSeek**: API id `deepseek-flash` = DeepSeek-V4.1-Flash-1017, 1M context, 384K max output, vision supported; **time-of-day pricing** (peak 01:00-04:00 and 06:00-10:00 UTC, Mon-Fri): $0.30 / $1.20 peak, $0.15 / $0.60 off-peak. `deepseek-v4-pro` (V4-Pro-0813) is $1.32 / $3.96 peak, $0.66 / $1.98 off-peak, no vision. Effort low / high / max, default `high` [V S17, S18].
- **MiMo-V2.6-Pro** (2026-09-22): $0.435 / $0.87, cache hit $0.0036, 1M context, 128K output, input text + image + video + audio, RPM 100 / TPM 10M; new **MiMo-V2.6-Pro-UltraSpeed** at $4.35 / $8.70, "up to 20x faster output" [V S19, S20]. MiMo-V2.5 retired 2026-10-21.
- **Grok 4.7**: no price or context change ($2 / $6, 500K; $4 / $12 at or above 200K prompt tokens). **Efforts supported: low, medium, high, xhigh; default `high`** (the catalog's "high = xhigh → high" is an AA-measured fact for the CLI and does not describe the API, where `xhigh` is a distinct documented level). xAI docs moved to `docs.grok.com` (SpaceXSI) [V S21, S22]. `grok-build-0.1` ended 2026-11-19.
- **Composer 2.5** (Grok Build's own model): 200K context, $0.50 / $2.50 per MTok (Fast variant $3 / $15, the product default), draws from the plan's included pool [V S23]. In Grok Build, Grok 4.7 at >256K context bills 2x [V S24], which differs from the API's 200K threshold.
- **Meta Muse Wonder** (preview, `muse-wonder-1.0`, ~2026-10-12) is no longer "day-1": $4 / $20, 1,048,576 context, text + image + video + audio + PDF in, effort minimal–max **default `max`**; Wonder Full only in Muse Code on Power / Maximum plans [V S25, S26, S27]. **Muse Spark 1.3**: $1.25 / $4.25, default effort `high`, audio input degraded; **Muse Ember** $0.10 / $0.50 [V S25, S27].
- **Qwen4-Max** (`qwen4-max`, released 2026-11-16 per [P]; vendor blog 2026-11-23): $1.5 / $4.5, cache $0.075, 1M context, 262,144 max output, text / image / video in, effort low / high / xhigh **default `high`** [V S28, S29]. It replaces the catalog's "Qwen3.8 Max (worst cost/quality)" row.

## Table 1: numeric specs (one row per model)

Prices are USD per MTok on the vendor's own API, standard tier. "Cache r/w" is cache read / cache write. Dates are release dates unless noted. Context is the vendor-API window; harness windows are in the notes.

| Model (API id) | Released | Context | Max output | Input / Output | Cache r / w | Batch | Long-context tier | Efforts (default) | Thinking | Cutoff | Retirement / status |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Claude Fable 5.2 `claude-fable-5-2` (Bedrock `global.anthropic.claude-fable-5-2`) | 2026-11-09 | 1M | 128K (300K Batch beta) | 8 / 40 | 0.20 / 10 (5m), 16 (1h) | -50% | none | low, medium, high, xhigh, max (API `high`; Claude Code `medium`) | adaptive, always on | Jun 2026 | not sooner than 2027-11-09; Active (latest) [V S1, S2, S6] |
| Claude Fable 5.1 `claude-fable-5-1` | earlier | 1M | 128K | 10 / 50 | 0.25 / 12.50 | -50% | none | five levels (`high`) | adaptive, always on | unknown here | not sooner than 2027-09-01 [V S4, S5] |
| Claude Opus 5.5 `claude-opus-5-5` | 2026-09-22 | 1M | 128K (300K Batch beta) | 4 / 20 | 0.20 / 5, 8 (1h) | -50% | none | five levels (`medium`) | adaptive, always on | Jun 2026 | not sooner than 2027-09-22 [V S1, S2] |
| Claude Sonnet 5.5 `claude-sonnet-5-5` | 2026-09-28 | 1M | 128K (300K Batch beta) | 2 / 10 | 0.10 / 2.50, 4 (1h) | -50% | none | five levels (`high` API, `medium` Claude Code) | adaptive; `between_tools` mode skips up-front thinking (works low–high, 400 at xhigh / max); `disabled` rejected | Jun 2026 | not sooner than 2027-09-28 [V S1, S2, S5] |
| Claude Haiku 5.5 `claude-haiku-5-5` | 2026-10-07 | 1M | 128K (300K Batch beta) | 0.10 / 0.50 up to 100K prompt; 0.50 / 2.50 above | 0.01 / 0.125 (<=100K); 0.05 / 0.625 (>100K) | -50% | whole request re-priced above 100K prompt tokens | five levels (`medium`); `thinking: disabled` allowed up to `high` | adaptive | Jun 2026 | not sooner than 2027-10-07 [V S1, S2] |
| Claude Haiku 4.5 `claude-haiku-4-5-20251001` | 2025-10 | 200K | 64K | 1 / 5 | 0.10 / 1.25 [V S24] | -50% | none | not supported | extended thinking | unknown here | Active, not sooner than 2026-10-15; no notice [V S4] |
| GPT-6.2 Astra `gpt-6.2-astra` | unknown (page carries no date) | 1,050,000 (max input 922,000) | 128,000 | 8 / 40 | 0.40 / 10 (30 min), 20 (12 h) | -50% | >272K input: input and cache x2, output x1.5 for the whole request | API: `none` rejected, start `medium`; Codex: low–max + ultra (`low`) | reasoning tokens | 2026-05-18 | Latest [V S7, S8, L S9] |
| GPT-6.2 Sol `gpt-6.2-sol` | unknown | 1,050,000 (922,000 in) | 128,000 | 2 / 10 | 0.10 / 2.50, 5 (12 h) | -50% | same x2 / x1.5 above 272K | `none` rejected; Codex low–max + ultra (`low`) | reasoning tokens | 2026-06-01 | Latest [V S7, S8, L S9] |
| GPT-6.1 Terra `gpt-6.1-terra` | 2026 | 1,050,000 (922,000 in) | 128,000 | 1 / 5 | 0.05 / 1.25 | Batch and Flex -50% | x2 / x1.5 above 272K | none, low, medium (default), high, xhigh, max; Codex low–max + ultra (`low`) | reasoning tokens | 2026-06-01 | "Latest" on API page; Codex lists it as previous generation [V S8, L S9] |
| GPT-6.1 Sol `gpt-6.1-sol` | 2026 | 1,050,000 (922,000 in) | 128,000 | 2 / 10 | 0.10 / 2.50 | Batch, Flex -50% | x2 / x1.5 above 272K | low, medium (default), high, xhigh, max | reasoning tokens | 2026-04-30 | Codex: "Previous generation" [V S8, L S9] |
| GPT-6 Astra `gpt-6-astra` | 2026 | 1,050,000 (922,000 in) | 128,000 | 10 / 50 | 1 / 12.50 | Batch, Flex -50% | x2 / x1.5 above 272K | low, medium, high, xhigh, max | reasoning tokens | 2026-04-30 | Codex: "Previous generation" [V S8, L S9] |
| GPT-6 Luna `gpt-6-luna` | 2026 | 1,050,000 (922,000 in) | 128,000 | 0.10 / 0.50 | 0.01 / 0.125 | Batch, Flex -50% | x2 / x1.5 above 272K | none, low, medium (default), high, xhigh, max | reasoning tokens | 2026-05-18 | Latest [V S8, L S9] |
| Grok 4.7 `grok-4.7` (alias `grok-4.7-latest`) | 2026-09 | 500K | no text output limit stated | 2 / 6 (<200K prompt); 4 / 12 (>=200K, whole request) | 0.50 (1.00 >=200K) / none | -20% | above | low, medium, high, xhigh (`high`); `none` returns 400 | reasoning cannot be disabled | May 2026 | Active [V S21, S22] |
| Composer 2.5 `composer-2.5` (Grok Build) | unknown | 200K | unknown | 0.50 / 2.50; Fast 3 / 15 (default in product) | 0.20 (Fast 0.50) / none | n/a | n/a | not documented | "thinking" capability listed | unknown | Included pool on every paid plan [V S23] |
| Kimi K3.1 Pro `kimi-k3.1-pro` | 2026-10-23/24 | 1,048,576 | not stated (max_tokens example 4096) | 2 / 10 | 0.20 / 2.00 (5m), 4.00 (1h) | -40% (60% of standard) | none | low, high, max (`max`) | always on, preserved | unknown | Active [V S12, S13, S14] |
| Kimi K3.1 Pro Highspeed `kimi-k3.1-pro-highspeed` | 2026-10-23/24 | 1,048,576 | not stated | 4 / 20 | 0.20 / 4 (5m), 8 (1h) | not stated | none | same | same | unknown | Active; "about 2-3x the speed" [V S12, S13] |
| Kimi K3 `kimi-k3` | 2026-07-16 | 1,048,576 | not stated | 3 / 15 | 0.30 / 3 (5m), 6 (1h) | -40% | none | low, high, max (`max`) | always on | unknown | "previous-generation flagship" [V S12, S13] |
| GLM-5.3 `glm-5.3` | 2026-08-18 | 1M | 128K | 1.4 / 4.4 | 0.26 / free (limited time) | not stated | none | low, high, max (`max`) | `enabled` only | unknown | Active [V S15, S16] |
| GLM-5.3-Flash `glm-5.3-flash` | 2026-08-26 | 1M | not captured | 0.15 / 0.50 | 0.03 / free | not stated | none | same family (`max` recommended) | `enabled` only | unknown | Active [V S16, S17] |
| GLM-5.3-FlashX `glm-5.3-flashx` | 2026 | 1M | not captured | 0.37 / 1.25 | 0.075 / free | not stated | none | same | same | unknown | Active; "200 tokens/s"; not on Coding Plan yet [V S16, S17] |
| DeepSeek V4.1 Flash 1017 `deepseek-flash` (legacy names `deepseek-v4-flash`) | V4.1 Flash 2026-09-10; 1017 update 2026-10-17 | 1M | 384K | peak 0.30 / 1.20; off-peak 0.15 / 0.60 | peak 0.006, off-peak 0.003 / n/a | not stated | none | low, high, max (`high`); `none` disables thinking | thinking default; non-thinking supported | unknown | Active [V S18, S19] |
| DeepSeek V4 Pro 0813 `deepseek-v4-pro` | GA 2026-08-13 | 1M | 384K | peak 1.32 / 3.96; off-peak 0.66 / 1.98 | peak 0.044, off-peak 0.022 / n/a | not stated | none | same | same | unknown | Service continues past 2026-09-14 "with the billing method remaining unchanged" [V S18, S19] |
| MiMo-V2.6-Pro `mimo-v2.6-pro` | 2026-09-22 | 1M | 128K | 0.435 / 0.87 | 0.0036 / free (limited time) | not stated | none | not captured | "Deep Thinking"; request can set `thinking: disabled` | unknown (sample prompt says Dec 2024: unreliable) | Active; V2.5 retired 2026-10-21 [V S20, S21] |
| MiMo-V2.6-Pro-UltraSpeed | 2026-09-22 | 1M (same model) | 128K | 4.35 / 8.70 | 0.036 / free | not stated | none | same | same | unknown | "up to 20x faster output" [V S21] |
| Muse Wonder `muse-wonder-1.0` | ~2026-10-12 | 1,048,576 | not stated | 4 / 20 | 0.20 / n/a | not stated | none ("No long-context premium") | minimal–max (`max`); `max` does not select Wonder Full | reasoning | unknown | **Preview** [V S25, S26, S27] |
| Muse Spark 1.3 `muse-spark-1.3` | 2026-09-02 [P S30] | 1,048,576 | not stated | 1.25 / 4.25 (Contributor variant 0.10 / 0.20) | 0.15 (0.002) / n/a | not stated | none | minimal–max (`high`); `max` not on Contributor variant | reasoning | unknown | Recommended for new work [V S25, S27] |
| Muse Ember `muse-ember-1.0` | 2026 | 1,048,576 | not stated | 0.10 / 0.50 up to 200K input; 0.30 / 1.50 above | 0.004 / 0.012 | not stated | whole request re-priced above 200K | minimal–max (`max`) | reasoning | unknown | Standard mode only [V S25, S27] |
| Qwen4-Max `qwen4-max` | 2026-11-16 [P S31]; blog 2026-11-23 | 1,000,000 (max input 983,616) | 262,144 (thinking + answer) | 1.5 / 4.5 (Singapore, Virginia; 1.413 / 4.24 in Beijing, HK, Frankfurt, Tokyo [P]) | 0.075 / n/a | not captured | none up to 1M | low, high, xhigh (`high`); `minimal`→low, `medium`→high, `max`→xhigh | thinking and non-thinking | unknown | Active; `qwen4-max-preview` retired after 2026-11-25 [V S28, S29, P S31] |

Fast / premium tiers [V]: Fable 5.2 fast mode $16 / $80 (up to 2.5x output speed; Messages API) [S36]; Opus 5.5 fast $8 / $40 [S36]; OpenAI Fast x2, Ultrafast x3 (x6 from 2027-03-01) on 6.2 Astra / Sol [S8]; Grok 4.7 Fast $4 / $12 and "Grok 4.7 500K" $4 / $12, Fast 500K $6 / $18 in Grok Build [S24]; Kimi Highspeed x2 price for 2-3x speed [S12]. Published tokens/s: only GLM-5.3-FlashX "200 tokens/s" [V S16]; MiMo UltraSpeed "up to 20x" [V S21]; Claude fast "up to 2.5x" [V S2]; Anthropic publishes only "Comparative latency" (Fable 5.2 and Opus 5.5 Moderate, Sonnet 5.5 Fast, Haiku 5.5 Fastest) [V S1]. Everything else: speed not published.

Rate and usage-limit notes: OpenAI 6.2 Astra standard tiers Build 5,000 RPM / 1M TPM, Launch 10,000 / 4M, Grow 15,000 / 40M [V S7]; Grok 4.7 150 requests/s, 50M TPM [V S22]; MiMo-V2.6-Pro RPM 100 / TPM 10M [V S20]; DeepSeek concurrency 2,500 (Flash) / 500 (Pro) [V S18]; Meta Model API 3,000 RPM and 4,000,000 TPM per team, 2026-10-14 snapshot [P S30, quoting Meta's docs]; Kimi limits scale with cumulative top-up tier [V S14]. Subscription surfaces: Claude Code bills Fable to plan limits or usage credits depending on plan and shows "Requires usage credits" in `/model` [V S6]; Codex and ChatGPT Work use credits per token, Sol costs fewer than Astra [V S10]; Grok Build Free and Plus include only first-party models (Grok 4.7 / 4.6 / 4.5, Composer 2.5) at fixed settings (effort medium, Grok 4.7 at 256K), Premium and above unlock third-party models at API list price from prepaid credit [V S24]; Muse Code: Muse Wonder on every plan, Wonder Full only on Power Usage and Maximum Usage [V S26]; GLM Coding Plan points-based quota, off-peak calls at 50% points [V S15]; MiMo Token Plan covers V2.6-Pro and Flash [V S20].

## Table 2: modalities, computer use, tool-use quirks

The Claude model pages state only "Text and images → text" [V S1, S2]. Multi-image and PDF cells without a source tag are API-feature assumptions I did not verify on a vendor page this run ([U]); the benchmark and X lanes or a local probe should settle them before a vision pick depends on them.

| Model | In: text | Single image | Multi-image | PDF | Audio | Video | Out | Computer / browser use | Tool-use quirks |
|---|---|---|---|---|---|---|---|---|---|
| Fable 5.2 | yes | yes [V S1] | yes [U] | via document blocks [U] | no | no | text | `computer_toolset_20260801` and `browser_toolset_20260801` [V S33]; `computer_20251124` 400 except Bedrock [V S3] | Forced tool use 400; `strict: true` with `tool_choice: auto` instead; `temperature` / `top_p` / `top_k` removed (400); needs 30-day retention (no legacy ZDR); advisor must be Fable / Mythos 5.2 [V S3] |
| Opus 5.5 | yes | yes [V S1] | yes [U] | via document blocks [U] | no | no | text | computer toolset: yes [V S33] | adaptive always on; sampling params removed [V S2, S4] |
| Sonnet 5.5 | yes | yes [V S1] | yes [U] | via document blocks [U] | no | no | text | computer toolset: yes [V S33] | `temperature` / `top_p` / `top_k` return 400; `thinking: disabled` returns 400, use `between_tools` [V S2, S5] |
| Haiku 5.5 | yes | yes [V S1] | yes [U] | via document blocks [U] | no | no | text | computer toolset: yes [V S33]; vendor-run only | omit sampling params; prompts over 100K pay 5x [V S2] |
| Haiku 4.5 | yes | yes [V S1] | yes [U] | via document blocks [U] | no | no | text | `computer_20251124`-era tool only (not re-read this run) | forced tool use allowed (older model) [U] |
| GPT-6.2 Astra | yes | yes | yes | via file input [U] | no ("Unsupported: audio, video") | no | text | `computer_use` tool listed [V S7] | tool calling needs the Responses API; omit `temperature`, `top_p`, `logprobs`; Multi-agent beta; instructions field moved after input (cache impact); background mode windows 2 h / 8 h [V S7, S8] |
| GPT-6.2 Sol | yes | yes | yes | via file input [U] | no | no | text | `computer_use` listed [V S8] | same as Astra |
| GPT-6.1 Terra | yes | yes | yes | via file input [U] | no | no | text | `computer_use` listed; "precise computer use" [V S8] | tool calling needs Responses |
| GPT-6 Luna | yes | yes | yes | via file input [U] | not stated | not stated | text | `computer_use` listed [V S8] | Chat Completions function calling only with `reasoning_effort: none` [V S8] |
| Grok 4.7 | yes | yes (JPEG, PNG, WebP, ICO; 25 MiB; no fixed image count) | yes | no | no | no | text | none documented [U]; Grok Build has a Browser subagent / tool [V S23] | function calling and structured outputs yes; `reasoning.encrypted_content` always returned on Responses; no `logprobs` [V S21, S22] |
| Composer 2.5 | yes | yes ("images") | unknown | unknown | no | no | text | Browser tool inside Grok Build (screenshots, test apps) [V S23] | tuned for tool use, file edits, terminal [V S23] |
| Kimi K3.1 Pro / K3 | yes | yes | yes | via file extraction | no | **conflict**: platform docs say text, image and video input [V S14]; HF model card says "Modality: Text, Image" [V S32] | text | none documented in the pages read [U] | `tool_choice` auto / none / required; `thinking` param unsupported; `temperature` fixed 1.0, `top_p` 0.95; must pass `reasoning_content` and `tool_calls` back unchanged; switching effort invalidates prefix cache [V S13, S32] |
| GLM-5.3 | yes | no (text-only) | no | no | no | no | text | no | tool calling, streaming tool output, structured output; reasoning cannot be disabled (`thinking.type: disabled` fails) [V S15] |
| GLM-5.3-Flash / FlashX | yes | yes | yes (multiple `image_url` blocks) | yes ("File") | not listed | yes | text | "visual coding" loop with browsers and GUIs; no computer-use API named [V S17] | `reasoning_effort: max` recommended; `thinking.clear_thinking: false`, `tool_stream: true` for streaming [V S17] |
| DeepSeek V4.1 Flash | yes | yes (vision flag set) | unknown | file input via API suite | no | no | text | none | JSON output, tool calls, Responses and Anthropic APIs, FIM only non-thinking [V S18, S19] |
| DeepSeek V4 Pro | yes | **no** | no | file input via API suite | no | no | text | none | same flags [V S18] |
| MiMo-V2.6-Pro | yes | yes | yes | not listed | yes | yes | text | "computer operation" listed as an optimisation target; OSWorld-Verified 82.0 is vendor-run [V S21] | tool call, structured output, web search, streaming, context caching [V S20] |
| Muse Wonder | yes | yes | yes | yes | yes | yes | text | native computer use tool, drives a desktop from screenshots [V S26] | "calls tools in parallel", sub-agent delegation; tool calling, structured output, search grounding [V S25, S26] |
| Muse Spark 1.3 | yes | yes | yes | yes | **degraded**: "response quality for requests that include audio may be degraded"; use 1.2 [V S27] | yes | text | computer use at lower cost than Wonder [V S25] | web search grounding $2.50 per 1,000 queries [V S25] |
| Muse Ember | yes | yes | yes | yes | yes | yes | text | computer use at lower cost [V S25] | latency-sensitive tool loops [V S25] |
| Qwen4-Max | yes | yes (16 MP) | yes | not listed | no | yes (up to 2 h / 2 GB) | text | not documented [U] | function calling, web search, structured output, explicit and implicit caching; OpenAI, Anthropic and DashScope protocols [V S28] |

## Table 3: vendor positioning, quoted verbatim

| Model | Quote | Source |
|---|---|---|
| Fable 5.2 | "For demanding reasoning and long-horizon agentic work" | [V S1] |
| Opus 5.5 | "For long-running agentic coding and knowledge work"; "start with Claude Opus 5.5 for most workloads" | [V S1] |
| Sonnet 5.5 | "The best combination of speed and intelligence" | [V S1] |
| Haiku 5.5 | "For high-volume, latency-sensitive tasks such as classification, extraction, and routing" | [V S1] |
| GPT-6.2 Astra | "Our most capable model for your hardest projects, from start to finish." | [V S7] |
| GPT-6.2 Sol | "Our go-to model for everyday work, from coding to powering agents at scale." | [V S8] |
| GPT-6.1 Terra | "A fast, efficient model for visual reasoning, precise computer use, and clear, natural writing." | [V S8] |
| GPT-6 Luna | "Our most efficient model for focused, high-volume tasks." | [V S8] |
| GPT-6.1 Sol | "Near-Astra performance for complex work at a lower cost." | [V S8] |
| Grok 4.7 | "Our flagship model for code and everything else: agentic tool calling, minimal hallucinations, configurable reasoning." | [V S22] |
| Composer 2.5 | "Grok Build's fast, cost-efficient model. Capable for most tasks, and built for interactive coding." | [V S24] |
| Kimi K3.1 Pro | "the first model of the new K3.1 series and Kimi's most capable flagship to date" | [V S12] |
| GLM-5.3 | "Claude Fable 5-level coding and agent capabilities Stronger in long-horizon, complex tasks" | [V S34] |
| DeepSeek V4.1 Flash | "the smallest model in our new architecture family, with native multimodal visual understanding" | [V S35] |
| MiMo-V2.6-Pro | "Xiaomi MiMo's most powerful flagship reasoning model — omni-modal, ultra-high performance, trillion-parameter" | [V S20] |
| Muse Wonder | "Meta's most capable model, built for complex software engineering and long-horizon agentic work." | [V S25] |
| Muse Spark | "Meta's model for agentic and coding work at scale" | [V S25] |
| Muse Ember | "the efficient execution model in the Muse family, built for high-volume, repeated work" | [V S25] |
| Qwen4-Max | "the new Qwen flagship that carries complex coding, office, agent and industry work in one model at 62% lower cost per task" | [V S28] |

## Notes that matter for selection

- **Price ladder at list (input / output):** Fable 5.2 8 / 40 = GPT-6.2 Astra 8 / 40; Muse Wonder and Opus 5.5 4 / 20 [V]; Sonnet 5.5, GPT-6.2 Sol, GPT-6.1 Sol and Kimi K3.1 Pro 2 / 10 (Grok 4.7 2 / 6; Qwen4-Max 1.5 / 4.5; GLM-5.3 1.4 / 4.4); Terra 1 / 5; MiMo-V2.6-Pro 0.435 / 0.87; Haiku 5.5, Luna 0.10 / 0.50. Fable 5.2 and Astra 6.2 are each 20% below their predecessors (Fable 5.1 10 / 50, GPT-6 Astra 10 / 50). Cache-read ratios differ widely (Fable 2.5%, Opus / Sonnet / Terra / Sol 5%, Haiku / Luna 10%, Grok 25%, GLM 19%), which matters for long agent loops [V].
- **Context in the harness is not the API window.** Codex 0.172.0 [L]: Astra 6.2 272K, Sol 6.2 / Terra / 6.1 Sol 500K, ceiling 872K for all; OpenAI says 6.2 Astra and Sol "each support a context window of up to 1 million tokens" via `model_context_window` [V S10]. Claude is 1M everywhere with no surcharge except Haiku 5.5 (whole request x5 above 100K). Grok Build runs Grok 4.7 at 256K unless the "500k" variant is chosen, billed at 2x [V S24]. Claude Code on Bedrock, Foundry, Google Cloud and Platform on AWS maps `haiku` to Haiku 4.5, and `sonnet` to 4.5 / 4.6 / 5 depending on the provider [V S6].
- **Default effort is a trap across surfaces.** Claude API: Fable 5.2 `high`, Opus 5.5 `medium`, Sonnet 5.5 `high`, Haiku 5.5 `medium`; Claude Code: all `medium` [V S2, S6]. Codex: `low` for 6.2 Astra / Sol, Terra, 6.1 Sol, 6 Astra, `medium` for Luna and legacy 6-Sol [L S9]; the OpenAI API says start at `medium` [V S8]. Kimi, GLM, Muse Wonder and Ember default to `max`; DeepSeek, Qwen4-Max, Grok 4.7 and Muse Spark default to `high` [V]. Pass effort explicitly on every lane.
- **Grok 4.7 effort is real on the API** (`low`–`xhigh`), but the local Grok Build CLI 2.0.6 ignores it for Grok 4.7 per the controller's probe [L, from brief; not re-run here].
- **Fable 5.2 on lanes**: forced tool use is a 400, so any harness that sets `tool_choice: required` or relies on forced JSON tool calls must use `strict` tool use or JSON outputs instead; cross-model thinking blocks are dropped when a session moves off Fable 5.2 [V S3].
- **Qwen4-Max, Muse Wonder and MiMo-V2.6-Pro are cheap, broad-modality candidates** with only vendor-run numbers in this lane; selection needs the benchmark lanes.

## Gaps

- **Speed (tokens/s) is almost never published.** Only GLM-5.3-FlashX (200 tokens/s), MiMo UltraSpeed (20x), Kimi Highspeed (2-3x), Claude fast mode (2.5x). Independent speed would come from Artificial Analysis or OpenRouter latency stats, not read here.
- **Release dates not on the vendor page**: GPT-6.2 Astra / Sol (model pages carry no date; Alibaba's 2026-11-17/18 price list still shows GPT-6 Astra and 6.1 Sol [P S28], so 6.2 is probably later), Composer 2.5, Grok 4.7 (release notes list it under "September", no day), Terra / Luna / 6.1 Sol dates. Qwen4-Max 2026-11-16 and Muse Spark 1.3 2026-09-02 come from [P] aggregators; Muse Wonder ~2026-10-12 from a vendor blog date string whose page also mentions Oct 13.
- **Knowledge cutoffs** not found for Grok 4.7 beyond "May 2026", Kimi, GLM, DeepSeek, MiMo (the sample-prompt cutoff Dec 2024 is a prompt template), Muse, Qwen.
- **Max output** not stated for Kimi K3.x, Grok 4.7 ("no text output limit"), Muse, Composer, GLM-5.3-Flash. Batch discount not captured for GLM, MiMo, Muse, Qwen.
- **Unverified controller claim**: `gpt-5.6-sol` / `-terra` retire 2026-12-23. Not on `developers.openai.com/api/docs/deprecations`; a Codex changelog entry was not fetched.
- **Computer-use support** for Grok 4.7, Kimi, DeepSeek, Qwen4-Max is undocumented in the pages read; independent OSWorld-class numbers belong to the benchmark lanes.
- **Kimi video input** conflicts between platform docs and the Hugging Face card (Table 2); the API page decides for API use, the card for self-hosting; not probed.
- **Muse Wonder Full, Antigravity-style orchestrators, Muse Code CLI limits**: only plan names were read, not quotas. Claude / ChatGPT / Kimi subscription quotas not quantified (vendors publish credits, not tokens).
- **Haiku 4.5 row** (modalities, tool-use quirks) not re-read this run; cache prices from the Grok Build older-model list [V S24].
- No page contained an instruction aimed at the reader; no injection to report.

## Sources

Accessed 2026-12-01 unless noted. "Re-check on every new model" marks pages that change with each release.

- [S1] Claude models overview — https://platform.claude.com/docs/en/models/overview.md — ids, price, effort defaults, retirement floors, latency, platforms. Re-check on every new model.
- [S2] Claude model pages (fable-5-2, opus-5-5, sonnet-5-5, haiku-5-5) — https://platform.claude.com/docs/en/models/{fable-5-2,opus-5-5,sonnet-5-5,haiku-5-5}/overview.md — pricing tables, capabilities, release dates, "Good to know". Re-check on every new model.
- [S3] What's new in Claude Fable 5.2 — https://platform.claude.com/docs/en/models/fable-5-2/whats-new-fable-5-2.md — breaking changes (forced tool use, computer tool, advisor), fast mode availability, refusal fallback targets.
- [S4] Model deprecations — https://platform.claude.com/docs/en/about-claude/model-deprecations.md — status and retirement dates (Haiku 4.5, Opus 4.5, Sonnet 4.5, Fable 5.x).
- [S5] Effort — https://platform.claude.com/docs/en/build-with-claude/effort.md — levels per model, defaults, `between_tools`, `thinking: disabled` rules.
- [S6] Claude Code model configuration — https://code.claude.com/docs/en/model-config.md — alias resolution per provider, `fable` alias, effort defaults in Claude Code, Fable usage credits.
- [S7] OpenAI GPT-6.2 Astra model page — https://developers.openai.com/api/docs/models/gpt-6.2-astra (served as Markdown via Accept header) — specs, price, tools, rate limits.
- [S8] OpenAI model pages for GPT-6.2 Sol, 6.1 Terra, 6 Luna, 6.1 Sol, 6 Astra; pricing page https://developers.openai.com/api/docs/pricing ; guides `latest-model` and `reasoning` — price, effort support, long-context rules, Fast / Ultrafast.
- [S9] Local probe: `~/.codex/models_cache.json` (Codex 0.172.0, fetched 2026-12-01T16:29Z) — default context, default effort, levels, visibility per slug [L]. Only model fields read; no auth file touched.
- [S10] Codex models — https://developers.openai.com/codex/models.md — default Codex context (272K / 500K), plan availability, GPT-5.5 retirement.
- [S11] OpenAI deprecations — https://developers.openai.com/api/docs/deprecations.md — no GPT-6 / 5.6 retirement row found.
- [S12] Kimi model list — https://platform.kimi.ai/docs/models.md — ids and descriptions (`kimi-k3.1-pro`, `-highspeed`, `kimi-k3`).
- [S13] Kimi pricing (rendered via Firecrawl) — https://platform.kimi.ai/docs/pricing/chat — K3 series prices; Model parameter reference https://platform.kimi.ai/docs/api/models-overview.md.
- [S14] Kimi K3.1 Pro quickstart — https://platform.kimi.ai/docs/guide/kimi-k3-1-pro-quickstart.md — positioning, access requirement, effort, modalities. Release date from moonshot.ai news list (2026-10-24) and [P] aggregators (2026-10-23).
- [S15] GLM-5.3 — https://docs.z.ai/guides/llm/glm-5.3.md — context, output, effort, text-only, Coding Plan.
- [S16] Z.ai pricing and release notes — https://docs.z.ai/guides/overview/pricing.md , https://docs.z.ai/release-notes/new-released.md — prices, release dates (GLM-5.3 2026-08-18, Flash 2026-08-26).
- [S17] GLM-5.3-Flash / FlashX — https://docs.z.ai/guides/vlm/glm-5.3-flash.md — modalities, 200 tokens/s, settings.
- [S18] DeepSeek models and pricing — https://api-docs.deepseek.com/quick_start/pricing — ids, peak / off-peak prices, concurrency (HTML parsed locally).
- [S19] DeepSeek change log and thinking mode — https://api-docs.deepseek.com/updates , https://api-docs.deepseek.com/guides/thinking_mode — release dates, effort mapping.
- [S20] MiMo-V2.6-Pro model page (rendered via Firecrawl) — https://mimo.mi.com/models/en-US/mimo-v2.6-pro — specs, RPM / TPM, price, positioning.
- [S21] MiMo-V2.6 series blog — https://mimo.xiaomi.com/mimo-v2-6 (2026-09-22) — release, UltraSpeed, Flash, price table, vendor-run benchmarks.
- [S22] xAI Grok 4.7 model page and models list — https://docs.grok.com/developers/models/grok-4.7.md , https://docs.x.ai/developers/models (redirects to docs.grok.com) — price, effort, rate limits; reasoning doc `.../model-capabilities/text/reasoning.md`; release notes `.../release-notes.md`.
- [S23] Composer 2.5 page — https://docs.grok.com/build/agents-window/models/cursor-composer-2-5.md — context, price, capabilities.
- [S24] Grok Build models and pricing — https://docs.grok.com/build/agents-window/models-and-pricing.md and saved `refresh-2026-12-01/grok-build-docs/` — plan gating, Grok 4.7 / Composer prices, third-party list prices (cross-check for Claude, Muse Wonder).
- [S25] Meta Model API models and choose-a-model — https://dev.meta.ai/docs/models , https://dev.meta.ai/docs/choose-a-model — ids, modalities, positioning, workload split.
- [S26] Muse Wonder page and launch — https://dev.meta.ai/docs/muse-wonder ; https://about.fb.com/news/2026/10/introducing-muse-wonder-models/ ; https://dev.meta.ai/resources/blog/build-with-muse-wonder — preview status, effort, availability, Wonder Full.
- [S27] Meta pricing and Muse Spark pages — https://dev.meta.ai/docs/pricing-rate-limits , https://dev.meta.ai/docs/muse-spark — prices, defaults, audio caveat.
- [S28] Alibaba Cloud Qwen4-Max blog (2026-11-23) — https://www.alibabacloud.com/blog/qwen4-max-one-flagship-for-complex-work-at-a-price-that-scales_603806 — spec sheet, price, positioning.
- [S29] Alibaba Model Studio pages — https://www.alibabacloud.com/help/en/model-studio/qwen4-max , .../model-pricing — default effort, max input, price.
- [S30] OrcaRouter Meta Model API summary — https://www.orcarouter.ai/blog/muse-api — [P] rate limits and Spark 1.3 date; octomind.run for the 2026-09-02 date.
- [S31] Neurohive Qwen4-Max — https://neurohive.io/en/news/qwen4-max/ — [P] 2026-11-16 release, regional prices, preview retirement.
- [S32] Hugging Face Kimi-K3.1-Pro card — https://huggingface.co/moonshotai/Kimi-K3.1-Pro/raw/main/README.md — 2.8T / 104B active, "Text, Image", weights license.
- [S33] Claude computer use tool — https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool.md — models that accept `computer_toolset_20260801`.
- [S34] Z.ai models overview — https://docs.z.ai/guides/overview/overview.md — GLM-5.3 positioning line.
- [S35] DeepSeek change log (2026-09-10 entry) — same URL as S19.
- [S36] Claude pricing — https://platform.claude.com/docs/en/about-claude/pricing.md — fast mode, long context, data residency (1.1x US-only), tool token overhead (~4,500 tokens for the computer toolset).

OpenRouter cross-check was not used as a deciding source: the model pages seen in search results (MiMo-V2.6-Pro weighted average $0.0725 / MTok, Muse Spark 1.3 Contributor) show blended or cheapest-provider prices, which the brief says are wrong for GLM, K3 and DeepSeek; the vendor pages above decided every number.
