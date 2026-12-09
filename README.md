# Discrete BJT Audio Amplifier with Volume Control (SPICE & 2-Layer PCB)

Design, SPICE simulation, and 2-layer SMD PCB layout of an audio-frequency amplifier ($20\text{ Hz} - 20\text{ kHz}$) with adjustable volume control, developed in **OrCAD Capture CIS** and **Cadence PCB Editor**.

## Design Specifications
- **Supply Voltage ($V_{CC}$):** $12\text{ V}$ unipolar supply with power-on LED indicator (`D1`).
- **Input Signal:** $10\text{ mV}$ sinusoidal audio signal.
- **Output Signal & Volume Control:** Adjustable output amplitude from **$10\text{ mV}$** (`SET = 1`, unity gain $A_v \approx 1$) up to **$200\text{ mV}$** (`SET = 0`, $A_v \approx 20$, $26\text{ dB}$) via a $2\text{ k}\Omega$ input potentiometer (`R1`).
- **Bandwidth:** Audio spectrum from **$f_L = 20\text{ Hz}$** to **$f_H = 20\text{ kHz}$**.
- **Load Resistance:** $R_L = 600\,\Omega$ purely resistive load.

## Circuit Architecture & Lab Component Constraints
- **Two-Stage Discrete BJT Topology:** Complementary SMD bipolar transistors (**BC846B** NPN + **BC856B** PNP) biased for a stable operating point and linear voltage gain across the audio band.
- **Standardized SMD Lab Values:** Instead of ideal SPICE values, the schematic uses **only standardized E12/E24 SMD components available in the lab inventory**:
  - **High-Frequency Cutoff ($20\text{ kHz}$):** $4 \times 100\text{ pF}$ capacitors in parallel (`C4`–`C7` = $400\text{ pF}$) with $22\text{ k}\Omega + 10\text{ k}\Omega$ (`R8` + `R9`).
  - **Low-Frequency Coupling ($20\text{ Hz}$):** $2 \times 4.7\,\mu\text{F}$ capacitors in parallel (`C2` $\parallel$ `C3` = $9.4\,\mu\text{F}$) at the output stage.
  - **Load Synthesis ($600\,\Omega$):** Parallel combination of $1.5\text{ k}\Omega \parallel 1\text{ k}\Omega$ (`RL1` $\parallel$ `RL2`).

### Schematic & Bias Point (OrCAD Capture CIS)
![OrCAD Schematic](docs/schematic.png)

## SPICE Simulation Results

### 1. Time-Domain (Transient) Volume Control Verification
- **Maximum Volume (`SET = 0`):** $10\text{ mV}$ input sine wave at $1\text{ kHz}$ is cleanly amplified to **$200\text{ mV}$** without distortion.
![Transient Simulation SET = 0](docs/simulation_tran_set0.png)

- **Mid Volume (`SET = 0.5`):** Output amplitude scales to **$\approx 100\text{ mV}$**.
![Transient Simulation SET = 0.5](docs/simulation_tran_set0.5.png)

- **Minimum Volume (`SET = 1`):** Unity-gain pass-through ($V_{out} \approx V_{in} = 10\text{ mV}$).
![Transient Simulation SET = 1](docs/simulation_tran_set1.png)

### 2. Frequency-Domain (AC Sweep) Verification ($20\text{ Hz} - 20\text{ kHz}$)
Confirms flat passband gain across the **$20\text{ Hz} - 20\text{ kHz}$** audio band.
![AC Simulation](docs/simulation_ac.png)

## PCB Layout & DRC / DFM Verification
Routed in **Cadence PCB Editor** and verified against automated manufacturing rules (**0 DRC/DFM errors**):
- **Board & Stackup:** $40.00 \times 40.00\text{ mm}$ 2-layer FR-4 board featuring a continuous **TOP** ground plane with thermal reliefs and minimal **BOTTOM** jumper traces.
- **Routing Constraints:** Minimum trace width **$0.410\text{ mm}$**, minimum clearance **$0.360\text{ mm}$**, $1.0\text{ mm}$ edge keep-out, no $90^\circ$ corners, and no acid traps.
- **Vias & Assembly:** 7 vias ($\varnothing\,0.4\text{ mm}$ drill) with strict no-via-in-pad compliance, 3 optical fiducials, IPC-7525B compliant SMD stencil apertures, and non-overlapping silkscreen labels.

### PCB Layout View
![PCB Layout](docs/pcb_layout.png)

## Repository Structure
- `docs/` — OrCAD schematic, SPICE transient (`SET = 0`, `0.5`, `1`) and AC frequency response plots, and PCB layout screenshot.
- `hardware/gerber/` — Manufacturing Gerber layers and NC Drill file (`DRILL.drl`).
- `hardware/` — Bill of Materials (`BOM_Fratila_Ioana_Selena_431B_P1DCE2026_2027.xlsx`).
