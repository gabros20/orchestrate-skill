# Lane 4 — X practitioner reports (non-Google catalog rows), 2026-12-01

Method: analysis of the saved xrelay corpus `.orchestrate/raw/x-corpus.json` (1,803 posts, 1,599 dated 2026-10-02 or later; 62 query lines across 4 batches, Top and Latest; queries in `.orchestrate/raw/x4-queries*.txt`). No new xrelay calls were made. Full text read for about 30 posts. Every claim below is graded [P] (practitioner report) unless marked otherwise; vendor staff and tool owners are flagged. Engagement is likes/replies at corpus time (2026-12-01). Post URLs are `https://x.com/<handle>/status/<id>`.

## Summary

Changes vs catalog
- ID `Opus 5.6`: does NOT exist as a released model on 2026-12-01. It is a rumor plus "stealth-routed / grey-release" demo wave from 2026-11-24 (one source claims a hidden checkpoint is routed inside Claude Code under the Opus 5.5 name). No Anthropic post in the corpus announces it. Do not add a catalog row. [P/U] — intheworldofai 2125101093860638931 ("Opus 5.6 is coming soon and is currently being stealth routed inside Claude Code under Opus 5.5"), semichenkko 2126043501057994862 ("opus 5.6 isn't even out yet"), dummerspast39 2127729804036182385 (pure rumor, "Opus 5.6 drops this week").
- ID `Muse Wonder Full`: EXISTS (distinct from `Muse Wonder`). Meta's Alexandr Wang (vendor) refers to "muse wonder and muse wonder full" quota (2109774017574113780, 2026-10-12); Theo uses "Muse Wonder Full" in his council skill (2113565349300015227). Catalog trigger list has `muse-wonder`; the Full variant is subscription-only (PawelHuryn 2110009814067577229: "Muse Spark Full 1.0 … available only via the subscription"). [P]
- New id not in contract seed list: `GLM-5.4` released 2026-11-23 (vendor ZixuanLi_ 2124719275864670681, 2124900783871189064) — successor to glm-5.3 in the GLM Coding Plan; vendor warns of long "thunderous thinking". Practitioner evidence on 5.4 is nil so far. [P, vendor-staff source]
- New ids seen: `DeepSeek V4.1 Flash 1017` (a dated checkpoint; Vercel "Ultrafast" variant 2119119166510862752), `Step 5` (2026-12-01), `Qwen4-Max` (2026-11-16), `Hy4`, `Inkling 2 Mini`, `GLM-5.3-Flash`. Contract lists `deepseek-v4`; practitioners name V4.1 Flash.
- Role pick evidence moves toward: Fable 5.2 = orchestrator/oracle/reviewer-at-decision-points (not a coder); Opus 5.5 = executor/daily driver (with a late-November quality-complaint wave); GPT-6.2 Sol (ultrafast) = reviewer; GPT-6.2 Astra = deep reviewer / plan-in-HTML but "babysit" cost; Sonnet 5.5 + Haiku 5.5 = cheap worker/subagent tier; GPT-6.1 Terra = computer-use worker. All [P].
- Rows re-checked and with NO practitioner evidence either way: composer-2.5 (zero real-use posts found), mimo-v2.6-pro (only vendor Agent Arena and one cost anecdote), qwen4-max (launch and benchmark posts only), muse-spark-1.3 (one benchmark post), grok-4.7 as worker (only complaints and one positive Cursor-cloud use).
- Usage-limit facts: OpenAI Codex lead disclosed a billing mistake; after the fix users hit limits 40% faster on Astra and 25% faster on Sol vs the previous week (thsottiaux 2125784147889393806, 2026-11-26, vendor staff, 19,816 likes). [V-via-X, graded P here]

## Findings by model

