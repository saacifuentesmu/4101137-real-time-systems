# RET — Timing Evidence Report

- **Team:** `<names>`
- **Product:** `<track and one-line description>` ([PROJECTS.md](../PROJECTS.md))
- **Boards:** `<serials/nicknames>`
- **AI use:** `<per week: tool, and what it did>` — required; a RET without it is returned

**Living document** — updated every week; handed in at the workshop (week 7) and
at the close (week 14).

**House rule:** *"show me the trace"* — every timing claim cites a measurement.

Three rules for every measurement:

- **State the sample rate.** At 24 MHz one sample is about 42 ns. A value below two
  samples is not a measurement.
- **Worst observed is not worst case.** State how long you measured and under which
  load, and compare with the bound from the analysis (§4).
- **Measured on your plant.** A number from the simulated plant is labelled as such.

## 1. The system and its task set

Requirements first — one sentence each, EARS style (*when/while `<condition>`, the
system shall `<response>` within `<deadline>`*) — then the task that implements them:

| ID | Requirement | Priority | Verified by | Status |
|---|---|---|---|---|
| REQ-CTRL-01 | While the system is irrigating, the control loop shall run every 10 ms (deadline = period). | Must | Analyzer capture, §3 week 4 | Open |

A requirement is closed only by a test record in §3 that cites it.

| Task | Req. | Type (H/F/S) | Period | Deadline | Measured C_i | How it was measured |
|---|---|---|---|---|---|---|
| Control loop | REQ-CTRL-01 | Hard | 10 ms | = T | ____ | <GPIO + analyzer / trace> |

## 2. ADRs

### ADR-001 — `<title>`
**Context:** … · **Decision:** … · **Justification (with numbers):** … · **Status:** …

## 3. Evidence by week

Each entry cites the `REQ`(s) it verifies.

### Week 2 — superloop baseline (state the board)
<jitter/latency table + a one-sentence reading>

### Week 3 — S3 baseline and silicon comparison
…

## 4. Schedulability analysis

U = ΣC_i/T_i with **measured** C_i; test used (RM / hyperbolic / EDF); RTA as a
script with its output; blocking B_i if there are mutexes. (Formulas: READINGS.md,
"The math that does get used".)

From week 12: the CAN frame plan (IDs, periods, sizes), bus utilization and each
frame's response time; then the end-to-end budget of each requirement that crosses
the bus, hop by hop:

| Requirement | Node `R` (APPCPU) | IPM hop | CAN `R` | Hub wake-up (max) | Actuation | Sum | Deadline | Measured end to end |
|---|---|---|---|---|---|---|---|---|
| e-stop → pump stop | ____ | ____ | ____ | ____ | ____ | ____ | 20 ms | ____ |

## 5. Functional safety (final project)

Declared safe state (failure ⇒ actuator off: valve closed, motors stopped),
watchdog, and the evidence of the fail-safe firing.

A valid watchdog test: the loop that kicks the watchdog is stopped while the
actuator is on, nobody else kicks it, and the capture shows the safe state within
the declared time. The kick comes from the loop it protects, never from a timer.

## 6. Agent-built components (final project)

One soft part of the product (an operator screen, a host dashboard, a log parser;
never the hard loop), built by an agent from `spec/soft.md`. Tool, model and where
the session log lives: `<…>`.

| REQ | What the spec asks | How it was measured | Measured | Met? |
|---|---|---|---|---|
| REQ-SOFT-xx | … | … | ____ | ____ |

Deviations: where the agent's code departed from the spec, and which measurement
caught it.

## 7. Parts, cost and power (final project)

| Part | Shop | Second source | Price (COP) |
|---|---|---|---|
| | | | |

Unit cost for 1 unit and for 100 units: ____ / ____ . Power budget (supply,
average and peak current): ____ .

**What it would take to ship:** one paragraph. What is missing between this
prototype and a product a client could sell (enclosure, certification, production
test, updates in the field).
