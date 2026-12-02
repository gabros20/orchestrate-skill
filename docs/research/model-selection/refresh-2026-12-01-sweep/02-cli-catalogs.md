# 02 — Live CLI catalogs, non-Google rows (probed 2026-12-01, sweep lane 2)

Grade [L] = local probe on this machine, 2026-12-01; [V] = vendor docs. No model prompt was sent, nobody was logged in or out, no auth file was read. Raw output: `.orchestrate/raw/t2/*.log` (`oc-verbose.log`, `oc-summary.tsv`, `codex-cache.log`, `grok.log`, `agy-models.log`, `model-config.md`). Google rows were not re-researched (see `../refresh-2026-12-01/`).

## Summary

- **Changes vs catalog.** Codex 0.172.0 (cache fetched 2026-12-01T16:29:55Z) picker rows: `gpt-6.2-sol` (500K ctx, default effort low), `gpt-6.2-astra` (272K, low), `gpt-6.1-terra` (500K, low), then `gpt-6.1-sol` ("Previous generation model for coding and everyday work."), `gpt-6-astra` ("Previous generation…"), `gpt-6-sol` ("Legacy"), `gpt-6-luna` (272K, default medium; max effort `max`, no `ultra`), and `gpt-5.6-sol/-terra/-luna` ("Legacy"). Catalog ids `gpt-6-astra` and `gpt-6.1-sol` still run but are demoted; `gpt-6-luna` is unchanged and current [L]. `gpt-5.6-sol` and `gpt-5.6-terra` carry `retirement_at 2026-12-23T20:00:00Z`; upgrade targets `gpt-6.2-sol` and `gpt-6.1-terra` [L]. `gpt-5.6-luna` has no retirement or upgrade entry [L].
- **Claude Code 2.1.333.** `fable` alias = Fable 5.2 (`claude-fable-5-2`) everywhere except Claude apps gateway sessions (Fable 5) [V code.claude.com/docs/en/model-config]. `opus`/`best` = Opus 5.5, `sonnet` = Sonnet 5.5, `haiku` = Haiku 5.5 on the Anthropic API; on Bedrock, Foundry, Google Cloud's Agent Platform and Claude Platform on AWS `haiku` is Haiku 4.5 and `sonnet` can be 4.5/4.6/5 [V]. Default effort `medium` for Fable 5.2, Opus 5.5, Sonnet 5.5, Haiku 5.5; Opus 4.7 `xhigh`; other effort-capable models `high` [V]. Catalog's `claude-fable-5-1` still selectable by explicit id; its default effort is `high` [V] (an Enterprise/Pro/Max `claude-fable-5-1` user setting migrates to the `fable` alias [V]). All 5.x ids confirmed present in the 2.1.333 binary (`strings`: fable-5-1, fable-5-2, opus-5-5, sonnet-5-5, haiku-5-5, haiku-4-5) [L].
- **grok 2.0.6 `[unified]` works** (the morning lane found it broken). `grok models` on this account lists only `grok-4.7 (default)`; login is "cursor.com" [L]. Grok Build docs: Plus plan = first-party models only (Grok 4.7/4.6/4.5, Composer 2.5) at fixed settings, "effort is medium"; Premium and above add third-party models at API list price from prepaid credit and effort/Fast choice [V docs.grok.com/build/agents-window/models-and-pricing, last updated 2026-11-23]. This account's plan therefore does not expose Composer 2.5, Claude or Gemini through `grok` [L, inference from `grok models`].
- **cursor-agent 2026.12.01-2cce722 is a working legacy binary but unauthenticated**: `cursor-agent --list-models` → `Error: Authentication required. Run 'agent login'…` [L]. Do not count it as a runnable lane on this machine; the successor is `grok`.
- **opencode 1.18.27 is the widest lane**: after `models --refresh` it lists 475 ids (352 openrouter, 83 opencode Zen, 29 opencode-go, 11 xai). Every trigger model resolves: Zen has `claude-fable-5-2`, `claude-opus-5-5`, `claude-sonnet-5-5`, `claude-haiku-5-5`, `gpt-6.2-astra`, `gpt-6.2-sol`, `gpt-6-luna`, `grok-4.7`, `kimi-k3.1-pro`, `glm-5.3`, `muse-wonder-1.0`, `muse-spark-1.3`; opencode-go has `deepseek-v4.1-flash`, `mimo-v2.6-pro`, `qwen4-max`, `kimi-k3.1-pro`, `glm-5.3`. `gpt-6.1-terra` is only on openrouter (`openrouter/openai/gpt-6.1-terra`, 1/5), and `composer-2.5` is in no opencode provider [L]. Whether a listed id is runnable depends on credentials; listing is not entitlement [L, caveat].
- **Id gotchas.** The trigger's `kimi-k3.1` is `kimi-k3.1-pro` everywhere; `deepseek-v4` is `deepseek-v4-pro` (Zen 1.74/3.48; opencode-go 0.66/1.98) or `deepseek-v4.1-flash`; `muse-wonder` is `muse-wonder-1.0` on Zen and `meta/muse-wonder` on openrouter; `qwen4-max` exists only in opencode-go and openrouter, not on Zen [L].
- **Absent or empty.** `pi` is not installed; `kimi` 0.28.0 reports `No providers configured.` (`kimi provider list`) so `k3` is not runnable through `kimi` here — use opencode `opencode/kimi-k3` or `opencode-go/kimi-k3.1-pro`; hermes 0.23.1 has only an interactive `hermes model`, config default `gpt-6.1-sol` via `openai-codex` [L]. agy 1.5.21 `agy models` shows only `gemini-4-hydrogen-{high,xhigh,medium,low}` (plan-gated; Google rows out of scope).

