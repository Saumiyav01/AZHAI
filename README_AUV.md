# AAZHI v9 — AUV extension: Pixhawk telemetry, HC-SR04 stop, STOP link to Python

> **v9.1:** the OLED is now one fixed dashboard (no rotating pages), the HC-SR04 measurement is strictly validated,
> the obstacle rule is "2 of 3 valid readings ≤ 10 cm", and ECHO (P403) has its internal pull-up enabled.
> **README_V9_1.md** describes those changes; where this file and README_V9_1.md differ, README_V9_1.md is current.

Board BGK-RA6E2 (R7FA6E2BB3CFM), e² studio, FSP 6.6.0, FreeRTOS. Pixhawk 2.4.8 with ArduSub 4.7.3 on TELEM2.

Labels:
**[verified]** checked in the code, the FSP 6.6.0 pack files or vendor documents ·
**[PC-tested]** run on a PC, or the compiled ARM firmware run in an emulator ·
**[not verified]** needs your hardware. **Nothing in this release has been run on the board, the Pixhawk or the HC-SR04.**

Everything from v8 is unchanged: pots (AN000/1/2/4) with filtering and priority selection, SSD1306 OLED and HS4001 on
I²C, GPT2 PWM, GPT4 waveform timing, DAC0/DAC1, LFM/GS/PCM/CFM, on-board FFT, existing FreeRTOS tasks and wiring.
The emulator shows the DAC0/DAC1/gate output of the waveform interrupt is bit-identical to v8 for 22 000 samples in
every mode, and the FFT output is identical to v8 (section 11).

---

## 1. Status at a glance

| Feature | Status |
|---|---|
| SCI9 UART reception (`g_uart9`, 115200 8N1, receive only) | Implemented. [not verified] on hardware |
| MAVLink v2 parsing (HEARTBEAT, ATTITUDE, SCALED_PRESSURE, SCALED_PRESSURE2, GLOBAL_POSITION_INT, ESC_TELEMETRY_1_TO_4 / 5_TO_8) | Implemented. [PC-tested] on a pymavlink-generated stream, on PC and as ARM code |
| Link state, heartbeat age, freshness, attitude, FC barometer | Implemented. [PC-tested] |
| **Depth** | **Hardware-dependent.** Shown only with an external water-pressure sensor that ArduSub reports, **and** `AUV_EXT_DEPTH_SENSOR_FITTED = 1`. Default: "DEPTH: N/A". The Pixhawk's internal barometer is never used as depth |
| **ESC RPM** | **Hardware-dependent.** Shown only if ArduSub sends ESC_TELEMETRY (ESCs with telemetry). With ordinary PWM ESCs it shows "RPM: N/A". Never calculated from PWM |
| HC-SR04 measurement (GPT3 input capture, trigger GPIO, timeouts, strict pulse validation, 2-of-3 confirmation — v9.1) | Implemented. Logic [PC-tested], capture timing [not verified]. **Dry tabletop demo only** |
| Obstacle state machine NORMAL / OBSTACLE_CANDIDATE / STOP_LATCHED / RESET_REQUIRED | Implemented. [PC-tested] (125 checks + emulator run of the ARM code) |
| STOP_REQUEST with stop id + CRC, repeated until ACK; explicit reset; status | Implemented both ends. Codec and client logic [PC-tested]; RTT transport [not verified] |
| OLED fixed dashboard + alert screens (v9.1) | Implemented. [not verified] on the display |
| FreeRTOS task separation | Implemented: 5 new tasks, queues, notifications |
| **Placeholder** | `demo_apply_stop()` in `tools/stop_link_client.py` only prints. You must connect it to your movement controller (section 8) |
| Not implemented | Hardware reset button for the stop (the reset comes from the laptop only); MAVLink signature checking |

---

## 2. Hardware limitations — read first

1. **HC-SR04 does not work underwater.** It is a 40 kHz in-air sensor (2 cm – 4 m, about 15° cone); almost all the
   sound is reflected at an air/water boundary and the module is not waterproof. Here it is a **dry tabletop
   demonstration** of the stop logic. Underwater obstacle detection needs an underwater sonar (for example an
   acoustic altimeter / echo sounder made for water) and new firmware for it.
