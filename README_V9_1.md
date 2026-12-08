# AAZHI v9.1 — fixed OLED dashboard and reliable HC-SR04 validation

Board BGK-RA6E2 (R7FA6E2BB3CFM), e² studio, FSP 6.6.0, FreeRTOS. This release modifies the v9 project in place.

**What was actually done here:** the full project was compiled and linked with arm-none-eabi-gcc 13.2 and ld.lld using
the project's own linker script (0 errors, 0 warnings in `src/`), and every C file was checked with clang 18 using the
project's warning flags (0 diagnostics). The e² studio / LLVM build itself was **not** run, the FSP code generator was
**not** run, and **nothing was tested on the board, the HC-SR04, the OLED or the Pixhawk**. All tests below are
simulated (PC host tests, plus the compiled ARM firmware functions run in an instruction emulator).

Labels used below: **[PC-tested]** host test or emulator · **[not verified]** needs your hardware.

---

## 1. Summary of the changes

| Area | v9 | v9.1 |
|---|---|---|
| OLED | v8 page and AUV page rotating every 3–4 s | **one fixed dashboard**: TEMP, HUMIDITY, PRESSURE, RPM, WAVEFORM (+ one status line). Replaced by **OBSTACLE DETECTED!** or **ULTRASONIC SENSOR FAULT** while those apply |
| OLED owner | app thread (also runs pots/waveform) | **dedicated OLED task** (priority 1) that owns the I²C bus (SSD1306 + HS4001) |
| ECHO input P403 | no pull-up (floats when the module is removed) | **internal pull-up enabled** (same pin, same GPT3 function) |
| Echo capture | first rising + first falling edge anywhere in the 40 ms window | **every edge logged** with its timer count; exactly one rise after the trigger and one fall required |
| Classification | OK / far / invalid | **VALID_NEAR / VALID_CLEAR / NO_ECHO / SENSOR_FAULT / PENDING** with a reason code |
| Obstacle rule | median of 3, < 30 cm, 3 confirmations | **2 valid near readings (≤ 10 cm) out of 3 consecutive measurements**; any invalid measurement empties the window |
| Clear / hysteresis | ≥ 40 cm | **≥ 15 cm**, 5 consecutive valid readings, then explicit reset |
| Sensor fault | 15 consecutive invalid readings | **3 consecutive fault-class measurements** (~0.2 s), or 43 consecutive non-valid ones (~3 s of NO_ECHO) |
| Safety tasks | OBSTACLE + STOPLINK at priority 3 | at **priority 4** (highest); SONAR stays 3 |
| STOP protocol | — | frame layout, types, CRC, ids and ACK rules **unchanged**; some field *values* changed (section 8) |

Everything else from v9 is unchanged: pots on AN000/1/2/4, HS4001 acquisition, GPT2 PWM, GPT4 timing, DAC0/DAC1,
LFM/GS/PCM/CFM, the FFT task, SCI9 Pixhawk reception, RTT STOP link. The waveform interrupt's machine code is the same
as v8 (only variable addresses differ) and the emulator gives bit-identical DAC0/DAC1/gate output for 22 000 samples in
all four modes; the FFT output in the emulator is identical to v8 **[PC-tested]**. The FFT keeps running but its result
is no longer shown on the OLED (the dashboard you specified has no FFT line).

---

## 2. Why a removed HC-SR04 produced obstacle alerts, and the fix

### Root cause in v9 (found by inspecting `sonar.c`, `obstacle_fsm.c`, `configuration.xml`)

1. **P403 had no pull-up.** With the module removed, the ECHO input floats and picks up noise and cross-talk from the
   TRIG wire next to it.
2. **The capture ISR trusted the first rising and the first falling edge** it saw in the 40 ms window — even an edge
   *before* the trigger pulse had ended, a late edge, or one of several noise pulses.
3. **Any such pair between 2 cm and 4 m became a distance.** A 1–2 ms noise pulse is 17–34 cm, which was "near" for
   the v9 threshold of 30 cm, so the state machine could confirm an obstacle from noise.
4. **"Echo held high" was treated as "nothing in range" (clear)**, not as a fault, and the sensor-fault latch needed
   15 *consecutive* invalid readings — noise that produced some valid-looking pulses never reached it.