## Findings

### Harness inventory

| Harness | Command | Version / state |
|---|---|---|
| claude | `claude --version` | `2.1.333 (Claude Code)`; `which -a` shows 4 identical `~/.local/bin/claude` entries [L] |
| codex | `codex --version` | `codex-cli 0.172.0`; fnm global is first when an fnm shell is active; `/opt/homebrew/bin/codex` is a second, older install (not run); shell function `codex` wraps `command codex` [L] |
| grok | `grok --version` | `grok 2.0.6 (945b2101f8a1, public 1.0.97) [unified]`; `which -a` shows `~/.local/bin/grok` and `~/.grok/bin/grok`; `agent` is the same family [L] |
| cursor-agent | `cursor-agent --version` | `2026.12.01-2cce722`; `--list-models` needs login; also `cursor-agent models` subcommand listed in help [L] |
| agy | `agy --version` | `1.5.21`; `agy models` works [L] |
| opencode | `opencode --version` | `1.18.27` at `~/.opencode/bin/opencode`; `/opt/homebrew/bin/opencode` is shadowed [L] |
| hermes | `hermes --version` | `Hermes Agent v0.23.1+1040.ga2fa0a4 (2026.9.24)`, "Update available"; `-m MODEL`, `--provider`, `--reasoning LEVEL` flags [L] |
| kimi | `kimi --version` | `0.28.0`; `-m, --model <model>` is a config.toml alias; no providers configured [L] |
| pi | `which -a pi` | not found [L] |

### Harness × model availability (non-Google; exact string to pass)

