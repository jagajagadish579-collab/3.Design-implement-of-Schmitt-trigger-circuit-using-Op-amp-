# 3.Design-implement-of-Schmitt-trigger-circuit-using-Op-amp
**Aim:**
To design and implement Schmitt-trigger-circuit-using-Op-amp

**APPARATUS REQUIRED:**
S.No	Name of the Apparatus	Range	Quantity
1.	Function Generator	3 MHz	1
2.	DSO	30 MHz	1
3.	Dual RPS	(0 – 30) V	2
4.	Op-Amp	µA741	1
5.	Bread Board		1
6.	Resistors	1K,27K,39K,33K	1
7.	Connecting wires and probes	As required	

**THEORY:**

The circuit shows an inverting comparator with positive feedback. This circuit converts irregular shaped wave forms to a square wave or pulse. The circuit is known as the Schmitt trigger (or) squaring circuit. The input voltage Vin changes the state of the output Vo every time it exceeds certain voltage levels called the upper threshold voltage VUT and lower threshold voltage VLT.
When Vo= - Vsat, the voltage across R1 is referred to as lower threshold voltage, VLT. When Vo=+Vsat, the voltage across R1 is referred to as upper threshold voltage VUT. The comparator with positive feedback is said to exhibit hysteresis, a dead band condition.
 

**DESIGN:**
1.	Select the desire value of Vut & Vlt with same magnitude & opposite polarity. Let VUT = 0.3V & VLT = -0.3V.
2.	For Op-amp 741C ± Vsat ≡ ±12V. And assume Vref = 0, Since the another end of R1 is grounded.
3.	If Vo = +Vsat the voltage at the positive terminal will be (voltage from potential divider R1 & R2).
VUTP = [R1/(R1+R2 )](+Vsat)
VLTP = [R1/(R1+R2 )](-Vsat) 0.3=[R1/(R1+R2 )](+12)
0.3/12=[R1/(R1+R2 )]
0.025(R1+R2)=R1
0.025R2=(1-0.025)R1 R2=(0.975/0.025)R1 R2 = 39 R1
Assume R1=1KΩ
R2=39 KΩ

 
**PROCEDURE:**
1.	Design the value of circuit components and select VUT & VLT as given in the design procedure.
2.	Connect the circuit as shown in the circuit diagram.
3.	Apply the input signal to the input terminal of op-amp & set VUT & VLT values.
4.	Note down the readings from the output waveform.
5.	Plot the graph & show the relationship between Input sine wave & Output


**CIRCUIT DIAGRAM**
<img width="1329" height="1600" alt="image" src="https://github.com/user-attachments/assets/da86bfdb-1d9e-4dde-aad7-17e587cbe9fe" />
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/6e321c35-c391-43d5-8628-7f2e64ef72ca" />

**MODEL GRAPH:**

<img width="1536" height="1266" alt="image" src="https://github.com/user-attachments/assets/c9e99abe-6837-43e1-9042-c8876ca50cef" />


**LTSPICE SIMULATION AND WAVEFORM:**

<img width="352" height="240" alt="image" src="https://github.com/user-attachments/assets/d5fbe3e3-ffa7-4f98-87f5-f1e759892dbb" />
<img width="351" height="456" alt="image" src="https://github.com/user-attachments/assets/f27693f0-75cd-4d31-9cc5-2f757a2dbc89" />

**RESULT:**
Thus a Schmitt trigger is designed and tested using op-amp IC 741.
 

