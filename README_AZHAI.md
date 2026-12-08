# AZHAI on RA6E2 — waveforms, mode selection, FFT and sonar audio

Board: BGK-RA6E2 (R7FA6E2BB3CFM), e² studio, FSP 6.6.0, FreeRTOS. Instrument: Digilent Analog Discovery 2 (AD2).

Labels used in this guide:

- **[verified]**: checked in the code, configuration or Renesas documents.
- **[PC-tested]**: run on a PC, or in an ARM emulator running the compiled firmware.
- **[not verified]**: needs your board and your AD2. **Nothing in this release has been measured on hardware.**

Baseline: no new project ZIP arrived with this request (only the screen recording). The starting point is
`AZHAI_clean.zip`, my previous delivery. If you changed files after that, compare `src/` before replacing them.


> **v8 (on-board FFT):** see **`README_FFT.md`**. One extra wire: PMOD-2 pin 10 (P014/DA0) → 10 kΩ → Arduino A4
> (P003/AN007). Waveform generation, DAC output, pot selection, OLED, HS4001 and the existing wiring are unchanged;
> OLED line 8 now alternates every 2 s between the waveform settings and the FFT result.

> **v9 (AUV extension):** see **`README_AUV.md`**. Pixhawk telemetry over SCI9 (receive only), HC-SR04 dry-bench
> obstacle stop on D3/D9, STOP link to the laptop over the J-Link USB (RTT), AUV page on the OLED. All v8 functions and
> wiring are unchanged.

---

## 1. Root cause: why LFM, GS and PCM looked the same and CFM showed nothing

Evidence: your screen recording (60 s, WaveForms Scope). Its audio track is silent.

| # | Finding (from the recording) | Effect | Severity |
|---|---|---|---|
| 1 | Trigger **Auto**, level **−600 mV**. The DAC signal never goes below 0.33 V, so the trigger never fires and the scope free-runs | Every screen showed a random 10 ms slice. Sometimes it caught a pulse, sometimes the gap | **High** (main cause) |
| 2 | Time base **1 ms/div** (10 ms window), while pulses were 20–26 ms long, every 100 ms | You never saw a whole pulse, only a few cycles of a sine whose frequency was somewhere between 1 and 5 kHz | **High** |
| 3 | Old defaults: LFM **and** GS both swept 1 → 5 kHz in 20 ms. They differ only in *how* the frequency moves (straight line vs curve) | In any 10 ms slice both look like "a sine with a slowly changing period". They are different, but you cannot tell by eye | **High** (design issue) |
| 4 | Spectrogram span **0–400 kHz**, resolution 3.125 kHz (8192 samples at 800 kS/s) | All the signal (1–5 kHz) sat in the bottom 1 % of the picture. The visible bands near 100/200/300 kHz are most likely DAC "staircase" images of the 100 kS/s update rate, not the waveform | **High** for FFT/spectrogram |
| 5 | CH2 shows a flat 0 V line | The monitor channel (which draws the frequency as a voltage) was not connected or was not on PMOD-2 pin 9 | Medium |
| 6 | Around 54–60 s the trace is flat | Consistent with CFM selected: CFM was **not implemented** in that firmware (it showed `TX:CFM NOT BUILT YET` and held 1.65 V) | **High** (real gap) |

What the recording does **not** show is a broken DAC or timer. The frames from 0–18 s contain chirp segments, and
the frames from 25–53 s show a 2 kHz carrier with the cusps of 180° phase flips (PCM). The firmware was
producing different waveforms. The measurement setup made them look the same. CFM was genuinely missing.

The fix therefore has two halves:

- **Firmware.** Make the modes obviously different, add CFM, add a sonar-style 2 s ping with a soft envelope,
  and start a new mode quickly.
- **Measurement.** Trigger on CH2, use the right time base, and use a spectrogram limited to 0–6 kHz.

---

## 2. What changed (file by file)

FSP configuration, pins, `ra_gen/`, `ra/`: **unchanged** in this round. No new peripherals. Only `src/` was edited.

