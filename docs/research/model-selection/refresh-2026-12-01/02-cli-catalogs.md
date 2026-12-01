# 02 — Live CLI catalogs (probed 2026-12-01)

All cells are [L] local probe unless marked [V] (docs). No model turn was sent, no auth file was read, nobody was signed in or out. Raw output is under `.orchestrate/raw/t2-*.log`.

## Summary

- **Changes vs catalog — Codex has moved on.** `~/.codex/models_cache.json` (fetched 2026-11-29, client 0.170.0) lists `gpt-6.2-sol`, `gpt-6.2-astra` and `gpt-6.1-terra` as the current picker rows. The catalog's `gpt-6-astra` / `gpt-6.1-sol` are now described "Previous generation". `gpt-5.6-sol` and `gpt-5.6-terra` carry `retirement_at 2026-12-23T20:00:00Z` [L, S2]. Re-pick Codex roles toward 6.2-astra (hardest work), 6.2-sol (everyday), 6.1-terra (vision / computer use). `gpt-6-luna` stays the cheap row (no 6.2 Luna exists).
- **Changes vs catalog — Claude Code:** `claude` 2.1.333. The `fable` alias now resolves to **Fable 5.2** (`claude-fable-5-2`) outside the apps gateway [V, S5]. The catalog still names `claude-fable-5-1`; that id still works but must be selected explicitly. Default effort per the binary registry: Fable 5.2 medium, Fable 5.1 high, Opus 5.5 medium, Sonnet 5.5 medium, Haiku 5.5 medium [L, S1].
- **Google in the live CLIs.** On this machine `agy models` shows only `gemini-4-hydrogen-{low,medium,high,xhigh}` (plan-gated). Neon, Carbon, Argon, 3.x Flash and the Orchestrator pair are not runnable through `agy` here. They are runnable through **opencode** (Zen provider) with ids `opencode/gemini-4-neon`, `-carbon`, `-hydrogen`, `-argon`, `gemini-3.8-flash`, `3.7-flash`, `3.6-flash` [L, S3]. `gemini-3.1-pro` and the Orchestrator ids are NOT in opencode's Zen list; only `openrouter/google/gemini-3.1-pro-preview` is, and that needs an OpenRouter key.
- **Google price and context as opencode reports them** (per 1M tokens, `release_date` from the registry) [L, S3]: Neon 3/15 (2026-11-18), Carbon 4/20 (2026-11-10), Argon 4/20 (2026-10-13), Hydrogen 1.5/7.5 (2026-11-12), 3.8/3.7/3.6 Flash 0.75/3.75. All 1,048,576 context, 65,536 output. Antigravity docs state Neon is 512K context [V, task brief], which conflicts with the opencode registry's 1M; the discrepancy is unresolved (the opencode number may be the API tier).
- **opencode now has Fable 5.2** (`opencode/claude-fable-5-2`, 8/40, 1M ctx, variants low..max), `kimi-k3.1-pro` (2/10, variants low/high/max, released 2026-10-23), `gpt-6.2-astra` (8/40, tiers 16/60 above 272K) and `gpt-6.2-sol` (2/10) [L, S3]. Catalog rows for `kimi k3`, `glm-5.3`, `deepseek-v4.1-flash`, `mimo-v2.6-pro` (opencode-go) still resolve.
- **Broken or missing harnesses on this machine:** `grok` (`~/.local/bin/grok` and `agent` are dangling symlinks to a deleted `~/.grok/downloads/grok-1.0.77-macos-aarch64`), `cursor-agent` (dangling symlink to deleted `~/.local/share/cursor-agent/versions/2025.10.02-bd871ac`), `pi` (not installed), and the Homebrew `codex` (ENOENT on its vendored binary). `kimi` 0.28.0 has no provider configured. Grok models are therefore reachable only via opencode (`opencode/grok-4.7`, `xai/grok-4.7`) here.
- Pitfall: `muse model-profile show <id>` echoes ANY id (even `gemini-pro-orchestrator`) with a profile, so it is not evidence of availability [L].

## Findings

### Harness inventory