5. A v9 obstacle stop stays latched by design. If one had latched before the module was removed, the alert stayed and
   the display did not say that the sensor was now missing.

### Fix (four layers)

1. **Input level (firmware pin setting):** internal pull-up on P403 (`configuration.xml` →
   `p403.gpio_pupd.gpio_pupd_ip_up`, `pin_data.c` → `IOPORT_CFG_PULLUP_ENABLE`). A disconnected ECHO now reads a
   steady HIGH: no edges at all → `STUCK HIGH` → sensor fault. The HC-SR04's push-pull ECHO output overrides the
   weak pull-up when it is connected. No wiring change.
2. **Per-measurement validation** (`us_classify.c`, section 4): the ISR only records edges; a measurement is valid only
   for exactly one rising edge after the trigger, within 10 ms of it, followed by one falling edge, with a width
   between 2 cm and 4 m. Everything else is NO_ECHO or SENSOR_FAULT and has **no distance** (`0xFFFF`, never 0). The
   capture record is cleared and the timer counter reset before every measurement, so nothing is reused.
3. **State machine** (`obstacle_fsm.c`, section 5): only VALID readings can be near; any invalid one empties the
   confirmation window and erases the "last distance". Three fault-class measurements in a row → SENSOR_FAULT stop
   with no distance.
4. **Display:** a sensor fault shows **ULTRASONIC SENSOR FAULT**, never "OBSTACLE DETECTED". If an obstacle stop is
   already latched and the sensor then fails, the obstacle alert stays and its `NOW:` line shows `SENSOR FAULT`.

### Limitation (stated plainly)

Firmware cannot always tell a disconnected or broken sensor from a working one that sees nothing within 4 m:
- a module that is powered and wired but whose transducers are blocked sends the same "no target" pulse as open space;
- if ECHO is still wired but the module has lost power or TRIG, ECHO sits LOW — this is detected (`STUCK LOW`), but it
  is the same signal as a module that never answers;
- a disconnected wire with very strong interference could in theory produce one perfectly shaped pulse after a
  trigger; the pull-up, the edge-count check, the trigger-timing check and the 2-of-3 rule make a false *obstacle*
  very unlikely, not impossible.

That is why **continuous NO_ECHO for ~3 s is also treated as a sensor fault** (`AUV_US_NOECHO_FAULT_N`, set to 0 to
disable). On the bench, keep a surface between 15 cm and 4 m in front of the sensor.

---

## 3. Pins (unchanged assignments)

| Function | Pin | Header | Note |
|---|---|---|---|
| HC-SR04 TRIG | **P408** | Arduino D3 | GPIO output, initial low |
| HC-SR04 ECHO | **P403** | Arduino D9 | GPT3 GTIOC3A input capture — **internal pull-up added** |
| HC-SR04 supply | 3V3 / GND | Arduino power | your existing 3.3 V supply, unchanged |
| Pixhawk TELEM2 RX | P110 (RXD9) | PMOD1 pin 3 | SCI9, unchanged |
| (Pixhawk TX, unused) | P109 (TXD9) | PMOD1 pin 2 | unchanged |
| OLED + HS4001 I²C | P100 / P101 (SCI0) | PMOD2 / Arduino SCL/SDA | unchanged |
| DAC0 / DAC1 | P014 / P015 | PMOD2 GPIO1/2 | unchanged |
| Waveform gate | P409 | Arduino D5 | unchanged |
| GPT2 PWM | P113 | Arduino D6 | unchanged |
| Pots | P000/P001/P002/P004 (AN000/1/2/4) | A0–A3 | unchanged |
| FFT input | P003 (AN007) | A4 | unchanged |
| LEDs | P104 (heartbeat), P112 (error) | LED1/LED2 | unchanged |

GPT3 (`g_sonar_timer`) is unchanged: PCLKD/64, period 40 ms. `sonar.c` now reads the real count frequency and period
from `R_GPT_InfoGet()` at start instead of assuming them (expected 1 562 500 Hz = 0.64 µs per count, 62 500 counts).

---

## 4. Measurement validation (`src/us_classify.c`)

One measurement = trigger (12 µs) → 40 ms window (until the GPT3 overflow) → if ECHO is still high, wait up to
250 ms for it to end (no overlap with the next trigger) → classify. The trigger and the read-back of its end time run
with the scheduler locked, so the end time is exact.

