# Week 8 — The two cores (AMP): guided workshop
> - **Talk:** [08_freertos_multicore_wcet](presentations/08_freertos_multicore_wcet.md)
> - **Tech guide:** [SOP-08](sops/sop08_amp.md)
> - **Reading:** [READINGS.md](../READINGS.md), week 8
> - **Module:** 4
> - **Guided, not graded on its own:** what you build today is the node you take
>   into the project if you take the two-core extension; stage 3 runs it.

**From:** Eng. Samuel Cifuentes — *"The S3 has two cores and we use one. The
project's node will run its hard loop alone on the second core. So today we build
that split together, step by step. Then we measure whether it gives the loop a
better **worst case**. Today's talk also gives you an honest answer: when FreeRTOS
is the right choice, because some customer will require it."*

| Stakeholder | Their question | How this session answers it |
|---|---|---|
| **Samuel** | Does the second core improve the tail of the distribution? | Max jitter with and without a dedicated core |
| **Gustavo** | Does the second core justify maintaining two images? | The tail numbers next to the cost, in ADR-003 |
| **Edwin** | How long does an e-stop take to leave the node now? | The inter-core hop, measured |

**On your project:** the loop you move to the second core is your product's hard loop. Teams that take the two-core extension keep today's work ([PROJECTS.md](../PROJECTS.md#the-core-and-the-extensions)).

## Session format (3 h)

| Time | Activity |
|---|---|
| 0:00–0:40 | Talk |
| 0:40–1:05 | **Step 1**, all together: both cores alive from one flash |
| 1:05–1:50 | **Step 2**: the node, split across the cores |
| 1:50–2:30 | **Step 3**: the tail table and the inter-core hop |
| 2:30–2:45 | **Step 4**: the hard path in internal RAM, last row |
| 2:45–3:00 | ADR-003 drafted; what changes in the project |

The instructor builds each step on the projector first. Pairs follow on their own
board and continue only when the step's check passes.

## The split

| Core | Runs | Why there |
|---|---|---|
| APPCPU | sampling at 1 kHz, control, the e-stop check, the valve output, their instrumentation GPIOs | the hard path, alone on its core |
| PROCPU | console, telemetry, display, flow batch, the synthetic load; from week 12, the CAN link | everything with a driver, a log or a person on the other end |
| IPM, APPCPU → PROCPU | the e-stop event, and a status snapshot for telemetry | the node's CAN e-stop frame leaves from PROCPU |
| IPM, PROCPU → APPCPU | `set` and `clear` from the console | |

## Steps

### Step 1 — Both cores alive
- Build and flash the `ipm_esp32` sample with sysbuild (SOP-08 §1).
- **Check:** the console shows PROCPU's requests and APPCPU's replies, from one `west flash`.

### Step 2 — The node, split
- Build two apps under one sysbuild (SOP-08 §2–3) from your week-4 node, with
  [firmware/amp_node/](../firmware/amp_node/) as the reference. The APPCPU image
  has the hard path from the table above, with no console. The PROCPU image keeps
  the rest and adds a **synthetic load** (`load on`), a thread that streams a 64 KB
  table out of flash.
- The e-stop path keeps ADR-005. Sampling drives the valve low in the same job, on
  APPCPU, then tells PROCPU over IPM.
- **Check:** `instr_samp` toggles at 1 kHz while the console answers `status`.
  `set 3300` trips the e-stop, the valve goes low, and PROCPU reports it.

### Step 3 — The tail table

Write the prediction column before you take out the boards. Usual protocol, ≥ 60 s
per case. Compare **maxima**, not averages.

| Measurement | Prediction | Your value | Note |
|---|---|---|---|
| Max loop jitter, 1 core, no load | (copy wk 4) | ____ µs | `firmware/kernel` + `load.conf`, `load off` (SOP-08 §4) |
| Max loop jitter, 1 core, **with synthetic load** | ____ µs | ____ µs | same build, `load on` |
| Max loop jitter on APPCPU, load on PROCPU | ____ µs | ____ µs | the two-core node, `load on` |
| Max loop jitter on APPCPU in IRAM, load on PROCPU | ____ µs | ____ µs | step 4 |
| Averages of all four cases | ____ | ____ | |
| Inter-core hop: the detecting `instr_samp` pulse → `instr_ipm` (GPIO18), max of 5 trips | ____ µs | ____ µs | SOP-08 §3, a GPIO on each side |

### Step 4 — The hard path in internal RAM
- Rebuild with `iram.conf` (SOP-08 §5). The APPCPU's sampling and control path
  moves from flash to internal RAM. Fill the last jitter row.
- Under the table, write one sentence: what explains the difference between rows 3
  and 4?
- **Check:** `sampling_thread` is at a `0x403…` address in the APPCPU's ELF.

### Stretch (optional) — The flow sensor as a driver
- Convert the YF-S401 reading into a minimal Zephyr driver with its own devicetree
  binding (`vendor,yf-s401`) and the sensor API. The app reaches it through
  `DEVICE_DT_GET`, with no hard-coded pin left in the app.
- **Check:** the overlay declares the sensor, and the app has no flow pin in it.

## What carries into the project

- With the two-core extension, the split above **is** the project's node: stage 3
  runs it. With the CAN extension too, add the link on PROCPU
  ([SOP-12](sops/sop12_can.md)).
- The e-stop budget (RET §4) gains a hop: detection on APPCPU → IPM → PROCPU →
  CAN frame queued. Today's last row is its first measurement.
- You draft ADR-003 today and close it at stage 3 with the project's numbers.

## What about FreeRTOS?

Here FreeRTOS wins on this board. ESP-IDF has real SMP on the S3: a global
scheduler across both cores, with optional per-task pinning. Zephyr runs the
S3's two cores only as AMP. Its SMP support covers the original ESP32, not the S3.
The honest criterion: if your product is "this S3, radio on, both cores fully
used", ESP-IDF/FreeRTOS is the mature option. If it's "a product family on
different chips", choose Zephyr.

## RET entries

- **§3 Week-8 evidence:** the table above + a one-sentence reading.
- **§2 ADR-003 — Does the hard loop live on its own core?** (draft) Decision
  supported by the tail numbers, IRAM row included. The cost: two images, no console
  on APPCPU, the inter-core hop, the IRAM it uses.
