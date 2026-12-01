# Lane 5 — Reddit and Hacker News practitioner reports (Google / Gemini 4 scope), accessed 2026-12-01

Grade is [P] unless stated. HN numbers are Algolia `points | comments` read 2026-12-01. Quotes ≤25 words.
Sample sizes are small: single commenters, mostly self-selected HN readers. Many commenters are Claude- or Codex-primary and say so.

## Summary

**Changes vs catalog.** Catalog has no Gemini 4 rows. Evidence below suggests: (1) Neon is the only Gemini 4 model practitioners call "Opus-class"; (2) Hydrogen is the cheap agentic-coding tier and beats 3.8 Flash at agentic coding but costs more; (3) Argon and Carbon draw mixed to negative coding reports; (4) Gemini models in general are described as over-optimistic self-reviewers; (5) Antigravity quota accounting is a live risk (custom agents reportedly 4x). Unchanged: nobody in this lane displaces Opus 5.5 as the reviewer/architect pick. Opus 5.5, Fable 5.2, Astra and Sol 6.x appear in comparisons only as incumbents; I did not re-check their rows.

- **Neon (released 2026-11-18)**: most-discussed. Consensus "roughly Opus 5.5 on benchmarks, faster, cheaper than Fable"; contested whether it matches Opus 5.5 in feel. Reported weakness: stops early on under-specified tasks ("gold plating"), so it suits delegated, well-specified work, not scope decisions. [P]
- **Carbon (2026-10-28 announce, available ~2026-11-10)**: slow (~46 tok/s on OpenRouter vs Neon ~127), verbose, garbled visible reasoning; one agent-battle benchmark ranks Argon worst; one user reports a big win on inference-engine tuning. Contested. [P]
- **Hydrogen (2026-11-12)**: "cheap one for straightforward tasks"; r/GeminiAI snippet says it beats 3.8 Flash at agentic coding but is 5x pricier for marginal gain. Orchestrator = Carbon plans read-only, Hydrogen executes, hands back on friction (vendor text quoted by a commenter). No practitioner report of Orchestrator in production found. [P]
- **3.8 / 3.7 / 3.6 Flash**: fast and cheap prototyping/grunt-work model; split between "excellent, put Gemini back on the radar" and "overcooked on agentic coding", "benchmaxxed". Sol writes better production code. [P]
- **Review role**: two users independently say Gemini reviewing its own context-poisoned work is over-optimistic; fix is a fresh-context subagent plus adversarial review. [P]
- **Reddit coverage is thin** (see Gaps): RSS was blocked from this IP, so Reddit evidence is search-snippet only.

## Findings

### Consensus vs contested

| Claim | Status | Evidence |
|---|---|---|
| Opus 5.5 remains the practitioner reference for feel/reliability; Gemini 4 is "near" it at best | Consensus on HN (Claude-heavy sample) | impulser_, ehsankia, aenis, pjankiewicz in Neon thread [P] |
| Neon is faster and cheaper than Carbon/Fable at similar benchmark level | Consensus | seizethecheese (127 vs 46 tok/s, OpenRouter, 2026-11-18); onlyrealcuzzo (vals.ai, "about 2x more expensive than Sol 6.2") [P] |
| Neon matches Opus 5.5 in practice | Contested | jolt42 "Neon is so much better for me" (2026-11-30) vs impulser_ "just don't seem as good as Opus 5.5" [P] |
| Carbon is a good coding/agentic model | Contested | jaykru positive; jorl17, aenis negative on reasoning noise and cost; seizethecheese ranks Argon worst in agent-duel [P] |
| Flash 3.x is good for grunt work | Consensus (with caveat: not production code) | artdigital, mattlondon, ipsod, p_l vs refulgentis [P] |
| Gemini hallucinates heavily | Contested | mjburgess "very high hallucination rates" vs mattlondon/applicative citing Artificial Analysis Omniscience (not opened by me) [P/U] |
| Gemini self-review is over-optimistic | Two independent reports | p_l 2026-11-13; fuussssip 2026-11-12 (models "optimistic about their capabilities") [P] |
| Antigravity custom agents consume 4x quota | Unverified; reported by one user, not documented | nhinck3 could not find a second source [U] |

### Per model

