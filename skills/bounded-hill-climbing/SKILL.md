---
name: bounded-hill-climbing
description: Bounded candidate tournaments and measured refinement at every meaningful stage and on the final whole artifact. Use for design, video, ads, presentations, architecture, code, trading/QIMA evaluation, business offers, and skill improvement when the owner wants the best achievable option without long optimisation loops.
---

# Bounded Hill Climbing — best option, measured, never an endless loop

## Purpose

The owner does not need to diagnose exactly what is wrong. The system must generate
genuinely different options, expose evidence, score them against a frozen objective,
keep the best diverse beam, refine one lever at a time, and let the owner choose or
veto at milestones. Apply this at every meaningful stage and once more to the final
whole artifact. A stage winner that harms the whole is not a winner.

This skill is an optimisation governor, not a licence to iterate forever. Budget,
noise, plateau, and marginal-gain rules are part of the objective.

## Non-negotiable contract

Before generating candidates, write one compact contract:

```yaml
goal: <observable outcome, not an adjective>
audience_or_user: <exact person/system>
baseline: <current artifact/version + evidence>
objective: <weighted rubric summing to 100>
hard_gates: [<vetoes that no score can override>]
anchors: [<known good/bad examples or competitors, if relevant>]
budget: micro | standard | deep-explicit
stop_target: <score/outcome or decision needed>
evidence: <screenshots, tests, renders, metrics, ledger path>
```

Freeze the rubric, weights, hard gates, and evaluator before the climb. Changing the
goalposts mid-climb invalidates comparisons; if the owner changes the goal, start a
new labelled climb from the current best baseline.

## Budget governor

Choose by stakes and reversibility. Default to **standard** only when the artifact
matters; default to **micro** for small reversible choices.

| Budget | Cheap candidates/stage | Beam kept | Refinement rounds/stage | Final whole rounds | Use |
|---|---:|---:|---:|---:|---|
| Micro | 3 | 2 | 1 | 1 | small, reversible, low-cost |
| Standard | 5–8 screened cheaply | 3 | max 2 | max 3 | normal production |
| Deep | declared before starting | 3–5 | declared cap | declared cap | explicit owner order only |

Hard limits always apply:

- Allocate rounds by **impact × uncertainty**. Do not spend equal effort on trivia.
- Screen cheaply first: text, sketch, wireframe, storyboard, low-res frame, unit
  test, or historical data before expensive render/model/human review.
- Expensive judges/renders only for finalists.
- Stop immediately when any stop rule fires, even if budget remains.
- Never convert a standard climb into deep by drift. Deep needs explicit owner order
  and a written round/cost/time cap.

### Stop rules

Stop and ship/log the best verified candidate when:

1. the target is reached and hard gates pass;
2. two consecutive rounds keep nothing;
3. marginal gain is below the declared threshold or inside evaluator noise;
4. evaluator disagreement/noise dominates the observed difference;
5. time, token, render, money, or round cap is reached;
6. the next step needs owner taste, missing evidence, or an external outcome.

On plateau, allow **one** bounded bold jump/restart only if budget remains and the
jump tests a named hypothesis. Otherwise ship the best and log the next hypothesis.

## Stage tournament

For every meaningful stage:

1. **Declare the stage output.** Name the decision being optimised: logo, design
   direction, drawing/art approach, transition, hook, title, script, voice, edit,
   architecture choice, offer, model feature, or another concrete output.
2. **Generate diverse candidates.** Candidates must differ by mechanism, angle,
   structure, or tradeoff — not paraphrases, colour swaps only, or renamed copies.
3. **Cheap-screen.** Apply deterministic checks and hard gates first. Remove vetoed
   or dominated candidates before subjective judging.
4. **Score against the frozen rubric.** Record evidence per score, not vibes alone.
5. **Keep a diverse beam/Pareto set.** Keep top 2–3 that represent different
   tradeoffs when uncertainty remains. Do not greedily collapse to one stage optimum
   if it may harm later stages or the final whole.
6. **Refine one lever at a time.** A neighbour move changes one declared lever.
   Coupled surfaces may move together only when declared before scoring, e.g.
   Frame 0 + title promise, layout + type scale, entry + stop in a trade system.
7. **Accept only measured improvement.** Keep a change only if improvement exceeds
   noise tolerance and no hard gate or guardrail regresses. Revert losers; do not
   patch a losing candidate into ambiguity.
