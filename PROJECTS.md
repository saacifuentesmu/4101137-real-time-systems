# Project menu

Each team builds one product, from week 3 to week 14. Pick a track in weeks 1–2 and
order its parts. From week 3, every lab runs on your own sensor and actuator.

- How the project is run and graded: [PROCESS.md](PROCESS.md)
- Parts and prices: [BOM.md](BOM.md)

## The six tracks

Each track starts from a client brief: a problem, a user and limits. It is not a
feature list. Your [proposal](templates/proposal.md) answers it.

### A. Irrigation node

GreenField, a farm-technology startup, wants to close the loop on its soil sensors:
farmers still open valves by hand and arrive late. The user is a farmer with no
technician nearby. Limits: low unit cost, and the valve closes on any failure.
Full brief: [PROJECT_SCENARIO.md](PROJECT_SCENARIO.md).

### B. Drone balance arm

A small drone maker wants a bench rig to tune attitude control before any flight: a
one-axis arm with two propellers that holds level. The user is a test engineer.
Limits: the arm is clamped to the bench and never flies; the motors stop on any
failure.

### C. Differential robot

A warehouse wants a low-cost cart that follows a line and never hits a person or a
shelf. The user is a warehouse worker. Limits: battery powered, and it stops when
it loses the line or sees an obstacle.

### D. Industrial cell

A small factory adds a stepper axis or a conveyor to a line that already speaks
Modbus RTU. The user is a machine operator. Limits: 12–24 V DC, an emergency stop
that works without the network, and an industrial proximity sensor.

### E. Pet wearable tracker

A pet-care company wants a collar-size tracker that reports activity and warns when
the pet leaves a safe zone. The user is a pet owner. Limits: small, light, and
days of battery life on one cell.

### F. Vehicle telematics unit

A fleet operator wants a unit that reads the vehicle's CAN bus, adds position and
motion, and loses no data when the uplink is down. The user is a fleet manager. A
second board plays the vehicle. Limits: no frame lost, and it survives power loss.

Tracks E and F are generic products of their kind. They copy no real product.

| Track | Sensor → actuator | Real-time content |
|---|---|---|
| A | Pressure or flow → pump and valve | Flow loop at 10 ms, overpressure stop, sampling at 1 kHz |
| B | IMU → two motors | Attitude loop at 500 Hz to 1 kHz, IMU sampling jitter, motor cut-off at the tilt limit |
| C | Wheel encoders, distance sensor → two motors | Speed loops from encoder interrupts, obstacle stop, interrupt load |
| D | Proximity sensor, emergency stop → stepper | Step-pulse jitter, emergency stop to safe state, Modbus timeouts |
| E | IMU, GNSS → buzzer | Fixed-rate activity windows, GNSS parsing against sampling, geofence alarm |
| F | CAN frames, IMU → alarm output, log | CAN reception deadlines, bus response time, harsh-event detection, logging without loss |

## Your own idea

A team can bring its own product. It is approved by the end of week 2, against the
same checklist.

## Checklist every project meets

| | Your product has |
|---|---|
| Real hardware | One real sensor sampled periodically and one real actuator |
| Core | One hard deadline with a stated consequence, three or more tasks with different periods, one shared resource |
| Failure | A safe state and a watchdog, both tested |
| Evidence | Every timing claim measured with the logic analyzer or a trace |
| Agent-built part | One soft part built by an AI agent from your spec, and measured against it ([PROCESS.md](PROCESS.md#ai-rule)) |

## The core and the extensions

The **core** is the node on the ESP32-S3 with Zephyr: your control loop, your hard
deadline, your safe state. Every team builds it in weeks 3–10.

From week 11 each team adds **one extension**; teams of four or more add two.

| Extension | What it adds | Taught in |
|---|---|---|
| Linux hub | A supervisor on a lent Raspberry Pi with PREEMPT_RT and a hard loop of its own | Weeks 9–10 |
| Second node over CAN | One deadline that crosses the bus, with the bus response-time analysis | Week 12 |
| Two cores (AMP) | The hard loop alone on the S3's second core, judged by its tail | Week 8 |

## Your plant in the provided firmware

The course firmware ([firmware/](firmware/)) knows its plant through two functions:
`read_pressure_mv()` reads the sensor and `write_valve()` drives the actuator. On
your project, replace the bodies of those two with your own sensor, scaled to
millivolts, and your own actuator. The tasks stay as they are, so your numbers
stay comparable with the rest of the room. The simulated plant stays as a
debugging aid; it is not evidence.

| Week | Lab | On your project |
|---|---|---|
| 1–2 | Bring-up, the superloop baseline | Any board. Pick the track, order the parts, write the proposal |
| 3 | The S3 port, the first thread | **Stage 0, kit check.** Your sensor and actuator behind the two functions |
| 4 | The migration and the A/B | **Stage 1.** The A/B measured on your plant; your requirements |
| 5 | Tracing | One preemption of your control thread while the actuator moves |
| 6 | Schedulability | Your task set, with the measured `C` of your sensor read and actuator write |
| 7 | Workshop | **Stage 2, design review** of your product |
| 8 | The two cores | Your hard loop on the second core |
| 9–10 | RT Linux | The lent Raspberry Pi, read against your product's deadlines |
| 11–14 | Extension, end to end, demo | **Stages 3 and 4, demo day** |

## Bench safety

- **Every track:** the actuator is powered from its own supply, never from a GPIO
  or the board's 3V3 pin.
- **Track B:** propeller guards, the arm clamped to the bench, eye protection and
  a current-limited supply.
- **Track D:** 12–24 V DC only. No mains wiring.