| Harness | Command | Version / path | State |
|---|---|---|---|
| claude | `claude --version` | 2.1.333 (Claude Code), `~/.local/bin/claude` -> `~/.local/share/claude/versions/2.1.333` | works |
| codex | `codex --version` | codex-cli 0.170.0 via fnm npm global `@openai/codex@0.170.0` | works; `/opt/homebrew/bin/codex` is a stale install: `Error: spawn .../codex-darwin-arm64/vendor/.../codex ENOENT`. `which -a` lists the fnm one first only when that fnm shell is active; shell function `codex` wraps `command codex` |
| grok | `~/.local/bin/grok --version` | `(eval): no such file or directory` — symlink to `~/.grok/bin/grok` -> `../downloads/grok-1.0.77-macos-aarch64`, `downloads/` is empty | BROKEN (stale). `/Applications/cmux.app/.../bin/grok` is a wrapper: `Error: grok not found in PATH` |
| cursor-agent | `cursor-agent --version` | symlink to `~/.local/share/cursor-agent/versions/2025.10.02-bd871ac/cursor-agent`, target missing | BROKEN (stale, Oct 2025). Cursor.app ships `cursor` in its app bin; not probed (not the agent CLI) |
| agy | `agy --version` | 1.5.21, `~/.local/bin/agy` (modified Dec 1 14:45) | works, signed in |
| opencode | `opencode --version` | 1.18.27 at `~/.opencode/bin/opencode`; `/opt/homebrew/bin/opencode` also exists but printed nothing (broken/shadowed) | works |
| hermes | `hermes --version` | Hermes Agent v0.23.1+1040.ga2fa0a4 (2026.9.24) | works; model list is interactive only |
| kimi | `kimi --version` | 0.28.0 (`@moonshot-ai/kimi-code`, fnm global) | installed; `kimi provider list` -> `No providers configured.` |
| pi | `which -a pi` | not found | MISSING |
| muse | `muse --version` | Muse Code 1.4.7 (1.4.7-R6101.1) | installed; no model-list command (`muse model-profile show <model>` only); `muse` headless needs `--trust-workspace` |

### claude (2.1.333)

- `--effort <level>` accepts `(low, medium, high, xhigh, max)`; `--model <model>` accepts aliases `'fable'`, `'opus'`, `'sonnet'` or a full id [L, `claude --help`].
- Aliases [V, S5 `code.claude.com/docs/en/model-config.md`, scraped 2026-12-01]: `best` = same as `opus`; `fable` = Fable 5.2 everywhere except Claude apps gateway sessions (Fable 5); `sonnet`/`opus`/`haiku` = latest of the family. "No Fable model is the account-type default on any plan or provider." Fable 5.2 needs Claude Code >= v2.1.321; Fable 5.1 >= v2.1.257. Fable usage may bill to usage credits.
- Content-based fallback: Fable models and Opus 5.5 re-run biology-flagged requests on Opus 5 and cyber-flagged on Opus 4.8; Sonnet 5.5 and Opus 5 also have classifiers [V, S5]. Relevant to security-review lanes.
- Registry in the binary [L, S1, `strings` on the 2.1.333 binary, ids exact]:

| id | alias family | context | max output | default effort | effort cost index (low/med/high/xhigh/max) | pricing tag |
|---|---|---|---|---|---|---|
| `claude-fable-5-2` | fable | 1M | 128K | medium | 0.75/0.86/1/1.38/1.74 | tier_8_40_cache_read_0_20 |
| `claude-fable-5-1` | fable | 1M | 64K (upper 128K) | high | same as 5.2 | tier_10_50_cache_read_0_25 |
| `claude-opus-5-5` | opus | 1M | 128K | medium | 0.48/0.66/1/1.66/3.44 | tier_4_20_cache_read_0_20 |
| `claude-sonnet-5-5` | sonnet | 1M | 128K | medium | 0.49/0.54/1/1.87/5.5 | tier_2_10_cache_read_0_10 |
| `claude-haiku-5-5` | haiku | 1M | 128K | medium | 0.38/0.52/1/2.03/4.34 | haiku_55 |

The binary also lists `claude-haiku-4-5`, `claude-opus-5`, `claude-sonnet-5`, `claude-fable-5`, `claude-opus-4-8` and older, plus `claude-mythos-5`, `-5-1`, `-5-2` strings (not in the picker docs; not a pick). The default-effort extraction for Fable 5.1 vs 5.2 came from adjacent registry entries; 5.2 = medium is read from the entry tagged `fable_5_2_prompt_bundle`. Fable 5.2 and Opus 5.5 have `fast_mode`.

