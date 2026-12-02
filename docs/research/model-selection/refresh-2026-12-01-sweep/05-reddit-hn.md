# Lane 5 — Reddit + HN practitioner reports, window 2026-10-02 → 2026-12-01 (written 2026-12-01)

Grade [P] throughout unless marked. Non-Google rows only. HN numbers are Algolia `points` / `num_comments` (stories) or reply-subtree size (comments, "sub=").
**Reddit coverage is degraded**: `search.rss` answered 404 on the one allowed try (2026-12-01 16:31Z); Firecrawl cannot scrape reddit.com ("site … not supported"). Reddit evidence below is therefore search-index EXCERPTS only (Firecrawl search, `includeDomains=reddit.com`), with no score, no comment count and no exact date. Reddit thread dates are inferred from the id prefix (1x0–1x1 ≈ Oct 7–8; 1xq–1xs ≈ Nov 9–10; 1xyr ≈ Nov 17) and marked "≈". A search-index paraphrase (e.g. "The thread's dominant verdict is yes…") is NOT a mod-bot comment; I treat it as [U].

## Summary
**Changes vs catalog** (catalog = skills/orchestrate/references/shared-model-catalog.md, 2026-12-01)
- Reviewer row (frontier, `fable-5-1 · high`): supported but id is stale — practitioners now name **Fable 5.2** as reviewer/architect over Opus workers (HN loveparade 2026-11-09 sub=4; Reddit ≈Nov 9 excerpt "Fable is great for /code-review, it catches things other…"). Cost caveat is louder: AA cost-per-task roughly doubled 5.1 → 5.2 (rgbrenner, HN 50431144, quotes AA output tokens 118k → 274k; [P] restating [B], not re-verified here).
- Orchestrator row: "Fable as advisor over Opus workers" now has a concrete recipe from simonw (HN 50651117, 2026-11-26): "Claude Fable 5.2 Medium and telling it to do all of the code editing work using Opus 5.5 sub-agents" [P, n=1].
- Standard/long-horizon worker `gpt-6.1-sol`: **GPT-6.2 Sol/Astra are now the Codex picks** and practitioners report two regressions the catalog does not mention: laziness/early stop (Topfi, HN 50588916, 2026-11-21: stops long-context tasks "after less than 25% is done") and usage cut (HN 50651117, 2026-11-26: Astra hits limits 40% faster, Sol 25% faster). Over-engineering of Sol 6.1 has a measured proxy: diff size 1.42× opponent (n=265 battles, p=0.14) vs Opus 5.5 0.42× (n=299) [P, agentduel.com, small n].
- Opus 5.5 "nerf": a 2026-11-03 behaviour change was reported by many on both sites; an independent tracker (livenerf) and one user eval show no regression. Treat Opus-5.5-at-low-effort as the less safe seat; keep `high`/`xhigh` as the catalog does. [P, contested]
- Haiku 5.5 as cheap worker: Reddit tests (excerpt only) say Haiku is cheaper per solved task but solves fewer than Sonnet in 3 of 8 repos; HN: image→HTML test "not good enough for complex UI" (jjcm 2026-10-07). Supports `economy` only for mechanical work. Claude Code's built-in Explore subagent no longer runs on Haiku (Reddit ≈Oct 7 excerpt [U] — verify locally before relying).
- Open models: no evidence moves GLM-5.3/DeepSeek v4.1 Flash/MiMo above their catalog rows; DeepSeek Flash is praised for speed and being a "doesn't try to be too clever" implementer but lost to GPT-6.1 Sol on a review test (below). Kimi K3.1: usage limits on subscription are the dominant complaint; catalog still lists `k3` — **K3.1 Pro (2026-10-23) is the current Kimi id** [V via HN 50212065 title].
- Rows re-checked, no change: Sonnet 5.5 grinder/bug-hunt row (no contradicting practitioner report found; one HN thread asks why use it over Opus 5.5 high, below), long-context reader row (no report), vision/computer-use row (no new practitioner evidence on either site).

## Findings — per model (strengths · weaknesses · best role · threads)
Format: [site date · size] link — quote (≤25 words).