**Gemini 4 Neon** — best role per practitioners: delegated implementation with a clear spec; candidate planner where Opus 5.5 is unavailable. Not: scope setting.
- Strengths: fast, cheap vs Fable; "communicates like a human"; vals.ai positions it just under Fable and slightly above Opus 5.5 (onlyrealcuzzo, quoting a vals.ai comparison I did not open).
- Weakness: early stop / gold plating on under-specified tasks. aenis: "It's a good model for delegating work to, but not deciding the detailed scope." [P]
- Threads: https://news.ycombinator.com/item?id=50552424 (1072 | 771, 2026-11-18); https://news.ycombinator.com/item?id=50554374 (259 | 82, 2026-11-19, Agent Duel projects Opus-5.5 parity from its own leaderboard, a self-interested source); https://news.ycombinator.com/item?id=50568130 (378 | 249, 2026-11-19, "Models Engineering Index" #1, third-party site, not checked).
- Access: mrbungie reports student accounts cannot use these models; _delirium (2026-11-18) says on the $20 tier Argon was removed from web/app but stays in Antigravity and Carbon is $100 tier only. Contradicts the vendor doc's Neon/Pro-Ultra statement only partially; check Antigravity plan gating before relying on it.
- Reddit snippet (no date, search description only): r/google_antigravity "Gemini 4 Neon builds on Gemini 4 Hydrogen with deeper reasoning. It brings quality close to Gemini 4 Carbon…" — this is quoted vendor text, not a practitioner report. https://www.reddit.com/r/google_antigravity/comments/1xzpyzk/google_just_released_gemini_4_neon_nearcarbon/

**Gemini 4 Carbon** — Long-horizon/planner in Orchestrator; poor interactive model.
- aenis: Argon and Carbon "discovering the world on first principles" on a multi-day soldier-simulation task; competent result, "a metric ton of tokens", few days (2026-11-18).
- jorl17 (2026-11-18): visible reasoning loops and misreads simple SSH request; others reply thoughts are summaries and unreliable evidence.
- seizethecheese: Carbon "way too slow" and verbose; 46 tok/s on OpenRouter (2026-11-18).
- jaykru (positive): Carbon "more than 10x'd the prefill and doubled the decode" in a tinygrad inference-engine tuning job where Astra and Sol made no progress (2026-11-18). One user, one task.
- declanjackson (2026-11-18): Carbon positioned as the "long horizon" model; scores lower than Neon on overall AA index but higher on research-scale evals (CritPt) — his reading of Artificial Analysis, not checked by me.
- Threads: https://news.ycombinator.com/item?id=50276792 (1019 | 803, 2026-10-28); https://news.ycombinator.com/item?id=50541790 (288 | 140, "Why is Carbon taking so long", 2026-11-18, mostly off-topic); AA article https://news.ycombinator.com/item?id=50288019 (339 | 248).
- Availability complaint: announced 2026-10-28, Topfi: "Three weeks from announcement to accessible for paying customers"; HN item 50442303 "now available" 2026-11-10.

