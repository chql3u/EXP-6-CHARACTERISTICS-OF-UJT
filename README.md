# EXP-6-CHARACTERISTICS-OF-UJT
1. AIM
To plot the characteristics of UJT (2N2446) and to determine the intrinsic stand-off ratio from the graph.
2. APPARATUS REQUIRED
S. No.	Components	Specification	Qty.
1	UJT	2N2446	1
2	Resistor	1 kΩ	2
3	Regulated dual power supply	Dual (0–30) V	1
4	Voltmeter	0–30 V	2
5	Ammeter	0–30 mA	1
6	Connecting wires & Bread Board	As required	As required
3. THEORY
UJT is the Uni Junction Transistor. It is a three-terminal device. The three terminals are emitter, base 1 and base 2. The equivalent circuit consists of two resistors, one variable resistor and one fixed resistor. The ratio of internal resistance is referred to as intrinsic stand-off ratio (η). It is defined as the ratio of the variable resistance to the total resistance.
Due to the existing PN junction, there will be a voltage drop. If voltage is applied to the emitter, the device will not turn on until the input voltage is less than the drop across the diode plus the drop at the variable resistance R1.
When the device is turned on, holes move from emitter to base resulting in a current flow. Due to the sudden increase in charge concentration in the base region, conductivity increases. This causes a drop at base 1. If we further increase the emitter voltage, the device undergoes saturation. Hence UJT has three operating regions: (i) cut-off region, (ii) negative resistance region and (iii) saturation region.
4. CIRCUIT DIAGRAM
<img width="1920" height="966" alt="ujt progam" src="https://github.com/user-attachments/assets/4280bb8b-f673-4bfb-8e3a-906faea3e906" />

 
Reference circuit diagram reproduced from the supplied record.
5. UJT EQUIVALENT CIRCUIT
The UJT equivalent circuit consists of the inter-base resistance RBB divided into two portions, RB1 and RB2, with the emitter PN junction represented by a diode.
6. UJT CHARACTERISTIC CURVE
The emitter characteristic is plotted between emitter voltage VE and emitter current IE. The curve contains the cut-off region, peak point, negative resistance region, valley point and saturation region.
 <img width="1920" height="966" alt="LTspice -  Draft4  27-11-2026 08_53_01" src="https://github.com/user-attachments/assets/9d8f4691-36ed-487c-8ae0-1ff988904b2a" />
<img width="1920" height="966" alt="ujt v(b1)" src="https://github.com/user-attachments/assets/fec7dc6f-f887-48b5-b2d1-afd41b212a1d" />

Reference model graph from the supplied record.
7. PROCEDURE
1. Set up the circuit as shown in the circuit diagram.
2. Give the power supply.
3. By varying the input power supply, take the values of voltage (VE) and current (IE).
4. Plot the graph between VE and IE.
5. Find the intrinsic stand-off ratio from the graph.
8. FORMULA
VBB = 12 V
VP = VD + ηVBB
Therefore, η = (VP − VD) / VBB
Find the value of VP from the graph and calculate η. Similarly, determine the intrinsic stand-off ratio for all values of VBB.
9. OBSERVATION

Simulation Results:




For VBB = 5 V and VBB = 8 V
VBB = 5 V		VBB = 8 V	
VE (V)	IE (mA)	VE (V)	IE (mA)
			
			
			
			
			
			
			
			
			
			
			
			
			
			
			
			
10. CALCULATION



For VBB = 5 V:
Peak voltage, VP = 3.3 V
Diode voltage, VD = 3.3 − 2.8 = 0.5 V
η = (VP − VD) / VBB
η = (3.3 − 0.5) / 5 = 2.8 / 5 = 0.56
Therefore, η = 0.56
11. RESULT
The characteristics of UJT were plotted and the intrinsic stand-off ratio was found.
Intrinsic stand-off ratio, η = 0.56
Peak voltage, VP = 3.3 V