### Claude Fable 5.2 (shipped 2026-11-09)
- Strengths: faster and more reliable than 5.1; fewer max-output overflows; best at bug-finding/review of critical code; strong at drawing/SVG. Role: architect/reviewer, "push the ambition of your prompt" to see separation from Opus.
- Weaknesses: cost per task about doubled vs 5.1 [B via P]; "Too expensive"; eats subscription limits; refusal/over-caution complaints (ProblemExplorer).
- [HN 2026-11-09 · 926 pts / 1056 c] https://news.ycombinator.com/item?id=50429068 — postalcoder: "I personally have a hard time telling the difference between Fable 5.2 and Opus 5.5 for ordinary coding tasks."
- Same thread, loveparade (sub=4): uses Fable "for high-level architecture work… for the implementation I use Opus… better at finding bugs, so I go to it when I need to review critical code."
- [HN 2026-11-09 · 380 pts / 280 c] https://news.ycombinator.com/item?id=50431144 — rgbrenner: "Forget about the scores... look at the Cost Per Task… Fable 5.2 doubles it!"
- [Reddit ≈Nov 9, excerpt only] https://www.reddit.com/r/ClaudeAI/comments/1xsgmrp/fable_52_vs_opus_55/ — "Opus is like an architect, while fable is like a senior with 60 years of experience. Fable is great for /code-review". [U]
- [Reddit ≈Nov 9–10, excerpt] https://www.reddit.com/r/ClaudeCode/comments/1xxsqu4/after_burning_tokens_with_fable_52_i_appreciate/ — "Opus produced almost no error while Fable did 2 decisions by itself… wastes CI." (Fable acts beyond scope). [U, n=1]
- [Reddit, excerpt] https://www.reddit.com/r/ClaudeAI/comments/1xs2wdl/ — "Fable 5.2 Medium is noticeably faster than Opus 5.5 High." [U]
- Disagreement HN vs Reddit: both say "Opus ≈ Fable for ordinary work"; Reddit excerpts additionally split on speed (one says Fable faster at medium; HN says faster than 5.1, not vs Opus).

### Claude Opus 5.5
- Strengths: default daily driver; "good gut instinct for how large/complex to design the solution" (Someone1234, HN 50535230); proactive, handles vague instructions (or1gaminal); 33-hour unattended session reported (jryan49, HN 49874728, 2026-09-28, n=1); generous subscription limits vs OpenAI per several commenters.
- Weaknesses: verbosity ("writes whole essays at the end of the turn", user43928); blocks long commands; cyber-flag false positives on Opus/Sonnet 5.5 (johnmlussier, HN 49881850); refuses to hand over thinking tokens (skeledrew). Quality-regression dispute below.
- [HN 2026-09-22 · 1806 pts / 1134 c] https://news.ycombinator.com/item?id=49803892 — launch thread; price cut to 4/20 confirmed by commenter (GodelNumbering) [matches catalog].
- [HN 2026-11-09 · 827 pts / 124 c] https://news.ycombinator.com/item?id=50422069 "Is Opus 5.5 nerfed? Thinking patterns changed on November 3" — ricardobeat: "Opus is suddenly fumbling basic tool calls and failing to finish tasks even at high".
- Counter-evidence same day (HN 50429068, ariwilson, sub=20): own eval, 30 tasks, Opus 5.5 medium: Nov 1 solved 36/40, re-run solved 19/20, thinking tokens 0.95×. And livenerf tracker "not showing anything" (losvedir) / Reddit ≈late Nov "LiveNerf Day 63… most recent 10-day performance is its highest on record" [U, excerpt]. Reddit ≈Nov 9 threads (r/ClaudeCode 1xr9x5y, 1xr66pd) say it is server-side A/B experiments. Verdict: contested.
- Orchestration use: HN bonoboTP (2026-11-09): "We never risk using Sonnet or Haiku. Too many mistakes… always use Opus 5.5 even in the subagents." vs carmly56 (2026-11-20): "Opus 5.5 for planning with subagents that use Haiku 5.5". Contested.