2. **The Pixhawk 2.4.8 barometer is not a depth sensor.** Its MS5611 is inside the flight controller and measures air
   pressure. The firmware shows it as `FC BARO … hPa` and never turns it into depth. Depth needs an external
   water-pressure sensor on the Pixhawk I²C port that ArduSub detects; ArduSub then reports it as the second
   barometer (SCALED_PRESSURE2) [verified: Blue Robotics support forum — Bar30/Bar100 data is read from
   SCALED_PRESSURE2; not verified on your Pixhawk]. Check in QGroundControl/Mission Planner that BARO2 really is that sensor, then set
   `AUV_EXT_DEPTH_SENSOR_FITTED` to 1. The depth shown is ArduSub's own estimate (−GLOBAL_POSITION_INT.relative_alt),
   only while SCALED_PRESSURE2 is arriving.
3. **ESC RPM needs ESC telemetry.** ArduPilot sends ESC_TELEMETRY only when ESC telemetry is really available
   [verified: the stream-group list says messages are only sent if the feature is active]. Ordinary PWM ESCs have
   none. The firmware never estimates RPM from thruster commands.
4. **The STOP is a software interlock, not a kill switch.** The RA6E2 never talks to the Pixhawk. The stop takes
   effect only because your Python controller obeys it. Keep the vehicle's own safety measures (tether, physical kill
   switch, ArduSub failsafes for lost pilot input) — they are outside this project.
5. **Stop latency (v9.1):** about 0.1–0.2 s from an object appearing to the first STOP_REQUEST (one measurement
   every 70 ms, 2 valid near readings out of 3), plus the laptop's RTT polling and your controller's reaction.
6. **RTT needs the J-Link USB cable.** If the cable or the laptop program is lost, the stop stays latched on the
   RA6E2 and is sent again when the laptop comes back. A reset or power cycle of the RA6E2 clears its RAM (and the
   latch); the Python client notices the restart (uptime goes backwards) and keeps blocking motion until the
   operator types `clear`.
7. **Speed of sound is fixed at 343 m/s** (air, about 20 °C): about 0.17 % distance error per °C.

---

## 3. Wiring

### 3.1 Pixhawk TELEM2 → RA6E2 PMOD1 (common ground, **no 5 V**)

| Pixhawk 2.4.8 TELEM2 | Signal | RA6E2 | Notes |
|---|---|---|---|
| pin 1 | +5 V | **not connected** | Do not connect 5 V |
| pin 2 | TX (out, 3.3 V) | **PMOD1 pin 3 = P110 / RXD9** | required |
| pin 3 | RX (in) | PMOD1 pin 2 = P109 / TXD9 | **optional — recommended: leave open.** The firmware never transmits (no write call exists), so the line only idles high. Leaving it open makes it physically impossible for the RA6E2 to send anything to the Pixhawk |
| pin 4, 5 | CTS, RTS | not connected | no flow control |
| pin 6 | GND | **PMOD1 pin 5 (or 11) = GND** | required |

PMOD1 pins 6/12 (VCC) are **not** connected to anything. [verified: PMOD1 pin functions from the BGK-RA6E2 board
manual figure.] The Pixhawk TELEM pin numbering is the usual Pixhawk 1 order; clone cables differ in colour, so check
pin 2 and pin 6 with a meter before connecting [not verified on your unit].

### 3.2 HC-SR04 → Arduino header (dry bench only)

| HC-SR04 | RA6E2 | Notes |
|---|---|---|
| VCC | Arduino **5V** | 5 V version. (HC-SR04P / 3.3 V-capable module: use **3V3** and connect ECHO directly — this is the setup used with v9.1) |
| TRIG | **D3 = P408** | 3.3 V trigger; works with most HC-SR04 modules. If yours ignores it, use an HC-SR04P or a level shifter [not verified] |
| ECHO | **D9 = P403 (GTIOC3A)** through a divider: ECHO → **1 kΩ** → D9, D9 → **2 kΩ** → GND | The 5 V echo becomes 3.3 V |
| GND | GND | |

D3 and D9 were unused GPIO inputs in v8 [verified in configuration.xml]. Nothing else on the board is rewired.
Since v9.1 the MCU's internal pull-up is enabled on P403, so a disconnected ECHO wire reads HIGH instead of floating.

### 3.3 Laptop

- On-board **J-Link micro-USB** (the cable you flash with): STOP link (RTT).
- **Pixhawk USB**: your Python movement controller's own MAVLink connection (unchanged).

---

## 4. FSP configuration (what was added)