**Gemini 4 Argon** (announced 2026-09-30, general availability 2026-10-20 per HN 50168983) — mixed.
- SwellJoe (2026-10-28): "stops and waits for confirmations far more often"; thorough, "still lagging Opus 5.5". Most generous $20-plan limits: "2x-3x faster consumption using Codex+Astra vs. Antigravity+Argon". Claim from one user in Oct; the 4x custom-agent report from 2026-11-29 may have changed this.
- seizethecheese (2026-10-28): Argon "really bad", worst in an agent-duel ranking; DeepSeek Flash, Muse Wonder, Grok above it; top Opus 5.5 then Fable. Source is the benchmark author's own leaderboard (https://github.com/bottomless/agent-duel).
- nater5000: "pretty good model", good value at intro price, sticks with Opus 5.5.
- vintermann: Argon better than competitors on historical handwriting transcription; failure modes listed (non-coding, vision/OCR-adjacent, one user) (2026-11-18).
- Reddit snippets: "finally usable in agentic scenarios unlike the Gemini 2.5/3 series (except for 3.8 Flash of course)" (r/GeminiAI https://www.reddit.com/r/GeminiAI/comments/1x7n28r/gemini_4_argon_is_fascinating/); "Using Argon in Gemini and you only get 5 minutes of it" (r/GeminiAI https://www.reddit.com/r/GeminiAI/comments/1xkmll9/gemini_38_flash_low_vs_med_vs_high/). Search descriptions only; scores, comment counts, dates unknown.
- HN: https://news.ycombinator.com/item?id=49913571 (1705 | 1199, 2026-09-30); cmrdporcupine's pattern prediction "it's smart as hell but completely inept at tool use and coding" is opinion, not measurement.

**Gemini 4 Hydrogen** (2026-11-12) — cheap executor.
- elxr: "Hydrogen is the cheap one for straightforward tasks." p_l: initial experience "looks great too" (not much played).
- r/GeminiAI snippet: "Positives: kicks 3.8 Flash's ass at agentic coding. Negatives: 5x more expensive than 3.8 Flash for marginal (if any at all) improvement" https://www.reddit.com/r/GeminiAI/comments/1xujth6/introducing_gemini_4_hydrogen/ (snippet only; date unknown).
- Threads: https://news.ycombinator.com/item?id=50471431 (576 | 356); https://news.ycombinator.com/item?id=50472260 (509 | 165, Hydrogen and Orchestrator).

**Antigravity Orchestrator (Carbon planner + Hydrogen executor)** — no real-world reports found; only the vendor text quoted by cloverich: Carbon "can start in a read-only phase… Hydrogen could then take over to write edits… hand back to Carbon". fuussssip is "nervous to delegate that authority to a model" and picks subagent models manually. p_l runs agy loops with adversarial review catching Flash hallucinations. https://news.ycombinator.com/item?id=50472260. Cost caveat: jeremyjjj and vegardx discuss advisor-mode whole-context resend billed at cache-input price; both guess, neither sourced.

**Gemini 3.8 / 3.7 / 3.6 Flash** — fast, cheap, prototyping.
- ipsod (2026-09-02): "Flash 3.7 high was ~9.4x faster than Luna High. But… Sol crushes Flash 3.7 at writing code in a codebase of any size beyond 'tiny'."
- refulgentis (2026-09-02): 3.8 "really addled", "overcooked on agentic coding yet not good at it" — one user, anecdote of "Hi" producing a 4-panel app.
- mattlondon: 3.8 Flash top on deepswe.datacurve.ai and AA score 59, "same as Opus 5 medium" (his claim; vendor/benchmark page not opened by me [U]).
- artdigital (2026-11-12): Flash 3.7/3.8 "excellent", used for simple implementations and grunt work.
- bisonbear (2026-08-13): 3.7 Flash priced vs Terra and Grok 4.6 looks poor on list price; mdasen counters with AA cost-to-run $485 vs $1,068 (AA figures as quoted, not checked). 3.7 Flash introductory price quoted by spelk: $0.75 / $3.75 per 1M until December 2026 — quoted from vendor text via a comment; this matters because it ends this month [V via P, verify].
- Threads: https://news.ycombinator.com/item?id=49537553 (1160 | 669, 2026-09-02); https://news.ycombinator.com/item?id=49289112 (968 | 495, 2026-08-13); https://news.ycombinator.com/item?id=48993414 (760 | 576, 2026-07-21).

**Gemini 3.1 Pro** — no practitioner report after 2026-10-02 found; WarmWash calls Neon "the long awaited successor to 3.1 pro". Nothing to move.

**Harness / quota (Antigravity)**
- https://news.ycombinator.com/item?id=50686688 (663 | 321, 2026-11-29): GitHub issue google-antigravity/antigravity-cli#1890, custom agent via ACP reported at 4x quota per token; the issue text says "This is intentional, not a regression" (dpkirchner). Second source not found.
- https://news.ycombinator.com/item?id=49548452 (338 | 220, 2026-09-03) third-party tools can get a Google account suspended (title as submitted; not read). Relevant to driving agy from another orchestrator.
- https://news.ycombinator.com/item?id=48196867 Gemini CLI stops June 18 2026 in favour of Antigravity CLI (title only).

### Where Reddit and HN disagree
Only one comparable pair: Hydrogen. The r/GeminiAI snippet is positive on quality, negative on price; HN has no Hydrogen coding report. Reddit snippets lean more positive about Argon in agentic use than HN's Claude-heavy threads. Not a measured disagreement: Reddit sample is four snippets.

## Queries

HN Algolia, `tags=story`, `created_at_i>1759363200` (2025-10-02), 15 hits each, 2026-12-01: gemini 4 (15) · gemini 4 neon (15) · gemini 4 carbon (15) · gemini 4 hydrogen (15) · gemini 4 argon (15) · gemini 3.8 flash (15) · gemini 3.7 flash (13) · gemini 3.6 flash (14) · gemini 3.1 pro (15) · antigravity (15) · antigravity orchestrator (14) · gemini cli (15) · gemini 4 coding (15) · gemini 4 benchmark (15). Comments read for: 50552424, 50276792, 50472260, 50471431, 49913571, 50554374, 50686688, 49537553, 49289112, 48993414, 50541790, 50568130, 50560575; read by keyword filter and top-subtree sampling, not exhaustively.

Reddit RSS (`search.rss`, www and old hosts): about 8 requests; every one returned 404, 429 or 302 (see Gaps). Zero entries retrieved.
Firecrawl web search restricted to reddit.com: 3 calls attempted; 1 returned 10 result snippets (query "Gemini 3.8 Flash Gemini 4 Carbon Argon agentic coding"); 2 were denied by the session's permission classifier and were not retried.

## Candidates

| name | link | why it ranked | grade |
|---|---|---|---|
| Gemini 4 Neon | HN 50552424 | most discussed, Opus-class claim | [P] |
| Gemini 4 Hydrogen / Orchestrator | HN 50472260 | cheap executor, planner/executor design | [P] |
| Gemini 4 Carbon | HN 50276792 | long-horizon planner, slow | [P] |
| Gemini 3.8 Flash | HN 49537553 | cheap prototyping tier | [P] |
| Gemini 4 Argon | HN 49913571 | earlier tier, mixed | [P] |
| Agent Duel leaderboard | https://github.com/bottomless/agent-duel | independent-ish head-to-head, author-run | [P/U] |

## Dissent

- Opus 5.5 primacy comes from a Claude-heavy HN sample; aenis states the bias ("I am biased; i mainly use the anthropic models") and ravikapoor101 reports the opposite experience with OpenAI vs Anthropic (2026-11-19).
- Gemini "benchmaxxed": js4ever, zuzululu, satvikpendem versus AA Omniscience hallucination defenders (mattlondon, applicative). Both sides cite benchmarks or unshared experience.
- Fable 5.2 vs Opus 5.5: jwpapi and ehsankia say Opus 5.5 (medium) is better value or equal; nicoburns says Fable is "significantly smarter on hard tasks". Does not move a Google pick but bears on the architect row.

## Watchlist

- "Helix" (rumored smaller Gemini 4) and "Krypton" (rumored Fable-level) — HN rumor only (WarmWash, sambejk, 2026-11-18/19) [U].
- Gemini 4 Neon "Models Engineering Index" #1 (https://git-aarvin.github.io/mei/) — unknown benchmark, not opened [U].

## Gaps

1. **Reddit RSS blocked from this IP on 2026-12-01.** `search.rss` returned 404 with `x-ratelimit-remaining: 0.0`, `x-ratelimit-reset: ~45`, then 429 on `.rss`; `old.reddit.com` returned 302. The prior-session note said RSS answered 200 on 2026-09-30. One retry round after 60-75s sleeps failed identically, so I stopped. r/google_antigravity also returned 404 (may be private or banned). Subreddits r/ClaudeAI, r/ClaudeCode, r/codex, r/OpenAI, r/ChatGPTCoding, r/cursor, r/LocalLLaMA, r/singularity, r/Bard, r/kimi, r/grok are unread. Another lane or a later run with a different network should retry.
2. Reddit snippets come from Firecrawl search results, which departs from the brief's "Reddit only via search.rss". Threads were not opened; no scores or comment counts; dates unknown.
3. Only one Firecrawl call of three succeeded; two were denied by the permission classifier. I did not work around it.
4. HN comment reading used keyword filters and top-subtree samples, so quiet but useful comments may be missed. Vision/computer-use for Gemini 4: no practitioner reports found beyond vintermann's handwriting note. No report of Antigravity Orchestrator on a real project. No Neon-vs-Hydrogen head-to-head from users.
5. No numbers here are first-party; Artificial Analysis, vals.ai, deepswe.datacurve.ai and Agent Duel figures are relayed by commenters and were not opened.

## Sources

[S1] HN Algolia API — https://hn.algolia.com/api/v1/search and /api/v1/items/<id> — accessed 2026-12-01 — story lists and comment trees for the threads above — reliable for text/dates/points; re-run when a new model ships.
[S2] HN threads — https://news.ycombinator.com/item?id=50552424 · 50276792 · 50472260 · 50471431 · 49913571 · 50554374 · 50686688 · 49537553 · 49289112 · 48993414 · 50541790 · 50568130 · 50560575 — accessed 2026-12-01.
[S3] Firecrawl search (reddit.com filter) — query "Gemini 3.8 Flash Gemini 4 Carbon Argon agentic coding" — accessed 2026-12-01 — ten Reddit URLs with descriptions: r/GeminiAI 1xujth6, 1xhw48g, 1xkmll9, 1x7n28r, 1xicuux; r/google_antigravity 1xzpyzk, 1x539fq; r/machinelearningnews 1xhvdeu — snippet-only, unverified.
[S4] Reddit RSS probes — https://www.reddit.com/r/ClaudeAI/search.rss — 404/429 on 2026-12-01 — recheck whenever running this lane.