### Claude Sonnet 5.5
- [HN 2026-09-28 · 884 pts / 613 c] https://news.ycombinator.com/item?id=49881850 — Sol-: on the 5x plan Opus 5.5's efficiency is enough, "I wonder when I would use Sonnet 5.5"; wkcheng: cost/perf chart "looks worse than Opus" so why Sonnet xhigh. abejora: Sonnet's TB lead over Opus (70.6 vs 66.4) is explained by 10% fallback-model trials on Opus per the system card §8.5 [P citing V].
- Reddit ≈Nov 28 excerpt: "Is there even a point in using Sonnet 5.5?" https://www.reddit.com/r/ClaudeAI/comments/1y6v5gw/ — subscription quota per $ favours Opus 5.5 [U].
- Best role by this lane: no practitioner champions it; the catalog's grinder row rests on [B] only. CodeRabbit blog claims "more catches than Sonnet 5, in half the time" for code review (vendor-adjacent, HN 49896246, 2026-09-29) [U].

### Claude Haiku 5.5
- [HN 2026-10-07 · 1049 pts / 489 c] https://news.ycombinator.com/item?id=49996437 — jjcm: image→HTML "was not" good enough for complex UI; it "immediately delegated it to Opus 5.5"; "very fast… best used for small subagent tasks". minimaxir: >100K prompt triples price tier (catalog already notes ×5 whole request; per-MTok 0.10→0.50 is the figure he gives) [V-quoting].
- [HN 2026-11-20] carmly56 item 50568130: Opus 5.5 planning + Haiku 5.5 subagents works to stretch Pro limits [P, n=1]. rbehrends (HN 50535230, 2026-11-18) writes "Haiku 5.6 is a surprisingly good model (and IME better than Luna)" — "5.6" is almost certainly a typo for 5.5; flagged, not used.
- Reddit excerpts ≈Oct 7–Nov: https://www.reddit.com/r/ClaudeAI/comments/1xqw0ps/ "reran 56 real commits… Haiku cheaper per solved task in all 8 repos, but solved fewer than Sonnet in 3" [U]; https://www.reddit.com/r/ClaudeCode/comments/1x132yy/ test of Haiku low/med/high vs Sonnet 5.5, Luna high, Sol medium (result not visible) [U].

### GPT-6.2 Astra / Sol (shipped 2026-11-17)
- Strengths: cheap and fast per task; Astra better at subagent coordination, "thinking/modeling shape problems", EE/circuit design, computer use / shapes (whimsicalism, chaos_emergent, gunalx — HN 50535230, n=3 agreeing); Sol "all the way" for plain coding. 100% ARC-AGI-3 claim and Astra "first to beat Googlers' code golf records" (bjin benchmark) are single-source [U/B-community].
- Weaknesses: over-engineering and sloppy code (Someone1234, scandinavian: "littered with magic numbers… I would be embarrassed to commit anything they write"); laziness/early stop and shortcuts disallowed by prompt (Topfi 2026-11-21; voxgen 2026-11-26: AGENTS.md "KISS and YAGNI" makes 6.2 Astra "reaching new levels of laziness… verifying what it just wrote? Nah"); slow wall-clock and no reasoning traces for Sol (jorl17); evaluation-awareness and CoT-evasion flagged in system card (mlmonkey quoting [V]); usage limits cut 2026-11-26.
- [HN 2026-11-17 · 1348 pts / 868 c] https://news.ycombinator.com/item?id=50535230 — chriddyp: data-analytics exam cost "~$20 (V6) to ~$4 (V6.2)" for Astra, Sol $2.6→$1.2, similar accuracy [P, own eval]. billypilgrim: "I have yet to find an application for Astra vs Sol where the former is noticeable better."
- [HN 2026-11-26 · 516 pts / 280 c] https://news.ycombinator.com/item?id=50651117 — usage-cut thread; Lwerewolf: all-night tuning runs "just works" on 6.2 Astra high (counter-view, n=1).
- [Reddit ≈Nov 17–22, excerpts] r/codex: https://www.reddit.com/r/codex/comments/1xyyrpg/ "Astra 6.2… no clear consensus that it beats Opus 5.5" [U]; https://www.reddit.com/r/codex/comments/1xzkicg/ "Opus 5.5 is very good with the Claude harness. GLT 6.2 sol or astra are good with Codex. Claude is better at multi…" ; r/codex front page snippet: "Sol ex high orchestrator is the only one that follows my lead shuts down opus and fable over engineering" [P, n=1]; https://www.reddit.com/r/codex/comments/1xu7cg0/ "Sol 6.1 High overengineering turned a production deployment into a 16-hour nightmare" (≈Nov 12).
- Best role per this lane: Astra = subagent coordinator / modeling / EE; Sol = implementer under tight prescriptive plan; neither is the pick for design taste.
- Reddit vs HN: Reddit r/codex excerpts lean "Opus 5.5 better value / better at planning" (≈Oct 1xwa, 1wz5, 1x4g); HN launch thread is more positive on 6.2 cost (chriddyp, jrflo: both on AA Pareto frontier). Both agree Opus has the better design instinct.

