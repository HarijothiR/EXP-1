## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name: Harijothi R** |  | **Reg. No.: 26018293** |  |
|---|---|---|---|
| **Date:17.11.2026** | | **Batch / Section:26ODJ121** | |

---

## AIM

a. To verify Kirchhoff's Voltage Law (KVL) for the given circuit.

b. To verify Kirchhoff's Current Law (KCL) for the given circuit.

## APPARATUS REQUIRED

| S. No. | Component | Range / Rating | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Resistor | 1 kΩ | 3 |
| 2 | DC Voltmeter | 0–30 V | 3 |
| 3 | DC Ammeter | 0–0.2 A | 3 |
| 4 | Breadboard | — | 1 |
| 5 | Regulated Power Supply (RPS) | 0–30 V | 1 |
| 6 | Connecting wires | As required | As required |
| 7 | Simulation software | Proteus Design Suite | 1 |

## THEORY

**Kirchhoff's Voltage Law (KVL):** The algebraic sum of all voltage rises and voltage drops around any closed loop in an electrical circuit is zero.

**Kirchhoff's Current Law (KCL):** The algebraic sum of currents at any node is zero. In other words, the total current entering a node is equal to the total current leaving the node.

## PROCEDURE

### A. Verification of KVL

1. Connect the circuit as shown in the KVL circuit diagram.
2. Ensure that the RPS output is set to zero volts before switching it on.
3. Check that all meters are correctly connected and set to their zero positions.
4. Switch on the RPS and gradually set the required input voltage within the specified range.
5. Measure and record the voltage across each resistor using the voltmeters.
6. Repeat the measurements for different input-voltage values and tabulate the readings.

### B. Verification of KCL

7. Connect the circuit as shown in the KCL circuit diagram.
8. Ensure that the RPS output is set to zero volts before switching it on.
9. Check that all meters are correctly connected and set to their zero positions.
10. Switch on the RPS and gradually set the required input voltage within the specified range.
11. Measure and record the current in each branch using the ammeters.
12. Repeat the measurements for different input-voltage values and tabulate the readings.

## CIRCUIT DIAGRAMS

### A. KVL circuit diagram
<img width="1280" height="471" alt="image" src="https://github.com/user-attachments/assets/dc944769-5a6c-4e15-94a1-47b67e3368cf" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram
<img width="1280" height="632" alt="image" src="https://github.com/user-attachments/assets/3caf1e69-9788-4eb2-b6df-45cbd1278b1c" />

**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation
<img width="1425" height="746" alt="Screenshot 2026-09-30 162220" src="https://github.com/user-attachments/assets/d34fd64e-92c2-475a-be0c-fb2a9d6a8d94" />

**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation
<img width="1561" height="861" alt="Screenshot 2026-10-07 154958" src="https://github.com/user-attachments/assets/1aa4b65b-0418-4429-baf0-9b5821ad33e2" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements
<img width="1280" height="428" alt="image" src="https://github.com/user-attachments/assets/584f8377-1f81-4c94-b02d-d5fd20029f60" />


### B. KCL – Current measurements

<img width="1280" height="405" alt="image" src="https://github.com/user-attachments/assets/c73b080c-422f-4c92-bd26-c4b5b3b779de" />


## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.
<img width="1147" height="1089" alt="image" src="https://github.com/user-attachments/assets/c7d7ee5a-0ff2-4e4f-bb92-07acbfa120fd" />


**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.
<img width="1148" height="1166" alt="image" src="https://github.com/user-attachments/assets/19cca847-d676-418c-af4a-588931aa005f" />
<img width="1148" height="353" alt="image" src="https://github.com/user-attachments/assets/af85c0f1-d9e7-47fd-8823-3645c488e601" />


**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
