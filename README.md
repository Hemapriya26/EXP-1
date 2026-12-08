## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name: HEMAPRIYA P** |  | **Reg. No.: 212225040126** |  |
|---|---|---|---|
| **Date: 08.12.2026** | 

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

<img width="1349" height="1600" alt="WhatsApp Image 2026-12-08 at 1 59 58 PM" src="https://github.com/user-attachments/assets/365d88a5-59be-445d-ab80-f62f3c2f041d" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1183" height="1600" alt="WhatsApp Image 2026-12-08 at 1 59 58 PM" src="https://github.com/user-attachments/assets/ab4613fe-870f-4b8a-a454-450c66536973" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="973" height="665" alt="image" src="https://github.com/user-attachments/assets/a68c9c1c-6f7e-498f-8eff-a65cfcd8b8ec" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="875" height="568" alt="image" src="https://github.com/user-attachments/assets/b1050f9c-2100-4f2e-98f3-818088c876e7" />

**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical | 100 | 16.68V | 27.8V | 55.6V|100.05 |
| Practical | 100|16.7V |27.8V |55.6V |100.1 |

### B. KCL – Current measurements

| S. No. | Branch current I1 (A) | Branch current I2 (A) | Branch current I3 (A) | V(A) |
|:---:|:---:|:---:|:---:|:---:|
| 1 |-1.48A |1.85A |0.56A |52.63V | 
| 2 |1.58A |1.05A |0.53A |52.6V | 

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="1600" height="1105" alt="WhatsApp Image 2026-12-08 at 1 59 59 PM" src="https://github.com/user-attachments/assets/ddfaa623-5533-48eb-a9cf-1e5446061fe9" />

<img width="1570" height="1026" alt="WhatsApp Image 2026-12-08 at 1 59 59 PM (1)" src="https://github.com/user-attachments/assets/ca77abed-d4b8-4e7b-819e-03739f9c8426" />


**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="1512" height="1282" alt="WhatsApp Image 2026-12-08 at 1 59 59 PM (2)" src="https://github.com/user-attachments/assets/8fadcff3-b3e1-4307-b8ca-bb8cf9917fc1" />

<img width="1409" height="1285" alt="WhatsApp Image 2026-12-08 at 2 00 00 PM" src="https://github.com/user-attachments/assets/19bb49ef-6166-4ba7-9b92-b63bda5d1b94" />


**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
