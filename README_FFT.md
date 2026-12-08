# AZHAI v8 — on-board real-time FFT (RA6E2)

This adds a real-time FFT to the existing AAZHI project. The ADC measures the actual DAC output pin. The MCU computes
a 512-point FFT 49 times per second and reports four things:

- the dominant frequency;
- its amplitude;
- the full magnitude spectrum;
- for every sonar ping, which waveform it looked like (LFM / GS / PCM / CFM), compared with the mode the generator
  was told to send.

Labels used below:

- **[verified]**: checked in code, configuration or the Renesas documents.
- **[PC-tested]**: run on a PC, or in an ARM emulator running the compiled firmware.
- **[needs hardware]**: not measured yet. **Nothing in this release has been run on your board.**

Baseline: `AZHAI_v7_waveforms_audio.zip` (my last delivery; no newer project was attached). That project is
delivered unchanged as `AZHAI_v7_backup.zip`.

---

## 1. What stays exactly the same

| Item | How it was checked |
|---|---|
| LFM / GS / PCM / CFM generation, DAC0/DAC1 output, D5 gate, 100 kHz GPT4 timer and its priority-0 interrupt | `wave_gen.c`, `wave_core.c`, `wave_sine.c` not edited. Compiled machine code is **identical** to v7 [PC-tested]. The compiled v7 and v8 firmware were both run in an ARM emulator for 22 000 samples per mode: DA0, DA1 and gate outputs are **bit-identical**, and the interrupt instruction counts are identical [PC-tested] |
| Pot reading (AN000, AN001, AN002, AN004), smoothing, "highest pot wins" rule | `pot_priority.c` unchanged (identical machine code). In `pot_selector.c` only the 3 lines that start/read the ADC were changed to call `adc_shared.c` (section 4) |
| OLED, HS4001, I²C, PWM on P113, FreeRTOS thread | Unchanged code (identical machine code), except OLED line 8 now alternates (section 7) |
| Existing wiring | Unchanged. **One extra wire** is added (section 2) |

---

## 2. Wiring (one extra wire)

| Signal | MCU pin | Board connector | Status |
|---|---|---|---|
| DAC output (waveform) | **P014 / DA0** | **PMOD-2 pin 10** | existing (AD2 CH1 1+) |
| DAC monitor | P015 / DA1 | PMOD-2 pin 9 | existing (AD2 CH2 2+) |
| **FFT ADC input** | **P003 / AN007** | **Arduino header A4** | **new** |
| Ground | GND | PMOD-2 pin 5/11, Arduino GND | existing. The DAC and ADC are on the same board, so no extra ground wire is needed |
| Pots | P000/P001/P002/P004 | A0–A3 | existing |

**Extra wire:** PMOD-2 pin 10 (P014/DA0) → **10 kΩ resistor (recommended)** → Arduino **A4** (P003/AN007).

Do the wiring with the board unpowered.

- **Why A4 / AN007.** It is the only free analog pin on the Arduino header that is a *high-precision high-speed*
  ADC channel (HW manual Table 45.38: AN000–AN002 and AN007). A5/AN011 would also work, but it is a normal-speed
  channel. P003 is already configured as an analog pin in the FSP pin settings, so no pin change is needed
  [verified in `pin_data.c`].
- **Why the resistor.** The DAC pin has no output amplifier and an output impedance of about 8.5 kΩ (HW manual
  Table 45.40). At each ADC sample, the ADC's internal 5 pF sampling capacitor briefly pulls on whatever it is
  connected to. With a plain wire, this shows up on the DAC line, which the AD2 also measures, as short spikes 25 000
  times per second. My estimate is up to about 0.1 V for roughly 1 µs. They are visible only when zoomed in to a few
  µs/div, and they are averaged away at normal time bases.

  The 10 kΩ series resistor keeps most of that charge on the A4 side. Any value from 4.7 kΩ to 22 kΩ is fine; the
  ADC sampling time (4 µs) is long enough for it [estimate, needs hardware]. A plain wire also works.
- **Connecting to PMOD-2 pin 10 without moving the AD2 lead.** The pin already carries the AD2 CH1 lead, so you
  need a second contact on the same pin. Possible ways:
  - a stackable / long-tail female header between the pin and the AD2 lead;
  - a Y-splitter jumper;
  - the pass-through connector of a PMOD adapter, if one is plugged into PMOD-2.

  If none of these is possible, use option B.