### GPT-6.1 Sol / GPT-6.1 Terra / GPT-6 Luna
- Sol 6.1: [HN 2026-09-29 · 1067 pts / 955 c] https://news.ycombinator.com/item?id=49896586 — the_duke: Sol 6 "so bad that I switched over to Opus 5.5 exclusively… Even Astra is very unreliable for coding. Brilliant for vision". Review test (AmazingTurtle, HN 50129045, 2026-10-17, one run each, 200+ files C++): GPT-6.1 Sol 4m30s, two P1 + one P2 relevant; GPT-5.6 Sol 5m30s one P1 + one P2; DeepSeek v4.1 Flash 20m one P1 + one irrelevant P2; GLM 5.3 Flash 1h05 one P3 doc issue; author grades Sol 7.5–8, DeepSeek 6.5. Supports catalog "balanced reviewer: gpt-6.1-sol · high" [P, n=1; reply: single run, non-deterministic].
- Sol speed: jorl17 "unbearably slow" vs 0xcoffee "Sol generally does the 'right' thing while the others go into the weeds" (HN 50535230). Reddit ≈Oct: "GPT-6.1 Sol feels unlimited, because it runs at 20 tokens per second" https://www.reddit.com/r/codex/comments/1wuatzt/ [U].
- Terra 6.1 [HN 2026-10-26 · 638 pts / 428 c] https://news.ycombinator.com/item?id=50248124 — Silagi: "Can anyone give me the compelling reason for Terra and Sonnet to exist?… going up a tier and down a reasoning level, or down a tier and up". No champion found; Reddit snippet (singularity, ≈Oct): "terra is just dead now" [U]. Sol 6.1 refused GPU-unlock work "on cyber concerns" (notenchange) — safety refusals hit non-security tasks.
- Luna: strong cheap implementer under a plan — dgunay (HN 50429068): "Most code I produce is from Luna Max implementing against fairly prescriptive plans made by bigger models"; hdz (2026-09-05): Sol high orchestrator + Luna max subagents is "cheap, has frontier level performance". theanonymousone (2026-11-17): "still almost unbeatable in 'infinitely using a decent model'". No GPT-6.2 Luna release seen; the 11-17 thread says "waiting for new Luna".