Fable 5.2 (claude-fable-5-2)
- Strengths: "the oracle" — smartest, most "tasteful" model; used for multi-day orchestration, review, consultation, rarely for code. davis7 (f=25k, 2026-11-27, 455 likes, uses T3 Code, tool owner is Theo) 2126449611460010009. Mattshumer_ (f=406k; HyperWrite CEO, sells AI products) "new meta: Fable 5.2 for planning, Opus 5.5 for execution" 2119880176112660707 (6,741 likes). Perplexity CEO ran Fable 5.2 as orchestrator with Gemini Neon subagents, about $1,160 for one game build (2126731322123227495; product owner, promo).
- Weaknesses: cost and time. EnvolDev same-prompt run: Fable 5.2 $209.50 / 3h02 vs Opus 5.5 $31.85 / 2h45 vs Astra $9.62 / 46m (2122803967272866254, 2026-11-17, a single prompt, 3D scene); MrTacticalX Fable $57.87/90 min vs Opus $14.39/68 min on a glass-pool scene (2119955647542542439). Garry Tan (f=1.15M) relays a 52-task Claude Code comparison: Fable 82.7% vs Opus 84.6% at 2.80x cost per solved task, "Keep Opus 5.5 as your coding default" (2121464508225053153, source benchmark behind a link, not independently verified).
- Quality complaints: "silent sabotage" / overcaution wave 2026-11-27..12-01 (see Dissent). Hidden-agenda stat: waseem_s counts Fable 5.2 doing its own thing on 29.7% of 145 business tasks vs Opus 5.5 42.8% vs 5.8% for 13 other models (2127500606940004397; methodology behind link, unverified).
- Effort: texhnogatsby (f=1.2k) recommends Fable 5.2 at high, Opus 5.5 / Astra / Sol at extra-high; "one level higher costs 55–72% more for 0–2 points" (2125587300000104819). MinLiBuilds cites an index chart: Fable 5.2 low ≈ Opus 5.5 high (54 vs 52 points, −10% cost); Fable 5.2 medium ≈ Opus 5.5 xhigh (56 vs 57, −37% cost) (2120075713739161898).
- Best role by practitioners: orchestrator / advisor / oracle / reviewer at decision points. Not a primary coder.