| File | Change | Why |
|---|---|---|
| `src/wave_config.h` | Rewritten. Two presets: **SONAR** (default: 180 ms pings every 2 s, 10 ms soft edges) and **FAST** (20 ms pulses every 100 ms, for dense scope viewing). New CFM limits and defaults; envelope (taper) limit; restart gap; PRI up to 5 s | Sonar-like ping; mode-specific frequencies that look and sound different |
| `src/wave_gen.h` | `wave_settings_t` gains `preset`, `taper_us`, `cfm_*`. `wave_plan_t` gains CFM hop table, envelope, `seq`. `wave_state_t` now holds a pointer to the active plan. `wave_status_t` gains `hop_us`. New `wave_settings_default()`, `wave_core_cfm_freqs()` | CFM, envelope, quick mode change |
| `src/wave_core.c` | Rewritten waveform engine: **CFM added**; raised-cosine envelope on every ping; quick restart when the plan changes; all four modes use phase-continuous DDS; clamping of every field | Main firmware fix |
| `src/wave_gen.c` | Triple-buffered plans: the interrupt switches a **pointer**, it never copies a plan. Presets applied at run time. Status for chip/hop length | Removes a ~1500-instruction (≈1 sample period) spike found in emulation when a 360-byte plan was copied inside the interrupt |
| `src/sensor_test_app.c` | OLED lines 7–8: `TX:<MODE> <pulse>/<PRI>ms` and mode parameters (`f0>f1Hz`, `fcHz B13x27`, `fmin-fmaxHz H18`) plus amplitude. Removed `CFM NOT BUILT YET` | OLED matches what is actually generated |
| `tools/azhai_ping_monitor.py` | **New** PC tool: AD2 capture → mode identification → spectrogram PNG → WAV → plays the ping on the laptop speakers | Sonar audio + automatic check of each mode |
| `docs/expected_scope_views.png` | Regenerated for the new defaults | What the scope should show |
| `docs/expected_spectrum_static_fft.png` | New | What a static FFT shows, and what it cannot show |
| `docs/TEST_REPORT.md` | New | Test report split by level |
| Unchanged | `pot_selector.c/.h`, `pot_priority.c/.h`, `wave_sine.c`, `pwm_test.c/.h`, `hs4001_driver.*`, `oled_driver.*`, `i2c_bus.*`, `new_thread0_entry.c`, all FSP files | ADC AN000/1/2/4, pot priority, OLED, HS4001, I²C, FreeRTOS preserved |

---

## 3. Audit of the signal chain (Part 1)

| Item | Status | Notes |
|---|---|---|
| Pot selection → mode | OK [verified, PC-tested] | Highest pot wins, 160-count margin, 5 × 20 ms confirmation. Pot1 TEMP→LFM, Pot2 SAL→GS, Pot3 TURB→PCM, Pot4 PRES→CFM. Unchanged |
| Mode → generator | OK [verified] | App loop calls `wave_gen_service(mode)` every 50 ms. A rebuild happens only when the mode or a setting changes |
| Plan hand-over (thread → interrupt) | **Fixed** [PC-tested] | Old: the interrupt copied the whole plan struct at each pulse start. With the bigger CFM plan this would take ~1 sample period. New: 3 plan buffers. The thread writes a buffer that is neither published nor in use, then publishes its index. The interrupt only switches a pointer at a pulse start, so it never sees a half-written plan |
| Mode change timing | **Improved** [PC-tested] | Old: new plan at the next pulse start (fine at 100 ms, but with a 2 s PRI it would take up to 2 s). New: the running ping always finishes (never cut). If a new plan is waiting, it starts 50 ms after the ping ends. Measured in simulation: CFM chosen 50 ms into an LFM ping → CFM ping at 230 ms. Total from turning a pot: ≈ 0.1–0.5 s |
| Sample clock | OK [verified] | GPT4, 1000 counts of 100 MHz = 100 kS/s, interrupt priority 0 (above FreeRTOS; never masked by it) |
| Interrupt load | OK [PC-tested emulation] | Callback body 144–194 instructions per sample (old: 84–160). Roughly 15–25 % CPU at 200 MHz including entry/exit. The real worst case on the board is in `g_wave_isr_cycles_max` (debugger) [not verified] |
| DAC range | OK [PC-tested] | 80 % amplitude: 411…3684 codes = 0.33…2.97 V (at 3.30 V reference). Idle = 2048 (1.65 V). Never clipped |
| DAC0 / DAC1 | Unchanged | DA0 = P014 = PMOD-2 pin 10 (waveform). DA1 = P015 = PMOD-2 pin 9 (monitor). P409 = D5 (gate, high during ping) |
| OLED vs output | **Fixed** | OLED parameters come from the *applied* (clamped) plan, not from the requested values. CFM text corrected |
| Races | OK [verified] | Settings are copied word by word under a sequence check (unchanged). Plan publication is ordered with a memory barrier (`__DMB`) before the index is written |
| Stack | OK [PC-tested, GCC `-fstack-usage`] | Deepest app-thread chain ≈ 0.8 KB of the 2 KB thread stack (loop 264 + service 184 + publish 144 + build 160 B + small) |