| Check (in order) | Result |
|---|---|
| window-end interrupt missing | SENSOR_FAULT `TIMER ERROR` |
| no edge at all | SENSOR_FAULT `STUCK HIGH` (line high, e.g. disconnected) / `STUCK LOW` |
| more than one rising or falling edge | SENSOR_FAULT `NOISE` |
| first edge is falling (line was high at trigger) / two rises | SENSOR_FAULT `BAD EDGES` |
| rising edge before the trigger ended | SENSOR_FAULT `EARLY EDGE` |
| rising edge > 10 ms after the trigger | SENSOR_FAULT `LATE ECHO` |
| rising edge only, echo never ended (250 ms) | SENSOR_FAULT `STUCK HIGH` |
| rising edge only, echo ended after the window | NO_ECHO `NO ECHO LONG` (clone "no target" pulse) |
| falling edge counted before rising after a counter wrap | wrap undone (+62 500 counts), then normal checks |
| width < 2 cm | SENSOR_FAULT `TOO SHORT` |
| width > 4 m (incl. the ~38 ms "no target" pulse) | NO_ECHO `NO ECHO` |
| 2 cm … 10 cm | **VALID_NEAR** + distance |
| > 10 cm … 4 m | **VALID_CLEAR** + distance |

Distance = echo time × 343 m/s ÷ 2 (air, ~20 °C). MEASUREMENT_PENDING exists only before the first measurement and is
ignored by every decision.

---

## 5. Obstacle detection and stop rules (`src/obstacle_fsm.c`)

- **Confirmation:** the last 3 *valid* measurements are kept. 1 near → `CANDIDATE`; **2 near among the 3 → STOP
  LATCHED** (reason OBSTACLE, distance = the confirming reading). A NO_ECHO or SENSOR_FAULT measurement **empties the
  window**: one near reading followed by invalid ones never latches.
- **Clearing (hysteresis):** while latched, only valid readings **≥ 15 cm** count; 5 in a row → `RESET_REQUIRED`
  (stop still active). Any near, 10–15 cm, NO_ECHO or fault reading restarts the count.
- **Sensor fault:** 3 consecutive SENSOR_FAULT measurements, or 43 consecutive NO_ECHO/fault ones → stop latched with
  reason SENSOR_FAULT and **no distance**. A fault never becomes an obstacle.
- **Reset:** only an explicit RESET_REQUEST from the laptop, only in `RESET_REQUIRED`, with the right stop id, a
  healthy sensor and a clear reading < 300 ms old. Communication loss, sensor failure or time never clear a stop.

Typical timing: object appears → stop latched after the 2nd near measurement (≈ 0.1–0.2 s) → STOP_REQUEST at once →
OLED alert drawn on the next OLED wake-up (it is notified immediately; one full redraw takes about 0.1 s at the
configured 100 kHz I²C). Sensor removed → fault latched after 3 measurements (≈ 0.2–0.3 s).

All thresholds are in `src/auv_config.h` (`AUV_US_NEAR_MM`, `AUV_OBST_CLEAR_MM`, `AUV_OBST_CONFIRM_N`,
`AUV_OBST_CLEAR_M`, `AUV_US_FAULT_N`, `AUV_US_NOECHO_FAULT_N`, `AUV_US_RISE_MAX_US`, …).

---

## 6. OLED (`src/oled_task.c`, `src/dash_model.c`)

Normal dashboard (always the same layout, no rotation, no animation):

```
  AZHAI AUV STATUS
                              
TEMP:     24.4 °C         HS4001, "--" if no good reading for 6 s
HUMIDITY: 45.6 %          HS4001
PRESSURE: 1013 HPA FC     Pixhawk SCALED_PRESSURE (FC = flight-controller barometer, air pressure)
RPM:      1210 MAX        highest RPM from ESC_TELEMETRY; "N/A" if the Pixhawk sends none
WAVEFORM: LFM             the waveform the GPT4 interrupt is generating now: LFM / GS / PCM / CFM / NONE
US:123CM PX:OK            ultrasonic (distance, NO ECHO, CHECK) and Pixhawk link
```

`--` = no data from the Pixhawk at all, `N/A` = Pixhawk connected but the value is not sent or is stale. Nothing is
estimated. With `AUV_EXT_DEPTH_SENSOR_FITTED = 1` and a fresh SCALED_PRESSURE2 the pressure line shows that external
sensor instead (`HPA EXT`). The display font is upper-case only, so hPa appears as HPA; a degree glyph was added to
the OLED driver.

