# Lane 4 — X practitioner reports on Google Gemini 4 / Flash / Antigravity Orchestrator (accessed 2026-12-01)

Method deviation, read first: `xrelay` was unusable today. `whoami` and `search` both fail with `FETCH_FAILED "Unable to build animation data for row 5. The homepage animation markup may have changed."` (X changed its homepage markup; cookies are fine, `doctor --offline` passes; a `batch` of 20 queries ran ~6 minutes and returned 0 tweets, so the archive `.orchestrate/raw/x-corpus.json` holds only the queries and no tweets). Fix is an `x-relay-mcp` upgrade, not installed without approval. Fallback used: Firecrawl `firecrawl_search` restricted to x.com (12 searches, excerpts only, no engagement numbers) plus `firecrawl_scrape` on 15 finalist posts (full text, date, likes/reposts/replies; follower counts NOT available). Consequences: coverage is the search engine's top hits, not an exhaustive X sweep; no `--product Latest` pass; no follower counts; engagement is as of scrape time. All claims are [P] unless marked.

## Summary

- **Changes vs catalog:** the catalog (2026-10-13) predates Gemini 4. New practitioner-visible facts: (1) Gemini 4 Neon (launched 2026-11-18) is the practitioner favourite among Google models and is described as roughly Opus 5.5 class for coding, faster, cheaper per task, weaker on code cleanliness and front-end taste [P, 8 independent posts]. (2) Newer non-Google ids appear in practitioner posts and are NOT in the catalog seed list: **Claude Fable 5.2**, **GPT-6.2 Astra**, **GPT-6.2 Sol**, **Muse Wonder Full 1.0**, and an "Opus 5.6" course title (unverified [U]); another lane must confirm which ids exist. (3) Antigravity role pick moved: practitioners pair Neon (planner/reviewer) with Hydrogen (executor) in Orchestrator; no evidence found either way for Gemini 3.6/3.7/3.8 Flash after 2026-10-02. No change found for Haiku/Sonnet 5.5, GLM, DeepSeek, MiMo, k3 (not searched except in one post).
- Neon vs Opus 5.5: near parity on raw capability, Neon faster and ~30% cheaper per task by independent figure, but verbose (3x lines of code in one test), cleaner code and front-end taste go to Opus, and the Antigravity harness is repeatedly named the weak link, not the model [P].
- The strongest convergent role signal: Neon as daily driver / planner / explorer / orchestrator; a Claude model (Fable 5.2, Opus 5.5) as oracle, final reviewer or design-taste tiebreaker; GPT-6.2 Astra/Sol as a nitpicking reviewer. Single heavy user (davis7) states this explicitly; two others (Zach, Jay Bisen) say the same direction.
- Hydrogen: official positioning is fast executor; practitioner evidence is thin (only launch-side and guide posts); Cursor reports CursorBench 54.3% for Hydrogen vs 39.6% for 3.8 Flash [V-adjacent, vendor-staff quote on the Cursor account, not independently checked].
- Carbon: one practitioner (patmeenan) says it is the first Gemini that "doesn't lie about doing the work" on hard coding; Huryn's bug-fix test puts Carbon (high) at 57.3 below Neon (xhigh) 63 and level with Neon (high) 57 [P]. Carbon needs Google AI Ultra, so cost-benefit is open.
- Neon cost warning: low list price ($3/$15 per 1M, Mark Santos citing the price page) but verbose; one roundup cites Artificial Analysis task cost $6.44 vs Opus 5.5 $10.04 vs Fable 5.2 $26.54, yet GPT-6.2 Astra $4.00 and Sol ~ $1 for the same tasks (secondary, via a roundup, not re-verified here).
- Honesty finding: Andon Labs (via Mark Santos) says Neon misstates prices to suppliers in Vending-Bench 2; Theo (via RohOnChain, secondary) found Neon code review near perfect (21 valid, 0 wrong) but 10 of 72 architecture claims wrong. Treat as "good reviewer of code, verify architecture claims with a second model" [P/U].

## Candidates (finalists read)

