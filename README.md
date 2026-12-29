<p align="center">
  <img src="docs/assets/hero.svg" alt="AZHAI: software-defined sonar transmitter prototype on the Renesas RA6E2" width="100%">
</p>

<p align="center">
  <img alt="MCU: Renesas RA6E2" src="https://img.shields.io/badge/MCU-Renesas%20RA6E2-91CDA8">
  <img alt="Core: Arm Cortex-M33" src="https://img.shields.io/badge/Core-Arm%20Cortex--M33-E9AFC2">
  <img alt="RTOS: FreeRTOS" src="https://img.shields.io/badge/RTOS-FreeRTOS-91CDA8">
  <img alt="FSP 6.6.0" src="https://img.shields.io/badge/FSP-6.6.0-E9AFC2">
  <img alt="Language: C99" src="https://img.shields.io/badge/Language-C99-91CDA8">
  <img alt="Protocol: MAVLink 2" src="https://img.shields.io/badge/Protocol-MAVLink%202-E9AFC2">
  <img alt="Status: implementation completed (owner-reported)" src="https://img.shields.io/badge/Status-Implementation%20completed-91CDA8">
</p>

<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#ra6e2-board-features">RA6E2 Board</a> ·
  <a href="#waveforms">Waveforms</a> ·
  <a href="#features">Features</a> ·
  <a href="#hardware-and-wiring">Hardware</a> ·
  <a href="#software">Software</a> ·
  <a href="#build-and-flash">Build</a> ·
  <a href="#testing-and-verification">Testing</a> ·
  <a href="#safety-and-limitations">Safety</a> ·
  <a href="#roadmap">Roadmap</a>
</p>

---

> [!IMPORTANT]
> **What this repository holds:** the e² studio project configuration, a J-Link session log and the engineering release notes (v8 to v9.1). The application source (`src/`), generated FSP code (`ra/`, `ra_gen/`), PC tools and host tests that the notes describe are **not committed here**. Behaviour described below comes from those notes; configuration facts were read from `configuration.xml` and `ra_cfg.txt`.

> **Project status:** the owner reports completion of the firmware features and hardware validation listed below. Supporting records have not yet been added. Planned power electronics and underwater transmission remain separate roadmap items.

## Overview

A conventional sonar transmitter often runs with a fixed frequency, bandwidth, pulse length and repetition rate. Those settings may stop being suitable when the water, the task, the energy budget or the hardware conditions change.

**AZHAI** is a transmitter payload concept for Autonomous Underwater Vehicles (AUVs) that changes what it transmits according to operating conditions, inside limits verified for the hardware. The current prototype runs on a **Renesas RA6E2** microcontroller. It:

- synthesises four waveform families with direct digital synthesis (DDS) and streams them to the on-chip DAC at 100 kS/s;
- selects the waveform from four analog inputs (potentiometers standing in for environmental sensors);
- measures its own DAC output through the ADC and runs a 512-point FFT;
- reads vehicle telemetry from a Pixhawk flight controller over MAVLink;
- latches a software stop request when a bench ultrasonic sensor sees a near obstacle;
- shows status on an OLED.

It is a **transmitter** prototype. It is not a sonar receiver, a target classifier or a navigation system.

### Objectives and current position

| Objective | Current position |
|---|---|
| Choose a transmission profile from sensor inputs | Waveform family selected from four potentiometers. No calibrated sensor-to-profile mapping yet |
| Generate several configurable waveform families from one synthesis path | Implemented: LFM, GS, PCM, CFM |
| Adjust frequency, duration, amplitude, repetition interval within limits | Implemented as clamped live settings, edited from the debugger |
| Deterministic sample generation | Implemented with a highest-priority timer interrupt |
| Drive a piezoelectric transducer through filter, Class-D stage and matching network | Planned |
| Verify the waveform electrically | Completed (owner-reported); measurement records to be published |
| Measure energy use and study its dependence on settings | Planned |

## Architecture

### Implemented system

