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
*(Optional: Fill in your simulated values below)*
* **Supply Voltage (V<sub>DD</sub>):** `... V`
* **Drain Current (I<sub>D</sub>):** `... mA`
* **Gate-to-Source Voltage (V<sub>GS</sub>):** `... V`
* **Drain-to-Source Voltage (V<sub>DS</sub>):** `... V`