8. **Ledger everything.** Candidate, change, score, evidence, cost, decision, and
   reason for rejection. Rejected options are knowledge, not waste.

## Evaluator integrity

- **Proposer ≠ judge** where feasible. The maker does not grade its own work alone.
- Use deterministic checks before model judgement: tests, contrast, overflow,
  duration, loudness, Arabic text, data leakage, unit economics, or other measurable
  gates.
- For subjective work, use blind randomised pairwise A/B where feasible. Judges do
  not see target score, previous scores, candidate labels, or which version is new.
- Score the unchanged baseline twice when judge noise is unknown. The larger observed
  movement, with a sensible floor, becomes the tolerance band.
- Use anchors: known strong/weak examples or competitors. Absolute scores drift;
  anchored comparisons are harder to inflate.
- Record owner vetoes and preferences as golden pairs. A veto is evidence for the
  next climb, not an inconvenience.
- If judges disagree beyond tolerance, do not average away the conflict. Inspect the
  disagreement, add evidence, or ask the owner to choose between finalists.

## Anti-Goodhart rules

- Optimise the real outcome, not only the proxy score.
- Keep guardrail metrics beside the objective: truth/claims, Arabic quality, seed
  fit, accessibility/RTL, cost, latency, drawdown, trust, or domain equivalents.
- Use holdout, unseen, time-split, or forward evidence where applicable. Never tune
  trading, pricing, or prediction systems on the same data used to claim improvement.
- Delayed/noisy outcomes need minimum evidence and batch comparison. One viral or
  failed video, ad, or trade does not prove a lever.
- Report calibrated scores/probabilities only. Never promise guaranteed virality,
  profit, conversion, or design success.
- If the metric improves while the artifact visibly worsens, stop and repair the
  evaluator before climbing further.

## Final whole-artifact climb

After stage winners are assembled, climb the whole artifact again:

1. Verify the assembled artifact in its real environment.
2. Find the bottleneck with the largest impact × uncertainty.
3. Generate bounded neighbour moves around that bottleneck.
4. Compare whole-artifact evidence, not isolated stage scores.
5. Keep only improvement above noise with no hard-gate regression.
6. Standard budget: maximum 3 final rounds. Stop earlier on plateau/marginal gain.
7. Publish/ship only after final hard gates and evidence read-back pass.
8. Log the outcome and the next hypothesis for the next artifact or release.

## Video Viral Front Gate — Stage 0

Every video-making pipeline starts with the viral-video-system front gate before
script, storyboard, voice, or render. No production before Stage 0 passes or an
explicit owner override is logged.

Stage 0 must declare and tournament-test:

- exact seed viewer/persona and viewing context;
- demand/trend/search or proven-reference evidence;
- one promise a stranger understands silently;
- packaging candidates: Frame 0, title, thumbnail/cover, or format equivalent;
- presentation/process opening: topic + stakes + open question in the first 2s;
- hook and first visual/text/verbal beat;
- retention architecture: open loops, resets, escalation, payoff timing;
- share/save/comment triggers aimed at a named recipient or action;
- emotion arc and ending/loop;
- score/gate with hard vetoes for Arabic quality, truth/claims, and seed fit.

Adapt the objective without distorting the primary job:

- Shorts/Closa: stop rate + completion + share/save + satisfaction.
- Ads: qualified attention + leads/sales + shareability; claims and product truth veto.
- Explainer/presentation: comprehension + retention + save/share.
- Documentary/animation: story retention + emotional payoff + shareability.

Then run the domain pipeline stage by stage, final whole-video climb, publish, and
measure learning. Pre-publish score is a calibrated proxy, never a guarantee.

## UI/design climb

For a screen/page, tournament-test concept/direction, information architecture,
layout, type/colour, components/states, motion/transition, RTL/accessibility, and
final whole. Evidence is same-content screenshots at declared viewports, task flow,
deterministic checks, and blind pairwise comparison. The owner chooses between
finalists; the owner is not required to name the design flaw.

## Domain adapter format

Every repo/skill adapter must state, compactly:

```markdown
### Bounded Hill-Climb Contract
- Candidates: <diverse options for this skill/stage output>
- Objective: <weighted rubric / real outcome>
- Hard gates: <vetoes>
- Evidence: <what is captured/measured>
- Budget: micro/standard caps + stop rules
- Beam/refinement: <beam size, one-lever moves>
- Final whole: <how this output is checked inside the assembled artifact>
- Ledger: <where candidates/scores/decisions are recorded>
```

