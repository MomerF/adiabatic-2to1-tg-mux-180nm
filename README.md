# Adiabatic Logic-Based Low-Power 2:1 Transmission-Gate Multiplexer (180nm CMOS)

Transistor-level design, Cadence Virtuoso implementation, and transient power comparison of a **Conventional CMOS Transmission-Gate (TG) 2:1 Multiplexer** vs. an **ECRL-Based Adiabatic 2:1 Multiplexer** in **180nm CMOS technology**.

---

## Key Results

| Metric | Conventional CMOS TG 2:1 MUX | Proposed Adiabatic TG 2:1 MUX (ECRL) | Improvement |
| :--- | :---: | :---: | :---: |
| **Technology Node** | 180 nm CMOS | 180 nm CMOS | Same node |
| **Supply / Power-Clock** | Constant DC (`1.8 V`) | 4-Phase Trapezoidal Power-Clock (`0 V – 1.8 V`) | Charge-recovery |
| **Output Architecture** | Single-ended (`Y`) | Dual-rail (`Out`, `Out_bar`) | Full-swing differential |
| **Average Power Dissipation** | **20 µW** | **5 µW** | **75% Power Reduction** |

> *Percentage reduction:* $\frac{20\,\mu\text{W} - 5\,\mu\text{W}}{20\,\mu\text{W}} \times 100 = 75\%$.

---

## Architecture & Working Principle

Conventional static CMOS circuits charge load capacitances abruptly from a constant $V_{DD}$ and dump the entire stored energy $\frac{1}{2} C_L V_{DD}^2$ to ground as heat on every switching cycle.

This project applies **Efficient Charge Recovery Logic (ECRL)** adiabatic principles to a 2:1 Multiplexer:
- **Cross-Coupled PMOS Latch (`MP1`, `MP2`):** Connected between the trapezoidal power-clock (`PC`) and differential outputs (`Out`, `Out_bar`).
- **Evaluation Network:** Implements $Y = \bar{S}\cdot A + S\cdot B$ and its complement.
- **Four-Phase Trapezoidal Power-Clock (`PC`):**
  1. **Wait:** `PC = 0 V`, outputs remain discharged.
  2. **Evaluate:** `PC` ramps slowly from `0 V → 1.8 V`; selected output charges adiabatically with minimal $I^2 R$ loss.
  3. **Hold:** `PC` holds at `1.8 V` so downstream stages can sample stable logic levels.
  4. **Recover:** `PC` ramps down `1.8 V → 0 V`, returning stored capacitive charge back to the power-clock supply.

---

## Cadence Virtuoso Schematics

### Conventional CMOS TG 2:1 MUX
![Conventional CMOS TG 2:1 MUX Schematic](fig4_1a_conventional_tg_mux_schematic.png)

### Proposed Adiabatic TG 2:1 MUX (ECRL)
![Proposed Adiabatic TG 2:1 MUX Schematic](fig4_2_adiabatic_tg_mux_schematic.png)

---

## Transient Simulation Waveforms (Cadence ADE)

### Conventional TG 2:1 MUX Transient Response
![Conventional TG 2:1 MUX Waveform](fig5_1_conventional_mux_waveform.png)

### Proposed Adiabatic TG 2:1 MUX Transient Response
![Proposed Adiabatic TG 2:1 MUX Waveform](fig5_2_adiabatic_mux_waveform.png)

---

## Power Analysis (Cadence ViVA Calculator & Table)

| Conventional TG 2:1 MUX (`20 µW`) | Adiabatic TG 2:1 MUX (`5 µW`) |
| :---: | :---: |
| ![Conventional Power](fig5_3a_conventional_power_calc.png) | ![Adiabatic Power](fig5_4a_adiabatic_power_calc.png) |

---

## Design Specifications

- **EDA Tool:** Cadence Virtuoso Schematic Editor & Analog Design Environment (ADE / ViVA)
- **Process Node:** 180 nm CMOS
- **Power-Clock Amplitude:** 1.8 V peak (PWL 4-phase trapezoidal waveform)
- **Simulation Type:** Transient Analysis & Average Power Estimation
- **Course:** Low Power VLSI Design (`MLVS202`), M.Tech VLSI Design & Embedded Systems, DSCE Bengaluru

*Note: Foundry PDK technology files and Cadence library databases are excluded to respect foundry NDA policies.*