Open `configuration.xml` in e² studio; the **Stacks** tab now shows two more modules. Everything follows the FSP 6.6.0
module descriptions (`r_sci_uart`, `r_gpt`) [verified against the pack's module XML templates].

| Item | Setting |
|---|---|
| **g_uart9 UART (r_sci_uart)** | Channel **9**, 115200 baud, 8 data bits, no parity, 1 stop bit, internal clock, baud-rate modulation off (0.469 % error), CTS/RTS selection = default (Hardware RTS; no pin is assigned so nothing is driven), **Callback `pixhawk_uart_callback`**, RXI/TXI/TEI/ERI priority **3**, Receive FIFO trigger **Max** |
| r_sci_uart common | Parameter checking = BSP, **FIFO support = Enable**, DTC / flow control / RS-485 / IrDA = Disable |
| **g_sonar_timer (r_gpt)** | Channel **3**, Periodic, Period **40 ms** (→ PCLKD/64, 62 500 counts), GTIOCA noise filter **PCLKD/64**, outputs disabled, **Callback `sonar_timer_callback`**, Overflow + Capture A + Capture B priority **3** |
| Capture sources | Left empty in the configuration. `sonar.c` opens GPT3 with a RAM copy of `g_sonar_timer_cfg` whose `capture_a_source` = GTIOCA rising edge and `capture_b_source` = GTIOCA falling edge (both "while GTIOCB low or high"), then calls `R_GPT_Enable()`, which writes them to GTICASR/GTICBSR [verified in r_gpt.c 6.6.0]. You do not need to set them in the editor |
| Pins | **P403 → GPT3 GTIOC3A** (peripheral), **P408 → output, low**. P109/P110 were already TXD9/RXD9 in v8 |
| Interrupts | 7 new ICU vectors: SCI9 RXI/TXI/TEI/ERI, GPT3 capture A, capture B, overflow. TXI/TEI are mandatory for r_sci_uart even though nothing is sent |

Priorities: GPT4 waveform 0 (unchanged, never masked), ADC scan end 2 (unchanged), new SCI9/GPT3 interrupts 3, SCI0 I²C
12 (unchanged). FreeRTOS `configMAX_SYSCALL_INTERRUPT_PRIORITY` = 1, so priority-3 callbacks may use FromISR calls.

**About the generated files.** e² studio is not available in my environment, so `ra_gen/hal_data.c/.h`,
`vector_data.c/.h`, `pin_data.c` and `ra_cfg/fsp_cfg/r_sci_uart_cfg.h` were written from the FSP 6.6.0 templates
with the same instance, callback and vector names the generator uses, and the driver sources were copied unmodified
from the FSP v6.6.0 tag. When you open the project, **Generate Project Content** will rewrite these files from
`configuration.xml`; the result should be equivalent (vector slot numbers may be ordered differently, which is
harmless because all code uses the `VECTOR_NUMBER_…` macros) [not verified in e² studio]. If the editor shows a
warning on a property, the module XML in the pack is authoritative; please tell me what it says.

---

## 5. ArduSub parameters (TELEM2 = SERIAL2)

| Parameter | Value | Why |
|---|---|---|
| `SERIAL2_PROTOCOL` | 2 | MAVLink 2 |
| `SERIAL2_BAUD` | 115 | 115200 baud |
| `SR2_EXTRA1` | 10 | ATTITUDE at 10 Hz |
| `SR2_RAW_SENS` | 2 | SCALED_PRESSURE / SCALED_PRESSURE2 |
| `SR2_POSITION` | 2 | GLOBAL_POSITION_INT |
| `SR2_EXTRA3` | 2 | ESC_TELEMETRY_1_TO_4 (only sent if ESC telemetry exists) |
| `SR2_EXT_STAT`, `SR2_EXTRA2`, `SR2_RC_CHAN`, `SR2_PARAMS`, `SR2_ADSB` | 0 | keep the link quiet |
| `BRD_SER2_RTSCTS` | 0 | no flow control (only if your firmware has this parameter) |

Reboot the Pixhawk after changing `SERIAL2_*`. HEARTBEAT is always sent. Stream groups:
ATTITUDE ∈ EXTRA1, SCALED_PRESSURE/2 ∈ RAW_SENSORS, GLOBAL_POSITION_INT ∈ POSITION, ESC_TELEMETRY_1_TO_4 ∈ EXTRA3
[verified: ArduPilot MAVLink message reference]. Expected traffic is well under 2 kB/s (< 20 % of 115200 baud).
ArduPilot forwards other links' traffic (for example your laptop's GCS heartbeats) onto TELEM2; the firmware locks
onto the first autopilot heartbeat (component 1, autopilot ≠ INVALID, type ≠ GCS) and ignores every other system.

