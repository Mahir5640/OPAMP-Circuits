Inverting Amplifier using LTspice
Student Name: Mahir F Chowdhury
Tool Used: LTspice

📌 Objective
The objective of this task is to design, simulate, and analyze an inverting operational amplifier using LTspice. The behavior of the amplifier is verified by observing the input and output waveforms.

📁 Files Included
1. Task1_InvertingAmplifier_Schematic.asc

Contains the basic schematic of the inverting amplifier
Shows placement of:

Input voltage source
Input resistor (Rin)
Feedback resistor (Rf)
Operational amplifier
Ground reference



✅ Used to understand the circuit structure.

2. Task2_InvertingAmplifier_Connected.asc

Fully wired and connected inverting amplifier circuit
No floating nodes (prevents LTspice hanging or errors)
Ready for simulation

✅ Used to verify all correct connections.

3. Task3_InvertingAmplifier_Transient.asc

Includes transient analysis command
Input signal:
SINE(0 1 1k)


Simulation command:
.tran 0 10m



✅ Used to observe Vin and Vout waveforms.

⚙️ Component Values Used

























ComponentValueRin10 kΩRf100 kΩInput SignalSINE(0 1 1k)Gain−Rf / Rin = −10

📈 Expected Result

Output waveform is inverted (180° phase shift) relative to input
Output amplitude is 10 times larger than input
Confirms theoretical inverting amplifier gain


▶️ How to Run the Simulation

Open LTspice
Open one .asc file at a time
Click Run
Click on:

Input wire → View Vin
Output wire → View Vout



⚠️ Do NOT open multiple .asc files at the same time.

✅ Conclusion
The LTspice simulation successfully demonstrates the working of an inverting operational amplifier. The simulated results match the theoretical gain equation and expected phase inversion.