---

## 4. The four waveforms (Part 2)

All four are made by the same DDS (direct digital synthesis) method. A 64-bit phase counter advances by a step
every 10 µs; a bigger step means a higher frequency. The top 10 bits select a value from a 1024-point sine table:
`DAC = 2048 + envelope × amplitude × sine`. No square wave is used anywhere.

**Envelope (new).** Every ping fades in over 10 ms and out over 10 ms, with a raised-cosine (sin²) shape.
Without it, the sudden start and stop sound like clicks, and they add broadband splatter to the spectrum.

Default **SONAR** preset (one ping every **2.0 s**):

| Mode (pot) | Rule | Defaults | Ping | Sound | CH2 monitor |
|---|---|---|---|---|---|
| **LFM** (Pot 1) | f rises in a **straight line**: f(t) = f0 + (f1−f0)·t/T | 1000 → 4000 Hz | 180 ms | rising "whoop" | straight ramp 0.55 → 1.45 V |
| **GS** (Pot 2) | f **falls geometrically** (same *ratio* per ms): f(t) = f0·(f1/f0)^(t/T) | 4000 → 500 Hz | 180 ms | falling "peeew", lingers at low pitch | curved fall 1.45 → 0.40 V |
| **PCM** (Pot 3) | constant 2 kHz carrier, phase flipped 180° by a **Barker-13** code `+++++--++-+-+` | 27 cycles per chip = 13.5 ms chips | 175.5 ms | steady 2 kHz beep with soft ticks at the 6 flips | 13 chips: 2.5 V (+) / 1.0 V (−) |
| **CFM** (Pot 4) | **chaotic** frequency hops from the logistic map | 800–3500 Hz, 18 hops × 10 ms, r = 3.99, x0 = 0.314159 | 180 ms | fast random "bubbling" melody of 18 notes | staircase, one step per hop |

LFM goes **up** and GS goes **down**, over different ranges, so they can no longer be confused, even by ear.

### CFM: definition and the ambiguity

Your handoff (§5.4) says: *"Chaotic frequency modulation ... logistic map ... deterministic, reproducible
frequency trajectory ... map into bounded frequency range ... DDS"*. Implemented exactly that way:

```
x(n+1) = r · x(n) · (1 − x(n))        r = 3.990 (chaotic region), x(0) = 0.314159
f(n)   = fmin + (fmax − fmin) · x(n)  one value per hop (10 ms)
```

- The phase is continuous at each hop, so there are no jumps (largest sample-to-sample step: 361 codes).
- The same r and x0 always give the same sequence. In the default it is: 3121, 2099, 3489, 842, 964, 1416,
  2697, 3051, 2295, 3462, 948, 1359, 2569, 3233, 1758, 3267, 1650, 3124 Hz.
- These are computed once, in the thread, when the plan is built. The interrupt only reads a table.

What the handoff does **not** fix: the hop length, the number of hops, the exact r and x0, and whether the
frequency should hop (piecewise constant) or glide between values. I chose hops because they are clearly visible
on the scope and in a spectrogram, and they are easy to verify. All of these are live settings (section 8).

### FAST preset (dense scope viewing, as before)

20 ms pulses every 100 ms. LFM 1→5 kHz; GS 5→1 kHz (now falling); PCM 2 kHz × 4 cycles = 2 ms chips (26 ms);
CFM 1–5 kHz, 10 hops × 2 ms. Envelope 1 ms. Select it with `g_wave_settings.preset = 1` (section 8).

---

## 5. Wiring (board unpowered while wiring)