Obstacle stop latched (overrides everything, stays until the accepted reset):

```
                              
 OBSTACLE DETECTED!
                              
DISTANCE: 8.3 CM          distance that latched the stop
NOW: 8.1 CM               current reading, or NO ECHO / SENSOR FAULT
                              
STOP #3 ACKED             laptop acknowledged (after its neutral command); "NO ACK", "!PC" = laptop link lost
RESET: WAIT CLEAR 2/5     becomes "RESET: ALLOWED" in RESET_REQUIRED
```

Sensor fault (latched, or health FAULT): `ULTRASONIC SENSOR` / `FAULT`, `NOW: STUCK HIGH` (reason), stop and reset
lines as above. No distance is shown for a fault.

Refresh: the OLED task wakes every 100 ms, and immediately when the obstacle task reports a change. A change of screen
is drawn at once; text changes inside a screen at most every 500 ms and only if the text changed. The HS4001 is read
every 2 s by the same task, so I²C is never shared between tasks.

---

## 7. FreeRTOS tasks

| Task | Prio | Stack | Role |
|---|---|---|---|
| OBSTACLE | **4** | 768 B | state machine, reset handling; notifies STOPLINK and OLED |
| STOPLINK | **4** | 1 KB | RTT STOP link (10 ms poll or notification) |
| SONAR | 3 | 768 B | one measurement per 70 ms |
| FreeRTOS timer (pots) | 3 | — | unchanged |
| FFT | 2 | 1 KB | unchanged |
| App thread (FSP "New Thread") | 1 | 2 KB | pots → waveform, PWM, LEDs (no I²C any more) |
| **OLED** (new) | 1 | 1.5 KB | I²C owner: SSD1306 + HS4001, dashboard |
| MAV RX, TELEM | 1 | 1 KB / 768 B | unchanged |