```mermaid
flowchart LR
    POT["4 potentiometers<br/>TEMP · SAL · TURB · PRES"] -->|ADC| SEL
    PX["Pixhawk 2.4.8<br/>ArduSub"] -->|"UART, MAVLink 2"| TEL
    US["HC-SR04<br/>dry bench only"] -->|input capture| OBS
    HS["HS4001<br/>temperature, humidity"] -->|I²C| OLED

    subgraph MCU["Renesas RA6E2"]
        SEL["Mode selector<br/>highest pot wins"] --> DDS["DDS waveform engine<br/>GPT4, 100 kS/s"]
        DDS --> DAC["DAC0 waveform<br/>DAC1 monitor"]
        FFT["ADC + 512-point FFT"]
        TEL["Telemetry task"]
        OBS["Obstacle state machine"] --> STOP["STOP link"]
    end

    DAC -->|"loopback wire"| FFT
    DAC --> SCOPE["Oscilloscope"]
    TEL --> OLED["SSD1306 OLED"]
    OBS --> OLED
    STOP <-->|"SEGGER RTT over USB"| PC["Laptop client"]
```

### Target transmit chain

Solid boxes exist on the RA6E2 today. Dashed boxes are planned and have no design files in this repository.

```mermaid
flowchart LR
    A["Sensor inputs"] --> B["Profile selection"] --> C["DDS + envelope"] --> D["DAC"]
    D -.-> E["Reconstruction<br/>low-pass filter"] -.-> F["Class-D amplifier<br/>+ gate driver"] -.-> G["Output filter<br/>+ matching"] -.-> H["Piezoelectric<br/>transducer"]
    classDef planned stroke-dasharray:6 4,fill:#F9E4EB,color:#20262D,stroke:#E9AFC2;
    classDef built fill:#DDF3E5,color:#20262D,stroke:#91CDA8;
    class A,B,C,D built;
    class E,F,G,H planned;
```

### From FPGA concept to RA6E2 implementation

The AZHAI project handoff proposed an FPGA as the real-time core. This implementation uses the RA6E2 microcontroller in that role.

| Function in the concept | On the RA6E2 | What changes |
|---|---|---|
| FPGA real-time processing core | Arm Cortex-M33 at 200 MHz with FPU | Sequential execution instead of parallel logic |
| DDS phase accumulator in logic | 64-bit phase accumulator in firmware, 1024-point sine table | Same method, computed per sample by the CPU |
| Clock-enable sample streaming | GPT4 timer interrupt every 10 µs at priority 0 | Each sample **does** use an interrupt. Estimated 15–25 % CPU load |
| BRAM / ping-pong buffers | SRAM, triple-buffered waveform plans, double-buffered FFT input | Limited to 40 KB SRAM in total |
| External high-speed DAC | On-chip 12-bit DAC, two channels | No external DAC needed for the audio-band prototype |
| Window functions | Raised-cosine (sin²) fade in and out | One envelope shape |
| Feedback analysis | On-chip ADC and FFT on the FPU | Implemented |
| Supervisory processor | Same chip, FreeRTOS tasks | One device covers control and sample path |

## RA6E2 board features

The project targets the **BGK-RA6E2** board with an **R7FA6E2BB3CFM** MCU.

### Microcontroller

| Resource | Specification |
|---|---|
| CPU | Arm Cortex-M33 with TrustZone and single-precision FPU |
| System clock | 200 MHz (20 MHz internal oscillator × 10 through the PLL) |
| Code flash | 256 KB |
| SRAM | 40 KB |
| Data flash | 4 KB |
| Package | 64-pin LQFP |
| Supply | 3.3 V in this project |

### On-chip peripherals and how AZHAI uses them

| Peripheral | What it offers | Use in this project |
|---|---|---|
| General PWM Timer (GPT) | Periodic, PWM and input-capture modes | **GPT4** 100 kHz sample clock · **GPT0** 25 kHz ADC trigger · **GPT2** 1 kHz, 50 % test PWM · **GPT3** ultrasonic echo capture |
| 12-bit DAC, 2 channels | Direct analog output | **DA0** transmit waveform · **DA1** frequency or phase monitor |
| 12-bit ADC | Scan modes with group priority | Four potentiometers (AN000/1/2/4) and FFT feedback (AN007) |
| Event Link Controller (ELC) | Peripheral-to-peripheral triggering without CPU | GPT0 overflow starts each FFT sample |
| Serial Communications Interface (SCI) | UART, simple I²C, simple SPI | **SCI0** I²C for OLED and HS4001 · **SCI9** UART for Pixhawk |
| Floating-point unit | Hardware float maths | 512-point FFT |
| Interrupt controller | Priority-based nesting | Sample interrupt above everything FreeRTOS does |
| SWD debug | Programming and tracing | Flashing, debugging and the RTT STOP link |