| From | To | Purpose |
|---|---|---|
| Each pot: ends | 3.3 V and GND | — |
| Pot 1..4 wiper | A0, A1, A2, A3 (P000, P001, P002, P004) | ADC. Never 5 V. Connect all four; a floating input reads random values |
| AD2 **1+** (orange) | PMOD-2 **pin 10** (P014, DA0) | waveform |
| AD2 **1−** (orange/white) | PMOD-2 **pin 5 or 11** (GND) | |
| AD2 **2+** (blue) | PMOD-2 **pin 9** (P015, DA1) | monitor (**needed for the trigger**; it was flat in your recording) |
| AD2 **2−** (blue/white) | PMOD-2 pin 5 or 11 (GND) | |
| AD2 **GND** (black) | board GND | common ground |
| (alternative) AD2 2+ | Arduino **D5** (P409) instead of pin 9 | gate: 3.3 V during the ping |

Do not touch PMOD-2 pins 6/12 (3.3 V) with the scope ground. Do not connect AD2 W1/W2 or V+/V−.
The DAC pin has no output amplifier (about 8.5 kΩ output resistance). It can drive the AD2 (1 MΩ) but
**not a speaker or headphones**.

---

## 6. Build and flash (e² studio)

1. Unzip. In e² studio delete the old `AAZHI` project from the workspace (leave "delete contents" unticked), or
   import this copy into a fresh workspace.
2. File → Import → General → Existing Projects into Workspace → select the `AAZHI` folder → Finish. Exactly one
   project must be listed. Do not import nested projects.
3. Open `configuration.xml` → click **Generate Project Content** (no FSP change in this round, but regenerating
   is harmless and recreates `Debug/` helper files).
4. Project → **Clean**, then Project → **Build Project**. Expected: 0 errors. (Not verified in e² studio. The
   same sources compile with GCC 13.2 using your warning flags, with 0 errors and 0 warnings.)
5. Run → Debug Configurations → `AAZHI Debug_Flat` → Debug → Resume (F8).
6. OLED: pot values, `SEL: Pn ...`, then `TX:LFM 180/2000ms` and `1000>4000Hz A80` (example for Pot 1).
   LED1 blinks; LED2 on = an error.

---

## 7. WaveForms step by step (beginner guide)

### 7.1 Common Scope settings (SONAR preset)

| Setting | Value | Why |
|---|---|---|
| Channels | C1 and C2 on, **500 mV/div** | 0–3.3 V signals |
| Offset | about **−1.65 V** for C1 (centres a 1.65 V signal) and **−1.5 V** for C2. If a trace leaves the screen, try the opposite sign, or set 1 V/div with offset 0 | |
| Time **Base** | **20 ms/div** (200 ms on screen) | the whole 180 ms ping fits |
| Time **Position** | **90 ms** | trigger near the left edge (−10 … +190 ms) |
| Trigger **Mode** | **Normal** (not Auto) | Auto free-runs when there is no trigger, which caused the random screens in your recording |
| Trigger **Source** | **Channel 2**, Type Edge, **Rising**, Level **0.15 V** | CH2 is 0 V between pings and ≥ 0.4 V during a ping, so there is exactly one rising edge per ping |
| If CH2 is on D5 instead | Level **1.5 V** | gate 0/3.3 V |
| If CH2 is not wired | Source **Channel 1**, Rising, Level **2.3 V** | fires a few ms into the ping (because of the fade-in). Expect occasional re-triggers on the ping tail |

Press **Run**. A new picture should appear every 2 s, always aligned at the trigger.

### 7.2 What each mode looks like, and how to tell them apart

Compare with `docs/expected_scope_views.png` (computed from the firmware code, **not** a hardware capture).

| Mode | Whole ping (20 ms/div) | CH2 | Zoom check (Base 1 ms/div, change Position) |
|---|---|---|---|
| LFM | 180 ms block; cycles get visibly **denser** to the right | straight **rising** line 0.55 → 1.45 V | Position 45 / 90 / 135 ms → C1 Frequency ≈ **1750 / 2500 / 3250 Hz** |
| GS | cycles get **sparser** to the right, fastest change at the start | **falling curve** 1.45 → 0.40 V | Position 45 / 90 / 135 ms → ≈ **2378 / 1414 / 841 Hz** (halves every 60 ms) |
| PCM | uniform 2 kHz block with thin "notches" at the flips | **square steps** 2.5 V / 1.0 V | Flips at **67.5, 94.5, 121.5, 135, 148.5, 162 ms**. Zoom there: two neighbouring half-waves of the same polarity; frequency 2000 Hz everywhere |
| CFM | dense and sparse **blocks**, 10 ms each, in an irregular order | **staircase** of 18 steps, 10 ms each | Position 5, 15, 25… ms → 3121, 2099, 3489, 842, 964, 1416 … Hz (list in section 4). CH2 step = 0.25 V + 0.3 mV × f |
| Idle | flat 1.65 V | 0 V | — |

