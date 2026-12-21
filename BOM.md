# Bill of Materials (BOM) — per team of 2–3 students

Each team buys a **base kit** and the **project pack** of its track
([PROJECTS.md](PROJECTS.md)). The ceiling is about **$350,000 COP per team**. The
**Hub Kit** is shared and lent by the course.

> Prices are references in COP: the base kit and pack A from July 2026, packs B–F
> read on the shops' pages on December 18, 2026. **Check the price and the stock
> before buying.** On AliExpress the total drops ~40–60 % but takes 2–5 weeks and
> may clear customs, so buy the first parts locally.

> **Weeks 1–2** run on the **NUCLEO-L476RG** from the prerequisite courses (USB
> **Mini-B** cable), or on any board you have for the setup. From week 3 on,
> everything runs on the ESP32-S3.

## Base kit (every team)

| # | Component | Qty | What for | MercadoLibre CO (approx.) | AliExpress (approx.) |
|---|-----------|-----|----------|---------------------------|----------------------|
| 1 | **ESP32-S3 DevKitC-1 N16R8** (or YD-ESP32-S3 N8R2) | 1 | The course board | [$41,000–85,000](https://listado.mercadolibre.com.co/esp32-s3-devkitc) ([option 1](https://articulo.mercadolibre.com.co/MCO-1494660367-tarjeta-desarrollo-esp32-s3-n16r8-doble-puerto-usb-tipo-c-_JM), [option 2](https://articulo.mercadolibre.com.co/MCO-1998898288-yd-esp32-s3-devkitc-n8r2-wroom-wifi-bluetooth-usb-dual-_JM)) | US$6–10 |
| 2 | **USB logic analyzer, 8 ch 24 MHz** | 1 | Measuring latency/jitter — the course's central instrument | [$30,000–50,000](https://listado.mercadolibre.com.co/analizador-logico-usb) ([with clips](https://articulo.mercadolibre.com.co/MCO-1420558229-analizador-logico-usb-24mhz-8ch-12-ganchos-de-prueba-cab-_JM)); also [Electronilab](https://electronilab.co/tienda/analizador-logico-usb-8-canales-24mhz/) | US$4–6 |
| 9 | **Breadboard kit**: 830-point breadboard, M-M/M-F jumpers, LEDs, resistors, buttons, potentiometer ("pressure"), breadboard supply | 1 | The base of every lab | $30,000–50,000 ([search kits](https://listado.mercadolibre.com.co/kit-protoboard-arduino)) | US$6–10 |
| 10 | USB-C **data** cable | 1–2 | Programming/monitor (check it's not charge-only) | $8,000–15,000 | US$1–2 |

**Base kit total**: about **$110,000–200,000 COP** per team.

## Project packs (one per team)

A pack is the sensor and the actuator of your product. Never drive an actuator
straight off a GPIO: every pack has a driver.

### A. Irrigation node

| # | Component | Qty | What for | MercadoLibre CO (approx.) | AliExpress (approx.) |
|---|-----------|-----|----------|---------------------------|----------------------|
| 4 | **YF-S401 flow sensor** (or YF-S201) | 1 | "Irrigation flow": Hall pulses → interrupts, the hard sampling task | [$15,000–30,000](https://listado.mercadolibre.com.co/sensor-de-flujo-yf-s201) ([YF-S401](https://articulo.mercadolibre.com.co/MCO-865008893-sensor-de-flujo-de-agua-yf-s401-_JM)) | US$3–5 |
| 5 | **5 V mini submersible pump** + hose | 1 | The control loop's actuator | [$8,000–15,000](https://listado.mercadolibre.com.co/mini-bombas-de-agua-arduino) ([example](https://articulo.mercadolibre.com.co/MCO-524609873-mini-bomba-de-agua-sumergible-5v-proyectos-arduino-_JM)) | US$2–3 |
| 6 | **MX1508/L298N H-bridge driver** (or MOSFET module) | 1 | PWM to the pump (never straight off the GPIO) | $8,000–15,000 ([search](https://listado.mercadolibre.com.co/modulo-driver-motor-mx1508)) | US$1–2 |
| 7 | **SG90 servo** | 1 | The "valve": a second output with a deadline | $10,000–15,000 ([search](https://listado.mercadolibre.com.co/servo-sg90)) | US$2 |
| 8 | **DS18B20** (probe) or thermistor | 1 | Temperature: slow sensor for the soft telemetry | $8,000–15,000 ([search](https://listado.mercadolibre.com.co/sensor-ds18b20)) | US$1–2 |
| 3 | **2.8" ILI9341 touch TFT (SPI)** *(optional)* | 1 | Control node's local GUI (LVGL on Zephyr) | [$35,000–60,000](https://listado.mercadolibre.com.co/ili9341) ([example](https://articulo.mercadolibre.com.co/MCO-2885980352-lcd-tft-tactil-28-pulgadas-240x320-ili9341-esp32-arduino-_JM)) | US$6–9 |
| 11 | **0.96" SSD1306 128×64 OLED (I²C)** *(optional)* | 1 | The superloop's HMI (weeks 2–4) — the node runs without it | [$10,000–20,000](https://listado.mercadolibre.com.co/pantalla-oled-096-i2c) | US$1–2 |

About **$50,000–90,000 COP** without the optional displays.

### B to F

| Track | Parts, with the price read and the shop | Read so far | Still to price |
|---|---|---|---|
| B. Drone balance arm | MPU6050 IMU $15,470 (Sigma Electrónica); two A2212 brushless motors $42,007 each and two 30 A ESCs $33,023 each (Vistronica) | ≈ $165,000 | Propellers and guards, 12 V current-limited supply, the arm and its clamp |
| C. Differential robot | Two-wheel chassis with gear motors and encoder discs $37,300 (Electronilab); TB6612FNG driver $7,081 (Vistronica) | ≈ $45,000 | Two optical encoder detectors, a distance sensor, batteries |
| D. Industrial cell | NEMA 17 stepper $62,900 (Electronilab, out of stock on the day); A4988 driver $8,000 (Ferretrónica); inductive sensor LJ12A3-4-Z/BX $21,300 and two MAX485 modules at $5,900 (Electronilab) | ≈ $104,000 | Emergency-stop button, relay, 12 V supply |
| E. Pet wearable tracker | MPU6050 $15,470 (Sigma Electrónica); NEO-6M GNSS $35,500 (Electronilab); TP4056 charger $4,500 (Ferretrónica); INA219 current monitor $7,497 (Vistronica) | ≈ $63,000 | One-cell LiPo battery, buzzer |
| F. Vehicle telematics unit | Two SN65HVD230 CAN transceivers at $17,900 and NEO-6M $35,500 (Electronilab); MPU6050 $15,470 (Sigma Electrónica) | ≈ $87,000 | microSD module, a second board to play the vehicle |

Bench safety for tracks B and D: [PROJECTS.md](PROJECTS.md#bench-safety).

## Extensions (weeks 11–14)

| # | Component | Qty | What for | MercadoLibre CO (approx.) | AliExpress (approx.) |
|---|-----------|-----|----------|---------------------------|----------------------|
| 12 | **SN65HVD230 CAN transceiver module (3.3 V)** | 1 | Only for the CAN extension: one per node on the bus | [search](https://listado.mercadolibre.com.co/sn65hvd230) | US$1–5 |

## Hub Kit (shared, lent by the course)

| # | Component | Qty | What for | Approx. price |
|---|-----------|-----|----------|---------------|
| 13 | **Raspberry Pi 4 (4 GB)** or Pi 5 + 32 GB microSD + official supply | 1 | The Hub (modules 5–6): PREEMPT_RT, `SCHED_DEADLINE`, GUI, routing | [$350,000–550,000](https://listado.mercadolibre.com.co/raspberry-pi-4) (verify; also [Sigma](https://www.sigmaelectronica.net/fabricante/raspberry-pi/)) |
| 14 | Hub display | 1 | Local GUI | Option A: **web HMI** (laptop browser) — $0. Option B: lab HDMI monitor — $0. Option C: 7" touchscreen ($200,000–300,000), only if the group wants it |
| 15 | **Waveshare RS485 CAN HAT** (MCP2515 + 3.3 V transceiver, 120 Ω on board) | 1 | The Hub's end of the CAN bus ([SOP-12](labs/sops/sop12_can.md)); Waveshare confirms the Pi 4B | ≈ US$16–20 abroad ([Waveshare](https://www.waveshare.com/RS485-CAN-HAT.htm)); [search locally](https://listado.mercadolibre.com.co/rs485-can-hat) |

> The Hub Kit serves weeks 9–10 for every team and the Linux hub extension of the
> project. Teams do not buy it. Design any screen as a web HMI or on the lab's
> HDMI monitor; the 7" touchscreen is optional.

## Local shops (Colombia)

[Electronilab](https://electronilab.co) · [Sigma Electrónica](https://www.sigmaelectronica.net) ·
Vistronica · Ferretrónica · Didácticas Electrónicas · Suconel — often better
price or stock than MercadoLibre for sensors and modules; national shipping to
Manizales. Write a second source for each part in your proposal.

## When each item is needed

- **Weeks 1–2**: the NUCLEO-L476RG, or any board, for the setup. Pick the track and order the first parts. The logic analyzer (#2) is the one part worth having by week 2, when the jitter baseline is measured; a team without it measures with another team's.
- **Week 3 (kit check)**: the ESP32-S3 (#1), the analyzer (#2), the breadboard kit (#9), and your project's sensor and actuator with its driver.
- **Week 7 (design review)**: the rest of your project pack.
- **Week 9**: the Hub Kit, lent.
- **Week 11**: the parts of your extension, such as the CAN transceiver (#12) and a twisted pair (one pair of a network cable works).