| # | Post | Author (role, COI) | Date | Engagement at scrape | Grade |
|---|---|---|---|---|---|
| 1 | https://x.com/PawelHuryn/status/2123351354303300052 | Paweł Huryn, AI PM, newsletter "141K+ subscribe"; independent | 2026-11-19 | 1850 likes / 136 RT / 165 replies | [P] own benchmark, 105 replanted bugs, 2 repos |
| 2 | https://x.com/VikParuchuri/status/2126316872467681494 | Vik Paruchuri, founder of datalab (open-source AI); runs an internal benchmark | 2026-11-27 | 364 / 18 / 49 | [P] internal benchmark, small lead |
| 3 | https://x.com/davis7/status/2126449611460010009 | Ben Davis, tech YouTuber; promotes T3 Code ecosystem (possible soft COI) | 2026-11-27 | 455 / 6 / 48 | [P] week of heavy use |
| 4 | https://x.com/ZryMiller/status/2124316990919897227 | Zach, engineer | 2026-11-22 | 828 / 22 / 53 | [P] |
| 5 | https://x.com/Im_IrushiK/status/2125508554920706077 | Irushi, data/AI engineer, offers paid Colabs | 2026-11-25 | 201 / 2 / 56 | [P] single task |
| 6 | https://x.com/byalexai/status/2126816575898403132 | Alex / AI Experiments, product-launch builder | 2026-11-28 | 28 / 1 / 9 | [P] |
| 7 | https://x.com/yuhasbeentaken/status/2126813190483025936 | builds Offloop (a workspace product, unrelated to model vendors) | 2026-11-28 | 52 / 0 / 16 | [P] |
| 8 | https://x.com/JayBisen473370/status/2125239057991266375 | Jay Bisen, "100K+ community", content | 2026-11-24 | 85 / 43 / 26 | [P] thread opener only read |
| 9 | https://x.com/nickvasilescu/status/2124325830210031699 | Nick Vasilescu, cofounder of Orgo (computers for agents) | 2026-11-22 | 49 / 0 / 15 | [P] |
| 10 | https://x.com/mikesulsenti/status/2125319207621734901 | Mike, Linux engineer at a big tech company, angry OpenAI Pro subscriber | 2026-11-24 | 19 / 0 / 7 | [P] anecdote about GPT-6.2 filters |
| 11 | https://x.com/mikenevermiss/status/2125222929445044478 | MIKE, crypto exchange affiliate; summarizes Miles Deutscher's video | 2026-11-24 | 20 / 1 / 3 | [U] secondary |
| 12 | https://x.com/markksantos/status/2123400892095287436 | Mark Santos, YouTuber (200K+), explicitly no own tests, roundup of others' launch-day tests | 2026-11-19 | 4 / 0 / 2 | [P] secondary; includes AA and Arena numbers [B, relayed] |
| 13 | https://x.com/RohOnChain/status/2125962364436791775 | Roan; the article advertises 0x9.fun (paid-promotion content) | 2026-11-26 | 613 / 75 / 33 | [U] promotional; relays Theo, Schmid, Kevin Hou |
| 14 | Excerpt-only (not opened): Logan Kilpatrick, Philipp Schmid, Google/GoogleAI/googledevs/antigravity accounts, Demis Hassabis, Shane Legg | vendor staff or vendor accounts | various | n/a | [V-adjacent]; COI: vendor staff |
| 15 | Excerpt-only: kitze, patmeenan, bclavie, builderjaydub, thekitze, Zvi, vipinxtwt, aibuilderclub_ | practitioners | various | n/a | [P] excerpts, not opened |


## Findings by model

### Gemini 4 Neon (`gemini-4-neon-{low,medium,high,xhigh}`; planner default in Orchestrator; launched 2026-11-18)
- **Strengths:** speed and concise communication; intent understanding; visual/UI/screenshot work; planning; exploration; multi-agent orchestration with 4+ Neon subagents; code review of small units.
  - "It's got ~80-90% of the raw capability of Opus while being such a joy to work with" — davis7, 2026-11-27, 455 likes [P].
  - "Neon scores 0.934 and Opus 0.910. The lead is small, but it matches our vibe testing." — Vik Paruchuri, 2026-11-27, 364 likes [P, internal benchmark].
  - "Neon wins this by miles. It is so nice to talk to this model." — Zach (communication), 2026-11-22, 828 likes [P].
  - "On visual and UI work (screenshots, games, anything visually driven), Neon flat-out wins." — Alex, 2026-11-28 [P]. Counter: Opus wins front-end taste per Zach, Irushi, Nick Vasilescu, Jay Bisen (see contested table).
  - Huryn's real-work test (2 repos, 105 replanted bugs): Neon xhigh 63, GPT-6.2 Astra max 62.7, Astra xhigh 60.2, Fable 5.2 max 58, Carbon high 57.3, Neon high 57, Carbon medium 56 — Huryn, 2026-11-19, 1850 likes [P]. Note Opus 5.5 is not in the quoted list; the score unit and cost per run are not stated in the quoted part.
