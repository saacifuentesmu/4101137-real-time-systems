# AGENTS.md — <product name>

Instructions for any AI agent that works in this repository. Keep it short and
true: the agent reads it on every task. It is graded at stage 1.

## The product

<Two sentences: what it is, the board, the RTOS.>

## Build and test

```sh
# the exact commands
west build -b <board> <app>
```

## Rules

- The hard loop is <file>. Do not change it without a human request that says so.
- Never write a measured value. Leave `____` and say which capture is needed.
- No blocking call inside an ISR or the control thread.
- Every change names the requirement it serves (`REQ-…`).
- <your own rules>

## Where things are

| Path | What |
|---|---|
| `RET.md` | Requirements, ADRs, evidence |
| `spec/` | Specs of the agent-built parts |