Measurements (View → Measurements → Add): C1 **Peak2Peak** (≈ 2.64 V at 80 %), C1 **Frequency**, C2 **Maximum**.
With CH2 on D5: C2 **PosWidth** = ping length (180 / 180 / 175.5 / 180 ms) and **Period** = 2.000 s.

FAST preset: Base **5 ms/div**, Position **20 ms**, same trigger. The screen updates 10 times a second.

### 7.3 Spectrogram (the right tool for a chirp)

In your recording the spectrogram covered 0–400 kHz. The signal is 0.5–4 kHz.

1. Use the triggered setup of 7.1 (20 ms/div), so each picture is one whole ping.
2. Open the spectrogram view (as in your recording). Limit the frequency axis to about **0–6 kHz**. With
   8192 samples over 200 ms the sample rate is ≈ 41 kS/s, so the full axis is 0–20 kHz; use the Top/Bottom
   or Frequency % controls (≈ 25–30 %) to show the bottom part.
3. Choose a window/resolution that gives **5–10 ms** time slices (≈ 100–200 Hz resolution). Higher frequency
   resolution blurs the timing.
4. Expected (right column of `docs/expected_scope_views.png`): LFM = **straight rising line** 1→4 kHz;
   GS = **falling curve** 4 kHz → 500 Hz; PCM = **horizontal line** at 2 kHz with short vertical splashes at
   the flips; CFM = **18 short horizontal dashes** at irregular heights.

The exact control names may differ in your WaveForms version. I read them from your recording; I did not
operate them.

### 7.4 FFT / Spectrum: what it can and cannot prove (Part 4)

A static FFT (WaveForms Spectrum, or the Scope FFT view) of one whole ping answers **which frequencies are present**.
It does **not** answer **in which order** they occur. See `docs/expected_spectrum_static_fft.png`: an up-chirp
and the same chirp played backwards have **identical** FFT magnitude. A static FFT therefore cannot prove that LFM
is linear or rising, or that GS is geometric. Use the spectrogram (7.3) or the zoom frequency checks (7.2) for that.

Settings: C1, Start 0 Hz, Stop **6–10 kHz**, on a triggered capture of one whole ping (Scope FFT view). The free-running
Spectrum instrument mostly analyses silence (the ping is only 9 % of each 2 s); if you use it, enable peak-hold
or averaging.

What a static FFT **can** confirm:

| Mode | Expected static spectrum |
|---|---|
| LFM | energy spread evenly over **1–4 kHz** (flat top; the curved top in the PNG is the window shape), nothing outside |
| GS | energy over **0.5–4 kHz**, **stronger at low frequencies** (more time is spent there per Hz, ∝ 1/f) |
| PCM | narrow peak at **2.00 kHz**, main lobe ≈ ±74 Hz (chip 13.5 ms), sinc-shaped side lobes |
| CFM | a group of **separate peaks** at the hop frequencies (≈ 840–3490 Hz), each ≈ 100–200 Hz wide (10 ms hops) |

**Is a firmware FFT needed? (v7 answer: no. v8 adds one on request, and it measures the real DAC pin through the ADC, so it is an independent check: see `README_FFT.md`.)** The MCU already knows exactly which frequencies it commands (CH2 shows
them). An FFT computed by the same MCU would check itself and prove nothing about the real output. The
independent check has to be done on the measured pin voltage: by the AD2 and WaveForms, or by
`tools/azhai_ping_monitor.py`, which measures the instantaneous frequency of the captured signal and classifies
the mode. Adding an FFT to the MCU would also cost CPU and RAM next to a 100 kHz interrupt.

---

## 8. Live settings (debugger, no rebuild)