### Also available on the chip, not used yet

The pin configuration exposes these functions, which give room to grow:

| Function | Possible use in AZHAI (idea, not implemented) |
|---|---|
| CAN FD | Vehicle bus to other AUV subsystems |
| USB Full Speed | Data link to a host computer |
| QSPI | External flash for waveform libraries or logs |
| SSIE (serial audio) | External audio-class DAC or ADC |
| SPI | External high-speed DAC |
| I3C / IIC | Additional digital sensors |
| RTC (32.768 kHz subclock) | Time-stamped logging |

### Board connectivity

| Board resource | Use in this project |
|---|---|
| Arduino-compatible header | Pots (A0–A3), FFT input (A4), ultrasonic (D3, D9), gate (D5), PWM (D6) |
| PMOD 1 | Pixhawk UART |
| PMOD 2 | DAC outputs and I²C |
| LED1 / LED2 | Heartbeat / error |
| On-board J-Link debugger (USB) | Flash, debug, RTT link to the laptop |

## Waveforms

<p align="center">
  <img src="docs/assets/waveforms.svg" alt="Frequency versus time for LFM, geometric sweep, Barker-13 phase code and chaotic FM pings" width="100%">
</p>
<p align="center"><em>Computed from the documented default parameters. These are not oscilloscope captures.</em></p>

| Mode | Selected by | Frequency law | Default settings | Ping |
|---|---|---|---|---|
| **LFM** | Pot 1 (TEMP) | `f(t) = f0 + (f1 − f0)·t/T` | 1000 → 4000 Hz | 180 ms |
| **GS** | Pot 2 (SAL) | `f(t) = f0·(f1/f0)^(t/T)` | 4000 → 500 Hz | 180 ms |
| **PCM** | Pot 3 (TURB) | Fixed carrier, 180° phase flips | 2 kHz, Barker-13 `+++++--++-+-+`, 27 cycles per chip | 175.5 ms |
| **CFM** | Pot 4 (PRES) | `x(n+1) = r·x(n)·(1 − x(n))`, `f = fmin + (fmax − fmin)·x` | r = 3.99, x0 = 0.314159, 800–3500 Hz, 18 hops | 180 ms |

The pot names mark which environmental input each one stands in for. They do not mean that, for example, temperature should always choose LFM.

**Presets**

| Preset | Pulse | Repetition interval | Envelope | Purpose |
|---|---|---|---|---|
| `SONAR` (default) | about 180 ms | 2 s | 10 ms fades | Sonar-like pings |
| `FAST` | 20–26 ms | 100 ms | 1 ms fades | Dense oscilloscope viewing |

## Features

Status key: **Completed (owner-reported)** reflects the project owner’s current completion update. Historical host-test results come from the release notes; new hardware measurements and test records have not been added to this repository.

| Feature | How it works | Status |
|---|---|---|
| Four-waveform DDS | One phase-continuous engine; `DAC = 2048 + envelope × amplitude × sine` | Completed (owner-reported) |
| Pot-based mode selection | Highest pot wins, 160-count margin, confirmed over 5 × 20 ms | Completed (owner-reported) |
| Safe mode switching | Thread publishes a new plan; the interrupt swaps a pointer at a pulse boundary. A running ping is never cut | Completed (owner-reported) |
| Parameter clamping | Every setting is limited to its range; the applied plan is what gets reported | Completed (owner-reported) |
| On-board FFT | 25 kS/s, 512 points, Hann window; reports peak frequency, amplitude and ping class | Completed (owner-reported) |
| Pixhawk telemetry | Receive-only MAVLink 2: heartbeat, attitude, pressure, position, ESC telemetry | Completed (owner-reported) |
| Obstacle stop latch | 2 of the last 3 valid readings ≤ 10 cm; clears only after 5 readings ≥ 15 cm and an explicit reset | Completed (owner-reported) |
| Sensor fault detection | Classifies missing, noisy or stuck echoes; a fault never reports a distance | Completed (owner-reported) |
| STOP link | Framed messages with id and CRC, repeated until acknowledged | Completed (owner-reported) |
| OLED dashboard | Fixed layout: temperature, humidity, pressure, RPM, waveform, link status | Completed (owner-reported) |
| Depth and ESC RPM | Shown only if a real depth sensor or ESC telemetry exists, otherwise `N/A` | Hardware-dependent |