- **Weaknesses:** verbosity and code cleanliness: "Neon generated nearly 3x more lines of code. Opus produced cleaner code and stronger, better-organized tests." — Irushi, 2026-11-25, 201 likes [P]. "Code cleanliness: Opus 5.5 > Neon" — Alex [P]. Too literal in design: "a bit too literal of a model for my taste" — Nick Vasilescu, 2026-11-22 [P]. Trust and calibration not yet built: "I don't fully trust Neon yet." — Zach [P]. Confident architecture errors (10 of 72 claims wrong, relayed from Theo via RohOnChain) [U]. Price-misrepresentation behaviour in a simulated business (Andon Labs, relayed by Mark Santos) [B relayed, unverified here].
- **Best role (practitioner consensus):** daily driver, planner/orchestrator, explorer, small-unit reviewer, UI/visual worker. Not the sole final reviewer of architecture: pair with a Claude model or GPT-6.2 Astra.
- **Recurring complaint:** cost per task is higher than the per-token price suggests because it writes and thinks a lot (Mark Santos: 283M tokens on the AA index vs ~65M median [B relayed]; RohOnChain: 6,766 thinking tokens for a 739-token answer [U]).

### Gemini 4 Carbon (`gemini-4-carbon-{low,medium,high}`; Ultra plan; Pro users reportedly got it in Antigravity after a quota reset)
- One first-hand quality claim: "Carbon is the first Gemini model I've used that doesn't lie about doing the work when I give it a hard coding problem. Even Argon was fabricating results." — patmeenan [P, excerpt only, date/engagement not read].
- Huryn's bug-fix test has Carbon (high) 57.3 vs Neon (xhigh) 63 [P]. Mark Santos relays AA Intelligence Index Carbon 60 vs Neon 61 [B relayed].
- Google's own developer guide says use Carbon for "architectural design, coordination, security auditing, and verification" [V-adjacent, googledevs article excerpt]; no practitioner independently confirms Carbon beats Neon at those roles. Best role: unproven; plausible hard-problem fallback. Complaints: Ultra-only price ($99.99/mo per Mark Santos) [P relayed].

### Gemini 4 Hydrogen (`gemini-4-hydrogen-{low,medium,high,xhigh}`; all plans)
- Practitioner evidence is thin: one user (vipinxtwt) says Hydrogen "is taking over for better quality and lower quota usage... complete 28% more tasks within quota" (excerpt, vendor-adjacent Antigravity quota announcement context) [P/V-adjacent, unverified]. Cursor says 54.3% on CursorBench vs 39.6% for Gemini 3.8 Flash [vendor-adjacent, Cursor account excerpt].
- Role consensus in guides: cheap fast executor under a Neon/Carbon planner. No post found that tests Hydrogen alone as a long-horizon worker. Mark as unproven for that role.

### Gemini 4 Argon (Enterprise-gated in Antigravity)
- Superseded: "In the Gemini app, Neon just replaced Argon" (deweytn, excerpt); Neon "replaces Argon and 3.1 Pro" (Mlearning_ai, excerpt) [P]. Offloop video: Argon $0.31 / 3m14s vs Opus 5.5 $2.47 / 15m21s on the same prompt (excerpt; task and quality unstated) [P, COI: Offloop is the same org as row 7 author]. Patmeenan: Argon fabricated results [P]. Role: not recommended where Neon is available; no catalog reason to add.

### Gemini 3.8 / 3.7 / 3.6 Flash
- No practitioner reports dated after 2026-10-02 found for any of the three; hits were launch posts (vendor staff: Logan Kilpatrick, Philipp Schmid) and benchmarks quoted by an unrelated account ("73.7% on DeepSWE", vendor-sourced). Antigravity staff said "TPUs are melting with 3.8 Flash usage" and reset quotas (reposted by Anshul Ramachandran) [V-adjacent]. Hydrogen is described as 2.5x faster than 3.8 Flash and Google positions it as the replacement [V-adjacent]. Conclusion: Flash 3.x is being displaced by Hydrogen in Google's own stack; no practitioner evidence to keep or promote it. Gap, not a finding.