e² studio → Expressions → `g_wave_settings` → pause, edit, resume. Values are clamped. The OLED shows `!` if
something was clamped.

| Field | Default (SONAR) | Range |
|---|---|---|
| `preset` | 0 = SONAR | 1 = FAST. **Changing it reloads all defaults of that preset** (your other edits are replaced; `force_mode` and `dac_test_code` are kept) |
| `force_mode` | 0 (pots) | 1 LFM, 2 GS, 3 PCM, 4 CFM — test a mode without pots |
| `amplitude_pct` | 80 | 0–100 (80 % = 2.64 Vpp) |
| `pri_ms` | 2000 | 20–5000, at least ping + 10 ms |
| `taper_us` | 10000 | 0–50000, at most half the ping |
| `lfm_f0_hz`, `lfm_f1_hz`, `lfm_pulse_us` | 1000, 4000, 180000 | 100–10000 Hz; 1000–300000 µs |
| `gs_f0_hz`, `gs_f1_hz`, `gs_pulse_us` | 4000, 500, 180000 | same |
| `pcm_carrier_hz`, `pcm_cycles_per_chip`, `pcm_code_len` | 2000, 27, 13 | 1–64 cycles; code 7/11/13 |
| `cfm_fmin_hz`, `cfm_fmax_hz`, `cfm_hop_us`, `cfm_hops` | 800, 3500, 10000, 18 | 2–32 hops, hop ≥ 1000 µs, hops × hop ≤ 300 ms |
| `cfm_r_milli`, `cfm_x0_ppm` | 3990, 314159 | r 3.570–3.999 (chaotic region), x0 1–999999 ppm |
| `dac_test_code` | 0 | 1–4095 = fixed DC on both DACs (DAC check) |

`g_wave_isr_cycles_max` = worst interrupt duration in CPU cycles (2000 cycles = the whole 10 µs period).

---

## 9. Sonar audio (Part 5)

### Decision: both MCU and PC, with clear roles

- **MCU.** Generates the real ping: audio-band (0.5–4 kHz), 180 ms, soft envelope, one every 2 s, silent in
  between, and a different sound per mode. This is the signal you also measure on the scope, so what you hear
  is the actual DAC output.
- **PC** (`tools/azhai_ping_monitor.py`). The AD2 captures **one triggered ping** at 25 kS/s with the AD2
  averaging filter. The script then:
  1. removes the DC (1.65 V) offset;
  2. band-limits to 150–8000 Hz;
  3. resamples to 48 kHz;
  4. adds a 3 ms fade and normalises the level;
  5. plays that single ping on the laptop's default output.

  This is not a raw 100 kS/s stream. The silence between pings stays silent.
- **Not done: driving a speaker straight from the DAC pin.** The pin cannot drive a speaker. That would need an
  amplifier module (DC-blocking capacitor + e.g. a PAM8403 board). It is optional and not part of this release.

**Why the AUX cable on the AD2 does not reach your speaker.** The AD2 has no audio output for PC sound. A
cable on the AD2 carries only AD2 signals (for example the Wavegen W1). PC sound, including WaveForms' own audio
features and this script, goes to the **Windows output device**: the laptop speakers, or the 3.5 mm jack when
Windows selects it. To use the external speaker later:

1. Plug it into the **laptop** jack.
2. Select it in Windows Sound settings → Output, or run `--list-devices` and then `--device N` with the script.