| Model | claude | codex | grok (this account) | opencode (provider/id) | kimi / hermes / agy |
|---|---|---|---|---|---|
| Fable 5.2 | `--model fable` or `claude-fable-5-2` [L,V] | no | no (Premium+ only [V]) | `opencode/claude-fable-5-2` | — |
| Fable 5.1 | `claude-fable-5-1` [L] | no | no | `opencode/claude-fable-5-1` | — |
| Opus 5.5 | `opus`, `best`, `claude-opus-5-5` | no | no (Premium+ [V]) | `opencode/claude-opus-5-5` | — |
| Sonnet 5.5 | `sonnet`, `claude-sonnet-5-5` | no | no | `opencode/claude-sonnet-5-5` | — |
| Haiku 5.5 | `haiku`, `claude-haiku-5-5` | no | no | `opencode/claude-haiku-5-5`, `opencode-go/claude-haiku-5-5` | — |
| Haiku 4.5 | `claude-haiku-4-5` (id in binary [L]) | no | no | `opencode/claude-haiku-4-5` | — |
| GPT-6.2 Astra | no | `gpt-6.2-astra` | no | `opencode/gpt-6.2-astra` | hermes `gpt-6.2-astra` via openai-codex (not verified) |
| GPT-6.2 Sol | no | `gpt-6.2-sol` | no | `opencode/gpt-6.2-sol` | — |
| GPT-6.1 Terra | no | `gpt-6.1-terra` | no | `openrouter/openai/gpt-6.1-terra` only | — |
| GPT-6.1 Sol / 6 Astra | no | `gpt-6.1-sol`, `gpt-6-astra` (previous gen) | no | `opencode/gpt-6.1-sol`, `opencode/gpt-6-astra` | hermes default `gpt-6.1-sol` |
| GPT-6 Luna | no | `gpt-6-luna` | no | `opencode/gpt-6-luna`, `opencode-go/gpt-6-luna` | — |
| Grok 4.7 | no | no | `grok-4.7` (default) | `opencode/grok-4.7`, `opencode-go/grok-4.7`, `xai/grok-4.7` | — |
| Composer 2.5 | no | no | not in `grok models` here | none | — |
| Kimi K3 / K3.1 | no | no | no | `opencode/kimi-k3`, `opencode/kimi-k3.1-pro`, `opencode-go/kimi-k3.1-pro` | kimi: no provider configured |
| GLM 5.3 | no | no | no | `opencode/glm-5.3`, `opencode-go/glm-5.3` | — |
| DeepSeek V4 | no | no | no | `opencode/deepseek-v4-pro`, `opencode-go/deepseek-v4.1-flash` | — |
| MiMo V2.6 Pro | no | no | no | `opencode-go/mimo-v2.6-pro` (Zen has only flash-free) | — |
| Muse Wonder 1.0 | no | no | no (Premium+ [V]) | `opencode/muse-wonder-1.0` | `muse` CLI not re-probed |
| Muse Spark 1.3 | no | no | no | `opencode/muse-spark-1.3`; opencode-go `muse-spark-1.3-contributor` | — |
| Qwen4 Max | no | no | no | `opencode-go/qwen4-max` | — |

All [L] unless marked. Not in this table, but present: `gpt-5.6-*` (codex, legacy), `grok-build-0.1` (Zen 1/2, 256K), `minimax-m3`, `muse-ember-1.0`.

### claude 2.1.333