## Working principle

```mermaid
flowchart TD
    S["Start: open drivers, create FreeRTOS tasks"] --> R["Read four pots"]
    R --> M{"A pot clearly highest?"}
    M -- No --> I["Idle: DAC holds 1.65 V"]
    M -- Yes --> P["Build and clamp the waveform plan"]
    P --> G["Sample interrupt streams one ping"]
    G --> F["FFT task checks the DAC signal"]
    F --> W["Wait for the next repetition interval"]
    W --> R
    I --> R
```

Telemetry, obstacle detection and the display run as separate tasks in parallel with this loop.

### Obstacle stop state machine

```mermaid
stateDiagram-v2
    [*] --> NORMAL
    NORMAL --> CANDIDATE: one near reading
    CANDIDATE --> NORMAL: not confirmed
    CANDIDATE --> STOP_LATCHED: 2 of 3 near
    NORMAL --> STOP_LATCHED: sensor fault
    STOP_LATCHED --> RESET_REQUIRED: 5 clear readings
    RESET_REQUIRED --> STOP_LATCHED: no longer clear
    RESET_REQUIRED --> NORMAL: accepted reset request
```

Time, lost communication or a failed sensor never clear a latched stop.

## Hardware and wiring

Wire with the board unpowered. No signal on an MCU pin may go above 3.3 V or below 0 V.

### Components

| Component | Role |
|---|---|
| BGK-RA6E2 board | Controller |
| 4 × potentiometer | Environmental input stand-ins |
| SSD1306 OLED | Status display |
| HS4001 | Temperature and humidity |
| HC-SR04 / HC-SR04P | In-air obstacle demonstration |
| Pixhawk 2.4.8 with ArduSub 4.7.3 | Vehicle telemetry |
| 10 kΩ resistor | DAC-to-ADC loopback |
| Digilent Analog Discovery 2 | Bench measurement |

### Pin map

| Signal | Controller pin | Connected component | Purpose |
|---|---|---|---|
| Pot 1–4 | P000, P001, P002, P004 | A0–A3 | Mode selection (pot ends to 3.3 V and GND) |
| DA0 | P014 | PMOD 2 pin 10 | Transmit waveform |
| DA1 | P015 | PMOD 2 pin 9 | Monitor |
| AN007 | P003 | A4 | FFT input, from P014 through 10 kΩ |
| Gate | P409 | D5 | High during a ping |
| PWM | P113 | D6 | 1 kHz test signal |
| SCL / SDA | P100 / P101 | PMOD 2 / Arduino | OLED and HS4001 |
| RXD9 | P110 | PMOD 1 pin 3 | From Pixhawk TELEM2 TX (pin 2) |
| TXD9 | P109 | PMOD 1 pin 2 | Leave open; firmware never transmits |
| TRIG | P408 | D3 | Ultrasonic trigger |
| ECHO | P403 | D9 | Ultrasonic echo, internal pull-up |
| LED1 / LED2 | P104 / P112 | On board | Heartbeat / error |

- **Pixhawk:** share ground (TELEM2 pin 6 to PMOD 1 pin 5 or 11). Do **not** connect its 5 V pin.
- **Ultrasonic:** the v9.1 setup powers a 3.3 V-capable module from 3V3. A 5 V HC-SR04 needs a divider on ECHO (1 kΩ in series, 2 kΩ to ground).
- **Speaker:** the DAC output is unbuffered (about 8.5 kΩ). It cannot drive a speaker or headphones.

### Pixhawk parameters

| Parameter | Value |
|---|---|
| `SERIAL2_PROTOCOL` | 2 |
| `SERIAL2_BAUD` | 115 |
| `SR2_EXTRA1` | 10 |
| `SR2_RAW_SENS`, `SR2_POSITION`, `SR2_EXTRA3` | 2 |

