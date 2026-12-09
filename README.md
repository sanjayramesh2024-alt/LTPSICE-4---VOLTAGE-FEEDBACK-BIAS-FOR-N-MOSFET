# Experiment 4: Voltage Feedback Bias for N-MOSFET

## Objective
To design, simulate, and analyze the DC operating point (Q-point) of an **N-Channel MOSFET (NMOSFET) Voltage Feedback Bias** circuit using LTspice.

## Circuit Schematic
![NMOSFET Voltage Feedback Bias Circuit](./nmosfet%20voltage%20feedback%20bias.png)

## Operating Point (.op) Simulation Results
![NMOSFET Voltage Feedback Bias Operating Point](./nmosfet%20voltage%20feedback%20bias%20operating%20point.png)

## Repository Contents
* **`EXP 4 MOSFET - VOLTAGE FEEDBACK BIAS.asc`**: LTspice circuit schematic file.
* **`nmosfet voltage feedback bias.png`**: Screenshot of the circuit schematic.
* **`nmosfet voltage feedback bias operating point.png`**: Screenshot of the DC operating point (`.op`) simulation output.

## Circuit Overview
In a **voltage feedback bias** configuration, a feedback resistor (R<sub>G</sub>) is connected between the drain and the gate of the N-MOSFET:
* **DC Behavior:** Since the gate current of a MOSFET is essentially zero (I<sub>G</sub> ≈ 0), there is no voltage drop across R<sub>G</sub>, meaning V<sub>G</sub> = V<sub>D</sub>.
* **Thermal & Q-Point Stability:** This configuration provides negative feedback. If the drain current (I<sub>D</sub>) increases, the voltage drop across the drain resistor (R<sub>D</sub>) increases, causing the drain voltage (V<sub>D</sub>) and gate voltage (V<sub>G</sub>) to drop. This reduces V<sub>GS</sub> and counteracts the initial rise in I<sub>D</sub>.
* **Saturation Condition:** Because V<sub>GD</sub> = 0 < V<sub>th</sub> (for an enhancement-mode N-MOSFET), the transistor is guaranteed to operate in the **saturation region** (V<sub>DS</sub> > V<sub>GS</sub> - V<sub>th</sub>).

## How to Run the Simulation
1. Download or clone this repository to your local machine.
2. Open **`EXP 4 MOSFET - VOLTAGE FEEDBACK BIAS.asc`** in **LTspice**.
3. Click the **Run** icon (running man symbol) to execute the `.op` (DC Operating Point) simulation.
4. View the node voltages and branch currents to verify the Q-point (I<sub>D</sub> and V<sub>DS</sub>).

## Results Summary

### Node Voltages
* **V(n001) (Supply Voltage V<sub>DD</sub>):** `24 V`
* **V(n002):** `24 V`
* **V(n003):** `3.60 mV` (`0.00359946 V`)

### Branch & Device Currents
* **Drain Current I<sub>d</sub>(M1):** `10.97 nA` (`1.09736e-08 A`)
* **Gate Current I<sub>g</sub>(M1):** `-3.65 nA` (`-3.65391e-09 A`)
* **Source Current I<sub>s</sub>(M1):** `-7.32 nA` (`-7.31972e-09 A`)
* **I(R1):** `7.34 nA` (`7.3427e-09 A`)
* **I(R2):** `239.96 µA` (`0.000239964 A`)
* **I(R3):** `239.96 µA` (`0.000239964 A`)
* **Supply Current I(V1):** `-239.97 µA` (`-0.000239971 A`)