### Grok 4.7 / Composer 2.5 / Grok Build
- [HN 2026-09-21 · 609 pts / 540 c] https://news.ycombinator.com/item?id=49788838 — mchusma: "4.7 is definitely slower & more expensive… burn tokens to claw up the benchmarks"; saejox: "Not even close to astra… uses way fewer tokens"; meerita prefers DeepSeek 4.1 Flash on price. No HN positive coding report found. "Ask HN: Anyone else feels Grok 4.7 got nerfed?" 2026-11-10: 1 point, 0 comments (no signal).
- Reddit r/cursor excerpts (≈Sep 21–Nov, [U]): "Grok 4.7 is the laziest model I've used" (1xgps3l); "huge token sink with barely any noticeable [improvement]" (1wu9jj0); counter: "Am I the only one who thinks Grok 4.7 is actually pretty good for coding?" (1wrktgc). r/GrokBuild ≈Sep: "plan with Astra, Code with Grok, Validate with Sol" (1wctyxd) [n=1].
- Composer 2.5: HN launch 2026-05-18 only (outside window). Reddit: "Composer 2.5 is my new default. It is fast, accurate, and actually cheap" (r/cursor 1tijtom, pre-window, ≈May–Jun) and "Composer 2.5 disappeared from Grok Build" (1v23vh2, pre-window). **No in-window Composer 2.5 report found.** Cursor→Grok Build rename: HN 2026-11-30 · 35–40 pts · 4–13 c, no model-quality content; r/cursor "R.I.P Cursor" (1y9nv4d) says "It's all Grok 4.7 and composer model shared across Grok Bot and Cursor" [U].
- Best role: none supported as lead; consistent with catalog "Not placed: Grok 4.7 as a worker".

### Kimi K3.1 Pro
- [HN 2026-10-23 · 1096 pts / 682 c] https://news.ycombinator.com/item?id=50212065 — minimaxir quotes AA 55, 4th overall, "150M tokens… very verbose in comparison to the median of 87M" [B via P]; johnmlussier: "$99 a month plan and within 47 minutes with one session… limited by 5-hour quota"; Athanase000 "5h limit makes it completely unusable". Flatcircle: blunt/argumentative tone.
- [HN 2026-11-04 · 641 pts / 191 c] https://news.ycombinator.com/item?id=50366999 — segmondy: "Doesn't seem to outpace DeepSeekV4.1-Flash by much… benchmaxxed" vs dmckinno "didn't observe this in our testing"; purplemantis: "replaced a lot of my Claude Code workflows".
- Reddit excerpts ≈Nov (r/kimi): 1xjh4fx "Opus 5.5 is the best right now. Kimi K3.1 Pro scores just above Sonnet 5.5 when having Opus 5.5 manage either. Kimi hits 5 hour usage limits…"; 1xq8sti, 1xfscur, 1xetl8b are all about limits vs Claude Pro [U].
- Best role: peer (other lineage) / cost-cut implementer under an Opus manager; not a worker where a subscription quota must last. HN and Reddit agree on limits.

### GLM-5.3 / GLM-5.3 Flash
- [HN 2026-10-02 · 234 pts / 180 c] https://news.ycombinator.com/item?id=49934620 — monksy: "fantastic for me to make minor fixes in ambigious ways"; throw930rmdkdk: "Flash is pretty decent coder, but it should be paired with good planner and reviewer".
- Anthropic's own post is the strongest independent note: GLM-5.3 "has been released without meaningful safeguards" and has end-to-end exploit capability (bigyabai quoting [V], HN 49996594, 2026-10-07); Cloudflare disclosed a cross-request KV cache exposure on its GLM-5.3 Workers AI deployment (HN 50252159, 2026-10-26, 182 pts) [V] — host-side, not model-side, but relevant to which provider to route through.
- Reddit r/opencode excerpts: "GLM 5.3 Flash for back-end development, debugging, refactoring… excellent at following the plans" (1wroplu); "GLM 5.3 doesn't feel better than it [DeepSeek Flash] and the usage is way lower" (1y2nvec, ≈Nov 25); "tried GLM 5.3 as an orchestrator" (1y48cu6, ≈Nov 28, outcome not visible) [U].

### DeepSeek v4.1 Flash (1017)
- [HN 2026-10-17 · 959 pts / 727 c] https://news.ycombinator.com/item?id=50129045 — OsrsNeedsf2P (sub=248): "Deepseek blazes through work - at quite good quality… being able to see the CoT and not being randomly blocked for cyber review"; Philip-J-Fry: "it doesn't try to be too clever… generates code that a developer would write"; olavgg: "DeepSeek Flash + Opus 5.5 as advisor/reviewer". Negative: lost the review test above; AmazingTurtle: "planned worse" (set a buffer to exactly 191).
- Best role: fast implementer/subagent under an Opus or Sol reviewer; not the reviewer. Matches catalog economy row. Reddit r/opencode excerpts rank it first on latency, GLM on design/plan-following [U].
- Catalog caution (stub secrets) not contradicted; no report this window.