---

## 6. Firmware structure

```
 SCI9 RXI/ERI ISR (prio 3) ──bytes──► 1 KB ring ──notify──► MAV RX task (prio 1) ──decoded msgs──► queue(16)
   pixhawk_uart.c                                             mav_rx.c + mav_parse.c                 │
                                                                                                     ▼
                                                                       TELEM task (prio 1) telemetry.c + telem_model.c
                                                                       link state / freshness / snapshot every 100 ms

 GPT3 capture A/B + overflow ISR (prio 3) ──notify──► SONAR task (prio 3, every 70 ms) ──reading──► queue(4)
   sonar.c                                                                                           │
                                                                                                     ▼
                       reset requests (queue) ──► OBSTACLE task (prio 3) obstacle.c + obstacle_fsm.c ──notify on latch──┐
                                                     ▲                                                                  ▼
                                                     └──── reset results (queue) ◄── STOPLINK task (prio 3, 10 ms) stop_link.c
                                                                                      SEGGER RTT channel 1 ◄──► laptop

 OLED task (prio 1, v9.1) owns the I2C bus (SSD1306 + HS4001) and draws the dashboard / alerts.
 App thread (prio 1, existing): pots, waveform, PWM, LEDs.   FFT task (prio 2, existing).
 v9.1: OBSTACLE and STOPLINK run at priority 4, SONAR at 3.
```

| Task | Prio | Stack | Period / wake-up | Work per wake-up |
|---|---|---|---|---|
| SONAR | 3 | 768 B | 70 ms | 12 µs trigger pulse, then blocks until the GPT3 interrupt |
| OBSTACLE | 4 (v9.1) | 768 B | each reading | state machine, a few µs |
| STOPLINK | 4 (v9.1) | 1 KB | 10 ms or notification | RTT poll, frames |
| OLED (v9.1) | 1 | 1.5 KB | 100 ms or notification | dashboard, HS4001 every 2 s |
| MAV RX | 1 | 1 KB | ring non-empty | ≤ 493 instructions per byte (emulator worst case) |
| TELEM | 1 | 768 B | queue / 100 ms | model update, snapshot |