Data between tasks: queues (sonar → obstacle, reset requests/answers), task notifications (ISR → sonar, obstacle →
stoplink/OLED), and snapshot copies inside short `taskENTER_CRITICAL()` sections (mutexes are disabled in this
project's FreeRTOS configuration; no spin-locks are used). No I²C or display function is called from an interrupt.
The OLED task is below the FFT task and the safety tasks; the waveform runs in the GPT4 interrupt (NVIC priority 0),
the I²C interrupt is priority 12.

RAM: 33.0 KiB of 40 KiB used (v9: 31.0 KiB; +2.0 KiB, mostly the OLED task stack). Flash: 51 KiB of 256 KiB.

---

## 8. STOP link — what changed (both ends updated)

Frame format, message types, CRC, stop ids and ACK rules are **unchanged**. Changed field values:

| Field | v9 | v9.1 |
|---|---|---|
| STOP_REQUEST byte 2–3 (distance) | 0 for a sensor fault | **0xFFFF** = no distance (sensor fault) |
| STOP_REQUEST byte 6, STATUS byte 3 | v9 sonar status 0–6 | **ultrasonic detail code 0–13** (`us_detail_t`) |
| STATUS byte 6–7 | median-filtered distance | **distance that latched the stop** (0xFFFF = none) |
| STATUS byte 8–9 | last raw distance | last distance **only if the last measurement was valid**, else 0xFFFF |
| STATUS flags bit3 / bit4 | filtered valid / last usable | latched distance present / last measurement valid |
| STATUS flags bit7 | unused | **sensor health FAULT** |

`tools/stop_link_client.py` decodes all of these (`distance_mm` is `None` for a fault, never 0) and keeps the v9 key
names `filtered_mm` / `raw_mm` as aliases. `docs/STOP_LINK_PROTOCOL.md` is updated.

**Python / MavWorker:** your MavWorker source was not part of the project, so it was not changed. The client provides
`make_stop_handler(send_neutral)`: STOP_ACK is sent only if your function returns True after the neutral command was
sent; on False or an exception no ACK goes out, the RA6E2 repeats the STOP_REQUEST every 200 ms and the handler is
called again. `ardusub_neutral(master)` is a reference for the neutral MANUAL_CONTROL (x = y = r = 0, z = 500,
because ArduSub's z axis is 0–1000 with 500 = no vertical thrust). Example:

```python
link = StopLinkClient(RttTransport(device="R7FA6E2BB"),
                      on_stop=make_stop_handler(mav_worker.send_neutral_blocking))   # your method
```

---

## 9. Tests (all simulated — no hardware)

Run: `sh tools/host_tests/run_host_tests.sh` (gcc, python3, `pip install pymavlink`). ARM emulator check:
`python tools/host_tests/emu_auv.py <elf> <stream.bin> <mav_0.txt>` (`pip install unicorn`). Results of the run made
for this release: `tools/host_tests/results_v9_1.txt`.

| # | Requested test | Where | Result |
|---|---|---|---|
| 1 | valid obstacle at 5 cm | `test_ultrasonic.c` [T1] + ARM emulator | pass |
| 2 | exactly 10 cm | [T2] (10.0 cm near, 10.1 cm clear) | pass |
| 3 | clear at 20 cm | [T3] | pass |
| 4 | disconnected at start-up | [T4] + ARM emulator (fault on the 3rd measurement, reason SENSOR_FAULT) | pass |
| 5 | disconnected after normal operation | [T5] (old distance not reused) | pass |
| 6 | ECHO stuck LOW | [T6] | pass |
| 7 | ECHO stuck HIGH | [T7] (no edge, never-ending pulse) | pass |
| 8 | missing rising edge | [T8] | pass |
| 9 | missing falling edge | [T9] (ends later → NO_ECHO; never → fault) | pass |
| 10 | invalid pulse width | [T10] (too short, zero, several pulses, early, late) | pass |
| 11 | timer overflow / wrap | [T11] | pass |
| 12 | no-echo timeout | [T12] (38 ms pulse; 3 s silence → fault) | pass |
| 13 | one near, then invalid | [T13] | pass |
| 14 | two near meeting the rule | [T14] (N,N and N,C,N latch; N,C,C,C,N does not) | pass |
| 15 | fluctuating around 10 cm | [T15] (9.5/10.5 latches, never clears; 10.5–12 never latches; 14.5/15.5 never clears) | pass |
| 16 | obstacle overrides the dashboard | `test_dashboard.c` [T16] | pass |
| 17 | sensor fault message, not obstacle | [T17] | pass |
| 18 | OLED does not delay waveform / FFT | **partly**: static priority checks [T18]; emulator: waveform ISR output and FFT output identical to v8. Real timing **[not verified]** → hardware test H11 |
| 19 | STOP retransmission and ACK | `test_logic.c` (stop link core) + Python self-test (ACK only after the neutral command, retry on failure) | pass |
| 20 | explicit reset and recovery | [T4][T20] FSM, [T17] display, Python self-test | pass |

Counts: ultrasonic/FSM 323 checks, dashboard 71, telemetry/protocol/stop-link 194 + 195, MAVLink parser 214 frames,
Python self-test — all pass with AddressSanitizer/UBSan. 13 deliberately broken versions of the new logic were all
caught by these tests.

---

## 10. Build in e² studio (FSP 6.6.0)

1. Unzip, **File → Import → Existing Projects into Workspace**, select `AAZHI`.
2. Open `configuration.xml` → **Pins** tab → P403: Mode *Peripheral*, GPT3 GTIOC3A, **Pull up: Input pull-up**.
   Then **Generate Project Content** (this regenerates `ra_gen/pin_data.c` with the same pull-up).
3. **Project → Build Project.** No new include paths; the new files are in `src/`.
4. Flash/debug as before. End the debug session before starting the Python RTT client (both use the J-Link).

---

## 11. Hardware test procedure **[not verified — to be done by you]**

Use a ruler. Keep the laptop client running (`python tools/stop_link_client.py`) to watch STOP frames.

| Step | Action | Expected |
|---|---|---|
| H1 | Power on with the HC-SR04 connected, a wall 40–100 cm away | dashboard within ~1 s; `US:xxCM`; TEMP/HUMIDITY after ≤ 2 s; `WAVEFORM:` follows the pots |
| H2 | Object at 5 cm | within ~0.2 s **OBSTACLE DETECTED!**, `DISTANCE: ~5 CM`; client prints the STOP, ACK after your neutral command → `STOP #n ACKED` |
| H3 | Reset with the object still there (`r`) | `REJECTED: … still present`; alert stays |
| H4 | Move the object to 12 cm | `RESET: WAIT CLEAR 0/5` stays at 0 (hysteresis band) |
| H5 | Move it to 30 cm | `WAIT CLEAR 1/5 … 5/5` → `RESET: ALLOWED`; `r` → `ACCEPTED`, dashboard returns |
| H6 | Exactly 10 cm, then 12 cm (fresh start) | 10 cm latches; 12 cm never latches |
| H7 | Pull the ECHO wire (or the whole module) while running | within ~0.3 s **ULTRASONIC SENSOR FAULT**, `NOW: STUCK HIGH`; client STOP with reason SENSOR_FAULT and distance `None`; never "OBSTACLE", never a distance |
| H8 | Power on with the module removed | fault screen after ~0.3 s, no obstacle |
| H9 | Pull only TRIG | fault, `STUCK LOW` |
| H10 | Reconnect | `NOW: xx CM OK`, `WAIT CLEAR n/5` → `RESET: ALLOWED` → `r` → dashboard |
| H11 | Scope DA0 and the gate (P409) while the OLED switches screens (trigger an obstacle repeatedly) and while the HS4001 is read | waveform timing as in v8 (README_FFT.md section 7); no gaps |
| H12 | Point into open space / cover the sensor for > 3 s | `US:NO ECHO`, then sensor fault (by design, section 2) |
| H13 | Pixhawk connected | `PRESSURE: ~1013 HPA FC`; `RPM: N/A` unless ESC telemetry exists |

If a working sensor ever shows `LATE ECHO` or `EARLY EDGE`, read `s_stats` in `sonar.c` with the debugger
(`max_rise_us`, `last_rise_us`, `clock_hz`, `period_counts`) and report the values; `AUV_US_RISE_MAX_US` (10 ms) may
need adjusting for that module.

---

## 12. Files

**New:** `src/us_classify.c/.h` (measurement validation), `src/dash_model.c/.h` (screen content),
`src/oled_task.c/.h` (OLED task, I²C owner), `src/stop_link_core.c/.h` (STOP retransmission/ACK logic),
`tools/host_tests/test_ultrasonic.c`, `tools/host_tests/test_dashboard.c`, `tools/host_tests/results_v9_1.txt`,
`README_V9_1.md`.

**Modified:**

| File | Change |
|---|---|
| `src/sonar.c/.h` | edge log in the GPT3 callback, drain of long echoes, scheduler-locked trigger, timer info from the driver, classification via `us_classify`, statistics |
| `src/obstacle_fsm.c/.h` | new reading type, health, 2-of-3 rule, 10 cm / 15 cm thresholds, fault streaks, no distance for invalid readings |
| `src/obstacle.c/.h` | new snapshot fields, STALE as fault class, display listener |
| `src/stop_link.c` | uses `stop_link_core`, new field values (section 8) |
| `src/sensor_test_app.c` | display and HS4001 moved to the OLED task; publishes the active waveform; error LED from the OLED task status |
| `src/oled_driver.c/.h` | degree glyph (character 0xB0); nothing else |
| `src/wave_gen.c/.h` | new read-only `wave_gen_active_mode()` (ISR unchanged) |
| `src/auv_app.c/.h` | rotating AUV page code removed; status getters |
| `src/auv_config.h` | new thresholds, task priorities, OLED task settings |
| `configuration.xml`, `ra_gen/pin_data.c`, `ra_cfg.txt` | P403 internal pull-up (P403/P408 rows of the pin summary corrected) |
| `tools/stop_link_client.py` | detail codes, `None` distance for faults, `make_stop_handler`, `ardusub_neutral`, tests |
| `tools/host_tests/test_logic.c`, `interop.py`, `run_host_tests.sh`, `emu_auv.py` | new tests |
| `docs/STOP_LINK_PROTOCOL.md`, `README_AUV.md` | updated |

---

## 13. Not verified / open points

- e² studio build and FSP regeneration (check step 10.2 shows the pull-up).
- Real HC-SR04 behaviour at 3.3 V with the pull-up, echo rise delay of your module, OLED appearance, all timing.
- Your MavWorker: the neutral-command function must block until the command is sent and return True only then.
- HC-SR04 remains an in-air, dry-bench sensor; it does not work underwater.
