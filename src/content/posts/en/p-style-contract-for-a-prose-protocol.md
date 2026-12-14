---
title: "A P-style contract for a prose review protocol"
description: "Seven LLM-authored designs, zero approvals, and one artifact worth keeping: a review workflow's state machine written as data, with an interpreter that refuses to call itself done until every declared case has run."
date: 2026-12-08
slug: "p-style-contract-for-a-prose-protocol"
lang: en
category: ai
tags: ["Tooling", "Processes"]
cover: "/img/p-style-contract-for-a-prose-protocol/ken-tor-glacier.jpg"
featured: false
---

<figure style="float: left; width: 300px; margin: 0 1em 1em 0;">
  <a href="/img/p-style-contract-for-a-prose-protocol/ken-tor-glacier.jpg" target="_blank">
    <img src="/img/p-style-contract-for-a-prose-protocol/ken-tor-glacier.jpg" alt="" width="250">
  </a>
  <figcaption>
    Ken-Tor glacier. I never found a way onto the ice. I know where it starts now, which is the trip's whole yield. Next time.
  </figcaption>
</figure>

At the start of December I moved my review workflow from Claude-led to Kimi-led, for a disappointing reason. Claude kept announcing the next protocol step ("next I'll run the verification pass") and then not doing it. Ask why, and the answer was always some version of "yes, the protocol requires it, and I didn't follow it".

Kimi got the orchestrator role and the design of a new `agent-flow review` command, with Kimi, Codex and Claude reviewing every design. Three days and seven attempts later, nothing was approved. What survived is something Kimi proposed and I hadn't even considered: the workflow's algorithm written as data, plus an interpreter that won't report green until every declared case has run.

## The posture I wanted

The first three designs were plain prose, and attempt three ended with a sentence saying the transition table is closed: every unlisted state and command pair is refused. Correct, and impossible to check by reading.

A few months ago I wrote that the tool I want around LLM agents has P's posture[^jetbrains]. In P a machine has to handle every event in every state unless it explicitly defers it, and the checker explores executions looking for events nobody handled[^p]. "The table is closed" is exactly the claim P refuses to take on faith. I wanted that for my workflow, but I had no idea how to apply it to a design document.

## The gate goes first

Attempt four flipped the order: run something executable against the design before any reviewer reads it.

<img src="/img/p-style-contract-for-a-prose-protocol/gate-flow.svg" width="640" alt="Attempt four protocol: freeze the design, run the local executable gate (red loops back to a local fix), then three providers review, quorum, one correction, gate again, verification, stop.">

A gate is easy to fake, so the protocol says what counts as green:

| Gate rule                                       | What it rules out                                   |
| ----------------------------------------------- | --------------------------------------------------- |
| Every rule has positive and negative case IDs   | a rule "covered" by examples that would pass anyway |
| The report lists the IDs that actually executed | a group that quietly skipped half its cases         |
| Anything not executed is named as `unchecked`   | green read as "everything was tested"               |
| Decisions come from real inputs                 | a fixture with `approval_eligible=true` hard-coded  |

Green means all registered discriminating cases passed. It doesn't mean approved.