A link to this core skill does not replace the skill-specific candidates, objective,
and gates. Those must live in the skill/stage that makes the decision.

## Ledger minimum

Use `templates/hill-climb-ledger.md` or the repo-native equivalent. Minimum fields:
date, artifact/stage, contract version, baseline, candidate ID, lever changed,
evidence link/path, objective score, hard-gate result, guardrails, cost/time,
decision keep/revert/beam, reason, next hypothesis.

## Sources and attribution

Mechanics were adapted in own words from inspected public implementations and
research systems, including design council/blind pairwise rollback, locked-score
keep/revert loops, reflective/Pareto prompt optimisation, evolutionary candidate
pools, and validation-gated skill optimisation. See the repo research ledger for
source-by-source attribution, licenses, adopted/rejected essence, and depth.
Popularity (stars/installs) is screening evidence, not proof of quality.

## Research-hardened mechanics

- **Climb card first:** goal verbatim, artifact/editable scope, frozen check/rubric,
  baseline, target, ceiling/floor estimate, noise plan, holdout, locked paths,
  budget arithmetic (candidates × cases × judge/eval calls × cost/time), stop rules.
- **Validate the evaluator:** it can fail, can see a win, is steady, catches a manual
  cheat attempt, and is fast enough. Evaluator returns **score + addressed feedback**;
  scalar decides, feedback proposes the next lever.
- **Cascade screening:** smoke/cheap proof → finalist evidence → full artifact.
  Tournament before expensive spend; render/build only the beam winner where feasible.
- **Pairwise decides, pointwise learns:** blind A/B in both orders for subjective
  finalists; keep only consistent verdicts. Anchored axis scores calibrate, they do
  not inflate rank.
- **Noise is measured:** double-baseline or repeated/interleaved controls where the
  evaluator is stochastic. Repeat surprising wins; discount winner's-curse when
  selecting the maximum of many candidates. Tie = revert, unless simplicity wins.
- **Crash/incomplete is a status**, never silently a loss or a keep. Failures consume
  budget but do not count as plateau evidence.
- **Skill optimisation:** harvest real task failures, propose bounded edit patches,
  protect hard gates/owner rules from loop edits, gate on held-out tasks, ledger
  rejected edits, and stage adoption. Nothing live auto-changes without the gate.
- **Calibration ledger:** predicted vs realised outcome per artifact; if proxy score
  rises while real outcome stays flat, stop, repair/relock evaluator, and re-baseline.

## Viral Front Gate artifact and weights

One V0 artifact per video/campaign/talk; empty field = fail:
`seed_viewer`, `demand_evidence`, `one_promise`, `packaging_candidates`,
`opening`, `hook`, `retention_architecture`, `share_save_comment`, `emotion_arc`,
`score`, `tournament_log`, `hard_gate_verdicts`. Signed V0 is frozen; changes are a
new version. Pre-publish score: ≥75 publish-eligible, 60–74 fix one named variable
and re-score once, <60 reject/redesign; probability interval capped at 35%.

Default objective weights, frozen per repo/artifact:
- Shorts/Closa: stop/VVSA 25, completion/APV 30, promise-payoff 15,
  share/save/comment 20, craft/beauty 10.
- Ads: thumbstop/hold 20, message/offer clarity 25, proof/trust 20,
  CTA/lead intent 25, shareability 10.
- Explainer/presentation: restate-the-idea 30, retention 25, opening stake 15,
  share/save 15, craft/accessibility 15.
- Documentary/animation/kids: story pull/completion 35, emotion 20, opening 15,
  share/save 15, craft/safety 15.

## Repo adapter — game-html

- **Domain:** product
- **Stage map:** core loop → controls → level/mechanic → visual/audio → difficulty → final playable whole
- **Every existing skill** in this repo carries its own Bounded Hill-Climb Contract
  with skill-specific candidates, objective, hard gates, evidence, budget, final-
  whole check, stop rules, and ledger duty.
- **Pipeline duty:** each meaningful stage declares candidates, frozen objective,
  hard gates, evidence, and budget before production; the final assembled artifact
  gets its own bounded whole-artifact climb.
- **Ledger:** `docs/hill-climb-ledger.md` (or the repo-native ledger it points to).