Shared data is passed only by queues, task notifications and snapshot copies inside `taskENTER_CRITICAL()`
(mutexes are disabled in this project's FreeRTOS configuration). The priority-3 tasks run for microseconds per
wake-up, so the FFT task (priority 2) and the waveform interrupt (NVIC 0) are not delayed in any meaningful way.

Memory (GCC build, end of used RAM incl. all task stacks): RAM 31.0 KiB of 40 KiB (v8: 22.0 KiB, so +9.0 KiB),
flash 52.5 KiB of 256 KiB (v8: 35.9 KiB). Largest new items: five task stacks (4.3 KiB), MAVLink parser buffers
(0.6 KiB), UART ring (1 KiB), RTT buffers (0.8 KiB), queues (0.9 KiB). Deepest measured stack frame of a new task
entry function is 288 B (`-fstack-usage`).

### Obstacle state machine (`obstacle_fsm.c`) — v9.1

- Each measurement is classified VALID_NEAR (≤ 10 cm) / VALID_CLEAR / NO_ECHO / SENSOR_FAULT by `us_classify.c`;
  only valid measurements carry a distance.
- **2 valid near readings among the last 3 valid measurements → STOP_LATCHED.** Any NO_ECHO or SENSOR_FAULT
  measurement empties that window.
- **STOP_LATCHED → RESET_REQUIRED** after **5** consecutive valid readings ≥ **15 cm**; anything else restarts the count.
- **Sensor fault:** 3 consecutive fault-class measurements (or ~3 s of NO_ECHO) latch a stop with reason SENSOR_FAULT
  and no distance.
- **Only an explicit RESET_REQUEST** clears a stop (RESET_REQUIRED, right id, healthy sensor, clear reading < 300 ms
  old). Communication loss, sensor failure or time never clear it.

Details and the full validation table: README_V9_1.md sections 4–5. All thresholds are in `src/auv_config.h`.

---

## 7. OLED

Since v9.1: one fixed dashboard (TEMP, HUMIDITY, PRESSURE, RPM, WAVEFORM, status line), replaced by
**OBSTACLE DETECTED!** or **ULTRASONIC SENSOR FAULT** while those apply. Layouts and refresh rules: README_V9_1.md
section 6. The red error LED (P112) also lights if an AUV task could not be created.

---

## 8. Python side

```
pip install pylink-square          # plus the SEGGER J-Link software
python tools/stop_link_client.py --self-test
python tools/stop_link_client.py                 # r = reset, s = status, clear = see below, q = quit
python tools/stop_link_client.py --rtt-addr 0x2000xxxx    # if RTT auto-search fails: address of _SEGGER_RTT in
                                                          # Debug/AAZHI.map
```

In your controller (the program that already talks to the Pixhawk over USB):

```python
from stop_link_client import StopLinkClient, RttTransport

def apply_stop(info):              # runs once per new stop
    controller.hold_neutral()      # YOUR action, e.g. stop motion commands and send neutral
    return True                    # only return True when the stop is really applied -> STOP_ACK

link = StopLinkClient(RttTransport(device="R7FA6E2BB"), on_stop=apply_stop)
link.start()
...
if link.motion_allowed():          # check before every movement command
    send_motion()
```

`motion_allowed()` is False while the RA6E2 reports a stop, while the laptop's own copy of the latch is set, before
the first STATUS, and if no frame arrived for 2 s. `clear` releases the laptop latch only after an RA6E2 restart lost
the stop; it is refused while the RA6E2 reports a stop. Protocol details: `docs/STOP_LINK_PROTOCOL.md`.

e² studio's debugger and the Python client both use the J-Link. Flash and start the firmware, **end the debug
session**, then start the client (or power-cycle the board first).

---

## 9. Build and flash

1. Unzip, **File → Import → Existing Projects into Workspace**, select the `AAZHI` folder.
2. Open `configuration.xml` → **Generate Project Content**. Check that the Stacks tab shows `g_uart9` and
   `g_sonar_timer` without errors.
3. **Project → Build Project**. No extra include paths are needed (`src/mavlink` and `src/SEGGER_RTT` are included
   relative to `src`).
4. Flash/debug as before (`AAZHI Debug_Flat`).

[PC-tested] here: the whole project compiles and links with arm-none-eabi-gcc 13.2 (0 warnings in `src/` with the
project's warning flags) and passes `clang` 18 with the same flags (the e² studio project uses the LLVM toolchain).

---

## 10. Test procedure

**A / B. HC-SR04 and display** — see the v9.1 hardware test procedure, README_V9_1.md section 11.

**C. Pixhawk** — set section 5 parameters, wire per 3.1.
1. Dashboard status line `PX:OK` within 2 s; `PRESSURE: ≈ local air pressure HPA FC`.
2. `RPM: N/A` unless your ESCs provide telemetry.
3. Unplug TELEM2: `PX:LOST` after 3 s, pressure `N/A`/`--`. Wrong baud (`SERIAL2_BAUD 57`): `PX:NOMAV`.
4. UART error / overflow counters are no longer on the OLED; read them in the debugger (`telemetry_get_counters`) or
   from `s_stats` in `pixhawk_uart.c`.

**D. Regression** — repeat the v8 AD2 checks (README_FFT.md section 7) on all four waveforms.

---

## 11. What was verified here

| Check | Result |
|---|---|
| Full build, GCC 13.2 + ld.lld with the project linker script | 0 errors, 0 warnings in `src/` |
| clang 18, project warning flags, all `src/` files + generated files + r_sci_uart.c | 0 diagnostics |
| MAVLink parser on a 11 449-byte stream from **pymavlink** (independent encoder): garbage, routed GCS heartbeat, other systems/components, unused message, bit-flipped payload, bad CRC, MAVLink v1, signed v2, unknown id, truncated frame, 200 back-to-back frames | 214 of 214 required messages decoded; byte-by-byte, one block, and random 1–64-byte chunks give identical results; the truncated frame cost exactly one following frame; locked on sysid 1 |
| Same parser as **ARM code** in the emulator | identical output, ≤ 493 instructions per byte |
| Obstacle FSM, telemetry model (both depth settings), STOP codec, 125+126 checks, ASan/UBSan | all pass; deliberately broken versions of the logic are caught |
| C codec ↔ Python client, both directions, fragmented | pass |
| Python client logic (ACK only after apply, re-ACK, reset, RA restart, laptop restart, refused apply) | pass |
| Waveform interrupt v8 vs v9, ARM emulator, 4 modes × 22 000 samples | DAC0/DAC1/gate identical, same instruction counts |
| FFT v8 vs v9, ARM emulator | identical output |

Run the host tests yourself: `sh tools/host_tests/run_host_tests.sh` (needs gcc, python3, `pip install pymavlink`).
The ARM-emulator check is `tools/host_tests/emu_auv.py` (needs `pip install unicorn` and a built ELF).

Not verified: anything electrical or timing-related on the real board, the e² studio code generator's output,
SCI9 reception, GPT3 capture, RTT with pylink, the OLED page, ArduSub's actual message set on your Pixhawk.

---

## 12. Files

**New**

| File | Purpose |
|---|---|
| `src/auv_config.h` | all AUV settings |
| `src/auv_app.c/.h` | starts the AUV tasks, formats the OLED page |
| `src/pixhawk_uart.c/.h` | `pixhawk_uart_callback`, ISR ring buffer, UART error counters (receive only) |
| `src/mav_include.h` | the only include of the MAVLink library (warnings off for library headers only) |
| `src/mav_parse.c/.h` | byte-wise MAVLink parser, autopilot lock, decoding |
| `src/mav_rx.c/.h` | MAV RX task |
| `src/telem_model.c/.h` | link state, freshness, depth policy (pure C) |
| `src/telemetry.c/.h` | TELEM task |
| `src/sonar.c/.h` | SONAR task, `sonar_timer_callback`, GPT3 capture |
| `src/obstacle_fsm.c/.h` | spike filter + obstacle state machine (pure C) |
| `src/obstacle.c/.h` | OBSTACLE task, reset handling |
| `src/stop_proto.c/.h` | STOP link frame codec (pure C) |
| `src/stop_link.c/.h` | STOPLINK task (RTT) |
| `src/mavlink/…` | MAVLink v2 C library, ardupilotmega dialect, commit 1a82fdbc (see `MAVLINK_LIBRARY.txt`) |
| `src/SEGGER_RTT/…` | SEGGER RTT target code, commit 9106eaa3, `SEGGER_RTT_Conf.h` (see `RTT_VERSION.txt`) |
| `ra/fsp/src/r_sci_uart/r_sci_uart.c`, `ra/fsp/inc/instances/r_sci_uart.h`, `ra/fsp/inc/api/r_uart_api.h` | FSP 6.6.0 driver, unmodified |
| `ra_cfg/fsp_cfg/r_sci_uart_cfg.h` | driver configuration (FIFO on) |
| `tools/stop_link_client.py` | laptop client + self-test |
| `tools/host_tests/…` | host tests (`run_host_tests.sh`) |
| `docs/STOP_LINK_PROTOCOL.md` | protocol specification |
| `README_AUV.md` | this file |

**Changed**

| File | Change |
|---|---|
| `configuration.xml` | r_sci_uart component + `g_uart9` module + config; `g_sonar_timer` module; stack entries; P403 → GTIOC3A, P408 → output low |
| `ra_gen/hal_data.c/.h` | `g_sonar_timer` and `g_uart9` instances |
| `ra_gen/vector_data.c/.h` | 7 vectors (SCI9 ×4, GPT3 ×3) |
| `ra_gen/pin_data.c` | P403 peripheral GPT, P408 output low |
| `ra_cfg.txt` | summary of the new modules |
| `.settings/com.renesas.cdt.ddsc.packs.componentfiles.prefs` | r_sci_uart file list with CRC32s |
| `src/sensor_test_app.c` | starts the AUV tasks; error LED includes AUV start failure (v9.1: display moved to `oled_task.c`) |

Everything else is byte-identical to v8.

---

## 13. Troubleshooting

| Symptom | Check |
|---|---|
| `PX:UART ERR` | `g_uart9` open failed (OLED keeps retrying every 2 s). Regenerate project content; check the SCI9 pins in the Pins tab |
| `PX:NO DATA` | TX of the Pixhawk to PMOD1 pin 3? GND? `SERIAL2_PROTOCOL = 2`? |
| `PX:NO MAVLINK`, `C` rising | baud mismatch (`SERIAL2_BAUD 115`), or wire on the wrong pin |
| `PX:NO AP HB` | only routed traffic is seen; check that it is TELEM2 of the autopilot |
| `RQ` or `TQ` rising | parser starved — should not happen; lower `SR2_*` rates and report it |
| `SON NO ECHO` always | ECHO divider/wiring, 5 V supply, TRIG on D3 |
| `SON SHORT` | something within 2 cm, or electrical noise on ECHO |
| client: "RTT control block not found" | firmware running? Debug session ended? Use `--rtt-addr` with `_SEGGER_RTT` from the map file |
