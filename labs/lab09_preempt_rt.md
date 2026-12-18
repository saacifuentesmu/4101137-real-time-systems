# Week 9 — PREEMPT_RT: Linux enters the loop
> - **Talk:** [09_preempt_rt](presentations/09_preempt_rt.md)
> - **Tech guide:** [SOP-09](sops/sop09_preempt_rt.md)
> - **Reading:** [READINGS.md](../READINGS.md), week 9
> - **Module:** 5
> - **Starting today:** larger groups (two pairs), one SBC per group. The Hub Kit is needed this week ([BOM](../BOM.md)).

**From:** Eng. Samuel Cifuentes — *"The Hub runs Linux for GUI, routing and cloud.
You don't do that on an MCU. But the Hub also controls the pump station, and there
Linux is known to be late. Opinions do not decide this. Install the PREEMPT_RT
kernel and bring me the latency distribution: stock vs. RT, without load and under
load. That curve decides whether the Hub can hold hard duties."*

| Stakeholder | Their question | How this session answers it |
|---|---|---|
| **Samuel** | What's the worst-case wake-up on this SBC? | `cyclictest` histogram, max under load |
| **Gustavo** | Do we need an extra MCU in the Hub, or is RT Linux enough? | The histogram's tail answers |

**On your project:** the Raspberry Pi is lent. Read today's histogram against your product's deadlines: could Linux hold your hard loop?

## What you'll measure

Submit the prediction column before the lab.

| Measurement (`cyclictest`, ≥ 5 min each) | Predicted max (µs) | Max (µs) | p99 (µs) |
|---|---|---|---|
| Stock kernel, no load | ____ | ____ | ____ |
| Stock kernel, **under load** (`stress-ng` + traffic) | ____ | ____ | ____ |
| PREEMPT_RT kernel, no load | ____ | ____ | ____ |
| PREEMPT_RT kernel, under load | ____ | ____ | ____ |
| PREEMPT_RT, under load, **powersave governor** (DFS penalty) | ____ | ____ | ____ |

## Tasks

### Task A — SBC bring-up
- Install an image with a PREEMPT_RT kernel on the group's SBC (SOP-09: the course image or the distro's RT kernel). Verify: `uname -v` must say `PREEMPT_RT`.
- **Evidence:** `uname -a` output + the group's SSH access.

### Task B — The curve that decides
- **Thermal & DFS Protocol:** Dynamic Frequency Scaling (DFS) ruins real-time guarantees. Before your official runs, lock the CPU to maximum frequency:
  `echo performance | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor`
- Run `cyclictest -m -Sp90 -i 1000 -h 400 -D 5m` under the table's first four conditions.
  Load: `stress-ng --cpu 0 --io 2` + a `ping -f` from a laptop (real traffic).
- Plot the four histograms (the SOP includes the plotting script).
- **Evidence:** the four histograms + the filled table.

### Task C — The DFS Penalty
- Change the governor to `powersave` (or `ondemand`) and run one more 5-minute `cyclictest` under load. 
- Watch how CPU throttling destroys your tail latency. Write the max in row 5.
- **Evidence:** The row 5 numbers proving why production servers lock their governors.

### Task D — Reading the tail
- In the RET: compare PREEMPT_RT's max under load with the pump loop's 10 ms deadline. Compare it also with the MCU's ~µs (week 8). Write three sentences: what this SBC can and cannot promise.
- **Evidence:** the paragraph, citing the table's numbers.

## What about FreeRTOS?

Change of scale, same question. On the MCU, the worst case came from the small kernel (FreeRTOS or Zephyr: ~µs). On Linux, it comes from the very large kernel (~tens–hundreds of µs even with RT). MCUs rarely use complex dynamic frequency scaling (DFS). They run at a fixed clock. The Hub's architecture is exactly that comparison: what runs in Linux, and what would require an MCU again. It is the final project's central ADR.

## Deliverables (RET)

- **§3 Week-9 evidence:** table + histograms for the four conditions.
- **§1:** new task-set section: the Hub's tasks (pumps, interlock, GUI, routing)
  with their types and deadlines. `C_i` is pending.

## Rubric (100 pts)

| | pts |
|---|---|
| **Execution** — RT kernel verified (10) · runs with constant protocol & performance governor (20) · DFS penalty captured (10) | 40 |
| **Evidence** — readable histograms + complete table (30) | 30 |
| **Analysis** — tail read against the Hub's deadlines and against the MCU (30) | 30 |