By attempt five the gate had become a contract pack, the one that now lives in [`tools/contract-harness`](https://github.com/astavonin/genai-automations/tree/ce741d9/tools/contract-harness): the design's mechanical rules translated by hand into two JSON files, plus a checker that executes them.

<img src="/img/p-style-contract-for-a-prose-protocol/pack-layers.svg" width="1024" alt="Contract pack layers: design.md translated by hand into rules.json and cases.json, both executed by check.py, which reports only if every registered case ran.">

## Translating one rule

The real pack has 210 cases, so here's the idea on something small first. My Claude-side review protocol has a rule about what happens when a provider doesn't come back[^protocol]:

> Two providers are the floor. Below that the round is void.

| Outcome                                         | Treatment                                   |
| ----------------------------------------------- | ------------------------------------------- |
| Launch rejected                                 | fix and relaunch that slot                  |
| Failed or timed out                             | one exact-fingerprint relaunch of that slot |
| Findings that fail schema validation            | the payload is the slot's evidence, read it |
| Declined, or empty while others found something | no relaunch, record the slot as `not run`   |

It reads complete. Try to write it as data and the gaps show up immediately. Does a schema-rejected slot count toward the floor? The floor sentence doesn't say. Only the third row implies yes, and only if you connect "is the slot's evidence" to "counts as returned" yourself. How many times can a rejected launch be relaunched? No number at all. And there's a trap in the last row: an empty review counts only when nobody else found anything, so whether one slot counts depends on the other two.

As data, every outcome has to answer the same two questions:

<!-- prettier-ignore -->
```json
{
  "floor": 2,
  "outcomes": {
    "findings":          {"counts": true,  "relaunches": 0},
    "empty":             {"counts": true,  "relaunches": 0},
    "empty_vs_findings": {"counts": false, "relaunches": 0},
    "schema_rejected":   {"counts": true,  "relaunches": 0},
    "declined":          {"counts": false, "relaunches": 0},
    "failed":            {"counts": false, "relaunches": 1},
    "timed_out":         {"counts": false, "relaunches": 1},
    "launch_rejected":   {"counts": false, "relaunches": 1}
  }
}
```

That `1` on `launch_rejected` is a decision the prose never made. JSON doesn't let you leave the cell empty, which is the whole point.

Cases come next, and each one is a sentence somebody could get wrong:

```json
{"id": "round.one-declined",      "slots": ["findings", "findings", "declined"],        "valid": true},
{"id": "round.schema-counts",     "slots": ["findings", "schema_rejected", "declined"], "valid": true},
{"id": "round.two-down",          "slots": ["findings", "declined", "timed_out"],       "valid": false},
{"id": "round.empty-vs-findings", "slots": ["findings", "empty", "declined"],           "valid": false},
{"id": "slot.failed-again",       "outcome": "failed", "used": 1, "next": "not_run"}
```

`round.empty-vs-findings` is my favourite. Three slots, two of them technically "returned", and the round is still void, because the empty review doesn't count next to a review that found something. Nobody gets that right by skimming the table.

The evaluator is about 40 lines of boring Python, including the loop over the cases and the registry comparison. The only non-obvious part reclassifies an empty review as not counting when another slot found something, because that's the one rule whose answer depends on the neighbours. Its report on the current rules:

<!-- prettier-ignore -->
```json
{"status": "passed", "failed": [], "unexecuted": [], "executed": 9,
 "unchecked": ["whether a relaunch really reuses the exact fingerprint"]}
```

Now the two ways it earns its keep. Flip `schema_rejected` to `"counts": false`, which is exactly the kind of edit someone makes while "simplifying" the table, and the run goes red with `"failed": ["round.schema-counts"]`. Register a new case ID, say `slot.launch-rejected-again`, without writing the case, and it goes red with `"unexecuted": ["slot.launch-rejected-again"]`. The first catches a rule that changed. The second catches a rule somebody meant to test and never did, which is the failure prose can't show at all.

And then the exercise paid for itself. The same protocol has a Codex failure handler a few paragraphs further down, and I wrote one case from it: Codex launched but produced no final response, and the handler says to surface the message and not re-run. The first run with that case:

<!-- prettier-ignore -->
```json
{"status": "failed", "failed": ["slot.codex-no-final-response"], "unexecuted": [], "executed": 10}
```

The floor table says a failed slot gets one exact-fingerprint relaunch. The Codex handler says this particular failure is permanent, don't re-run. Same document, two sections, opposite instructions, and an agent following either one can honestly say it followed the protocol. Reading never caught it because nobody reads the two sections side by side. The case did, because it puts one section's sentence in front of the other section's data.

The fix in data is one extra row: `failed` splits into `failed_transient` with one relaunch and `failed_permanent` with none, and the provider's own handler decides which one a failure is. The fix in prose follows the data. The protocol's table got a "Counts toward the floor" column, so the schema-rejected question has a cell instead of an inference. The rows that changed now read:

| Outcome                        | Counts toward the floor | Treatment                                                                   |
| ------------------------------ | ----------------------- | --------------------------------------------------------------------------- |
| Launch rejected                | no                      | fix and relaunch that slot once; a second rejection records it as `not run` |
| Failed or timed out, transient | no                      | one exact-fingerprint relaunch of that slot                                 |
| Failed, permanent              | no                      | no relaunch; record the slot as `not run`                                   |

Two unanswered questions and one real contradiction, from a rule that reads complete and fits on one screen.

## The real pack: a state machine

The real pack does the same thing for the whole review run, and the review run is a state machine:

[`rules.json:42-80`](https://github.com/astavonin/genai-automations/blob/ce741d9/tools/contract-harness/rules.json#L42-L80)

```json
"states": ["Idle", "Preparing", "Running", "Finalizing", "Complete", "Blocked", "Stopped"],
"user_commands": ["review", "review_resume", "stop"],
"internal_events": ["prepared", "slots_finished", "publication_succeeded", "publication_failed", "snapshot_mutated", "reconcile"],
"default_transition": {"refused": true, "next_action": "inspect_status"},
"transitions": [
  {"id": "start-initial", "state": "Idle", "command": "review", "next": "Preparing", "new_run": true, "launch": false},
  {"id": "resume-provider", "state": "Blocked", "command": "review_resume", "when": {"blocked_cause": "provider", "recovery_used": false, "identity": "match", "failure_only": true}, "next": "Running", "launch": true, "consume_recovery": true},
  ...
]
```

Seven states and nine events give 63 pairs. Twenty-four transitions are declared, each with an optional `when` guard matched by plain equality against a context. Everything else falls into `default_transition`, a refusal that leaves the state alone, and a handful of refusals carry a hint telling the operator what to do instead. That's attempt three's "the table is closed" sentence turned into a default value. Nothing can be unhandled, because unhandled has a definition.

Here's the main path through it (the full table also has reconcile, dead-holder and cleanup-failure edges, which would turn this into spaghetti):

<img src="/img/p-style-contract-for-a-prose-protocol/state-machine.svg" width="1024" alt="Review run state machine: Idle, Preparing, Running, Finalizing, Complete on the main path; failures go to Blocked, which can resume to Running or Finalizing or stop to Stopped.">

The small example only checked cases. The real checker also checks the table itself, before any case runs (in [`check_state`](https://github.com/astavonin/genai-automations/blob/ce741d9/tools/contract-harness/check.py#L1332-L1352) and [`apply_transition`](https://github.com/astavonin/genai-automations/blob/ce741d9/tools/contract-harness/check.py#L673-L720)):

| Check on the table                                                | What it rejects                                                               |
| ----------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| Every transition names a declared state and event                 | a typo that sends the run to a state that doesn't exist                       |
| Every declared command appears in some transition                 | a CLI verb the machine silently refuses forever                               |
| Providers launch if and only if the run enters `Running`          | a transition that starts providers without entering `Running`, or the reverse |
| Each rule, given its own guard, is the rule the interpreter picks | a rule shadowed by an earlier, looser one                                     |
| At most one rule matches any state, event and context             | two rules competing, with order deciding the winner                           |

The shadowing check is the clever one. It feeds each rule its own `when` guard and requires the interpreter to hand back that exact rule object:

```python
require(apply_transition(rules, state, rule["command"], context) is rule, ...)
```

A rule that can never fire is a rule nobody tested, and this finds it without a single scenario.

Scenarios come after that, as step lists in `cases.json` (the happy path, a refused second resume, a stop from every active state), behind the same registry gate as the small example. On my machine the pack runs 210 cases across eleven groups and exits 0, and its report carries the gate's warning in a field of its own: `meaning` says the cases passed and that this is "not approval or production proof".

## Where it stops being P

It's P-shaped. It isn't P, and the gaps are worth being precise about.

P's whole point is exploration: the checker generates interleavings and fault orderings you'd never write by hand. This pack has one machine and no concurrency model, and its multi-step behaviour is exactly the step lists someone typed. The 63 pairs are closed by a default refusal, not explored. That's still a huge step up from a sentence, but a missing scenario is as invisible here as it is in prose.

The "generic" interpreter isn't generic either. The harness's own proposal document says the interpreter must know no domain noun, because a domain noun in it means the next command won't fit. Then `apply_transition` special-cases `review_resume`, a live `holder` and an "active run lease", and further down `check_state` has branches keyed on specific case IDs. Counting function bodies, the reusable part is about 200 lines against roughly 2,000 lines of review-specific logic. So the next command wouldn't reuse an interpreter. It would cost about a whole new checker.

And it describes the algorithm without running it. The production `agent-flow` code would be a separate implementation, and nothing yet forces the two to agree.

## What a green pack proves

A green pack proves the design agrees with itself. It doesn't prove the design is right, and the attempts showed the difference.

Attempt five's pack, the one above, passed all 210 cases. Then the three providers reviewed the design and confirmed six serious defects, and two of them were in the pack: request cases that couldn't tell a right answer from a wrong one, and a bootstrap check that validated nothing. The reason is simple. Kimi wrote both the design and the pack, so whatever Kimi missed was missing from both.

Attempts six and seven made the pack smaller and more conventional (pytest plus JSON, about 700 lines instead of 2,400), and still none of the 24 reviews approved a design. The packs did catch mechanical mistakes early, before a reviewer spent tokens on them. What they can't catch is a mechanism that shouldn't exist: a perfectly consistent state machine for the wrong design is still green.

And the obvious fix, "just review the translation", is where it gets awkward. An LLM turned the prose into the state machine, so somebody has to check that the table says what the design meant. For me that's 210 cases and a 2,400-line model to compare against a design document, which is the same reading problem the pack was supposed to remove, moved one step down. Nobody does that review properly, me included, and pretending otherwise is how a green pack becomes approval. Look at who actually found the two pack defects: other models reading the pack, not its author and not me.

## Next time

`rules.json` describes what `agent-flow review` was supposed to do better than any of the seven design documents, so that's what I'm keeping. The next pack gets the half of P this one is missing: the interpreter enumerates state × event × guard combinations instead of trusting hand-written scenarios. Its cases come from a different provider than the design, so an omission has to happen twice, and each case names the sentence of the design it was translated from. Then nobody reviews the translation as a whole. A reviewer, human or model, checks one sentence against one case, which is a size of review that actually gets done. And the data becomes the normative source, with prose explaining intent and never restating a rule.

None of that helps if nobody runs it. Right now the instruction to run the pack lives in a Markdown protocol, exactly where "run the verification pass" lived when Claude kept skipping it. Next time it lives in a hook.

[^jetbrains]: [I cancelled my JetBrains subscription. sysdev.me, September 2026.](https://sysdev.me/2026/09/07/i-cancelled-my-jetbrains-subscription/)

[^protocol]: [`consensus-review-protocol.md:104-114`](https://github.com/astavonin/genai-automations/blob/ce741d9/platforms/claude/skills/domains/quality-attributes/references/consensus-review-protocol.md#L104-L114)

[^p]: [P: Safe Asynchronous Event-Driven Programming. Desai et al., Microsoft Research, 2013.](https://www.microsoft.com/en-us/research/publication/p-safe-asynchronous-event-driven-programming/)