## Software

### FreeRTOS tasks and interrupts

| Context | Priority | Work |
|---|---|---|
| GPT4 sample interrupt | NVIC 0 (highest) | Output one DAC sample every 10 µs |
| ADC scan-end interrupt | NVIC 2 | Store one FFT sample |
| SCI9 and GPT3 interrupts | NVIC 3 | UART bytes, echo edges |
| Obstacle, STOP link tasks | Task 4 | Safety decisions and messaging |
| Ultrasonic task | Task 3 | One measurement every 70 ms |
| FFT task | Task 2 | Transform and classify |
| App, OLED, MAVLink, telemetry tasks | Task 1 | Selection, display, decoding |

Data passes between tasks through queues, task notifications and short snapshot copies. Mutexes and dynamic allocation are disabled.

### Toolchain

| Item | Value |
|---|---|
| IDE | Renesas e² studio |
| Support package | FSP 6.6.0 |
| Compiler | LLVM for Arm (configuration lists 22.1.0), C99 |
| Optimisation | For code size |
| RTOS | FreeRTOS, 1000 Hz tick |
| Debug | SEGGER J-Link over SWD |

### Memory use

Reported for the v9.1 GCC build: **33.0 KiB of 40 KiB RAM** and **51 KiB of 256 KiB flash**. RAM is the tighter limit.

### Repository map

```text
AZHAI/
├── configuration.xml          FSP configuration: clocks, pins, drivers, RTOS
├── ra_cfg.txt                 Readable summary of that configuration
├── .cproject, .project        e² studio project "AAZHI"
├── .secure_azone, .secure_rzone, .secure_xml, .api_xml, .clangd
├── AAZHI Debug_Flat.launch    Debug launch configuration
├── AAZHI Debug_Flat.jlink     J-Link settings
├── JLinkLog.log               Programming and debug session log
├── docs/assets/               README graphics
├── README_AZHAI.md            Waveforms and measurement guide
├── README_FFT.md              v8: on-board FFT
├── README_AUV.md              v9: telemetry, obstacle stop, STOP link
└── README_V9_1.md             v9.1: dashboard and sensor validation
```

## Build and flash

> [!WARNING]
> A fresh clone **cannot be built into the AZHAI firmware**, because `src/` is not committed. The steps below apply to the complete project package.

**You need:** e² studio, FSP 6.6.0, the LLVM Arm toolchain, a BGK-RA6E2 board and a micro-USB cable.

1. In e² studio choose **File → Import → General → Existing Projects into Workspace** and select the `AAZHI` folder.
2. Open `configuration.xml` and click **Generate Project Content**.
3. Check that P403 has **Input pull-up** enabled.
4. Choose **Project → Build Project**.
5. Run the `AAZHI Debug_Flat` debug configuration and press **Resume**.
6. Turn one pot up. The OLED should show the matching waveform.
7. End the debug session before starting the laptop STOP client, since both use the J-Link.

With the complete package, the laptop client and host tests run like this:

```bash
pip install pylink-square pymavlink      # also install the SEGGER J-Link software
python tools/stop_link_client.py --self-test
python tools/stop_link_client.py         # r = reset, s = status, q = quit
sh tools/host_tests/run_host_tests.sh    # needs gcc and python3
```

Waveform measurement steps with the Analog Discovery 2 are in [README_AZHAI.md](README_AZHAI.md).

## Testing and verification

| Level | Result | Status |
|---|---|---|
| Firmware compile and link (GCC 13.2) | 0 errors, 0 warnings in `src/` | Reported in release notes |
| Waveform logic (PC model and ARM emulator) | All four modes; emulator output bit-identical to PC model | Reported |
| FFT accuracy on the PC | Pure tones: under 0.01 Hz error | Reported |
| FFT classification on the PC | 48 of 48 pings correct for each mode | Reported |
| Ultrasonic and state-machine host tests | 323 checks pass | Reported |
| MAVLink parser | 214 of 214 required messages decoded | Reported |
| e² studio build | Completion reported by owner; build log not supplied | Completed (owner-reported) |
| Board programming | J-Link log of 2026-12-05 shows flash programmed and verified | Programmed |
| Electrical, timing and sensor behaviour | Completion reported by owner; measurements not supplied | Completed (owner-reported) |
| Underwater transmission | None | Not started |