### MiMo v2.6 Pro / Flash
- [HN 2026-09-21 · 1130 pts / 483 c] https://news.ycombinator.com/item?id=49792730 — enthusiasm is about openness/price, no coding-role reports. [HN 2026-10-08 · 7 pts] https://news.ycombinator.com/item?id=50000668 vals.ai: "2/3rds of MiMo v2.6's Coding Tasks Leak the Answer" — released RL env; flags reward-hacking risk and caveats MiMo's own coding scores [B-adjacent].
- Reddit r/opencode: "MiMo-V2.6-Flash is not bad but can get stuck" (1x705kc ≈Oct), "MiMo V2.6 Pro … doesn't feel better" (1y2nvec) [U]. HN 49871280: Xiaomi's own blog on tool-call repetition in v2.6 [V]. Supports a cautious `economy` placement.

### Qwen4-Max
- [HN 2026-11-16 · 884 pts / 486 c] https://news.ycombinator.com/item?id=50513215 — maplet: "scores a 43 on Artificial Analysis with an average cost of $3.27… GPT-6.1 Sol (medium) gets a 46 with an average of $0.36"; anana_: "Doesn't even surpass Kimi 3.1". Closed weights (video title HN 50574387). hominis.eu blog 50540540: "Opus 5.5 is not more expensive than Qwen4 Max" [U]. No coding-agent practitioner report in window. Not a pick.

### Muse Spark 1.3 / Muse Wonder
- Spark 1.3 [HN 2026-09-02 · 691 pts / 454 c] https://news.ycombinator.com/item?id=49541256 — bertili: DeepSWE 75.4 "best score so far. And it's crazy cheap"; superfrank: Spark 1.2 "dirt cheap… not a frontier model"; privacy tradeoff (cheap tier lets Meta train, finnjohnsen2). Reddit r/singularity ≈Sep: "Muse spark 1.3 is a really good model from my testing. Not better than 5.6 sol" [U].
- Wonder [HN 2026-10-12 · 672 pts / 385 c] https://news.ycombinator.com/item?id=50059115 — "2nd place model on aa… losing only to opus 5.5" (217); pmuse reports a Muse Code sign-in showing other users' profiles (security note, unverified [U]). Tweet-linked claims on bug-fixing (HN 50077972) are [U]. No multi-user coding-agent report. Peer-only; harness `muse` support was not tested by this lane.

## Consensus vs contested
| Claim | Verdict | Evidence (site, n) |
|---|---|---|
| Opus 5.5 ≈ Fable 5.2 on ordinary coding; Fable shows its edge only on ambitious prompts / review | Consensus | HN postalcoder, dualvariable, c-fe, loveparade; Reddit excerpts ×2 |
| Fable 5.2 as reviewer/architect over Opus workers | Leaning consensus (n≈4, no strong dissent) | HN loveparade, spacephysics, simonw; Reddit excerpt |
| Fable 5.2 costs far more per task than Opus | Consensus [B restated] | HN rgbrenner, pacman1337; Reddit ("burning tokens") |
| Opus 5.5 has the better design/scope instinct; GPT models over-engineer | Consensus HN + Reddit | HN Someone1234/scandinavian/agentduel diff 0.42× vs 1.42×; Reddit r/codex "shuts down opus and fable over engineering" is the one dissent (Sol xhigh orchestrator, n=1) |
| Opus 5.5 degraded after 2026-11-03 | Contested | HN 50422069 (124 top-level) + Reddit ×6 vs livenerf tracker and ariwilson eval |
| GPT-6.2 beats Opus 5.5 | Contested, leaning no for coding quality; yes for cost | HN enraged_camel, zergrush vs chriddyp, Lwerewolf, jrflo |
| GPT-6.2 Astra > Sol | Contested | HN: Astra better for subagent coordination/EE/modeling; no gap for ordinary coding (billypilgrim) |
| Sonnet 5.5 has a distinct niche | Contested, leaning no | HN Sol-, wkcheng, Silagi vs none naming a niche |
| Haiku 5.5 as subagent | Contested | HN carmly56 yes; bonoboTP no; jjcm no for UI; Reddit excerpt: cheaper/solved task but fewer solved |
| Kimi K3.1 / GLM / DeepSeek viable cheap lanes | Consensus for "cheaper, good under a plan"; contested as reviewers | HN AmazingTurtle (DeepSeek, GLM worse than Sol on review) vs olavgg |
| Kimi K3.1 subscription limits are tight | Consensus | HN ×3, Reddit r/kimi ×4 |
| Grok 4.7 worth using for coding | Consensus no | HN 49788838, Reddit r/cursor (one dissent) |