### codex (0.170.0) — `~/.codex/models_cache.json`, `fetched_at 2026-11-29T21:04:32Z`

Command: python3 over the file (slug, display_name, description, default_reasoning_level, supported_reasoning_levels, context_window, service_tiers, upgrade). `visibility` list = shown in picker. All rows accept text+image input and have one service tier `priority` ("Fast", "2x speed, increased usage").

| slug (pass to `-m`) | description (verbatim) | vis | default effort | supported efforts | ctx | upgrade |
|---|---|---|---|---|---|---|
| `gpt-6.2-astra` | Our most capable model for complex coding and professional work. | list | low | low..xhigh, max, ultra | 272000 | — |
| `gpt-6.2-sol` | Fast, go-to model for coding and everyday work. | list | low | low..xhigh, max, ultra | 500000 | — |
| `gpt-6.1-terra` | Efficient model that excels at visual understanding and computer use. | list | low | low..xhigh, max, ultra | 500000 | — |
| `gpt-6.1-sol` | Previous generation model for coding and everyday work. | list | low | low..xhigh, max, ultra | 500000 | — |
| `gpt-6-astra` | Previous generation model for complex coding and professional work. | list | low | low..xhigh, max, ultra | 272000 | — |
| `gpt-6-sol` | Legacy model for coding and everyday work. | list | medium | low..xhigh, max, ultra | 272000 | — |
| `gpt-6-luna` | Fast and affordable model for easier tasks. | list | medium | low..xhigh, max (no ultra) | 272000 | — |
| `gpt-5.6-sol` | Legacy model for coding and everyday work. | list | low | low..ultra | 272000 | -> `gpt-6.2-sol`, retires 2026-12-23 |
| `gpt-5.6-terra` | Legacy balanced model for agentic coding. | list | medium | low..ultra | 272000 | -> `gpt-6.1-terra`, retires 2026-12-23 |
| `gpt-5.6-luna` | Legacy fast model for simpler tasks. | list | medium | low..max | 272000 | — |
| `gpt-reserve` | Fast and affordable agentic coding model. | hide | medium | low..max | 272000 | — |
| `codex-auto-review` | Automatic approval review model for Codex. | hide | medium | low..max | 272000 | — |

- `ultra` = "Maximum reasoning with automatic task delegation" (the harness delegates; not a plain deeper tier). `max` = "Maximum reasoning depth for the hardest problems".
- Context from `context_window`; the cache also has `max_context_window` (not tabulated; opencode shows 1,050,000 for GPT-6.x via Zen). No price in the cache. Hermes config default is `gpt-6.1-sol` on provider `openai-codex` (config.yaml `model.default`), i.e. one rung behind.

### agy (1.5.21)

- `agy models` (output verbatim; first line `Fetching available models...`):
```
gemini-4-hydrogen-high	Gemini 4 Hydrogen (High)
gemini-4-hydrogen-xhigh	Gemini 4 Hydrogen (XHigh)
gemini-4-hydrogen-medium	Gemini 4 Hydrogen (Medium)
gemini-4-hydrogen-low	Gemini 4 Hydrogen (Low)
```
- `agy agents` printed nothing (no agents). `agy --help`: `--model` "Model for the current CLI session"; `--effort` "Reasoning effort for the current CLI session (low|medium|high|xhigh|max)"; `-p/--print`; `--output-format (text, json, stream-json)`; `--mode (accept-edits, auto, plan)`; `--json-schema`; `--print-timeout`; `--dangerously-skip-permissions`; `--sandbox`; `--remote-agent`. Pass id as in the list, e.g. `agy --model gemini-4-hydrogen-high -p "…"`. Effort is baked into the slug; `--effort` is a separate flag whose interaction with a suffixed slug is untested.
- The full slug set per Antigravity docs (from the task brief, [V]): neon-{low..xhigh}, carbon-{low,medium,high}, hydrogen-{low..xhigh}, argon-{medium,high}, 3.8/3.7/3.6-flash-{medium,high}, `gemini-3.1-pro-high`, `gemini-pro-orchestrator-neon`, `gemini-pro-orchestrator`. Only hydrogen is gated in for this account. Changelog 1.5.20/1.5.21 mention switching Gemini <-> Claude mid-conversation, so Claude models are offered on plans that include them; direct `GEMINI_API_KEY` sessions and `gemini-api:` custom models exist and accept `xhigh`/`max` efforts.