**Option B — no extra wire (experimental).** P014 is also ADC input AN012 (HW manual pin table: "AN012/DA0"). Set
`#define FFT_INPUT (FFT_INPUT_P014_DIRECT)` in `src/fft_config.h`, and the ADC then measures the DAC pin directly.
Renesas does not document using DA0 and AN012 on the same pin at the same time. It should work electrically,
because both are analog functions of the same pad, but it is **not verified**, and the sampling spikes on the DAC
line cannot be reduced with a resistor in this option.

Never connect anything above 3.3 V or below 0 V to A4.

---

## 3. How it works

```
GPT4 100 kHz (unchanged) -> DAC0 = P014 ──wire──> A4 = P003 = AN007
                                                     │
GPT0, 25 kHz, no interrupt ──ELC event (GPT0 overflow -> ADC "ELC_AD00")──> ADC group A: AN007 (4 µs sample)
                                                     │  (no CPU involved in timing: sample instants are hardware-exact)
ADC scan-end interrupt, priority 2 (DAC interrupt priority 0 always pre-empts it)
   └─ adc_shared_scan_end_cb(): store 1 sample in the active 512-sample buffer (76–82 instructions)
         └─ buffer full -> swap buffers, notify FFT task (vTaskNotifyGiveFromISR)
FFT task (FreeRTOS, priority 2, 1 KB stack)
   └─ fft_core_process(): remove DC, Hann window, 512-point radix-2 FFT (float, FPU),
      magnitude spectrum, peak search, interpolation -> dominant frequency, amplitude, RMS, DC
   └─ fft_tracker_update(): groups frames into pings, classifies each ping (LFM/GS/PCM/CFM/TONE/SHORT)
   └─ publishes g_fft_status (debugger) -> OLED line 8
ADC group B: AN000, AN001, AN002, AN004 (pots), scanned continuously in the background; pot task reads the latest values
```

### Choices and why

| Item | Choice | Reason |
|---|---|---|
| Sample rate | **25 000 S/s** (GPT0: 4000 counts of PCLKD 100 MHz) | Nyquist 12.5 kHz covers the generator range (max 10 kHz; defaults 0.5–5 kHz). 100 kS/s ÷ 25 kS/s = 4 exactly, so the ADC reads every 4th DAC value at a fixed phase, and the DAC's 100 kHz staircase cannot create false frequencies |
| FFT size | **512** points: 20.48 ms per frame, 48.8 Hz bins, 48.8 frames/s, no gaps (double buffer) | Short enough to follow a 180 ms chirp (8–9 frames per ping) and 10 ms CFM hops. Long enough for good frequency resolution. Interpolation gives far better than 1 bin on steady tones |
| Window | Hann | Low leakage. Allows exact frequency interpolation (Grandke formula) and amplitude correction |
| Arithmetic | 32-bit float on the M33 FPU. Twiddles and window from the existing 1024-point sine table. No libm (own sqrt via `vsqrt.f32`, own ln) | Simple and accurate. No new library needed |
| Trigger | GPT0 overflow → ELC → ADC (hardware) | Exact sample timing with no CPU jitter. Does not touch GPT4 or the DAC interrupt |
| Data move | ADC interrupt, 1 sample per interrupt | About 1.5–2 % CPU. Avoids adding DTC/DMAC drivers. Priority 2, so the priority-0 DAC interrupt is never delayed by it, and FreeRTOS critical sections never mask the DAC interrupt |
| ADC sharing with pots | ADC **group scan with group-A priority** and "group B continuous" (HW manual 36.3.4.3, ADGSPCR.PGS = 1, GBRP = 1) | The RA6E2 has one ADC unit. Group A (FFT) interrupts group B (pots) at each trigger; group B rescans automatically. The pots are still sampled with 255 states, as before, about every 40 µs instead of every 20 ms. The pot task reads the latest values |
| Safety net | Self-test at start: at least 150 samples must arrive within 10 ms, and group B must be running | Otherwise the ADC is put back into the original v7 mode (single scan, software trigger), so **the pots keep working** and the OLED shows `FFT:OFF ADC LEGACY` |

### CPU and memory

| Item | Value | Source |
|---|---|---|
| ADC interrupt | 76–82 instructions per sample (FSP wrapper + callback), 25 000/s | ARM emulator [PC-tested] |
| FFT processing | 88 500 instructions per 512-point frame (~0.45 ms at 200 MHz if 1 instruction ≈ 1 cycle; flash wait states and FPU latency make it more), 48.8 frames/s | ARM emulator [PC-tested]; real cycles in `g_fft_status.cycles_max` [needs hardware] |
| Total added CPU | ≈ 4–6 % (estimate) | from the two lines above |
| RAM | +13.9 KB (22.0 KB of 40 KB used in total) | linker output |
| Flash | +5.3 KB | linker output |
| FFT task stack | ≈ 0.5 KB of 1 KB worst case | GCC `-fstack-usage` |