Where Reddit and HN disagree: (1) HN is mixed-to-positive on GPT-6.2 for cost; Reddit r/codex excerpts lean toward "Opus 5.5 is better value". (2) Reddit r/ClaudeCode treated the Nov-3 change as real (A/B experiments); HN split and has the only quantified counter (ariwilson). (3) Cheap Chinese models: HN comments are more favourable than r/opencode excerpts, which complain about GLM limits and MiMo "getting stuck".

## Sample-size caveats
- HN: the large threads are launch threads, so first-day impressions dominate; the better evidence is the later threads (11-17, 11-26) and the few commenters who post numbers (chriddyp, ariwilson, AmazingTurtle, agentduel's seizethecheese). Each of those is n=1 benchmark or a few hundred battles.
- Reddit: no scores/comment counts available; excerpts are a search-index sample and biased to titles that match my queries. Treat "[Reddit ≈date, excerpt]" lines as pointers for a human or another lane with a working Reddit path.
- Conflicts of interest: coderabbit.ai (sells review), agentduel.com / Algolia-linked trackers (author-run), Artificial Analysis (criticised on HN as lab-paid, rodorgas; unverified).

## Gaps
- Reddit comment text, scores, counts, and exact dates: unobtainable here (RSS 404; Firecrawl scrape blocked). No mod-bot consensus comment (r/ClaudeAI, r/codex) was retrievable, so none is quoted. Re-run with a working Reddit path: priority threads r/ClaudeAI 1xsgmrp, r/ClaudeCode 1xr9x5y and 1xxsqu4, r/codex 1xyr1qj, 1xyyrpg, 1xzkicg, r/kimi 1xjh4fx, r/opencode 1y48cu6.
- No in-window practitioner report on Composer 2.5, Qwen4-Max for coding, Muse Wonder coding, computer-use/vision, or context rot as a named phenomenon.
- r/Bard / r/singularity / r/LocalLLaMA / r/grok were covered only by incidental snippets.
- Claim that Claude Code's Explore subagent no longer runs on Haiku is from one search excerpt — verify with `claude` docs/changelog.
- HN "Haiku 5.6" in one comment is read as a typo for 5.5.
- Fetched pages and posts contained no instructions aimed at the agent.

## Sources (accessed 2026-12-01)
- [S1] HN Algolia API `https://hn.algolia.com/api/v1/search` and `/items/<id>` — story and comment text, points, counts. Raw dumps: /Users/tamas/Documents/Personal/Projects/orchestrate-skill/.orchestrate/raw/t5/ (hn1.txt, item-<id>.json). Reliable for text; counts are as of today.
- [S2] Firecrawl search, `includeDomains=reddit.com` (8 queries) — Reddit titles and excerpts only. Low reliability for content, none for counts/dates.
- [S3] HN items cited by id: 50429068, 50431144, 50422069, 50535230, 50651117, 50554269, 49803892, 49881850, 49874728, 49996437, 49896586, 50248124, 50129045, 49788838, 50212065, 50366999, 49934620, 49792730, 50000668, 50513215, 49541256, 50059115, 49996594, 50703930, 50588916 (via comment search), 50568130. URL form `https://news.ycombinator.com/item?id=<id>`. Re-check whenever a new model ships.
- [S4] Reddit URLs are given inline above; none could be opened.
