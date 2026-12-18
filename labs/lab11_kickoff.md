# Week 11 — Extension kickoff
> - **Talk:** [11_kickoff](presentations/11_kickoff.md)
> - **Reading:** [READINGS.md](../READINGS.md), week 11
> - **Module:** 6
> - Also covers stage 3 (wk 12), stage 4 (wk 13) and demo day (wk 14).
> - **Tech guide:** [SOP-12](sops/sop12_can.md) — the CAN link, for teams that take the CAN extension.

**From:** Eng. Samuel Cifuentes — *"Your node works and you can prove it. Now the
product grows: one more computer, one more core or one more bus, and a deadline
that crosses it. You have already measured everything you need to design it. Today
nobody codes: today you **decide**, in writing. Design a mixed-criticality system
before coding, or debug it forever."* — Tracks and extensions in
[PROJECTS.md](../PROJECTS.md); gates in [PROCESS.md](../PROCESS.md).

The examples below are track A with the Linux hub and CAN
([scenario](../PROJECT_SCENARIO.md)). Write yours for your product.

## Pick the extension

One per team; two for teams of four or more.

| Extension | Its hard target (stage 3) | The end-to-end path (stage 4) |
|---|---|---|
| **Linux hub** — a supervisor on the lent Raspberry Pi, PREEMPT_RT, linked to the node by UART (or by CAN, if you also take it) | The hub's hard loop under synthetic load (wk-10 protocol), misses = 0 | Node event → link → hub → actuator |
| **Second node over CAN** | The frame plan's worst-case response, by analysis and measured on the bus | Event on node 1 → frame → actuator on node 2 |
| **Two cores (AMP)** — week 8's split, kept | The hard loop's tail on its own core, under load on the other | Event on one core → IPM hop → actuator |

## What gets decided today (the kickoff ADRs)

| ADR | The decision | The evidence behind it |
|---|---|---|
| **ADR-P1 — Partitioning** | What runs where (cores, node, Linux), and why | Tails: wk 8 (µs, MCU) vs. wk 9 (RT Linux) |
| **ADR-P2 — Timing budget** | The extension's task set with its `REQ` IDs (EARS): H/F/S types, periods, deadlines; one end-to-end deadline split into its hops (track A: node e-stop → pump stop, ≤ 20 ms) | RET §1 task set + §4 RTA/CBS |
| **ADR-P3 — Isolation** | Policy + runtime/period + CPU + IRQs for the hard loop | Week 8's split or week 10's recipe (ADR-004), adapted |
| **ADR-P4 — Functional safety** | **Safe state** (failure ⇒ actuator off) + watchdog: who kicks, who bites, what happens on a bite | Demonstrated at stage 4 |
| **ADR-P5 — The link** *(drafted today, closed at stage 3)* | The messages that cross the link: order, periods, sizes, worst-case response. On CAN: IDs in deadline order and the bus RTA | Week-12 talk: CAN response-time analysis |

## Session tasks

### Task A — Architecture proposal
- Diagram of the system: processes/threads, scheduling policies, CPUs, the link,
  and the critical path marked in red (your sensor → your hard loop → your
  actuator, and the path that crosses the extension).
- **Evidence:** the diagram + the 4 draft ADRs (and the ADR-P5 draft) defended
  before Samuel (in class).

### Task B — Stage plan
- Declare *what number* stages 3 and 4 will demonstrate (not "progress": a number).
- **Evidence:** both targets written in the RET, with their load condition.

### Task C — The spec for the agent
- Nobody on the team writes the soft part of your product (an operator screen, a
  host dashboard or a log parser; never the hard loop). An AI agent builds it from
  your spec. Write the spec as `spec/soft.md` in the team repo:
  1. Its `REQ` IDs in EARS, each with its type (F/S) and a number that a test can fail.
  2. Its budget: the policy and CPUs it may use (the hard loop's core is not one of them, ADR-P3).
  3. The interfaces it may use (the ADR-P5 messages, the loop's status) and the ones it may not.
  4. For each requirement, the measurement that decides it.
- Any agent is fine. Declare the tool and keep the session log (RET §6).
- **Evidence:** the spec in the repo, defended with the ADRs.

## The three milestones

| Week | Milestone | Passes if… |
|---|---|---|
| 12 | **Stage 3 — extension up** | The kickoff ADRs are defended; the extension runs and meets its hard target under the declared load, table presented; ADR-P5 closed (and ADR-003, if you use the two cores) |
| 13 | **Stage 4 — end to end** | The agent-built part integrated and measured against `spec/soft.md` under real interference; the end-to-end path measured hop by hop against its deadline; **the watchdog bites live** (the loop is killed and the actuator goes to its safe state on its own) |
| 14 | **Demo day** | Live demo + **final RET**, with parts, cost and power (§7) + postmortem |

Each milestone is a gate: a tagged release, and one member picked at random answers
without AI. The result is pass, pass with actions, or not yet
([PROCESS.md](../PROCESS.md)).

## Project rubric, weeks 11–14 (45 % of the course)

Stages 0–2 (weeks 3, 4 and 7) are worth the other 25 %.

| | % |
|---|---|
| **Stage 3** — the kickoff ADRs and the agent spec defended, citing evidence, not opinion (4) · the extension's hard target met and measured with a declared protocol (6) | 10 |
| **Stage 4** — agent-built part measured against its spec (3) · end-to-end budget measured hop by hop (4) · fail-safe demonstrated (3) | 10 |
| **Demo day** — stable live demo (8) · final RET: task set, analysis and evidence coherent end to end (12) · cost, power and what is needed to release it (2) · honest postmortem: what did not meet its target and why, where the agent did not follow the spec, and which measurement detected it (3) | 25 |