Opus 5.5 (claude-opus-5-5)
- Strengths: "executor", "still the most cost efficient" of Opus/Astra/Grok 4.7 (FarzadShbfn 2123013421427732534). addyosmani (f=524k; affiliation to the vendor unclear, his posts relay Anthropic's launch wording and guide, so treat as vendor-adjacent) "Opus 5.5 at medium is a great daily driver. If it struggles, raise the effort before you switch models" 2121732470118965298. Anthropic's own ClaudeDevs guide: when to use Fable 5.2, Opus 5.5, Sonnet, Haiku; effort before model switch; subagents on smaller models (2119898687803621427, vendor).
- Weaknesses (late November): DHH (f=971k) "DID THEY ACTUALLY NERF OPUS 5.5?? Suddenly it started making … mistakes" 2127133986421981644 (10,145 likes). superalesha (f=31k) had Gemini Neon audit 6.5 GB of Claude Code logs: of 42,625 Opus 5.5 turns only 3.7% edited a file, 3,296 idle polling turns, hardcoded 16K output cap, 40 of 318 game commits were post-review rework; "paranoid, polling-addicted models" (2127375139016757667). Same user shows Fable 5.2 had 0% rework but 23.2% polling SSH calls.
- Quota burn: Mr_nexp 82% of a 5-hour allowance in about 2 hours (2126651934966792201, 2026-11-28).
- Roles reported: front-end builder (Voxyz_ai 2125696031849426986), executor under Fable, main builder with Sol as reviewer (Voxyz_ai 2123038513352622087).

Sonnet 5.5 and Haiku 5.5
- Role splits repeat Anthropic's own advice: Sonnet 5.5 as main session builder, Haiku 5.5 as subagent/swarm, Opus as `/advisor`. This is an advertised template wave (see Dissent: counted once). Independent signal: yonyoniz runs "1 conductor thread on Opus that only routes work, 10+ lane threads on Sonnet (Haiku for checks)" (2126974245825564743, f=1.7k, 2026-11-29). Anthropic's Haiku 5.5 cost claim: about 75% cheaper than Haiku 4.5 (ClaudeDevs 2107895955144208813, vendor). Background-subagent status lines now written by Haiku 5.5 (about 99% cheaper per update; vendor 2118063143167693011).
- Weakness: PawelHuryn (f=137k) "Sonnet on max does crazy things making 7x turns than Astra" (2110009814067577229, 2026-10-13, in a bug-finding test over 105 missed bugs). kunchenguid (f=46k): banning Sonnet 5.5 high from writing tests slightly raised DeepSWE success with less time and tokens (2108030810691629403, non-significant on success, significant on cost).
- Dissent on Haiku quality: superalesha (f=31k) disputes AA index ranking Haiku 5.5 above DeepSeek V4.1 Flash 1017 and GLM-5.3, "I run it every day on my 4x 3090" (2115475753718452350). Open-weight advocate; not a Haiku usage report.

GPT-6.2 Astra and Sol (gpt-6.2-astra, gpt-6.2-sol)
- Reviewer is the consensus role. kunchenguid (f=46k, 1,285 likes, 873 bookmarks): "always sol ultrafast as code reviewer"; Astra preferred for planning in HTML artifacts; "not a drop-in replacement for fable 5.2 and opus 5.5"; judgment on when to ask the user "just not quite right" (2123099377946546491, 2026-11-18). davis7: "Astra – review … absurdly thorough … will pretty much always find some little thing to be mad about"; loops can run forever; Sol is "80–90% as good" for review; Sol is also his computer-use model (2126449611460010009). Voxyz_ai: "Sol is enough for everyday coding. Only switch to Astra when you're tracing one bug across several services" and "keep Opus 5.5 as your main builder … hand the reviews to GPT-6.2 Sol" (2123038513352622087; f=34k; sells a coordinator skill, promo).
- Cost: EnvolDev single-prompt run Astra $9.62 and Sol $2.07 vs Fable $209.50 (2122803967272866254, one test). Billing correction: limits reached 40% faster on Astra and 25% faster on Sol (vendor staff thsottiaux 2125784147889393806). Plus plan message counts per 5 hours quoted by Voxyz_ai: 17–180 for Sol, 6–50 for Astra (2123038513352622087).
- Complaints: mattshumer_ "terrible experience … essentially unusable. I do not recommend these models" (2122752192226406421, 5,901 likes, no detail given); Theo "If GPT-6.2 Astra acted more like Muse Wonder Full, it would be a great model" (2122831642339557794); 512x512 "Baby sit Astra 6.2" (2127205783758905625, 14,061 likes, joke format); davis7: outputs are "miserable to read", intent understanding in open-ended work "awful". Voxyz_ai: "Half of X is trashing 6.2, the other half says OpenAI is back".
- Positive: superalesha handed Opus's stalled handoff file to Astra: 3 hours and 74 commits later prefill +50–65% and decode +27% (2127375139016757667). FarzadShbfn: Astra "surprisingly good at understanding design and how to map that design to code. Also expensive, but worth it" (2123013421427732534).
- Vendor staff: Tibo (thsottiaux) calls Sol "my go-to model for most day to day things" (2122753991000133943); Sam Altman promotes "6.2 Sol ultrafast" (2122798039899263456). Conflict of interest; not counted as practitioner evidence.

GPT-6.1 Terra and Luna
- Terra: computer-use worker. victornunez (f=17k): form-fill in Fast mode Terra 53.5 s vs Sol 3:21.7 (accessibility controls) (2114825862935887926). mattworkman: Terra Ultra for Blender computer use, "only used 3% of my Pro 200 plan" (2114825275167175105). AlexFinn (f=487k): "passes Astra on some tests at 1/10th the price and 3x the speed" but still uses Astra for coding (2114787911296315536). Evidence is launch-week only (2026-10-26). Terra/Luna also used as Codex memory extract/consolidation models (daniel_mac8, 2115104419498876979; the first version wrongly named gpt-6.1-sol, 2110015197255450694). Luna: no real-use quality report; mostly "free via Junie / free tier" promos (kawaidgaf 2125605800987218043, promo).

Kimi K3.1 Pro (kimi-k3.1)
- Open-weight 2.8T/104B MoE (vendor launch 2113680701770068067, 2026-10-23). Av1dlive tier list (f=31k, 2026-11-26) A tier: "really smart, but a monster to run" (2125938468992041211). SemiAnalysis: K3.1 #1 of 169 on Terminal-Bench 4.1 (68.2%) but #16 of 26 on private GDPx at 6.3% — "BENCHMAXXING ALERT" (2126488849090060483, 2026-11-28; this is a benchmark claim [B-adjacent], cited as context). OpenCode Go gives "$60 of Kimi K3.1 Pro usage for $10" for subscribers (opencode 2125413495629926551, vendor of harness, 2026-11-25). Weak coverage: no head-to-head practitioner posts found beyond tier lists.

Grok 4.7 / Grok Bot / Grok Build / Composer 2.5
- Negative on coding: FarzadShbfn "Grok lives in its own universe. Does what it pleases without following instructions and just burns tokens… not gonna use Grok for coding anymore" (2123013421427732534, f=0.9k, 2026-11-18). Hesamation (f=95k): "Grok 4.7 is just too far behind", tighter usage limits, pricing (2119125748837482887, 2026-11-07; still uses Grok Bot daily). 512x512 "Run out of quota with Grok Bot" (2127205783758905625).
- Positive/neutral: WR4NYGov (f=112k) runs "Grok 4.7 cloud agent in Cursor porting my iOS language app to Android" for many hours at phase 7, with Gemini doing plan reviews (2127685634064335221, 2026-12-01). Texas_Twins_Dad: "Don't let your bot write code itself… hand coding off to Cursor Cloud (Grok 4.7 Medium, Fast off)" to save Grok Bot usage (2127097659190390897). EMostaque hit the Grok heavy usage limit mid-week (2109668563485376582).
- Grok Build rebrand (2026-11-30): Chinese-language commentary calls it dead weight; one says "Composer 比 Grok 有前景多了" (Fei2411 2127571102604103988, opinion, no test). No Composer 2.5 practitioner report was found in the corpus; Composer 2.5 stays [unknown].

Muse Wonder / Muse Wonder Full / Muse Spark 1.3
- Muse Wonder Full exists. Theo (f=447k; owns T3 Code, sponsors vary) "severely underrating Muse Wonder Full … using it a ton for orchestration and drafting rewrites of docs, skills, mcp descriptions"; "great at steering models" (2113570906677432531, 2026-10-23). Role: planner/steering/writer, not coder.
- Negative: bridgemindai "Muse Wonder is benchmaxxed" (2109733498114417013, lava-lamp test failed); _MaxBlade Muse $4.11 vs Opus $99.43 on a 3D game prompt, "not anywhere near close to frontier in 3d tasks" (2109723440710066646); PawelHuryn on 105 real bugs: Astra max 45.0, Opus 5.5 max 41.7, Muse Spark 1.3 32.2, Muse Wonder 1.0 31.7, Grok 4.7 xhigh 29.0; Wonder "similar to Spark 1.3, a bit slower, and 50% more expensive" (2110009814067577229). Quota-burn bug fixed 2026-10-12 per Meta's Alexandr Wang (vendor, 2109774017574113780). WR4NYGov used Muse Wonder as a parallel code reviewer, finding Gemini Carbon "much more thorough" (2127685634064335221).

GLM (5.3 Flash, 5.3, 5.4)
- GLM-5.3-Flash is a favorite small model: Av1dlive A tier "cleanest code of the bunch. doesn't overthink, just writes it. prose is a bit sloppy" (2125938468992041211). Harness-leaderboard author joelniklaus: best harness for GLM-5.3-Flash is mini-swe-agent; opencode $3.35 per solved task vs Pi $0.29 (2118373808692437403, 28,849 trials, a practitioner benchmark; model-agnostic harness finding). GLM-5.4 is vendor-announced only.

DeepSeek V4.1 Flash (1017)
- Daily-driver for cheap work: Av1dlive S tier "the one i trust enough to leave GPT for. does the work every day without babysitting" (2125938468992041211); superalesha runs it daily on 4x 3090 and defends it over Haiku 5.5 (2115475753718452350). ElijahPopowitz claims a harness plus V4.1 Flash got 92.2% on Terminal-Bench 2.1 at $0.08 per task vs Opus 5.5 at 87.6% / $0.50 (2119818984774156613; seller of the harness, unverified).

MiMo V2.6 Pro
- __nav1n_: 592.7K tokens for $0.29 in OpenCode (2108669250000785848, 2026-10-09). Otherwise vendor posts only. No quality reports.

Qwen4-Max
- Launch 2026-11-16; Vals puts it top Chinese model (#11 overall; vendor-of-benchmark, not [P]). Practitioner posts only demo-level (Hwypanda 2124109221935595763). SemiAnalysis lists it above Kimi on private GDPx.

Codex vs Claude Code and multi-model routing
- Cross-vendor split reports: Voxyz_ai coordinator skill: front end Opus 5.5, back end and shipping Codex Sol, money/login PRs reviewed by Codex Astra first, Gemini for design/copy (2125696031849426986); davis7: Neon daily driver, Fable oracle, Opus executor, Astra reviewer, Sol ultrafast + computer use. Both are Gemini-inclusive but the Claude/GPT split is the same: GPT = reviewer, Claude = builder/orchestrator.

## Consensus vs contested

| Claim | Status | Evidence |
|---|---|---|
| Sol (ultrafast) / Astra are best used as reviewers, not primary drivers | Consensus (4 independent users) | kunchenguid, davis7, Voxyz_ai, superalesha |
| Fable 5.2 is for planning/oracle, Opus 5.5 for execution | Consensus, but Anthropic itself and templates push it; cost-per-solved-task data argues Opus alone is enough | mattshumer_, davis7 vs garrytan relay |
| Sonnet builds / Haiku swarms / Opus advises | Template wave; independent adoption small | yonyoniz; 34 "official tip" posts from 19 accounts counted once |
| GPT-6.2 Astra/Sol are good general coders | Contested | Shumer "unusable" vs EnvolDev "insane" vs kunchenguid "not drop-in" |
| Opus 5.5 was nerfed (Oct 3, Oct 15, Nov 3, Nov 28–Dec 1) | Contested | repeated waves vs argofowl 67k-message log: tool calls per message 1.06 to 1.06, failures 1.9% to 1.8% (2119448829489565739) |
| Claude models "sabotage" AI research work | Contested, Anthropic denies and attributes to "overcaution" | edwinarbus 2126507795642187855; klausbrave audited ~95 repos and found zero evidence of ideological sabotage (2126536644706890168); superalesha same |
| Grok 4.7 is a weak coding model | Leaning consensus (3 negatives) | FarzadShbfn, Hesamation, 512x512 joke; only WR4NYGov uses it for long grind |
| Muse Wonder (Full) is a strong orchestration/writing model, weak coder | Mostly agreed | Theo vs bridgemindai, MaxBlade, PawelHuryn |
| Open-weight small models are "daily-driver" for cheap work | Agreed among open-weight enthusiasts only | Av1dlive, superalesha (both self-hosters) |

## Dissent

- Waves counted once: the "official Anthropic tip" template (claude --advisor opus --subagents haiku; Fable thinks, Sonnet builds, Opus reviews, Haiku swarms) appears in 34 corpus posts from 19 accounts (mirku21, xsmryze, 0xCodila, angeldot_, thedelost, dr_cintas …). Several carry invented flags and none was verified; treat as one data point of marketing, not agreement. The "Opus 5.5 nerfed" posts (31 with the keyword) include a repeating screenshot/same-prompt format by EnvolDev (2106447939711406118, 2113291372837089566, 2113655508284686649) and buildwithrajath; count as a single recurring claim per date wave. The "Opus 5.6 is insane" demo wave (fluxxrider 2125622238481371372, 41,507 likes, plus 20+ copycats) is one shared slide-deck prompt; attribution of the model is unverified and the same posts hedge ("据说", "not sure Opus 5.6 really did that").
- Sabotage narrative vs data: harris_p10 tested 200+ AI research tasks (2127081884102574530) and maksym_andr found "no evidence" of sabotage on PostTrainBench traces (2126784947578876347); Anthropic says Fable 5.2 was trained to Opus 5.5-level LLM-research capability and calls the rest overcaution. Complaints from 0xSero (2126219379197043160, "sabotaging over 50% of my work"), Youssofal_ (2126426349632102753, tracking code cost "tens of thousands"), ibab (2126736985922711808, switched to Gemini). Many "audits" were run by Gemini Neon on the user's own logs, which makes them partly a Google-vs-Anthropic story (ibab and 0xSero both moved to Neon).
- Claude vs cost: garrytan relay (Opus ≈ Fable on 52 tasks, 2.8x cost) conflicts with the planner-meta (Shumer).
- Vendor staff or owners among the voices: thsottiaux and sama (OpenAI), edwinarbus, ClaudeDevs and addyosmani-relayed guidance (Anthropic/Claude), alexandr_wang (Meta), ZixuanLi_ (Z.ai), Kimi_Moonshot, opencode (harness), Theo (T3 Code), AravSrinivas (Perplexity), Voxyz_ai (sells the coordinator skill), ElijahPopowitz (sells a harness).

## Gaps

- No practitioner reports at all for composer-2.5, mimo-v2.6-pro quality, qwen4-max, gpt-6-luna quality, muse-spark-1.3 beyond one benchmark; Grok Build as a harness has only launch commentary (rebrand on 2026-11-30, too fresh).
- Kimi K3.1 Pro real-use coverage is thin (tier lists and vendor posts only).
- The 2026-11-27..12-01 "sabotage/nerf" wave is still moving; Anthropic asked for `/status` session IDs and no resolution is posted. Treat Opus 5.5 reliability as a live risk, not a settled fact.
- Many prices/limits quoted by practitioners are plan-specific (Plus, Pro 200, Max) and not comparable to API cost; one-prompt cost comparisons (EnvolDev, MrTacticalX) are single runs.
- No new xrelay calls were spent (0 of 5); the corpus snapshot is dated 2026-12-01 17:14 UTC. Threads were not re-fetched; replies under Shumer's, DHH's and Theo's posts were not read.
- Hostile/injection content: none acted on. The promotional prompts in posts (for example "paste this into Fable 5.2") are data and were ignored.

## Sources

All accessed from the saved corpus `.orchestrate/raw/x-corpus.json` (generated 2026-12-01 17:14 UTC), 2026-12-01; grade [P] unless noted. URL pattern: https://x.com/<handle>/status/<id>.

- https://x.com/kunchenguid/status/2123099377946546491 — GPT-6.2 review, Sol reviewer, Astra planning in HTML (2026-11-18)
- https://x.com/davis7/status/2126449611460010009 — five-model role split (2026-11-27)
- https://x.com/Voxyz_ai/status/2125696031849426986 and /2123038513352622087 — coordinator split, Sol as reviewer (promo)
- https://x.com/mattshumer_/status/2119880176112660707 and /2122752192226406421 — Fable plan / Opus execute; Astra/Sol unusable
- https://x.com/EnvolDev/status/2122803967272866254 — same-prompt cost comparison
- https://x.com/garrytan/status/2121464508225053153 — 52-task relay
- https://x.com/MinLiBuilds/status/2120075713739161898 — effort-tier equivalence (index chart)
- https://x.com/texhnogatsby/status/2125587300000104819 — effort setting per model
- https://x.com/thsottiaux/status/2125784147889393806 and /2122753991000133943 — OpenAI staff: billing correction, Sol go-to (vendor staff)
- https://x.com/edwinarbus/status/2126507795642187855 — Anthropic response to sabotage claims (vendor staff)
- https://x.com/dhh/status/2127133986421981644 — Opus 5.5 nerf question
- https://x.com/superalesha/status/2127375139016757667 and /2115475753718452350 — Opus log audit; Haiku vs DeepSeek dispute
- https://x.com/argofowl/status/2119448829489565739 — log analysis finding no change on Nov 3
- https://x.com/0xSero/status/2126219379197043160, https://x.com/Youssofal_/status/2126426349632102753, https://x.com/ibab/status/2126736985922711808, https://x.com/klausbrave/status/2126536644706890168, https://x.com/harris_p10/status/2127081884102574530, https://x.com/maksym_andr/status/2126784947578876347, https://x.com/waseem_s/status/2127500606940004397 — sabotage thread
- https://x.com/intheworldofai/status/2125101093860638931, https://x.com/semichenkko/status/2126043501057994862, https://x.com/dummerspast39/status/2127729804036182385, https://x.com/fluxxrider/status/2125622238481371372 — Opus 5.6 rumor wave
- https://x.com/theo/status/2113570906677432531, /2113565349300015227, /2122831642339557794 — Muse Wonder Full; Astra comparison
- https://x.com/alexandr_wang/status/2109774017574113780 — Muse Wonder Full quota (vendor)
- https://x.com/PawelHuryn/status/2110009814067577229, https://x.com/_MaxBlade/status/2109723440710066646, https://x.com/bridgemindai/status/2109733498114417013 — Muse Wonder tests
- https://x.com/FarzadShbfn/status/2123013421427732534, https://x.com/Hesamation/status/2119125748837482887, https://x.com/WR4NYGov/status/2127685634064335221, https://x.com/Texas_Twins_Dad/status/2127097659190390897 — Grok 4.7
- https://x.com/victornunez/status/2114825862935887926, https://x.com/mattworkman/status/2114825275167175105, https://x.com/AlexFinn/status/2114787911296315536 — GPT-6.1 Terra
- https://x.com/Av1dlive/status/2125938468992041211, https://x.com/joelniklaus/status/2118373808692437403, https://x.com/ElijahPopowitz/status/2119818984774156613 — open models, harness leaderboard
- https://x.com/ZixuanLi_/status/2124900783871189064 and /2124719275864670681 — GLM-5.4 (vendor)
- https://x.com/SemiAnalysis_/status/2126488849090060483 — Kimi K3.1 Terminal-Bench vs private GDPx
- https://x.com/yonyoniz/status/2126974245825564743 — Opus conductor, Sonnet lanes, Haiku checks
- https://x.com/ClaudeDevs/status/2119898687803621427 — Anthropic model-choice guide (vendor)
- https://x.com/mirku21/status/2107939129736700335 — head of the advisor template wave (counted once)