### opencode (1.18.27)

Commands: `opencode models --refresh` (printed "Models cache refreshed" then list), then `opencode models` (identical list, 475 lines). Providers present: `opencode` (Zen, 83 ids), `opencode-go` (29), `openrouter` (352), `xai` (11). No `google`, `anthropic`, or `openai` direct provider is configured. `opencode models opencode --verbose` gives JSON with cost, limit and variants (efforts); table below is from it (price per 1M tokens, input/output; cache read in parens).

| id to pass (`-m`) | context / output | price in/out | variants (efforts) | registry release_date |
|---|---|---|---|---|
| `opencode/gemini-4-neon` | 1,048,576 / 65,536 | 3 / 15 (0.15) | low, medium, high, xhigh | 2026-11-18 |
| `opencode/gemini-4-carbon` | 1,048,576 / 65,536 | 4 / 20 (0.2) | low, medium, high | 2026-11-10 |
| `opencode/gemini-4-hydrogen` | 1,048,576 / 65,536 | 1.5 / 7.5 (0.075) | low..xhigh | 2026-11-12 |
| `opencode/gemini-4-argon` (also `opencode-go/gemini-4-argon`) | 1,048,576 / 65,536 | 4 / 20 (0.2) | low, medium, high | 2026-10-13 |
| `opencode/gemini-3.8-flash` | 1,048,576 / 65,536 | 0.75 / 3.75 (0.075) | low, medium, high | 2026-09-02 |
| `opencode/gemini-3.7-flash` | same | 0.75 / 3.75 | low, medium, high | 2026-08-13 |
| `opencode/gemini-3.6-flash` | same | 0.75 / 3.75 | minimal, low, medium, high | 2026-07-21 |
| `opencode/claude-fable-5-2` | 1,000,000 / 128,000 | 8 / 40 (0.2) | low..xhigh, max | 2026-11-09 |
| `opencode/claude-opus-5-5` | 1,000,000 / 128,000 | 4 / 20 (0.2) | low..max | 2026-09-22 |
| `opencode/claude-sonnet-5-5` | 1,000,000 / 128,000 | 2 / 10 (0.1) | low..max | 2026-09-28 |
| `opencode/claude-haiku-5-5` (also `opencode-go/`) | 1,000,000 / 128,000 | 0.1 / 0.5, 0.5 / 2.5 above 100K | low..max | 2026-10-07 |
| `opencode/gpt-6.2-astra` | 1,050,000 (922K input) / 128,000 | 8 / 40; 16 / 60 above 272K | low..max | 2026-11-17 |
| `opencode/gpt-6.2-sol`, `opencode/gpt-6.1-sol` | 1,050,000 / 128,000 | 2 / 10; 4 / 15 above 272K | low..max | 2026-11-17, 2026-09-29 |
| `opencode/gpt-6-luna` (also `opencode-go/`) | 1,050,000 / 128,000 | 0.1 / 0.5; 0.2 / 0.75 above 272K | none, low..max | 2026-09-22 |
| `opencode/grok-4.7` (also `xai/grok-4.7`, `opencode-go/grok-4.7`) | 500,000 / 500,000 | 2 / 6; 4 / 12 above 200K | low..xhigh | 2026-09-21 |
| `opencode/kimi-k3` | 1,048,576 / 1,048,576 | 3 / 15 (0.3) | low, high, max | 2026-07-16 |
| `opencode/kimi-k3.1-pro` (also `opencode-go/`) | 1,048,576 | 2 / 10 (0.2) | low, high, max | 2026-10-23 |