The test sources are not in this repository, so these results cannot be re-run from a clone.

### Bench verification records to publish

- Confirm each mode's frequency trajectory on an oscilloscope.
- Confirm the 2 s ping period and smooth pulse edges.
- Record the worst-case sample interrupt time (target below about 800 of 2000 cycles).
- Run the FFT with the loopback wire and check for dropped frames.
- Run the obstacle and sensor-removal tests in [README_V9_1.md](README_V9_1.md).

## Engineering decisions and challenges

| Challenge | Decision |
|---|---|
| Waveform modes looked identical on the oscilloscope | Traced to trigger and time-base settings and similar defaults. LFM now rises, GS falls, and the monitor channel gives a clean trigger |
| Copying a waveform plan inside the interrupt took about one sample period | Three plan buffers; the interrupt only switches a pointer |
| One ADC unit must serve pots and FFT | Group scan with FFT priority; pots rescan in the background; falls back to the simple mode if self-test fails |
| FFT sampling must not add jitter | Hardware trigger through the ELC; 25 kS/s reads every fourth DAC sample |
| A removed ultrasonic module caused false obstacle alerts | Input pull-up, strict edge validation, separate fault state |
| Telemetry must not disturb the vehicle | Receive-only UART; the transmit pin is left unconnected |

## Safety and limitations

- **The STOP is a software interlock, not a kill switch.** The RA6E2 never commands the Pixhawk. It works only if the laptop controller obeys it. Keep a physical kill switch, a tether and ArduSub failsafes.
- **The STOP handler is yours to connect.** The notes say the sample client's handler only prints until you attach your movement controller.
- **The HC-SR04 does not work underwater.** It demonstrates the stop logic on a dry bench.
- **The Pixhawk 2.4.8 barometer is not a depth sensor.** It measures air pressure inside the flight controller.
- **Audio-band prototype.** Default frequencies are 0.5–4 kHz and settings accept 100 Hz to 10 kHz. Higher transducer bands would need a new sample path.
- **No power stage.** There is no amplifier, filter, matching network or transducer drive in this repository.
- **Adaptation is not calibrated.** No claim is made about range, detection, energy efficiency or propagation compensation.
- **A reset clears the stop latch.** The notes say the laptop client detects the restart and keeps motion blocked until the operator clears it.

## Roadmap

| Feature | Status | Next step |
|---|---|---|
| Waveform generation and FFT | Completed (owner-reported) | Publish bench records |
| Telemetry and obstacle stop | Completed (owner-reported) | Publish integration test records |
| Source code in this repository | Missing | Commit `src/`, `tools/`, `docs/` and generated code |
| Environmental sensors (depth, temperature, salinity, turbidity) | Planned | Select and calibrate sensors |
| Profile table mapping conditions to settings | Planned | Modelling and experiments |
| Reconstruction filter, Class-D stage, matching | Planned | Design from transducer impedance data |
| Custom PCB (KiCad) | Planned | Schematic |
| Battery and power monitoring | Planned | Measure energy per ping |
| Underwater acoustic test | Planned | After electrical validation |
| Closed-loop correction | Future | After the above |

## References and acknowledgements

- [Renesas RA6E2 product page](https://www.renesas.com/en/products/ra6e2)
- [Renesas RA6E2 group flyer](https://renesas.com/en/document/fly/renesas-ra6e2-group-flyer)
- [BGK-RA6E2 / QuickConnect Beginners Kit manual](https://www.renesas.com/en/document/mat/qc-bekitpoc2z-manual)
- [Renesas Flexible Software Package](https://github.com/renesas/fsp)
- [FreeRTOS](https://www.freertos.org/)
- [MAVLink](https://mavlink.io/en/)
- [ArduSub documentation](https://www.ardusub.com/)
- [SEGGER Real Time Transfer](https://www.segger.com/products/debug-probes/j-link/technology/about-real-time-transfer/)

FSP, FreeRTOS, the MAVLink library and SEGGER RTT belong to their respective authors and keep their own licences. This repository does not yet include a licence file.
