# 3-Phase Industrial Load & Power Factor Correction Tool

A MATLAB-based engineering tool that analyzes a 3-phase industrial plant's lagging loads, calculates total active ($P$), reactive ($Q$), and apparent ($S$) power, and sizes a Delta-connected capacitor bank to achieve a target power factor of 0.95.

## Project Overview
Inductive industrial loads (induction motors, HVAC compressors) draw excess reactive power from the utility grid, lowering the power factor, increasing line current, and causing utility penalties. This script automates capacitor bank sizing and visualizes the reduction in reactive power and line current.

## Key Results (415V, 50Hz Industrial Plant)

| Metric | Before PFC | After PFC |
| :--- | :---: | :---: |
| **Active Power ($P$)** | 38.00 kW | 38.00 kW |
| **Reactive Power ($Q$)** | 28.89 kVAR | 12.49 kVAR |
| **Apparent Power ($S$)** | 47.74 kVA | 40.00 kVA |
| **Power Factor** | 0.796 (Lagging) | 0.950 (Lagging) |
| **Line Current ($I_L$)** | 66.41 A | 55.65 A (**16.2% drop**) |

* **Required Capacitor Bank ($Q_C$):** `16.40 kVAR`
* **Delta Capacitance per Phase ($C_\Delta$):** `101.04 µF`

## Visual Output
![Power Factor Correction Analysis](images/pfc_results.png)

## Repository Structure
* `pfc_analyzer.m` — Main MATLAB script for load analysis, capacitor sizing, and plotting.
* `docs/derivation_and_validation.md` — Full mathematical derivation of Delta capacitance and validation report.
* `images/pfc_results.png` — High-resolution comparison chart of plant power and line current.

## How to Run
1. Open `pfc_analyzer.m` in **MATLAB** or **MATLAB Online**.
2. Adjust `P_loads`, `PF_loads`, or `PF_target` to match your plant configuration.
3. Run the script to generate the Command Window engineering report and comparison plots.