---

## 4. Files changed and why

New files (all in `src/`):

| File | Purpose |
|---|---|
| `fft_config.h` | All FFT settings: enable switch, input pin choice, sample rate, FFT size, ADC sampling time, priorities, thresholds, OLED paging |
| `fft_core.c/.h` | Hardware-independent maths: window, FFT, magnitude spectrum (`g_fft_spectrum_mv`), peak interpolation, ping tracker and classifier |
| `fft_task.c/.h` | FreeRTOS FFT task, `g_fft_status` (debugger), OLED text line |
| `adc_shared.c/.h` | Owns ADC unit 0: group scan setup (FFT + pots), ELC link, GPT0 start, self-test, fallback to the original mode, ADC interrupt callback, double buffer. Contains the original pot scan code (moved from `pot_selector.c`) as the fallback |

Modified files:

| File | Change | Why |
|---|---|---|
| `src/pot_selector.c` | ADC open/scan/close calls now go to `adc_shared_open()`, `adc_shared_read_pots()`, `adc_shared_close()`. The original ADC code moved verbatim into `adc_shared.c` | One ADC unit, two users. Filtering, priority rule and error handling unchanged |
| `src/sensor_test_app.c` | Starts the FFT task. OLED line 8 alternates every 2 s between the waveform settings and the FFT result | Show the result without a debugger |
| `configuration.xml` | `g_adc0`: Scan End Interrupt Priority = **Priority 2**, Callback = `adc_shared_scan_end_cb`. New stack **`g_fft_timer`**: r_gpt, **channel 0**, periodic, **4000 raw counts**, no interrupt, no pins | The ADC interrupt needs a vector. GPT0 is the 25 kHz sample clock |
| `ra_gen/hal_data.c/.h`, `ra_gen/vector_data.c/.h`, `ra_cfg.txt` | Generated-file equivalents of the two changes above (vector slot 3 = ADC0 scan end; `g_fft_timer` instance) | So the project builds even before you click Generate. FSP regenerates the same content (it may use a different vector slot number; the code uses the generated names, so that is fine) |
| `README_AZHAI.md` | Short pointer to this file | — |

Unchanged: `wave_*.c/.h`, `pot_priority.*`, `pwm_test.*`, `hs4001_driver.*`, `oled_driver.*`, `i2c_bus.*`,
`new_thread0_entry.c`, all pins, clocks, `ra/`, FreeRTOS settings.

**Note on the FSP editor.** In the FSP editor, `g_adc0` still shows its original "single scan, software trigger"
settings, and these are exactly what the fallback mode uses. The FFT mode configuration (group scan, ELC trigger,
group B continuous) is in `src/adc_shared.c`, because the FSP editor only allows group scan mode together with an ELC
driver module and an ELC trigger for group B. The ELC link (`ELSR8` = GPT0 overflow) is written directly in
`adc_shared.c`.

If you ever add the FSP "ELC" driver (`g_elc`) and call `R_ELC_Open`, put the link
"ADC0 (group A) ← GPT0 COUNTER OVERFLOW" into its table, or it will be overwritten.

---

## 5. Build and flash (e² studio)

1. Keep `AZHAI_v7_backup.zip` unopened as your reference. Both projects are called `AAZHI`, and e² studio cannot
   hold two projects with the same name in one workspace. Use a new workspace, or delete the old project from the
   workspace first (leave "delete contents" unticked).
2. File → Import → Existing Projects into Workspace → select the extracted `AAZHI` folder.
3. Open `configuration.xml`:
   - Stacks tab: you should see the new **g_fft_timer (r_gpt)**, channel 0, period 4000, Raw Counts;
   - `g_adc0` → Interrupts: Callback `adc_shared_scan_end_cb`, Scan End Interrupt Priority **Priority 2**.
   - Then click **Generate Project Content**.
4. Project → Clean, then Build. Expected: 0 errors, 0 warnings. If you see
   `#error "FFT_ENABLE needs the ADC0 scan end interrupt..."`, the `g_adc0` scan-end priority was not saved: set it
   as in step 3 and generate again.
5. Debug → `AAZHI Debug_Flat` → Resume (F8).