Also listed: `opencode/glm-5.3`, `glm-5.3-flash`, `deepseek-v4.1-flash`, `deepseek-v4-pro`, `minimax-m3`, `qwen3.8-max`, `mistral-large-4`, `muse-spark-1.3`; `opencode-go/mimo-v2.6-pro`, `step-5`, `qwen4-max`, `longcat-2.5`, `hy4`; `openrouter/google/gemini-3.1-pro-preview`, `gemini-3.5-flash`, `gemini-omni-1.2-flash`, `openrouter/moonshotai/kimi-k3.1-pro`. Not in any list: `gemini-3.1-pro` (non-preview), `gemini-pro-orchestrator`, `gpt-6.1-terra`, `gpt-5.x` older than 5.6 aside. `opencode/gpt-6.1-terra` is absent (Terra only as `gpt-5.6-terra` here). Modalities: Gemini rows accept text, audio, image, video, pdf; Claude/GPT rows image+pdf; Kimi image+video; Grok image only.
Quirk: a first call after idle can be stale; `--refresh` first, as the brief says. A stale Homebrew `opencode` exists beside the 1.18.27 binary.

### hermes, kimi, muse, pi

- hermes: `hermes model` is an interactive picker (`--refresh` re-fetches `/v1/models`); no non-interactive list command was found, so none was run. `~/.hermes/config.yaml` `model.default: gpt-6.1-sol`, `provider: openai-codex`, `api_mode: codex_responses` (that model block only; no auth read). `-m MODEL`, `--provider PROVIDER` override per call.
- kimi 0.28.0: `-m, --model <model>` "LLM model alias to use for this invocation. Defaults to default_model in config.toml"; `-p`, `--output-format text|stream-json`; `kimi provider list` -> "No providers configured." So model availability is unknown here; needs `kimi login` (not run) or `kimi provider catalog`.
- muse 1.4.7: `--reasoning-effort none|minimal|low|medium|high|xhigh|max|ultra` (alias `--effort`); `muse model-profile show <model> [--effort]` resolves a profile for any string, e.g. `muse-spark-1.3` default effort high; `gemini-4-neon` shows `measured_tuning_cell true`, default effort high — treat as not evidence that Muse can run it (no list command; `muse login`/`usage` not run).
- pi: not installed; `pi --list-models` not runnable.

## Harness x model availability today (this machine)

"Y" = listed by the CLI's own catalog; the id column is the exact string. "gated" = documented but not offered to this account.

| Model | claude | codex | agy | opencode | grok | cursor-agent | kimi |
|---|---|---|---|---|---|---|---|
| Fable 5.2 | `claude --model fable` / `claude-fable-5-2` Y | — | gated/unknown | `opencode/claude-fable-5-2` Y | — | broken | — |
| Fable 5.1 | `claude-fable-5-1` Y | — | — | `opencode/claude-fable-5-1` Y | — | broken | — |
| Opus 5.5 / Sonnet 5.5 / Haiku 5.5 | `claude-opus-5-5` / `-sonnet-5-5` / `-haiku-5-5` Y (aliases opus, sonnet, haiku) | — | gated (docs: Opus/Sonnet 5.5 in Antigravity) | `opencode/claude-*-5-5` Y | — | broken | — |
| GPT-6.2 Astra / Sol | — | `gpt-6.2-astra`, `gpt-6.2-sol` Y | — | `opencode/gpt-6.2-astra`, `gpt-6.2-sol` Y | — | broken | — |
| GPT-6.1 Terra | — | `gpt-6.1-terra` Y | — | no | — | broken | — |
| GPT-6.1 Sol / 6 Astra / 6 Luna | — | `gpt-6.1-sol`, `gpt-6-astra`, `gpt-6-luna` Y | — | `opencode/gpt-6.1-sol`, `gpt-6-astra`, `gpt-6-luna` Y | — | broken | — |
| Gemini 4 Hydrogen | — | — | `gemini-4-hydrogen-{low,medium,high,xhigh}` Y | `opencode/gemini-4-hydrogen` Y | — | broken | — |
| Gemini 4 Neon / Carbon / Argon | — | — | gated (this plan) | `opencode/gemini-4-neon`, `-carbon`, `-argon` Y | — | broken | — |
| Gemini 3.8 / 3.7 / 3.6 Flash | — | — | gated | `opencode/gemini-3.8-flash`, `3.7-flash`, `3.6-flash` Y | — | broken | — |
| Gemini 3.1 Pro | — | — | gated (`gemini-3.1-pro-high` per docs) | only `openrouter/google/gemini-3.1-pro-preview` | — | broken | — |
| Gemini Pro Orchestrator (Neon / Carbon) | — | — | gated (`gemini-pro-orchestrator-neon`, `gemini-pro-orchestrator`) | not listed | — | broken | — |
| Grok 4.7 | — | — | — | `opencode/grok-4.7`, `xai/grok-4.7` Y | binary missing | broken | — |
| Kimi K3 / K3.1 Pro | — | — | — | `opencode/kimi-k3`, `opencode/kimi-k3.1-pro` Y | — | broken | not configured |
| GLM 5.3 / DeepSeek V4.1 Flash / MiMo V2.6 Pro | — | — | — | `opencode/glm-5.3`, `opencode/deepseek-v4.1-flash`, `opencode-go/mimo-v2.6-pro` Y | — | broken | — |