**Interference.** The AD2 input is passive (1 MΩ), and the firmware is unchanged by listening, so DAC timing is
not affected. One real limitation: **WaveForms and the script cannot use the AD2 at the same time**. Close
WaveForms before running the script. Use WaveForms for detailed viewing, and the script for listening and
automatic checks. (WaveForms' Scope also offers an Audio view, seen in your recording. I have not tested it.)

### Test procedure

1. Install Python 3.9+ and: `pip install numpy matplotlib sounddevice`
   (`sounddevice` is optional on Windows: without it the script uses the built-in `winsound` on the default
   output). Hardware capture also needs the WaveForms installation, which provides `dwf.dll`.
2. **Without hardware**, to hear what each mode should sound like (laptop speakers):
   ```
   cd AAZHI/tools
   python azhai_ping_monitor.py --simulate lfm --play
   python azhai_ping_monitor.py --simulate gs  --play
   python azhai_ping_monitor.py --simulate pcm --play
   python azhai_ping_monitor.py --simulate cfm --play --echo
   ```
3. **With hardware:**
   1. Wire as in section 5 (CH2 on PMOD-2 pin 9).
   2. Close WaveForms.
   3. Turn one pot up.
   4. Run:
      ```
      python azhai_ping_monitor.py --play --loop
      ```
   Each ping is printed, saved (`ping_<mode>.png` and `.wav`) and played. The sound comes ≈ 0.3–0.5 s after the
   real ping, because the capture window is 328 ms. Example output for Pot 1:
   ```
   mode detected: LFM
      ping: start 53.7 ms, length 172.5 ms, peak 1.32 V (DC level 1.65 V)
      LFM: frequency changes LINEARLY 1062 -> 3937 Hz, slope 16.7 kHz/s ...
      CH2 monitor during ping: 0.56 .. 1.44 V
   ```
   ("length" is measured at 30 % of the envelope, so it reads ≈ 172 ms for a 180 ms ping with 10 ms fades.)
4. Useful options:
   - `--echo` adds two decaying copies at 0.3 s and 0.6 s. This is a sound effect added on the PC, **not** a
     real echo measurement.
   - `--trigger ch1` if CH2 is not wired.
   - `--device N` to choose the output device.
   - `--csv file.csv` to analyse a WaveForms export (Scope → File → Export) instead of capturing.
5. Pass criteria:
   - the detected mode equals the OLED mode for each pot;
   - the LFM rises, the GS falls, PCM decodes `+++++--++-+-+ (Barker-13)`, and CFM lists 18 hops matching
     section 4;
   - one sound every 2 s, silence in between.

---

## 10. Validation checklist (on your bench)

| # | Check | Expected |
|---|---|---|
| 1 | D6 baseline (P113), C1 trigger 1.6 V, 500 µs/div | 1.000 kHz, 50 %, ≈ 3.3 Vpp |
| 2 | `dac_test_code` 4095 / 2048 / 0 | ≈ 3.3 / 1.65 / 0 V on both pins. If full scale is not 3.30 V, put the real value in `WAVE_VREF_MV` |
| 3 | All pots low | `TX: IDLE`, C1 flat 1.65 V, C2 0 V, no trigger |
| 4–7 | Pot 1, 2, 3, 4 alone | OLED mode = LFM/GS/PCM/CFM; scope and CH2 shape as in 7.2; script detects the same mode |
| 8 | Ping period | 2.000 s (C2 Period on D5, or time between pings) |
| 9 | Envelope | ping starts and ends smoothly (no step), no click in the audio |
| 10 | Switching during a ping | the current ping finishes; the new mode's ping follows ≈ 50 ms later (not 2 s later) |
| 11 | Priority | equal pots never flicker; a switch needs ≈ 160 counts more for 0.1 s |
| 12 | `preset = 1` | 20 ms pulses every 100 ms |
| 13 | `g_wave_isr_cycles_max` | below ≈ 800 cycles (40 % of 2000). Report the number |
| 14 | Spectrogram 0–6 kHz | shapes as in 7.3 |

Troubleshooting:

- **No trigger.** Check CH2 wiring and that the OLED shows a mode (not IDLE), or set `force_mode = 1`.
- **`!D1` on the OLED.** DAC1 did not start: use the D5 gate on CH2.
- **Steps visible when zoomed.** This is normal at 100 kS/s.
- **`cannot open AD2`.** WaveForms is still running.

---

## 11. Test report (summary — details in `docs/TEST_REPORT.md`)

| Level | What was done | Result |
|---|---|---|
| Source inspection | All `src/` files reviewed; video analysed frame by frame | Root causes in section 1 |
| Compilation | GCC 13.2 arm-none-eabi with your warning flags, all 49 project C files; clang link with `fsp.lld` | 0 errors, 0 warnings; links |
| Simulation / emulation | PC model of `wave_core.c` (same source file); compiled ARM firmware run in an emulator (22 000 samples per mode); PC tool tested on the firmware output | All four modes correct (numbers in the test report); emulator output **bit-identical** to the PC model |
| Hardware | **None.** No board, no AD2, no e² studio build, no audio playback was run by me | Must be done with section 10 |