To switch the FFT off completely: `#define FFT_ENABLE (0)` in `src/fft_config.h`. This gives exactly the v7
behaviour (built and checked: 0 warnings).

---

## 6. What you should see

| Situation | OLED line 8 (every other 2 s) | Meaning |
|---|---|---|
| Loopback wire **missing** | `F:NO SIG DC…mV`, with a random DC value | A4 is floating |
| Wire present, all pots low (IDLE) | `F:NO SIG DC1650mV` (± ~30 mV) | ADC, sample clock and wire work. 1650 mV = DAC idle level |
| Pot 1 (LFM), SONAR preset | `F:LFM 1350>3740 OK` (numbers ±50) | Rising, linear |
| Pot 2 (GS) | `F:GS 3150>600 OK` | Falling, geometric |
| Pot 3 (PCM) | `F:PCM 2000Hz OK` | Constant 2 kHz with phase reversals |
| Pot 4 (CFM) | `F:CFM 945-3490 OK` | Irregular hops between ≈ 840 and 3490 Hz |
| FAST preset (20 ms pulses) | `F:SHORT ...` | Pulses are shorter than the 5 frames needed for classification; only the frequency is reported |
| FFT could not start | `FFT:OFF ADC LEGACY` | Pots work as in v7; see troubleshooting |

`OK` = measured class equals the commanded mode. `??` = it does not.

**Why the LFM shows 1350>3740 and not 1000>4000.** Each FFT frame reports the average frequency over its
20.48 ms. The classifier also drops the first and last frame of every ping, because they are only partly filled.

`docs/fft_expected_onboard.png` shows the expected frame-by-frame frequency tracks and spectra. They were computed by
the on-board code on a PC; this is not a hardware measurement.

### Debugger (e² studio → Expressions)

| Expression | Meaning | Expected |
|---|---|---|
| `g_fft_status.running` | FFT active | 1 |
| `g_fft_status.samples` | ADC samples taken | +25 000 per second |
| `g_fft_status.frames` | FFT frames processed | +48.8 per second |
| `g_fft_status.overruns` | frames dropped because the task was late | 0 |
| `g_fft_status.frame.peak_hz / peak_mv / rms_mv / dc_mv` | last frame | during a ping: the current frequency, ≈1300 mV peak at 80 % amplitude |
| `g_fft_status.ping.cls` | last ping: 1 LFM, 2 GS, 3 PCM, 4 CFM, 5 TONE, 6 SHORT | matches the pot |
| `g_fft_status.ping.f_first / f_last / f_min / f_max / lin_pct / log_pct / coh_min` | ping details | LFM: `lin_pct` ≈ 0, `log_pct` > 3; GS: the opposite |
| `g_fft_status.cycles_max` | worst FFT processing time in CPU cycles (200 000 = 1 ms) | expected roughly 90 000–200 000 |
| `g_fft_spectrum_mv[0..256]` | magnitude spectrum of the last frame, mV peak; bin k = k × 48.83 Hz | peak at the current frequency |
| `g_wave_isr_cycles_max` | DAC interrupt worst case (existing variable) | should be the same as in v7 |

---

## 7. Test procedure (with the existing setup and the AD2)

Do the tests in order.

1. **Build and boot.** The OLED looks as before. Line 8 alternates every 2 s. LED2 is off.
2. **Without the extra wire:** `F:NO SIG DC…` with a random DC value. This shows the FFT runs, and the pots still
   select modes as before.
3. **Add the wire** (board off). With all pots low you should see `F:NO SIG DC1650mV`. In the debugger,
   `g_fft_status.samples` grows by 25 000 per second, and `overruns` stays 0.
4. **Each pot alone:** LFM, GS, PCM, CFM. Line 8 should show the class and `OK` after 1–2 pings (2–4 s).
5. **Cross-check with the AD2** (existing CH1 wiring, WaveForms as in README_AZHAI section 7):
   - Scope at 1 ms/div, positioned at 45 / 90 / 135 ms after the trigger → LFM 1750 / 2500 / 3250 Hz. Compare with
     `g_fft_status.frame.peak_hz` while paused during a ping. The FFT value is the 20 ms average, so expect it within
     ±200 Hz of the scope reading at the same moment.
   - AD2 Spectrum or Scope FFT of one ping vs `g_fft_spectrum_mv`: same frequency range.