## Notes for selection

- Subscription vs key: claude, codex and agy ride sign-in subscriptions (agy plan gates models; codex shows `priority` Fast tier at "increased usage"); opencode Zen and opencode-go are pay-per-token or plan-based with the prices above; `xai/` and `openrouter/` rows require their own keys (not verified whether set — not probed).
- Effort enums differ: claude low/medium/high/xhigh/max; codex low..xhigh, max, ultra (ultra adds auto delegation; Luna stops at max); agy effort is in the slug plus a `--effort` flag; opencode variants per model (Kimi only low/high/max, Gemini 4 Carbon/Argon only up to high).
- Context: Claude 1M, GPT-6.x 272K-500K in codex vs 1.05M in opencode (the harness caps differ), Gemini 1,048,576 in opencode vs 512K Neon in Antigravity docs.
- Cost ladder for the "cheap worker" row at the registry prices: `gpt-6-luna` 0.1/0.5 and `claude-haiku-5-5` 0.1/0.5 are the floor; Gemini 3.8 Flash 0.75/3.75 and Gemini 4 Hydrogen 1.5/7.5 are 7-15x above them. Quality numbers belong to the benchmark lanes.

## Gaps

- Grok and cursor-agent could not be probed (dangling symlinks); their native model catalogs are unknown. Repair requires reinstalling (not done; install needs the user's OK).
- Why `agy models` shows only Hydrogen is plan gating per the brief; I could not list what an Enterprise/Ultra plan would expose.
- No price is shown by claude, codex or agy; Claude prices are the binary's tier tags (`tier_8_40_...`) read as in/out per 1M. Codex prices unknown.
- hermes and kimi live model lists unavailable without interactive/sign-in steps. pi not installed.
- Neon context 512K (docs) vs 1,048,576 (opencode registry) unresolved; second-hand Zen pricing is a reseller's, not Google's list price (another lane should check ai.google.dev pricing).
- Default effort for Fable 5.1 vs 5.2 was read from adjacent registry entries, not a documented table; the model-config docs only say sessions "start at Fable 5.2's default effort".

## Sources

- [S1] Claude Code 2.1.333 binary model registry (`strings`), `claude --version`, `claude --help` — local, 2026-12-01 — ids, context, default_effort, effort_cost_index, pricing tags. Re-check on every Claude Code update.
- [S2] `~/.codex/models_cache.json` (not an auth file), fetched_at 2026-11-29T21:04:32Z, client 0.170.0 — codex catalog. Re-check on every codex update.
- [S3] `opencode models --refresh`, `opencode models`, `opencode models opencode --verbose` (1.18.27) — raw: `.orchestrate/raw/t2-oc-models.log`, `t2-oc-verbose.log`, `t2-oc-refresh.log`. Zen prices are opencode's, not vendor list prices.
- [S4] `agy --version`, `agy models`, `agy --help`, `agy changelog` (1.5.21) — raw: `.orchestrate/raw/t2-agy-models.log`, `t2-agy-help.log`.
- [S5] https://code.claude.com/docs/en/model-config.md — accessed 2026-12-01 via Firecrawl — alias targets, Fable 5.2 alias, fallbacks — raw: `.orchestrate/raw/t2-claude-modelconfig.md`. Re-check whenever a model ships.
- [S6] `kimi --help`, `kimi provider list`, `muse --help`, `muse model-profile show`, `hermes --help`, `~/.hermes/config.yaml` (`model:` block only) — local, 2026-12-01.
