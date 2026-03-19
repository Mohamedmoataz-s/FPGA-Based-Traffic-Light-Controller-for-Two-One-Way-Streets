# FPGA-Based Traffic Light Controller for Two One-Way Streets

A Verilog HDL implementation of a smart traffic light controller for two one-way intersecting streets (North and East), deployed on a **Cyclone III FPGA** with a 50 MHz clock. The system uses a finite state machine (FSM) to manage traffic phases, sensor-based state transitions, a BCD countdown timer displayed on a 7-segment display, and active-low LED outputs for the traffic lights.

---

## Table of Contents

- [Features](#features)
- [System Architecture](#system-architecture)
- [State Machine](#state-machine)
- [Module Descriptions](#module-descriptions)
- [Timing](#timing)
- [Pin Description](#pin-description)
- [Display](#display)
- [How to Run](#how-to-run)
- [File Structure](#file-structure)

---

## Features

- 4-state FSM controlling North and East traffic lights
- Sensor-based green phase extension (holds green until traffic detected on the other street)
- BCD countdown timer shown on a multiplexed 7-segment display
- 1 Hz FSM clock and 100 Hz display multiplexing clock, both derived from 50 MHz
- Active-low LED outputs (0 = ON, 1 = OFF)
- Asynchronous active-low reset

---

## System Architecture

```
CLOCK_50 (50 MHz)
    │
    ├──► counter_divider_1hz  ──► clk_1hz  ──► FSM + BCD counters + sensor sync
    │
    └──► counter_divider_100hz ──► clk_100hz ──► Display multiplexer

Sensors (sN, sE) ──► Synchronized to clk_1hz ──► FSM transition conditions

FSM state ──► Output logic ──► GN, YN, RN, GE, YE, RE (active-low LEDs)
BCD counters ──► b2d_ssd decoder ──► HEX (7-segment)
```

---

## State Machine

The FSM has **4 states**, cycling through North green → North yellow → East green → East yellow:

| State | North Light | East Light | Duration | Transition Condition |
|-------|-------------|------------|----------|----------------------|
| **S0** | 🟢 Green | 🔴 Red | Up to 30s | Moves to S1 only when East sensor (`sE`) detects traffic |
| **S1** | 🟡 Yellow | 🔴 Red | 5s (fixed) | Always moves to S2 after 5s |
| **S2** | 🔴 Red | 🟢 Green | Up to 30s | Moves to S3 only when North sensor (`sN`) detects traffic |
| **S3** | 🔴 Red | 🟡 Yellow | 5s (fixed) | Always moves back to S0 after 5s |

> **Smart behavior:** Green phases (S0, S2) last up to 30 seconds but only transition when the opposing street's sensor detects a waiting vehicle — preventing unnecessary phase changes on an empty road.

### FSM Diagram

```
        sE detected           5s elapsed
  S0 ──────────────► S1 ──────────────► S2
  ▲                                      │
  │      5s elapsed          sN detected │
  └────────── S3 ◄──────────────────────┘
```

---

## Module Descriptions

### `traffic_light` (Top Module)
The main controller. Instantiates all sub-modules and contains:
- Sensor synchronization registers
- FSM (next-state logic + state register)
- BCD up-counter (counts 00–39 on a 1 Hz clock)
- Output logic for all 6 traffic light signals
- Display multiplexing logic (alternates between tens and ones digits at 100 Hz)

### `counter_divider_1hz`
Divides the 50 MHz input clock down to **1 Hz** using a 25-bit counter that toggles the output every 25,000,000 cycles.

### `counter_divider_100hz`
Divides the 50 MHz input clock down to **100 Hz** using a 20-bit counter that toggles the output every 250,000 cycles.

### `b2d_ssd`
A **BCD to 7-segment decoder**. Converts a 4-bit BCD digit (0–9) to the 7-segment encoding for the FPGA display. Outputs are active-low (segment ON = 0).

| Digit | SSD Output (gfedcba) |
|-------|----------------------|
| 0 | `0000001` |
| 1 | `1001111` |
| 2 | `0010010` |
| 3 | `0000110` |
| 4 | `1001100` |
| 5 | `0100100` |
| 6 | `0100000` |
| 7 | `0001111` |
| 8 | `0000000` |
| 9 | `0000100` |

---

## Timing

| Signal | Frequency | Source |
|--------|-----------|--------|
| `CLOCK_50` | 50 MHz | FPGA onboard oscillator |
| `clk_1hz` | 1 Hz | `counter_divider_1hz` |
| `clk_100hz` | 100 Hz | `counter_divider_100hz` |
| Green phase max | 30s | BCD counter wraps at 39 → 00 |
| Yellow phase | 5s (fixed) | Counter reaches 05 |

---

## Pin Description

| Port | Direction | Width | Description |
|------|-----------|-------|-------------|
| `CLOCK_50` | Input | 1 | 50 MHz system clock |
| `reset_n` | Input | 1 | Asynchronous active-low reset |
| `sN` | Input | 1 | North street vehicle sensor |
| `sE` | Input | 1 | East street vehicle sensor |
| `GN` | Output | 1 | North Green LED (active-low) |
| `YN` | Output | 1 | North Yellow LED (active-low) |
| `RN` | Output | 1 | North Red LED (active-low) |
| `GE` | Output | 1 | East Green LED (active-low) |
| `YE` | Output | 1 | East Yellow LED (active-low) |
| `RE` | Output | 1 | East Red LED (active-low) |
| `HEX` | Output | 7 | 7-segment display segments |
| `EN1` | Output | 1 | Enable tens digit display |
| `EN2` | Output | 1 | Enable ones digit display |

---

## Display

The countdown timer is shown on a **multiplexed 2-digit 7-segment display**:
- `EN1` enables the **tens** digit, `EN2` enables the **ones** digit
- They alternate at **100 Hz**, fast enough to appear simultaneous to the eye
- The BCD counter increments every second (1 Hz) and resets to `00` on each state transition

---

## How to Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/youssef-7atem/light-traffic-controller-
   cd light-traffic-controller-
   ```

2. **Open in Quartus Prime**
   - Create a new project targeting the **Cyclone III** device
   - Add all `.v` source files to the project

3. **Assign pins**
   - Map `CLOCK_50` to the onboard 50 MHz oscillator pin
   - Map `reset_n`, `sN`, `sE` to push-button or switch pins
   - Map `GN/YN/RN/GE/YE/RE` to LED pins
   - Map `HEX[6:0]`, `EN1`, `EN2` to 7-segment display pins

4. **Compile and program**
   - Run Analysis & Synthesis → Fitter → Assembler
   - Program the `.sof` file onto the FPGA via JTAG

---

## File Structure

```
├── traffic_light.v          # Top-level module + FSM + output logic
├── counter_divider_1hz.v    # 1 Hz clock divider
├── counter_divider_100hz.v  # 100 Hz clock divider
├── b2d_ssd.v                # BCD to 7-segment decoder
└── README.md                # This file
```

---

## Authors

Developed as part of a digital design course project.  
Contributors: **Mohamed Moataz Sallam**, Youssef Hatem
