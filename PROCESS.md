# How the project runs

The project runs like a small client engagement in a product company: a brief, a
proposal, gates with evidence, and a repository a stranger can audit. Tracks and
the checklist: [PROJECTS.md](PROJECTS.md).

## Stages and gates

The project is 70 % of the course. Each stage ends in a gate, in class.

| Stage | Week | Gate | Passes if | % of course |
|---|---|---|---|---|
| 0. Kit check | 3 | Kickoff | Track approved; [proposal](templates/proposal.md) in the repo; board, sensor and actuator on the bench and passing the smoke test | 5 |
| 1. Requirements and baseline | 4 | Requirements | Requirements for your product in RET §1; the superloop-vs-kernel A/B measured on your plant; `AGENTS.md` in the repo | 10 |
| 2. Design review | 7 | Design review | RET v1: task set, schedulability and response-time analysis, ADRs, test plan, parts and cost | 10 |
| 3. Extension up | 12 | Verification | The kickoff ADRs defended; your extension meets its hard target under load | 10 |
| 4. End to end | 13 | Verification | The agent-built part measured against its spec; one deadline measured end to end; the watchdog bites and the safe state holds | 10 |
| Demo day | 14 | Release and acceptance | Live demo, final RET, postmortem | 25 |

A gate ends in one of three results:

- **Pass.**
- **Pass with actions:** the listed actions are closed before the next gate.
- **Not yet:** the team fixes the listed gaps and presents again the next week.

Rules for every gate:

- The gate is a tagged release of the team repository (`stage-0` … `demo`).
- One member, picked at random, answers for five minutes without AI. Every
  member can explain every part.
- Roles rotate at each gate: **lead** (the plan and the gate), **verification**
  (the test records), **integrator** (the main branch and the tag). In a pair, one
  person holds two roles.
- After the design review the client changes one requirement. The team answers
  with the impact on time, cost and risk before it changes any code.

## The team repository

The **RET** ([template](templates/ret.md)) is the record of the product:
requirements, ADRs, test records, analysis, safety, parts and cost. Next to it:

| File | What it is |
|---|---|
| `proposal.md` | One page: your answer to the client brief ([template](templates/proposal.md)) |
| `AGENTS.md` | How an AI agent must work in this repository ([template](templates/AGENTS.md)) |
| `spec/` | The spec of the agent-built part |
| `.github/pull_request_template.md` | Copy of [templates/pull_request.md](templates/pull_request.md) |

## Workflow

- Every task has acceptance lines before work starts: what a test will show.
- One branch per task. The pull request says what changed and why, which
  requirement it serves, how it was tested and how AI was used.
- A teammate reviews and merges. Nobody merges their own pull request.
- The firmware builds on every pull request. Tests that need no board
  (`native_sim`, the response-time script) run there too.
- The RET changes in the same pull request as the code it describes.

## AI rule

1. AI tools are allowed in all work except the quiz and the defenses.
2. Declare it in every pull request and in the RET: the tool and what it did.
   Work handed in without the declaration is returned.
3. No passwords, keys or other people's data go into a prompt.
4. You can explain every line you merge. "The AI wrote it" is not an answer.
5. A number an AI wrote is never evidence. Measured values come from your
   hardware.
6. `AGENTS.md` tells any agent how to work in your repository. It is graded at
   stage 1.
7. One soft part of your product is built by an agent from your spec: an operator
   screen, a host dashboard or a log parser, never the hard loop. The RET shows by
   measurement where it met the spec and where it did not.
8. An AI review of a pull request is welcome before the human review. It does not
   replace it.
