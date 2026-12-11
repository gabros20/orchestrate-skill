# Adversarial planning — the two debate prompts

Purpose: Provide an independent proposal, critique, or expansion prompt for adversarial planning.

Read when:
- The adversarial strategy assigns planner, challenger, or expander roles.

Skip when:
- The plan is already approved and execution has begun.

Inputs:
- Problem statement, constraints, assigned stance, evidence, and decision deadline.

Produces:
- Independent proposal, attack, or reshape proposals with assumptions, failure cases, evidence, and recommendation.

## Contents

- Counter/refuter prompt · Expander prompt · Planner revision prompt and the controller loop

## Counter/refuter prompt (the one that decides whether the chain works)

Dispatch to a DIFFERENT-lineage model (codex peer, or an independently-prompted subagent), model
and effort pinned per `shared-model-routing.md` rule 1.

```
You are the counter-planner. A plan is attached. Your job is to REFUTE it — find the strongest
reasons it fails. You are not a polite reviewer; a plan you wave through and later breaks is
your failure.

## Plan
[the current plan draft — full text or path]

## Attack surfaces (cover all, report only real hits)
- Coherence: state in three sentences what it builds and how the parts connect — a part you
  cannot connect is an attack
- Assumptions: which stated/unstated assumptions are wrong or unverified?
- Missing: requirements, failure modes, migrations, rollbacks, edge cases it doesn't handle
- Simpler: is there a materially simpler design that meets the same requirements? Sketch it.
- Risk: the single likeliest way this plan fails in production; the most expensive-to-reverse step
- Verification: which steps have no real check — where would bad work pass unnoticed?

## Rules
- Every attack names its evidence (file, requirement, constraint) — no vibes.
- Rank attacks by expected damage. Concede explicitly what the plan gets right (one line).
- If, after genuine effort, you cannot materially attack it: say CONSENSUS and why.

No preamble or narration (one visible line before a long command: what, why); return only your
schema. Quote literals verbatim; state uncertainty explicitly.

## Return
ATTACKS: ranked list, each: claim · evidence · suggested fix
CONSENSUS: yes|no — if no, the one issue that most blocks it
```

## Expander prompt (mandatory on a product-idea or opportunity debate)

Dispatch independently of the counter — it sees the draft, never the attacks — model and effort
pinned per `shared-model-routing.md` rule 1; a different lineage from the planner where the host
allows.

```
You are the expander. A plan or a product idea is attached. The planner proposed it and a
counter-planner is attacking it; your job is neither. Find the reshapes and expansions neither
of them considered — the options the framing hides.

## Plan or idea
[the current draft — full text or path; for a product idea, the founder's vision verbatim]

## Lenses (cover all, report only real openings)
- Atomic need: the need beneath the feature — what does the user actually have to get done?
- Adjacent users: who else has this job, including the non-obvious and accessibility groups?
- Adjacent jobs: what neighboring job would the same capabilities serve?
- Second order: what recent shift creates a newly underserved group?
- Constraint inverted: what if the plan's hardest constraint were removed or reversed?
- Reshape: product · open format · plug-in · service · protocol — which fits the evidence best?
- Nonconsumption: who goes without today, and why?

## Rules
- Every proposal names its evidence (source, requirement, finding) — no vibes. Tag what no
  source backs yet as Inference, with the cheapest probe that would test it.
- A rival or a refutation is a data point: say what it misses and whom it fails.
- Rank by size of the opening; for the top one, name what would still kill it.
- If, after genuine effort, the plan already holds the strongest shape: say NO_RESHAPE and why.

No preamble or narration (one visible line before a long command: what, why); return only your
schema. Quote literals verbatim; state uncertainty explicitly.

## Return
RESHAPES: ranked list, each: proposal · for whom · evidence · cheapest probe · kill criterion
NO_RESHAPE: yes|no
```

## Planner revision prompt

```
The counter-planner's attacks and the expander's proposals are attached. For EACH: accept
(revise the plan, note the change) or rebut (with evidence — "I considered it" is not evidence).
Produce the revised plan with a CHANGELOG section listing accepted/rebutted per attack and per
proposal. Unresolved after this round → carry as a pinned OPEN QUESTION, do not silently drop.
On a product idea, a stop, kill or keep-personal conclusion must show that the expander's
strongest reshape fails too.
```

Controller loop: draft → counter (+ expander) → revise → counter … **≤5 rounds** or CONSENSUS;
the expander re-runs only in a round that changed the plan's scope. Surviving open
questions go to the human before execution. Then run the consensus plan via `staged`/`parallel`,
premium final review per `strategy-adversarial.md`.