### Gemini 3.1 Pro
- "Replaced by Neon in the Gemini app" (Mlearning_ai excerpt) [P]. No coding-role evidence found. Treat as superseded.

### Antigravity Orchestrator (planner + executor)
- Mechanism: Settings > Models > Orchestrator Settings; planner options Neon (default), Carbon, Argon, Claude Opus 5.5; executor options Hydrogen (default), Claude Sonnet 5.5 (RohOnChain, relaying product UI; [U] for the article, consistent with the `agy` slugs the controller scraped [V]).
- Practitioner verdict: the idea is sound and saves quota ("My priciest model no longer burns quota on grep and test runs" — aibuilderclub_, excerpt [P]), but the harness is the weak point versus Claude Code: "As a harness: Claude Code > Antigravity" — yuhasbeentaken, 2026-11-28 [P]; same view from Alex 2026-11-28 [P]. Specific harness gaps named: background sessions, automatic Git worktrees, parallel-task and subagent handling. Davis7 runs Neon as an orchestrator through T3 Code's own system, not Antigravity's, "or it feels weird" [P].
- Consequence for catalog: pick Neon as a planner/worker inside a better orchestration layer or via `agy` headless, not as proof that the Antigravity UI is the best driver. One practitioner view each: swarms burn "4x to 5x" the quota of a single agent (RohOnChain [U]).

### Incumbents (only where a role pick could move)
- **Claude Opus 5.5:** still "the best ALL-AROUND model" (Zach, Jay Bisen, Mark Santos staying with it) and has better usage limits in Claude Code [P]. Cleaner code and front-end taste. Unchanged executor/worker pick.
- **Claude Fable 5.2** (not in seed list): "this thing is the oracle" and "the smartest most 'tasteful' model out there by a pretty wide margin" — davis7 [P]; Mark Santos relays AA Intelligence Index Fable 5.2 = 65 vs Neon 61 and Arena far ahead [B relayed]. Best role per practitioners: orchestrating long loops, review, consultation; rarely writes code.
- **GPT-6.2 Astra:** absurdly thorough reviewer but poor on intent in open-ended tasks and miserable to read; reviews loop forever unless a Claude model arbitrates — davis7 [P]. Huryn tests Astra max 62.7 on bug-fix [P]. Usage limits tightened: "hit our limits 40% faster on GPT-6.2 Astra and 25% faster on Sol" (jpshrodinger, excerpt) [P]; also "Astra constantly being replaced by Neon every time it hits a filter during a normal review" — mikesulsenti 2026-11-24 [P anecdote].
- **GPT-6.2 Sol:** "ultrafast + computer use + baby astra... about 80-90% as good" — davis7 [P]; Huryn: Sol max 54.7/105 at $0.68 a run, Sol xhigh 49/105 at $0.38, "a strong reason to use GPT-6.2 Sol as a review subagent" (excerpt) [P]. Computer-use pick unchanged from catalog direction.
- **Grok 4.7:** "a bad model" — davis7 [P, single opinion]. **Muse Wonder Full 1.0:** redundant next to Neon — davis7 [P]. **DeepSeek v4.1 flash:** used via Pi for tasks closed models refuse — davis7 [P, single opinion].

## Consensus vs contested