6. **Independent known-frequency test (optional, extra AD2 wire).**
   1. Remove the loopback wire.
   2. Set the AD2 **Wavegen W1** to Sine, 1234 Hz, Amplitude 1 V, Offset 1.65 V, so the signal stays between 0.65 and
      2.65 V. Check this on the scope **before** connecting.
   3. Connect W1 → 10 kΩ → A4 and the AD2 ground to board GND.

   Expected: `F:1234Hz 1000mV`, and `g_fft_status.frame.peak_hz` = 1234 ± 1 Hz. Try 500, 3000 and 7000 Hz.

   Never connect W1 and the DAC loopback to A4 at the same time. Never set W1 outside 0–3.3 V.
7. **Non-interference check:**
   - `g_wave_isr_cycles_max` with the FFT running vs with `FFT_ENABLE (0)`;
   - the AD2 CH1 frequency and amplitude readings with and without the loopback wire;
   - at 2 µs/div on CH1, you may see small spikes every 40 µs (ADC sampling); they should be smaller with the
     10 kΩ resistor.

   Report what you see.
8. **Pots:** the priority rule as in the README_AZHAI checklist (margin, 0.1 s confirmation, no flicker).

### Troubleshooting

| Symptom | Likely cause / action |
|---|---|
| `FFT:OFF ADC LEGACY` | The self-test failed: no ADC samples within 10 ms. Check `configuration.xml` (g_fft_timer channel 0, g_adc0 scan-end priority 2), regenerate and rebuild. Pots still work |
| `F:NO SIG DC1650mV` while a waveform is on | Wrong pin (must be A4), or the wire goes to PMOD-2 pin 9 (monitor) instead of pin 10 |
| Class `??` with LFM/GS | Very narrow sweeps (e.g. 1000→1200 Hz) make linear and geometric look the same; widen the sweep |
| Class `TONE` instead of PCM | No phase reversal inside any full frame (very long chips); expected for custom codes |
| Nothing detected at low amplitude | `FFT_SIGNAL_RMS_MV` = 100 mV; lower it for amplitudes below ~15 % |

---

## 8. Verification report

| Level | What | Result |
|---|---|---|
| Source inspection | ADC group-priority procedure against HW manual 36.3.4.3, Fig. 36.17 and 36.33; ELC ELSR8 = ELC_AD00 (Table 17.2); GPT0_OVF event 0x0C6 (Table 17.3); AN007 high-speed channel; P003 analog in `pin_data.c` | Consistent [verified] |
| Compilation | GCC 13.2 (your warning flags + `-Wdouble-promotion`): 52 files, 0 errors, 0 warnings in `src/`. Clang 18 (`src/`): 0 warnings. Linked with the project linker script (`fsp.lld`). Also built with `FFT_ENABLE 0` and with option B: 0 warnings | [PC-tested] |
| FFT accuracy (PC) | Pure tones 300–10 000 Hz with 1 LSB noise: frequency error < 0.01 Hz, amplitude error < 0.2 mV | [PC-tested] |
| Classification (PC) | Firmware DAC samples (bit-exact model) → every 4th sample + noise → on-board FFT code: SONAR LFM 48/48, GS 48/48, PCM 48/48, CFM 48/48 pings correct over 8 frame alignments; idle: 0 false pings. Stress (blend with previous sample 30 %, gain 0.9, +30 LSB offset, 8 LSB noise; and 25 % amplitude): still 48/48 each. FAST preset: SHORT, as designed | [PC-tested] |
| ARM emulation | Compiled firmware: `fft_core_process` gives the same results as the PC build (max difference 0.0005), same ping classes; 88 500 instructions per frame. ADC interrupt: 76–82 instructions; double buffer fills and swaps correctly. Register write sequence of `adc_shared_open()` checked step by step against the HW manual (10/10 checks). Self-test failure → clean teardown → original single-scan mode. Pot read in group mode returns AN000/1/2/4 and never the FFT channel | [PC-tested] |
| Waveform regression | v7 vs v8 compiled firmware, 22 000 samples × 4 modes in the emulator: DA0/DA1/gate identical, interrupt instruction counts identical. `wave_*.o` machine code identical | [PC-tested] |
| **Hardware** | Real ADC readings, the ELC trigger actually firing, sample-rate accuracy, CPU cycles, spikes on the DAC line, e² studio "Generate Project Content" with these settings | **[needs hardware] — not done** |

Limits of the PC tests:

- The PC model does not include the analog behaviour of the pins (DAC settling, sampling-capacitor kick, board
  noise).
- The emulator does not model the ADC peripheral itself. The hardware behaviour "setting GBRP starts group B" was
  imitated from the manual's description.

The verification sources are in `tools/fft_verification/`.
