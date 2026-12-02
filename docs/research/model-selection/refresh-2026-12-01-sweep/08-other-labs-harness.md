# 08 — Other labs x harness (research-8, sweep 2026-12-01)

Scope (run note): every non-Google, non-Anthropic/OpenAI/xAI row — Kimi, GLM, DeepSeek, MiMo, Muse, Qwen, MiniMax, Composer 2.5. Google is in ../refresh-2026-12-01/08-other-labs-harness.md. All numbers seen 2026-12-01 unless dated. AA = Artificial Analysis; **II v5.0.2** and **CAI v2.1** are the re-based indices (older catalog cells are II v4.3.2 / CAI v1.5 and are NOT comparable). Grades: [V] vendor, [B] independent benchmark, [P] practitioner, [L] local probe, [U] unverified.

## Summary

**Changes vs catalog** (catalog = shared-model-catalog.md rows `kimi · k3`, `opencode · glm-5.3`, `opencode · deepseek-v4.1-flash`, `opencode · mimo-v2.6-pro`; `muse` = "installed-candidate"):
- **Kimi K3 → K3.1 Pro.** `kimi-k3.1-pro` (2026-10-23, $2 / $10 vs K3 $3 / $15, 1,048,576 ctx) replaces `k3` as the Kimi pick [V S1, S2]. Open weights published 2026-11-04 (Hugging Face `moonshotai/Kimi-K3.1-Pro`) [P S19]. AA: CAI v2.1 **48.6 at $2.94/task, 0/966 fallback** in Kimi Code CLI; II v5 46.6 at $3.68 [B S5, S6]. K3 on the same Terminal-Bench 4.1 board and harness: 23.0% vs K3.1 Pro 59.7% (Claude Code, max) [B S7] — K3 is dominated. Catalog's "44 max ($2.00) / CAI 52" are v4/v1.5 numbers; drop them. New `kimi-k3.1-pro-highspeed` $4 / $20, "about 2-3× the speed" [V S2].
- **GLM-5.3-Flash outranks the catalog's GLM-5.3 on value.** `glm-5.3` ($1.4 / $4.4) in OpenCode scores CAI 40.1 at $5.41/task; `glm-5.3-flash` ($0.15 / $0.5) scores 38.5 at $0.60 in the same harness [B S5]. Flash is 96% of the score at 11% of the cost. **GLM-5.4** is new (2026-11-23): coding-plan only, vision, no API price, weights "planned", no AA row [V S10; L models.dev]. GLM-5.3 itself is text-input only; Flash and 5.4 take image/video/pdf [L S4].
- **DeepSeek**: catalog id `deepseek-v4.1-flash` = vendor `deepseek-flash` = snapshot `DeepSeek-V4.1-Flash-1017`; price is peak $0.30 / $1.20, **off-peak half** (01:00–04:00 and 06:00–10:00 UTC Mon–Fri are PEAK) [V S3]. AA II v5 32.4 at $0.60 (max); CAI 36.8 at **$0.32** in the DeepSeek Harness (the only CAI row) [B S5, S6]. Open weights [V S3, S4].
- **MiMo-V2.6-Pro**: price/context unchanged ($0.435 / $0.87, 1,048,576 ctx), open weights [V S12]. Catalog's "AA 46 at $0.13" is II v4.3.2; on II v5 it is **29.9 at $0.26** and there is **no CAI row**; TB 4.1 27.0% only in mini-swe-agent [B S5, S7]. A Vals blog title reports 2/3 of MiMo v2.6 coding tasks leak the answer [P S20, title only, not opened]. Evidence for it as the economy pick is the thinnest of the cheap models.
- **Muse is no longer a candidate-only**: `muse-ember-1.0` ($0.10 / $0.50, 2026-11-09) scores **CAI 39.7 at $0.22/task** in Muse Code and II v5 36.1 at $0.14 [B S5, S6] — more than GPT-6 Luna max (25.9 at $0.19) and Haiku 5.5 max (29.6 at $2.25) on the same index. `muse-wonder-1.0` ($4 / $20) CAI 44.5 at $7.59; the subscription-only "Wonder Full" scores CAI 54.5 (TB 59.6, SWE-Atlas QnA 68.8, highest QnA in the table) [B S5]. All closed weights [V S13].
- **Qwen4 Max** (`qwen4-max`, 2026-11-16, $1.50 / $4.50, closed): II v5 42.8 at $3.27; no CAI row [B S6]. Not a pick: Kimi K3.1 Pro is higher at similar cost.
- **Composer 2.5** (`composer-2.5`, Grok Build's own, 200k, $0.5 / $2.5, Fast $3 / $15) has no independent number on any current board; only vendor TB 2.0 69.3% (May 2026) [V S8, S9]. This account's `grok models` lists `grok-4.7` only [L].
- **Re-checked, no change**: Kimi `1M`; GLM-5.3 `1M`, DeepSeek `1M`; MiMo `1M`; opencode ids `opencode/glm-5.3`, `opencode/deepseek-v4.1-flash`, `opencode-go/mimo-v2.6-pro` still resolve [L].

**What matters for selection**
1. Harness moves the same model by up to 11 CAI points: GLM-5.3-Flash (max) scores 38.9 in Claude Code, 38.5 OpenCode, 37.5 Kimi Code CLI, 37.4 DeepSeek Harness, 35.4 Grok Build, 34.7 Qwen Code, 32.4 Muse Code, **29.8 Pi, 27.8 Codex** [B S5]. For non-native models run them in OpenCode or Claude Code, not Pi or Codex.
2. Best value cheap workers on CAI: Muse Ember 39.7 at $0.22 (Muse Code only), GLM-5.3-Flash 38.5 at $0.60, DeepSeek V4.1 Flash 36.8 at $0.32 [B S5]. Each CAI row is a single harness; none is cross-checked. Muse Ember needs a Meta login, not configured here.
3. Best non-US peer/reviewer: Kimi K3.1 Pro (CAI 48.6 at $2.94; TB 67.2 in CAI but FrontierCode only 22.0) — strong on terminal work, weak on hard SWE tasks [B S5]. Wonder Full is higher (54.5) but subscription-locked.
4. Do not use the `-contributor` Muse ids (`opencode-go/muse-spark-1.3-contributor`, `meta/muse-spark-1.3-contributor`, $0.10 / $0.20): the discount requires letting Meta train on prompts and outputs [P S13].
5. Practitioner skepticism about benchmark fit is common for the Chinese open models: "benchmaxxed" claims for K3.1 and MiniMax M3.1 Flash, and a counter-view that K3.1 holds up in testing [P S19, S21].
6. Kimi CLI, Pi, Hermes, opencode, Claude Code and Grok Build 2.x all take non-native models by provider config; only opencode lists them out of the box on this machine [L].

## Findings

### 1. Lab × model spec table

Prices per MTok in / out (cache read) from the vendor's own page or models.dev entry for the vendor's API; ctx = context window / max output.

| Lab · model | API / harness id | Released | Open weights | ctx / out | Price (first-party) | Modalities in | Effort levels | Source |
|---|---|---|---|---|---|---|---|---|
| Moonshot · Kimi K3.1 Pro | `kimi-k3.1-pro` | 2026-10-23 | yes (HF `moonshotai/Kimi-K3.1-Pro`, 2026-11-04, ~1.45 TB) | 1,048,576 / 1,048,576 | $2 / $10 (0.20) [V] | text, image, video | low, high, max (default max) | [V S1, S2; P S19; L S4] |
| Moonshot · K3.1 Pro Highspeed | `kimi-k3.1-pro-highspeed` | 2026-10-23 | same weights | 1,048,576 | $4 / $20 (0.20); "2-3× the speed" | same | same | [V S1, S2] |
| Moonshot · K3 | `kimi-k3` | 2026-07-16 | yes | 1,048,576 | $3 / $15 (0.30) | text, image, video | low, high, max | [V S1; L S4] |
| Moonshot · Kimi Code plan ids | `kimi-for-coding` (ctx 1,048,576, out 32,768), `kimi-for-coding-highspeed` (262,144), `k3.1-pro`, `k3.1-pro-highspeed`, `k3`, `k3-256k` | 2026-06..10 | n/a | see id | subscription (Pro $39/mo; Highspeed included on Pro+) [P S2b] | image, video | — | [L kimi catalog; P] |
| Z.ai · GLM-5.3 | `glm-5.3` | 2026-08-14 | yes | 1,000,000 / 131,072 | $1.4 / $4.4 (0.26) | **text only** | low, high, max | [L S4; V S10] |
| Z.ai · GLM-5.3-Flash | `glm-5.3-flash` (320B total / 18B active) | 2026-08-26 | yes (HF `zai-org/GLM-5.3-Flash`) | 1,000,000 / 131,072 | $0.15 / $0.5 (0.03) | text, image, video, pdf | low, high, max | [V S10; L S4] |
| Z.ai · GLM-5.4 | `glm-5.4` (`glm-5.4[1m]` in Claude Code) | 2026-11-23 | **no** ("plan to open-source… after safety hardening") | 1,000,000 | no API price; Coding Plan only (Pro $56/mo, Max $117.6/mo) | text, image, video, pdf | low, high, max (medium maps to high; unset = max) | [V S10, S10b; P S11] |
| DeepSeek · V4.1 Flash | `deepseek-flash` (= V4.1-Flash-1017; legacy `deepseek-v4-flash` served by it) | 2026-10-17 | yes (HF `deepseek-ai/DeepSeek-V4.1-Flash-1017`) | 1M / 384K | peak $0.30 / $1.20 (0.006), off-peak half [V] | text, image | low, high, max | [V S3, S4; L S4] |
| DeepSeek · V4 Pro 0813 | `deepseek-v4-pro` | 2026-08-13 | yes | 1M / 384K | peak $1.32 / $3.96 (0.044) | text | high, max | [V S3] |
| Xiaomi · MiMo-V2.6-Pro | `mimo-v2.6-pro` | 2026-09-22 | yes (HF `XiaomiMiMo/MiMo-V2.6-Pro-RL`) | 1,048,576 / 131,072 | $0.435 / $0.87 (0.0036); UltraSpeed $4.35 / $8.70 | text, image, audio, video | low, medium, high (OpenRouter) | [V S12; L S4] |
| MiniMax · M3 | `MiniMax-M3` (opencode `minimax-m3`) | 2026-06-01 | yes | 1,000,000 / 524,288 | $0.30 / $1.20 (0.06) | text, image, video | none / thinking | [L S4] |
| MiniMax · M3.1 Flash | `MiniMax-M3.1-Flash` | 2026-10-19 | yes (428B total / 23B active) | 1,000,000 / 524,288 | $0.15 / $0.60 (0.015) | text, image, video | low..max | [V S14; L S4] |
| Meta · Muse Wonder | `muse-wonder-1.0` | 2026-10-12 | no | 1,048,576 / 131,072 | $4 / $20 (0.20) | text, image, video, pdf, audio | minimal..max | [V S13; L S4] |
| Meta · Muse Wonder Full | AA name "Muse Wonder Full"; Muse Code subscription only ($50 / $200 per month) [P S13]; the id is not published | 2026-10 | no | 1,000,000 (AA) | none (subscription) | — | max (AA row) | [B S5; P S13] |
| Meta · Muse Spark 1.3 | `muse-spark-1.3` | 2026-09-02 | no | 1,048,576 / 131,072 | $1.25 / $4.25 (0.15), flat across context | text, image, video, pdf, audio | minimal..xhigh (max in Muse Code) | [V S13; L S4] |
| Meta · Muse Ember | `muse-ember-1.0` | 2026-11-09 | no | 1,048,576 / 524,288 | $0.10 / $0.50 (0.004) | text, image, video, pdf, audio | minimal..max | [L S4; V S13] |
| Meta · Muse Spark Open | `muse-spark-open` (816B / 42B active, own Muse licence) | 2026-10-15 | **yes** | 1,048,576 | $1.25 / $4.25 | text, image, video, audio | low..xhigh | [P S13] |
| Alibaba · Qwen4 Max | `qwen4-max` (2.4T total / 71B active) | 2026-11-16 | no (smaller Qwen4 later) | 1,000,000 / 262,144 (thinking) | $1.50 / $4.50 (0.075), same with or without thinking | text, image, video, pdf | none, low, high, xhigh | [P S15; L S4] |
| Alibaba · Qwen3.8 Max | `qwen3.8-max` | 2026-08-03 | no | 262K–1M by route | $2 / $6 | text, image | low, medium, xhigh | [L S4] |
| SpaceXSI · Composer 2.5 | `composer-2.5` | 2026-05-18 [P S9] | no | 200k | $0.5 / $2.5 (0.2); Fast (default in product) $3 / $15 (0.5) | images | not documented | [V S8] |

OpenRouter/Zen price notes. OpenRouter's public `/api/v1/models` returned figures that match no vendor list for several of these (Kimi K3.1 Pro 0.253 / 8.8, GLM-5.3 0.0699 / 1.4) — treat OpenRouter prices as unreliable here and quote first-party [L S16]. opencode's Zen metadata is lower than first-party for some ids (`opencode/glm-5.3` 0.56 / 1.76 vs 1.4 / 4.4; `opencode/deepseek-v4.1-flash` 0.12 / 0.48; `opencode/deepseek-v4-pro` 1.74 / 3.48 vs 1.32 / 3.96); `opencode-go/*` metadata shows the underlying API price but Go is a plan with usage limits, not per-token billing [L S4, S17]. Metadata is not billing.

### 2. Model × harness availability (exact strings)

"L" = verified on this machine 2026-12-01 (opencode 1.18.27 list; kimi 0.28.0 catalog list; muse 1.4.7 help). "D" = documented, not run. Auth in column 2.

| Model | opencode (`-m`; `--variant` = effort) | Kimi CLI `kimi -m <provider>/<alias>` | Claude Code | Grok Build `grok -m` (2.0.6) | Hermes `--provider P -m ID` | Pi `--model provider/id` | Muse Code |
|---|---|---|---|---|---|---|---|
| K3.1 Pro | `opencode/kimi-k3.1-pro` (Zen, $2/$10) [L]; `opencode-go/kimi-k3.1-pro` (Go plan) [L]; `openrouter/moonshotai/kimi-k3.1-pro` [L]; variants low, high, max | provider `kimi-code` (OAuth via `kimi login`) alias `k3.1-pro`; or `kimi provider catalog add moonshotai --api-key … --default-model kimi-k3.1-pro`. Docs show `kimi -m kimi-code/kimi-for-coding -p "…"` [D S18]. This account: no provider configured [L] | Moonshot's API speaks the Anthropic format [P S2b]; AA ran "Claude Code · Kimi K3.1 Pro" [B S7]; base URL and env not verified [U] | not in the current model list; older "Kimi K3" row at $3/$15 [V S8]; custom BYOK via `[model.<id>]` | `kimi-coding` / `moonshot` catalog has `kimi-k3` only; K3.1 absent from build 2026.9.24 [L]; try `-m kimi-k3.1-pro` free-form [U] | `kimi-coding/kimi-for-coding` page exists [P S22]; `moonshotai/kimi-k3.1-pro` 404 on pi.dev [P S22] | no |
| K3 | `opencode/kimi-k3` (3/15), `opencode-go/kimi-k3` (variant max only) [L] | alias `k3` (default in docs) [D S18] | — | listed in "older models" [V S8] | `kimi-coding`: `kimi-k3` [L] | — | no |
| K3.1 Pro Highspeed | not in opencode's lists [L] | `kimi-code/k3.1-pro-highspeed` in the plan catalog [L]; included on Kimi Pro and above [P S2b] | same as above | — | — | — | no |
| GLM-5.3 | `opencode/glm-5.3`, `opencode-go/glm-5.3`, `openrouter/z-ai/glm-5.3`; variants low, high, max [L] | catalog `zai-coding-plan`: `glm-5.3`, `glm-5.3-highspeed` [L] | Z.ai Coding Plan lists Claude Code, Codex, OpenCode as supported tools [V S10b] | `[model.<id>]` BYOK | `zai`: `glm-5.3` [L] | `ZAI_API_KEY` provider "ZAI Coding Plan" [P S22] | no |
| GLM-5.3-Flash | `opencode/glm-5.3-flash`, `opencode-go/glm-5.3-flash` [L] | `zai-coding-plan` `glm-5.3-flash` [L] | AA row "Claude Code · GLM-5.3-Flash" 38.9 [B S5] | AA row "Grok Build · GLM-5.3-Flash" 35.4 [B S5] | `zai`: `glm-5.3-flash` [L] | AA row "Pi · GLM-5.3-Flash" 29.8 [B S5] | AA row 32.4 [B S5] |
| GLM-5.4 | not in opencode lists; docs: provider `zai-coding-plan`, config `"model": "zai-coding-plan/glm-5.4"` [P S11] | `zai-coding-plan` `glm-5.4` in catalog [L] | `glm-5.4[1m]`; set `/effort`, else runs max [P S11] | — | — | — | no |
| DeepSeek V4.1 Flash | `opencode/deepseek-v4.1-flash` (0.12/0.48), `opencode-go/deepseek-v4.1-flash`; variants low, high, max [L]; also `-free` row (ctx 200K, out 32K) | `kimi provider catalog add deepseek --api-key …` -> `deepseek-flash` [L] | AA row "Claude Code · DeepSeek V4.1 Flash 1017 (max)" TB 38.5% [B S7] | `[model.<id>]`; Grok Build lists "DeepSeek V4.1 Flash 1017" at $0.3/$1.2 in older models [V S8] | `deepseek`: `deepseek-flash` [L] | `deepseek/deepseek-flash` page exists [P S22] | no |
| DeepSeek V4 Pro | `opencode/deepseek-v4-pro`, `opencode-go/deepseek-v4-pro` [L] | `deepseek-v4-pro` [L] | AA Claude Code TB 6.7% [B S7] | — | `deepseek-v4-pro` [L] | — | no |
| MiMo-V2.6-Pro | `opencode-go/mimo-v2.6-pro` [L]; Zen has only `opencode/mimo-v2.6-flash-free`; `openrouter/xiaomi/mimo-v2.6-pro` [L] | `xiaomi` catalog: `mimo-v2.6-pro` [L] | Token Plan lists OpenCode, OpenClaw, Claude Code [V S12b] | — | `xiaomi`: `mimo-v2.6-pro` [L] | "Xiaomi MiMo" provider, `XIAOMI_API_KEY` [P S22] | no |
| MiniMax M3 / M3.1 Flash | `opencode/minimax-m3`, `opencode-go/minimax-m3`, `opencode-go/minimax-m3.1-flash`; Zen has no M3.1 Flash [L] | `minimax-coding-plan`: `MiniMax-M3`, `MiniMax-M3.1-Flash` [L] | Anthropic-format endpoint `https://api.minimax.io/anthropic/v1` [L S16] | — | `minimax`: `MiniMax-M3` [L] | `MINIMAX_API_KEY` provider [P S22] | no |
| Muse Wonder | `opencode/muse-wonder-1.0` ($4/$20), `openrouter/meta/muse-wonder` [L] | catalog `meta`: `muse-wonder-1.0` [L] | — | Grok Build lists "Muse Wonder (Meta)" at $4/$20 as a current third-party model [V S8] | not in catalog | `META_API_KEY` provider [P S22] | `muse exec --model muse-wonder-1.0 --reasoning-effort xhigh` [L help; id from catalog] |
| Muse Spark 1.3 | `opencode/muse-spark-1.3` ($1.25/$4.25); `-contributor` ids are training-opt-in, avoid [L] | `meta` `muse-spark-1.3` [L] | — | "older models" list [V S8] | `meta/muse-spark-1.3` (OpenRouter route) [L] | — | `--model muse-spark-1.3` [D] |
| Muse Ember | `opencode/muse-ember-1.0`, `openrouter/meta/muse-ember` [L] | `meta` `muse-ember-1.0` [L] | — | — | — | — | AA row "Muse Code · Muse Ember (max)" [B S5] |
| Qwen4 Max | `opencode-go/qwen4-max` (Go plan); `openrouter/qwen/qwen4-max` [L] | `alibaba` catalog `qwen4-max` [L] | QwenCloud speaks the Anthropic Messages format, so Claude Code can use it [P S15] | — | `alibaba` provider (static catalog lacks qwen4) [L] | "Qwen Token Plan" providers [P S22] | no; Qwen Code CLI is a separate tool (not an orchestrate engine) |
| Composer 2.5 | not in opencode [L] | no | no | `grok -m composer-2.5` [V S8, D]; `grok models` here shows only `grok-4.7` -> not on this plan [L] | no | no | no |

Notes on auth and quirks.
- **opencode**: `opencode models --refresh` first; one machine-wide 475-line list (providers `opencode` Zen, `opencode-go`, `openrouter`, `xai`) [L]. Zen = pay per token; Go = low-priced plan whose limits are not per-token. A stale Homebrew `opencode` sits beside 1.18.27 [L].
- **Kimi CLI**: `kimi provider catalog list [providerId]` pulls models.dev and imports a provider with `--api-key` [L S18]. `kimi login` is a device-code OAuth to the Kimi Code managed service; "kimi-for-coding" there is a plan alias (ctx 1,048,576, out 32,768), not the K3.1 API id [L, models.dev]. Effort is config, not a flag: `[thinking] effort = "high"`; per-model `support_efforts = ["low","high","max"]`, `default_effort = "max"` [V S18]. Headless: `kimi -m <alias> -p "…" --output-format stream-json` [V S18]. Moonshot subscription quota is tight: one report of a $99 plan hitting the 5-hour limit in 47 minutes of a single session [P S19].
- **Grok Build 2.x**: third-party models need Premium or above, at API list price from prepaid credit; Plus has only Grok 4.7/4.6/4.5 and Composer 2.5 at fixed settings. Custom models: `~/.grok/config.toml` section `[model.<id>]` with `model`, `base_url`, `env_key`, `api_backend` (`chat_completions` | `responses` | `messages`), `context_window`, `supports_reasoning_effort`, `stream_tool_calls`; `GROK_MODELS_BASE_URL` points the catalog at another endpoint [V S8b]. Not run here.
- **Muse Code 1.4.7**: `muse exec --model <id> --reasoning-effort none|minimal|low|medium|high|xhigh|max|ultra [--json] [--yolo|--trust-workspace]`; needs `muse login` (Meta account) or `META_API_KEY`; this machine has neither, so no model list was obtainable [L]. `--base-url` overrides the Meta endpoint, so other OpenAI-compatible hosts may work: untested [U].
- **Hermes** 0.23.1 (2026-09-24 static catalog): knows `kimi-k3` (not K3.1), `glm-5.3`, `deepseek-flash`, `mimo-v2.6-pro`, `qwen3.8-max-0902` (via OpenRouter), `minimax-m3`, `muse-spark-1.3`; not Muse Wonder, Qwen4 Max, K3.1, GLM-5.4 [L]. Flags: `hermes chat --provider P -m MODEL --reasoning LEVEL -q "…"`.
- **Pi**: `--model provider/id`, effort suffix `:high` or `--thinking`; env-key providers include DeepSeek, Kimi For Coding, Moonshot AI, MiniMax, Xiaomi MiMo, ZAI Coding Plan, OpenCode Zen/Go, Meta, Qwen Token Plan (per `pi.dev/docs/latest/providers`) [P S22]; pi.dev has model pages for `kimi-coding/kimi-for-coding` and `deepseek/deepseek-flash` only among those I tried; others returned 404 (slug unknown, not proof of absence). Pi scored lowest of 14 harnesses on GLM-5.3-Flash [B S5]. Not installed locally.

### 3. Benchmarks

**AA Coding Agent Index v2.1** (966 attempts/row, API pay-per-token cost; rows from AA's flight JSON, raw `.orchestrate/raw/t8/cai-all.txt`) [B S5]. Only rows for these labs; incumbents for scale: Fable 5.2 high 58.2 ($7.51), Opus 5.5 max 58.2 ($12.61), GPT-6.2 Astra high 52.3 ($2.37), Sol xhigh 49.8 ($0.90), Luna max 25.9 ($0.19), Haiku 5.5 max 29.6 ($2.25 tiered).

| Harness · model (effort) | CAI | $/task | min | steps | FrontierCode | SWE-Atlas QnA | Terminal-Bench |
|---|---|---|---|---|---|---|---|
| Muse Code · Muse Wonder Full (max) | 54.5 | n/a (subscription) | 34 | 202 | 35.0 | 68.8 | 59.6 |
| Kimi Code CLI · Kimi K3.1 Pro (max) | 48.6 | 2.94 | 42 | 185 | 22.0 | 56.7 | 67.2 |
| Muse Code · Muse Wonder (max) | 44.5 | 7.59 | 27 | 201 | 24.4 | 61.6 | 47.5 |
| OpenCode · GLM-5.3 (max) | 40.1 | 5.41 | 53 | 114 | 21.3 | 58.6 | 40.4 |
| Muse Code · Muse Ember (max) | 39.7 | 0.22 | 20 | 225 | 20.8 | 54.8 | 43.4 |
| Claude Code · GLM-5.3-Flash (max) | 38.9 | 0.58 | 68 | 170 | 18.8 | 55.6 | 42.4 |
| OpenCode · GLM-5.3-Flash (max) | 38.5 | 0.60 | 73 | 117 | 19.3 | 55.4 | 40.9 |
| mini-swe-agent · GLM-5.3-Flash | 37.9 | 0.65 | 96 | 136 | 16.0 | 56.7 | 40.9 |
| Kimi Code CLI · GLM-5.3-Flash | 37.5 | 0.56 | 74 | 265 | 18.6 | 55.9 | 37.9 |
| DeepSeek Harness · GLM-5.3-Flash | 37.4 | 0.70 | 64 | 135 | 18.0 | 57.3 | 36.9 |
| DeepSeek Harness · DeepSeek V4.1 Flash 1017 (max) | 36.8 | 0.32 | 31 | 99 | 20.7 | 61.6 | 28.3 |
| Muse Code · Muse Spark 1.3 (max) | 36.8 | 4.34 | 24 | 215 | 21.9 | 58.6 | 29.8 |
| Claude Code · Step 5 Preview | 35.8 | 5.99 | 60 | 147 | 18.5 | 58.6 | 30.3 |
| Grok Build · GLM-5.3-Flash | 35.4 | 0.59 | 119 | 143 | 16.5 | 56.5 | 33.3 |
| Qwen Code · GLM-5.3-Flash | 34.7 | 0.54 | 88 | 108 | 16.9 | 54.6 | 32.8 |
| Claude Code · Qwen3.8 Max | 32.7 | 4.03 | 81 | 119 | 24.8 | 56.2 | 17.2 |
| Muse Code · GLM-5.3-Flash | 32.4 | 0.80 | 86 | 246 | 17.5 | 51.1 | 28.8 |
| Pi · GLM-5.3-Flash | 29.8 | 0.41 | 58 | 106 | 15.5 | 47.3 | 26.8 |
| Codex · GLM-5.3-Flash | 27.8 | 0.59 | 92 | 134 | 15.1 | 46.5 | 21.7 |

Absent from CAI (no row at all): MiMo V2.6, MiniMax (any), Qwen4 Max, Composer 2.5, GLM-5.4, K3, V4 Pro, Hermes harness [B S5]. Claude Code rows for non-Claude models are not fallback-served (0/965–966), so they are clean votes of the named model.

**AA Intelligence Index v5.0.2** (model-level; cost = AA's cost per index task at today's list price) [B S6]:

| Model (effort) | II | $/index task | $ in/out | tok/s | TTFT s | Notes |
|---|---|---|---|---|---|---|
| Muse Wonder Full (max) | 49.9 | n/a | n/a | n/a | n/a | subscription |
| Kimi K3.1 Pro | 46.6 | 3.68 | 2 / 10 | 35 | 147 | verbose: 150M tokens vs median 87M on the earlier index [P S19] |
| Muse Wonder (max / high) | 43.7 / 40.5 | 6.95 / 4.56 | 4 / 20 | 81 | 32 / 14 | |
| Qwen4 Max | 42.8 | 3.27 | 1.5 / 4.5 | 84 | 71 | |
| Step 5 | 40.4 | 2.53 | 1 / 2.7 | 109 | 30 | |
| Muse Ember (max / xhigh) | 36.1 / 34.2 | 0.136 / 0.116 | 0.1 / 0.5 | 347–353 | 6 / 4.5 | |
| DeepSeek V4.1 Flash 1017 (max / high / non-reasoning) | 32.4 / 28.7 / 18.5 | 0.60 / 0.46 / 0.43 | 0.3 / 1.2 | 156–172 | 46 / 20 / 1 | |
| GLM-5.3 (max / low) | 31.6 / 23.1 | 5.01 / 1.57 | 1.4 / 4.4 | 75–80 | 70 / 5 | |
| MiMo-V2.6-Pro | 29.9 | 0.26 | 0.435 / 0.87 | 46 | 48 | |
| MiniMax-M3.1-Flash | 29.1 | 0.49 | 0.15 / 0.6 | 126 | 57 | |
| GLM-5.3-Flash (max) | 27.7 | 0.58 | 0.15 / 0.5 | 53 | 99 | |
| MiMo-V2.6-Flash | 26.8 | 0.13 | 0.14 / 0.28 | 38 | 37 | |
| MiniMax-M3 | 19.0 | 1.29 | 0.3 / 1.2 | 95 | 80 | |
| DeepSeek V4 Pro 0813 (max) | 23.1 | 1.77 | 1.32 / 3.96 | 75 | 73 | |

Incumbents on the same index (lane 3): Fable 5.2 max 64.8, Astra max 62.2, Neon xhigh 61.5, Opus 5.5 max 59.1, Sol max 57.3, Sonnet 5.5 max 54.7, Haiku 5.5 max 36.5, Luna max 27.9 [B]. So on II v5 Kimi K3.1 Pro (46.6) sits between Haiku 5.5 and Sonnet 5.5; Ember max (36.1) is level with Haiku 5.5 max at about a third of the cost ($0.14 vs $0.41).

**Terminal-Bench 4.1** (tbench.ai, 330 trials/row, accuracy %, run date) [B S7]: Claude Code · Kimi K3.1 Pro (max) 59.7 ± 4.2, $3.29/trial (2026-10-24); Muse Code · Muse Wonder (xhigh) 47.0, $7.43; Claude Code · GLM-5.3 (max) 41.2, $8.27; Claude Code · DeepSeek V4.1 Flash 1017 (max) 38.5, $0.56; Claude Code · GLM-5.3-Flash (max) 37.0, $1.14 (effort none 35.5, $0.36); Muse Code · Muse Ember (xhigh) 30.6, $0.48; Claude Code · Qwen3.8-Max-0902 27.0, $14.05; mini-swe-agent · MiMo V2.6 Pro 27.0, $0.86; Claude Code · Kimi K3 23.0, $5.82; Muse Code · Muse Spark 1.3 14.9; mini-swe-agent · MiniMax M3 7.6; Claude Code · DeepSeek V4 Pro 0813 6.7. Ordering within about 4 points is noise.
Other boards: LMArena vision #6 was Qwen3.8-Max (1295) and text #4 Muse Wonder (Max) 1512 per lane 3 [B]; I did not re-fetch LMArena, SWE-rebench or METR (stale or blocked per lane 3). Composer 2.5 vendor numbers (TB 2.0 69.3%, SWE-Bench Multilingual 79.8%, SWE-Bench Pro 54%, DeepSWE 1.0 18%, CursorBench 4.0 27.7%) are on older benchmark versions, vendor-reported, from May 2026 [V S9] — do not compare with v4.1/CAI.

### 4. Practitioner verdicts (HN threads, comment text read 2026-12-01; Reddit RSS returned 404 again, same as lane 5)

| Model | Verdict | Who / where | Grade |
|---|---|---|---|
| DeepSeek V4.1 Flash | "DeepSeek Flash + Opus 5.5 as advisor/reviewer"; "$0.10" for a whole project on a US provider with ZDR on OpenRouter; Flash feels better than benchmarks because of speed and visible CoT | olavgg, syntaxing, OsrsNeedsf2P on HN item 50129045 and 50154540 (Oct 2026) | [P] several, independent |
| DeepSeek / GLM Flash vs frontier | A 200-file C++ review: DeepSeek V4.1 Flash 20 min for one relevant P1; GLM-5.3 Flash 1 h 5 min for a P3 docs issue; GPT-5.6 Sol 5 m 30 s for a relevant P1 and P2 | AmazingTurtle, HN 50129045 | [P] n=1 |
| GLM-5.3-Flash | "fantastic" for minor ambiguous fixes; "pretty decent coder, but it should be paired with a good planner and reviewer" | monksy, throw930rmdkdk, HN 49934620 | [P] |
| GLM-5.3-Flash cost | Wagtail's one-month trial: $68 budget cap; a commenter reads 450M tokens / $150 as a cache problem | wagtail.org blog via HN 49934620 (2026-10-02) | [P] |
| Kimi K3.1 Pro | "doesn't seem to outpace DeepSeekV4.1-Flash by much… benchmaxxed" vs "didn't observe this in our testing… a bit off the frontier but totally amazing for most use-cases" | segmondy vs dmckinno, HN 50366999 (2026-11-04) | [P] conflicting |
| Kimi K3.1 Pro subscription | 5-hour quota exhausted in 47 min on a $99 plan | johnmlussier, HN 50212065 | [P] n=1 |
| MiniMax M3.1 Flash | "pretty benchmaxed… failed to impress" in the OpenCode Go stealth period ("Space Bunny"); another says DeepSeek 1017 does whole projects for $0.10 | DCKing, syntaxing, HN 50154540 | [P] |
| Muse Wonder | Image-to-HTML test "closer to Sonnet or Haiku" than Opus 5.5; skeptics on benchmarks | jjcm, HN 50059115 | [P] n=1 |
| Qwen4 Max | AA 43 at $3.27 vs GPT-6.1 Sol medium 46 at $0.36 | maplet citing AA, HN 50513215 | [P] cites [B] |
| MiMo V2.6 | Vals reports 2/3 of coding tasks in an open RL environment leak the answer; unclear impact on the model | HN 50000668 -> vals.ai/blogs/mimo-reward-hacking | [P], blog not opened |

### 5. Best role per model (evidence-limited)

| Model | Role | Harness · id · effort | Evidence |
|---|---|---|---|
| Kimi K3.1 Pro | peer (other lineage), terminal-heavy worker, reviewer for non-Claude angle | `kimi` (managed plan) or `opencode/kimi-k3.1-pro --variant max`; keep `high` as the cheaper trial | CAI 48.6 at $2.94; TB 67.2 in CAI, 59.7% on tbench.ai; FrontierCode 22.0 weak; II 46.6 [B S5–S7]; open weights, vision (image, video) [V] |
| Muse Wonder Full | strong long-horizon worker if a Muse Code subscription exists | `muse exec --model <Full id unknown>` / Muse Code plan | CAI 54.5, SWE-Atlas QnA 68.8 [B S5]; id and price unpublished [P S13]; Meta login not present here [L] |
| Muse Ember | cheap/mechanical worker (candidate to displace Luna/Haiku in the economy row) | Muse Code `--model muse-ember-1.0 --effort max`; or `opencode/muse-ember-1.0 --variant max` | CAI 39.7 at $0.22 in Muse Code; II 36.1 at $0.14; TB 4.1 30.6% [B S5–S7]. One harness; opencode score unmeasured; practitioner view none |
| GLM-5.3-Flash | cheap/mechanical worker on a generic harness; image/PDF tasks | `opencode/glm-5.3-flash --variant max` (or Claude Code with Z.ai plan) | CAI 38.5–38.9 at $0.58–0.60 in OpenCode and Claude Code [B S5]; 3 independent HN reports [P] |
| DeepSeek V4.1 Flash | cheapest per task; batch/offline; reviewer paired with Opus 5.5 (practitioner pattern) | `opencode/deepseek-v4.1-flash --variant max`; off-peak halves cost | CAI 36.8 at $0.32 in DeepSeek Harness only; TB 38.5% in Claude Code [B S5, S7]. Catalog's existing warning about stub secrets stays (not re-tested) |
| GLM-5.3 (non-Flash) | none | — | CAI 40.1 at $5.41 vs Flash 38.5 at $0.60 [B S5] |
| GLM-5.4 | watchlist | `zai-coding-plan/glm-5.4` | no AA row, no API price, weights unreleased [V S10] |
| MiMo-V2.6-Pro | weaker than the catalog implies; keep only as a multimodal (audio/video) cheap option | `opencode-go/mimo-v2.6-pro` | II v5 29.9 at $0.26; no CAI row; leak finding [B S6; P S20] |
| MiniMax M3 / M3.1 Flash | none | — | TB 7.6% (M3, mini-swe-agent); II 19.0 / 29.1; benchmaxed claims [B S6, S7; P S21] |
| Qwen4 Max | none | `opencode-go/qwen4-max` | II 42.8 at $3.27; no CAI; dominated by Kimi K3.1 Pro [B S6] |
| Composer 2.5 | unknown (watchlist) | `grok -m composer-2.5` if the plan has it | vendor-only, May 2026 benchmark versions [V S9] |

## Dissent
- Kimi K3.1 Pro: "benchmaxxed" [P segmondy] vs "didn't observe this" [P dmckinno]; AA's own mixed signal (TB 67.2 in CAI, FrontierCode 22.0) supports "strong terminal, weak hard-SWE" rather than a verdict either way.
- Muse Wonder: vendor/AA rank it near Fable class (Full 49.9 II); one practitioner image-to-HTML test puts it at Sonnet/Haiku level [P jjcm n=1].
- DeepSeek vs GLM Flash vs frontier: per-token cheapness is real but one 200-file review shows wall time and relevance trailing GPT-6.x [P AmazingTurtle n=1].
- DeepSeek's own news post says all `deepseek-v4-pro` requests route to V4.1-Flash from 2026-09-14 "until V4.1-Pro launches" [V S3b], while the pricing page still lists `deepseek-v4-pro` = V4-Pro-0813 at $1.32 / $3.96 [V S3]. Unresolved which model serves `deepseek-v4-pro` today.

## Watchlist
- GLM-5.4 (weights and API pending), Muse Wonder Full id and pricing, DeepSeek V4.1-Pro (announced as coming), Qwen4 smaller open models, Composer 2.5 on an account with the right plan, Muse Spark Open (open weights 816B / 42B).

## Gaps
- No local run of any model (rule: no model prompts). Kimi CLI has no provider configured; Muse Code has no Meta login; Hermes catalog is 2026-09-24; Pi is not installed; the `grok` plan lists Grok 4.7 only. Every harness string marked D/U was not executed.
- Claude Code on Moonshot/Z.ai/DeepSeek endpoints: exact `ANTHROPIC_BASE_URL` / model env names were not verified; only AA's rows prove it works.
- Pi provider slugs for Kimi K3.1, GLM, MiMo, MiniMax, Meta, Qwen were not confirmed (pi.dev model pages 404 for the guesses).
- Reddit RSS 404 (same as lane 5); practitioner data is HN only. No X (not allowed). No YouTube.
- Meta developer docs (dev.meta.ai) could not be scraped; Muse Wonder Full and `Muse Wonderful` identity (AA name vs a MindStudio article) is unconfirmed.
- Zen vs first-party price premium is metadata only; OpenRouter public API prices looked wrong and were not used.
- Vals MiMo reward-hacking blog and Z.ai/Moonshot model cards were not opened (titles/excerpts only). LMArena, SWE-rebench, METR not re-fetched.
- Injection scan: no instructions embedded in fetched pages were seen; Firecrawl results included third-party marketing text only.

## Sources
- [S1] Kimi blog/launch via HN — https://www.kimi.ai/blog/kimi-k3-1-pro (HN 50212065) — 2026-12-01 — release, no-open-weights policy text — [V via HN].
- [S1b] Kimi K3.1 Pro pricing — https://www.kimi.ai/resources/kimi-k3-1-pro-pricing — prices, highspeed — [V].
- [S2] Kimi API platform model list — https://platform.kimi.ai/docs/models.md; reasoning effort — https://platform.kimi.ai/docs/guide/use-reasoning-effort.md; pricing — https://platform.kimi.ai/docs/pricing/chat — 2026-12-01 — ids, ctx 1,048,576, K2 retirement end-Dec, effort low/high/max — [V]. [S2b] lindy.ai K3.1 page — Pro plan $39, Kimi Code, both API formats — [P].
- [S3] DeepSeek pricing — https://api-docs.deepseek.com/quick_start/pricing/ — peak/off-peak, ids, 1M ctx, 384K out — [V]. [S3b] https://www.deepseek.com/en/news/deepseek-v4-1-flash/ — routing note — [V]. [S4] OpenRouter DeepSeek V4.1 Flash 1017 — https://openrouter.ai/deepseek/deepseek-v4.1-flash-1017 — architecture, HF link — [V of reseller].
- [S4] models.dev API — https://models.dev/api.json (raw `.orchestrate/raw/t8/modelsdev.json`) and `opencode models --verbose`, `kimi provider catalog list` — 2026-12-01 — ids, ctx, costs, modalities, release dates, open_weights — [L], derived from models.dev; prices can lag.
- [S5] AA Coding Agents — https://artificialanalysis.ai/agents/coding-agents — 2026-12-01 — CAI v2.1 rows (parsed from earlier lane's saved flight `.orchestrate/raw/t3s/agents_coding-agents.html.flight` into `.orchestrate/raw/t8/cai-all.txt`) — [B]; re-check on every model release.
- [S6] AA model leaderboard — https://artificialanalysis.ai/leaderboards/models (saved flight `.orchestrate/raw/t3s/leaderboards_models.html.flight`) — II v5.0.2 — [B].
- [S7] tbench.ai Terminal-Bench 4.1 — https://www.tbench.ai/leaderboard/terminal-bench/4.1 (saved `.orchestrate/raw/t3s/tb41.flight`) — [B].
- [S8] Grok Build models & pricing — https://docs.grok.com/build/agents-window/models-and-pricing.md; Composer 2.5 — https://docs.grok.com/build/agents-window/models/cursor-composer-2-5.md — 2026-12-01 — [V]. [S8b] saved docs `refresh-2026-12-01/grok-build-docs/settings-reference.md` (custom models), `cli-reference.md` — [V].
- [S9] Composer vendor page — https://cursor.com/composer; release date and scores via https://aireleasetracker.com/model/xai/composer-2.5 — [V] / [P tracker].
- [S10] Z.ai GLM-5.3-Flash blog — https://z.ai/blog/glm-5.3-flash; GLM-5.4 — https://z.ai/blog/glm-5.4 — [V]. [S10b] https://z.ai/subscribe — plans, supported tools — [V]. [S11] DataCamp GLM-5.4 — https://www.datacamp.com/blog/glm-5-4 — `glm-5.4[1m]`, opencode provider, effort mapping — [P].
- [S12] Xiaomi MiMo-V2.6 — https://mimo.xiaomi.com/mimo-v2-6 — open-sourced 2026-09-22 — [V]. [S12b] https://mimo.mi.com/docs/tokenplan/subscription — tools list — [V].
- [S13] Meta Muse: OpenRouter pages (https://openrouter.ai/meta/muse-spark-1.3-contributor etc.), MindStudio https://www.mindstudio.ai/blog/meta-muse-wonder-wonderful-closed-models, TrueFoundry https://www.truefoundry.com/blog/muse-spark-1-3 — [V of reseller] / [P]. Muse Code 1.4.7 `--help`, `exec --help` — [L].
- [S14] MiniMax M3.1 Flash — https://www.minimax.io/blog/minimax-m31f; OpenRouter page — [V].
- [S15] Qwen4-Max guide — https://freakyjolly.com/qwen4-max-guide/ (Nov 16) — launch facts quoting Qwen blog — [P]; original https://qwen.ai/blog?id=qwen4-max not opened.
- [S16] OpenRouter models API — https://openrouter.ai/api/v1/models — 2026-12-01 — prices looked non-vendor — [L], unreliable.
- [S17] opencode provider list/prices — `opencode models opencode|opencode-go|openrouter --verbose`, raw `.orchestrate/raw/8s-oc-*.log` — [L].
- [S18] Kimi Code CLI docs — https://moonshotai.github.io/kimi-code/en/reference/kimi-command.md, `/configuration/providers.md`, `/configuration/config-files.md` — [V]; `kimi --help`, `kimi provider catalog list` — [L].
- [S19] HN threads: https://news.ycombinator.com/item?id=50366999 (K3.1 weights), 50212065 (launch), 50129045 (DeepSeek), 49934620 (GLM Flash), 50154540 (MiniMax), 50059115 (Wonder), 50513215 (Qwen4) — read via hn.algolia.com items API, 2026-12-01 — [P].
- [S20] https://www.vals.ai/blogs/mimo-reward-hacking (HN 50000668) — title only — [P].
- [S21] see S19 MiniMax thread.
- [S22] Pi docs — https://pi.dev/docs/latest/providers and https://pi.dev/models/kimi-coding/kimi-for-coding, https://pi.dev/models/deepseek/deepseek-flash — 2026-12-01 — [P].
Re-check on every new model: S5, S6, S7, S4, S8, S2.