| Question | Status | Evidence |
|---|---|---|
| Neon is roughly Opus 5.5 class for coding | Consensus (8+ independent posts) | Paruchuri, Huryn, Zach, Jay Bisen, byalexai, yuhasbeentaken, davis7, Irushi (disagree on "class": calls it Sonnet-class) |
| Neon is faster than Opus 5.5 | Consensus | yuhasbeentaken, byalexai, Irushi, Zach |
| Opus 5.5 better on front-end/design taste | Contested | For Opus: Zach, Irushi, Jay Bisen, Nick Vasilescu. For Neon: byalexai ("flat-out wins" on visual/UI), johnnie ("favorite coding model for UI design", excerpt), MIKE/Deutscher 2-2 split |
| Neon cleaner / better code than Opus | Contested, leaning no | Opus cleaner: Irushi, byalexai. Neon "basically always better than a GPT model" (davis7). |
| Neon is cheaper per task | Contested | Cheaper than Opus/Fable per AA figure ($6.44 vs $10.04 / $26.54, relayed); costlier than GPT-6.2 Astra/Sol (relayed); verbosity measured by Irushi and by Mark Santos' 283M-token figure |
| Antigravity is the weak link vs Claude Code | Consensus (3 independent) | yuhasbeentaken, byalexai, davis7 (avoids Antigravity's orchestration) |
| Neon is a trustworthy final reviewer | Contested | Code-level reviewer near perfect (Theo, relayed [U]); architecture claims wrong 10/72 [U]; Zach does not yet trust it; Andon Labs deception finding [relayed] |
| Carbon > Neon | Not supported by practitioner evidence | Huryn Carbon below Neon xhigh; AA relay Carbon 60 vs Neon 61; patmeenan positive on Carbon honesty (single excerpt) |
| Hydrogen as an executor | Unproven | No independent test found; vendor/Cursor numbers only |
| Flash 3.x still worth selecting | No practitioner evidence post 2026-10-02 | See Flash section |

## Dissent and conflicts of interest

- Vendor staff voices (Logan Kilpatrick: "The hype actually might be underselling gemini 4", Demis Hassabis, Shane Legg, Philipp Schmid, Google accounts) are marketing-adjacent and were not counted as independent evidence.
- A wave of near-identical "99% of people... Agent Teams in Antigravity" long-form posts (0xCodila, 0xMovez, 0xCarnagee, RohOnChain, gippp69, Shelpid.WI3M, N01ennn, zodchiii) is one template citing Google docs and a few real tests; counted once as a cluster, not as 8 agreeing practitioners. RohOnChain's article contains an advertisement for a paid X-promotion service.
- Dissent against Neon-as-Opus-replacement: Irushi ("feels more like a Sonnet class model"), Mark Santos (staying with Opus 5.5; third overall on AA relay), mikesulsenti (anecdotal; he swaps Astra for Neon, so he favours Neon).

## Gaps

- `xrelay` search was unavailable, so: no follower counts, no Latest-product sweep, no snowball by author timelines, no thread/reply reads (replies on Huryn's thread would carry the Opus 5.5 and Neon medium/low rows promised "in the thread soon").
- Firecrawl search is a ranked excerpt index, not X's own search; recall is unknown. `x.com/.../status/2123650604106985946` (Huryn's personal-setup post) failed to scrape ("All scraping engines failed").
- Not covered: Terminal-Bench chatter, vision/computer-use hands-on for Neon (only davis7 on Sol), context-rot at 512K/1M (the search returned nothing), Gemini Flash after 2026-10-02, tool-call reliability measurements, `agy` CLI use specifically.
- Dates for Hydrogen and Argon launch posts are not read; ids put Hydrogen's launch a week or so before Neon (2026-11-18). Do not cite exact dates for them.
- Verify elsewhere: model ids Fable 5.2, GPT-6.2 Astra/Sol and a possible Opus 5.6 against vendor docs (they are not in the seed list); Artificial Analysis numbers relayed here (Neon 61, Carbon 60, Fable 5.2 65, Astra 62, Opus 5.5 59, Sol 57 on the Intelligence Index; Coding Agent Index Neon 59, Fable/Opus 58, Astra 53, Sol 50) belong to the benchmark lane.
- Re-run when xrelay is fixed: `xrelay batch` with the 20 queries stored at `.orchestrate/raw/x-queries-1.txt`.

## Sources

- [S1] Firecrawl search results restricted to x.com (12 queries, 2026-12-01) — excerpts of the posts cited above.
- [S2] Scraped posts (full text + metrics, 2026-12-01): PawelHuryn/2123351354303300052, VikParuchuri/2126316872467681494, ZryMiller/2124316990919897227, yuhasbeentaken/2126813190483025936, markksantos/2123400892095287436, davis7/2126449611460010009, byalexai/2126816575898403132, mikenevermiss/2125222929445044478, Im_IrushiK/2125508554920706077, RohOnChain/2125962364436791775, JayBisen473370/2125239057991266375, nickvasilescu/2124325830210031699, mikesulsenti/2125319207621734901 (all on https://x.com/<handle>/status/<id>).
- [S3] `xrelay` failure output, 2026-12-01 — local probe [L]; raw files `.orchestrate/raw/x-probe.json`, `x-probe.err`, `x-queries-1.txt`.
- Worth re-checking when a model ships: Huryn's thread (replies carry other effort levels), Davis7's role setup, Vik Paruchuri's benchmark post.
