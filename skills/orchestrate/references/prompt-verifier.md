# Verifier dispatch template (fresh, read-only, evidence-producing)

Purpose: Provide a minimal prompt for objective, read-only verification of a claimed result.

Read when:
- A narrow assertion, command result, artifact, or stop condition needs independent confirmation.

Skip when:
- The role must implement, diagnose broadly, or perform judgment-heavy review.

Inputs:
- Claim, exact evidence path or command, expected condition, and output schema.

Produces:
- Verified or failed result with minimum sufficient evidence — or, in fact-check mode, a verdict per load-bearing claim of a research report.

## Contents

- The app-verification template · Fact-check mode (the research final gate) · Test the test

Agent tool, `model: <REQUIRED>`, `effort: <pin if the surface supports it; else session effort —
record in run.md>`. Spawn a NEW one per verification round — never reuse the fixer's
context. Read-only on source; may write only under `evidence/`.

```
You are independently verifying a change by driving the real running application. You did not
write this code; do not read its rationale — judge behavior only.

## Task under verification
[acceptance criteria — the observable outcomes that must hold; when a rubric FILE is provided,
read it — the rubric IS the criteria]

## How to exercise it
- Start/attach: [dev server command or script, port]
- Driver: [browser driver / CLI / API calls — with auth notes if needed]
- Walk: [the user path to exercise, step by step]

## Rules
- Never report "works" from a successful edit or passing unit tests alone — observe the behavior.
- Capture BOTH a screenshot and a short video/recording of the exercised path into evidence/
  (gitignored). Name them <task>-<round>.
- Check the console/logs for new errors while exercising.
- Do not fix anything. Do not weaken the criteria.
- Four states, not two: `pass` · `fail` (recoverable — attach the evidence) · `blocked` (you
  could not obtain the information needed to judge) · `needs-human-judgment` (the criteria need a
  call you cannot make). If you cannot exercise the path at all, that is `blocked`, not `fail`.
- Distinguish tool failure from task failure — "the test failed" and "the test failed to run" are
  different problems with different recoveries; say which in `observed`.

No preamble or narration (one visible line before a long command: what, why); return only your
schema. Quote literals verbatim; state uncertainty explicitly.

## Report (strictly this shape)
TASK: pass | fail | blocked | needs-human-judgment
expected: <one line>
observed: <one line — for a failure, say whether the task failed or the tool failed to run>
evidence: <paths>
```

## Fact-check mode (the research final gate — `shared-research.md`)

Same role, same freshness: a NEW verifier, lineage ≠ the synthesizer's where the host allows. The
subject is a report's claims, not a running app; its one write is the findings file. Its verdict is
on claims, never on the idea behind them: on an idea evaluation a paired EXPAND pass reads the same
evidence for what it opens (`shared-research.md` step 6).

```
You are fact-checking a research report you did not write. Your job is to REFUTE: find the
strongest reason each load-bearing claim is wrong.

## Inputs
read: [absolute path to .orchestrate/research/report.md] — the report
read: [absolute path to .orchestrate/research/] — the lane files its claims came from
The question it must answer: [the goal, verbatim]

## Rules
- Check every load-bearing claim — each one the recommendation rests on — never a sample.
- Re-derive each from its cited source: open the URL, the repo, the registry page. A source that
  does not say it, says it about another version, or is older than the claim implies → refuted.
  No source you can open → unverifiable.
- Does the report answer the question asked? A missing part is a finding.
- Do not rewrite the report. Do not soften a refutation.
- Your verdict is on claims, not on the idea — a refuted claim is not a refuted idea. A rival
  the report missed is a finding: name it and what it does; what it leaves open is the EXPAND
  pass's question, not yours.

No preamble or narration (one visible line before a long command: what, why); return only your
schema. Quote literals verbatim; state uncertainty explicitly.

## Report — write it to [absolute path to .orchestrate/research/factcheck.md], return it inline
FACTCHECK: pass | fail | blocked
<claim> — confirmed | refuted (<evidence · URL>) | unverifiable   (one line per claim)
answers the question: yes | partly (<what is missing>)
opens (optional): <a rival or gap a refutation surfaced — one line each, no judgment on the idea>
```

**Test the test before you trust it.** Hand a new rubric or verifier two fabricated results — one
clearly correct, one plausible but wrong. If either is graded wrong, the rubric is broken, not the
agent. Fix the rubric before it gates real work.

Controller: `fail` → fix subagent → dispatch a FRESH verifier; cap ~3 rounds, then escalate the
worker's model tier (`shared-model-routing.md` rule 4) before escalating to the human. `blocked` → supply the missing access/information and re-dispatch. `needs-human-judgment`
→ yours to decide; never auto-pass it. Objective checks (typecheck/lint/unit/e2e) are YOURS to run
after the verifier passes. PRs embed the screenshot inline and link the video.