- `claude --help`: `--effort <level>`, `--model <model>` ("Use an alias for the latest model…"), `--fallback-model` [L].
- Effort levels [V model-config#adjust-effort-level]: Fable models, Opus 5.5, Sonnet 5.5, Haiku 5.5, Opus 5, Sonnet 5, Opus 4.8, 4.7 accept `low, medium, high, xhigh, max`; Opus 4.6/Sonnet 4.6 accept `low, medium, high, max`. Unsupported level falls to the highest supported at or below. Default resolution: Fable 5.2, Opus 5.5, Sonnet 5.5, Haiku 5.5 = `medium` [V]. Docs say Opus 5.5 at `medium` "matches or exceeds Opus 5 at `high`" on Anthropic's coding and knowledge-work evals (vendor claim [V]).
- Context: all Claude 5.x rows 1M context, 128K max output in the opencode registry [L]; "Up to 1M tokens … at the same per-token rates (no long-context surcharge)" for Opus 5.5 and Sonnet 5.5 [V docs.grok.com]. Haiku 5.5 bills 5x above 100K input tokens in Grok Build [V docs.grok.com]; verify against Anthropic's own pricing page, which this lane did not fetch.
- `--effort ultracode` starts at `xhigh` with ultracode (dynamic workflows) on [V]. Fable usage may be billed to usage credits; Fable and Opus 5.5 re-route cyber/bio-flagged requests to older Opus [V, prior lane].
- Price per 1M in/out [L registry via opencode; matches Grok Build docs [V]]: Fable 5.2 8/40 (cache read 0.2); Fable 5.1 10/50 (0.25); Opus 5.5 4/20 (0.2); Sonnet 5.5 2/10 (0.1); Haiku 5.5 0.1/0.5 (0.01); Opus 5 5/25; Sonnet 5 2/10. Release dates [L]: Fable 5.2 2026-11-09, Opus 5.5 2026-09-22, Sonnet 5.5 2026-09-28, Haiku 5.5 2026-10-07.

### codex 0.172.0 (`~/.codex/models_cache.json`, `fetched_at 2026-12-01T16:29:55.856925Z`, client_version 0.172.0; not an auth file)

Command: python3 over the file, fields slug, display_name, description, default_reasoning_level, supported_reasoning_levels, context_window, max_context_window, visibility, service_tiers, upgrade [L].

| slug | description (verbatim) | vis | default effort | efforts | context_window / max | Fast tier | upgrade |
|---|---|---|---|---|---|---|---|
| `gpt-6.2-sol` | Fast, go-to model for coding and everyday work. | list | low | low, medium, high, xhigh, max, ultra | 500000 / 872000 | "2x speed, increased usage" | none |
| `gpt-6.2-astra` | Our most capable model for complex coding and professional work. | list | low | same six | 272000 / 872000 | 2x, increased usage | none |
| `gpt-6.1-terra` | Efficient model that excels at visual understanding and computer use. | list | low | same six | 500000 / 872000 | "1.5x speed" | none |
| `gpt-6.1-sol` | Previous generation model for coding and everyday work. | list | low | same six | 500000 / 872000 | 2x | none; nux "Try it on complex work for near-Astra performance at a lower cost." |
| `gpt-6-astra` | Previous generation model for complex coding and professional work. | list | low | same six | 272000 / 872000 | 2x | none |
| `gpt-6-sol` | Legacy model for coding and everyday work. | list | medium | same six | 272000 / 872000 | 1.5x | none |
| `gpt-6-luna` | Fast and affordable model for easier tasks. | list | medium | low..max (no ultra) | 272000 / 872000 | 1.5x | none |
| `gpt-5.6-sol` | Legacy model for coding and everyday work. | list | low | six | 272000 / 872000 | 1.5x | `gpt-6.2-sol`, retires 2026-12-23T20:00:00Z |
| `gpt-5.6-terra` | Legacy balanced model for agentic coding. | list | medium | six | 272000 / 872000 | 1.5x | `gpt-6.1-terra`, retires 2026-12-23T20:00:00Z |
| `gpt-5.6-luna` | Legacy fast model for simpler tasks. | list | medium | low..max | 272000 / 872000 | 1.5x | none |
| `gpt-reserve` | Fast and affordable agentic coding model. | hide | medium | low..max | 272000 / 872000 | 1.5x | none |
| `codex-auto-review` | Automatic approval review model for Codex. | hide | medium | low..max | 272000 / 872000 | 1.5x | none |

Notes: effort enum on 6.x Sol/Astra/Terra includes `max` and `ultra` ("Maximum reasoning with automatic task delegation") — a shift from `xhigh` as the top level [L]. Codex's default effort for the new flagships is `low`, so an orchestrator must pass effort explicitly [L]. `gpt-reserve` is a hidden, unannounced slug with no vendor description beyond the cache text; not a pick [L]. `context_window` is the working window; `max_context_window` 872000 is the ceiling [L]. Unknown: whether `gpt-6.2-astra` is billed above 272K; opencode's registry lists 1.05M context and its prior-lane note said 16/60 above 272K [L, prior lane].

### grok 2.0.6 [unified]

- `grok models` output: `You are logged in with cursor.com.` / `Default model: grok-4.7` / `Available models:` / `* grok-4.7 (default)` [L].
- Flags: `-m, --model <MODEL>`, `--reasoning-effort <EFFORT>` (alias `--effort`) [L]; the effort enum is not printed by `--help`. Per the morning lane, Grok 4.7 ignores effort on 2.x (not re-tested; no prompt allowed) [L, prior lane].
- Grok Build rates [V docs.grok.com models-and-pricing, 2026-11-23]: Composer 2.5 0.5/2.5 in/out per 1M (cache read 0.2); Composer 2.5 Fast 3/15; Grok 4.7 2/6 (Fast 4/12); Grok 4.7 over 256K bills 2x up to 500K; Grok 4.6 2/6; Grok 4.5 2/6. Third-party at list price: Fable 5.2 8/40, Opus 5.5 4/20, Sonnet 5.5 2/10, Haiku 5.5 0.1/0.5 (5x above 100K input), Muse Wonder 4/20. Grok Build docs state Fable 5.2 and Opus 5.5 "Requires Max Mode on legacy request-based plans".
- Composer 2.5 id string to pass is unknown here: `grok models` does not list it on this account [L]. Unknown, not guessed.

### cursor-agent 2026.12.01-2cce722

`cursor-agent --help` lists `--list-models` ("List available models and exit") and `models` ("List available models for this account"); `--model` takes ids like `gpt-5`, `sonnet-4-thinking`, and bracket parameters such as `claude-opus-4-8[context=1m,effort=high,fast=false]` [L]. Listing errors without login, so no account-specific ids [L].

### opencode 1.18.27

Commands: `opencode models --refresh` (output discarded), then `opencode models` (475 lines) and `opencode models --verbose` (JSON per model: `cost`, `limit`, `capabilities`, `release_date`, `variants`) [L]. Pass `-m provider/id` and `--variant <name>`. Costs are per 1M tokens as the registry states them, not necessarily the vendor price (OpenRouter rows show provider-specific discounts, e.g. `openrouter/z-ai/glm-5.3` 0.0699/1.4 vs Zen 0.56/1.76 vs opencode-go 1.4/4.4) [L].

| id (provider/id) | in / out per 1M | ctx / max out | image in | variants (effort enum) | released |
|---|---|---|---|---|---|
| `opencode/claude-fable-5-2` | 8 / 40 | 1,000,000 / 128,000 | yes | low, medium, high, xhigh, max | 2026-11-09 |
| `opencode/claude-opus-5-5` | 4 / 20 | 1M / 128K | yes | low..max | 2026-09-22 |
| `opencode/claude-sonnet-5-5` | 2 / 10 | 1M / 128K | yes | low..max | 2026-09-28 |
| `opencode/claude-haiku-5-5` | 0.1 / 0.5 | 1M / 128K | yes | low..max | 2026-10-07 |
| `opencode/gpt-6.2-astra` | 8 / 40 | 1,050,000 / 128K | yes | low, medium, high, xhigh, max | 2026-11-17 |
| `opencode/gpt-6.2-sol` | 2 / 10 | 1.05M / 128K | yes | low..max | 2026-11-17 |
| `openrouter/openai/gpt-6.1-terra` | 1 / 5 | 1.05M / 128K | yes | none, low..max | 2026-10-26 |
| `opencode/gpt-6-luna` | 0.1 / 0.5 | 1.05M / 128K | yes | none, low..max | 2026-09-22 |
| `opencode/grok-4.7` | 2 / 6 | 500,000 / 500,000 | yes | low, medium, high, xhigh | 2026-09-21 |
| `opencode/kimi-k3.1-pro` | 2 / 10 | 1,048,576 / 1,048,576 | yes | low, high, max | 2026-10-23 |
| `opencode/kimi-k3` | 3 / 15 | 1,048,576 / 1,048,576 | yes | low, high, max (opencode-go copy: `max` only) | 2026-07-16 |
| `opencode/glm-5.3` | 0.56 / 1.76 | 1M / 131,072 | no | low, high, max | 2026-08-14 |
| `opencode-go/glm-5.3` | 1.4 / 4.4 | 1M / 131K | no | low, high, max | 2026-08-14 |
| `opencode/deepseek-v4-pro` | 1.74 / 3.48 | 1M / 384,000 | no | high, max | 2026-04-24 |
| `opencode-go/deepseek-v4-pro` | 0.66 / 1.98 | 1M / 384K | no | high, max | 2026-04-24 |
| `opencode/deepseek-v4.1-flash` | 0.12 / 0.48 | 1M / 384K | yes | low, high, max | 2026-10-17 |
| `opencode-go/mimo-v2.6-pro` | 0.435 / 0.87 | 1,048,576 / 131K | yes | none (no variants) | 2026-09-22 |
| `opencode/muse-wonder-1.0` | 4 / 20 | 1,048,576 / 131K | yes | minimal, low, medium, high, xhigh, max | 2026-10-12 |
| `opencode/muse-spark-1.3` | 1.25 / 4.25 | 1,048,576 / 131K | yes | minimal, low, medium, high, xhigh | 2026-09-02 |
| `opencode-go/qwen4-max` | 1.5 / 4.5 | 1M / 262,144 | yes | low, high, xhigh | 2026-11-16 |
| `opencode/grok-build-0.1` | 1 / 2 | 256,000 / 256,000 | yes | none | 2026-04-16 |

All [L]. Pitfalls: the first `opencode models` after idle can serve a stale cache; this run refreshed first. Models like `deepseek-v4-pro`, `glm-5.3` and `mimo-v2.6-pro` report image input `False` or no variants — `mimo-v2.6-pro` exposes no effort control, so effort cannot be set for it. The Gemini ids on Zen/opencode-go (`gemini-4-*`, `gemini-3.8-flash`) are present but out of scope.

### kimi 0.28.0, hermes 0.23.1, pi

- kimi: `-m, --model <model>` is "LLM model alias… Defaults to default_model in config.toml"; `kimi provider list` → `No providers configured.`; `~/.kimi/config.toml` does not exist [L]. No model enum is printable without a provider, so `k3` cannot be confirmed through `kimi`.
- hermes: no non-interactive list command; `hermes model` is a picker (`--refresh` wipes its cache and refetches); `--reasoning LEVEL` flag exists; local config default model `gpt-6.1-sol`, provider `openai-codex` (the codex subscription path) [L]. Hermes is behind its latest release ("Update available").
- pi: not installed [L].

## Gaps

- Composer 2.5's runnable id and effort enum: not exposed by `grok models` or `cursor-agent` on this account (plan-gated / unauthenticated). Re-probe on a Premium+ login or read the Grok Build CLI docs; do not guess an id.
- `grok` effort enum for Grok 4.7 and whether `--reasoning-effort` has any effect: `--help` prints no enum and no prompt may be sent. Needs a bench probe.
- Listed is not entitled: opencode and the codex cache list models regardless of which credentials work here (no `opencode auth list` / credential reads were done). A one-token real call per lane, run by the controller with approval, is the only proof of runnability.
- Haiku 5.5's >100K 5x surcharge and Fable's usage-credit billing come from Grok Build docs and Claude docs respectively, not from Anthropic's pricing page (not fetched; lane 1 owns vendor prices).
- hermes and kimi catalogs could not be listed non-interactively; `muse` CLI and `deepseek-v4`/`qwen4-max` first-party CLIs not re-probed (out of the brief's harness list).
- Not checked: `gpt-6.2-astra` long-context tier price (codex shows 272K working window, opencode shows 1.05M).

## Sources

- [S1] `claude --version`, `claude --help`, `strings` on the 2.1.333 binary — local — 2026-12-01 — version, flags, model id presence. Re-run when Claude Code updates.
- [S2] `~/.codex/models_cache.json` via python3 — local — fetched_at 2026-12-01T16:29:55Z — codex picker rows, efforts, retirements. Highest-value re-check on every Codex release; raw: `.orchestrate/raw/t2/codex-cache.log`.
- [S3] `grok --version`, `grok models` — local — 2026-12-01 — raw: `.orchestrate/raw/t2/grok.log`.
- [S4] `cursor-agent --version`, `--help`, `--list-models` — local — 2026-12-01 — raw: `.orchestrate/raw/t2/cursor.log`, `cursor-models.log`.
- [S5] `opencode models --refresh`, `opencode models`, `opencode models --verbose` — local — 2026-12-01 — raw: `.orchestrate/raw/t2/oc-models.log`, `oc-verbose.log`, `oc-summary.tsv`. Re-run after each refresh.
- [S6] `agy --version`, `agy models`; `kimi --version/--help/provider list`; `hermes --version/--help` — local — 2026-12-01 — raw: `agy.log`, `agy-models.log`, `kimi.log`, `hermes.log`.
- [S7] Claude Code model configuration — https://code.claude.com/docs/en/model-config.md — accessed 2026-12-01 — aliases, effort levels, defaults [V]; raw: `.orchestrate/raw/t2/model-config.md`. Re-check when a Claude model ships.
- [S8] Grok Build models & pricing — https://docs.grok.com/build/agents-window/models-and-pricing — accessed 2026-12-01 (page "Last updated: November 23, 2026") — plans, Composer 2.5 and Grok 4.x rates, third-party list prices [V]. Re-check weekly.
- [S9] Grok Build available models — `docs/research/model-selection/refresh-2026-12-01/grok-build-docs/agents-window-help-models-and-usage-available-models.md` — fetched 2026-12-01 — plan gating, router pool [V].
- [S10] Prior-lane CLI probe — `docs/research/model-selection/refresh-2026-12-01/02-cli-catalogs.md` — earlier 2026-12-01 — registry cost-index and effort table for Claude, grok/cursor-agent states before fix [L]; superseded where this file differs.
