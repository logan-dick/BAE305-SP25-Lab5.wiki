# Lab 5: Transistors as Switches  
By: Lindsay Hall and Logan Dick

## Introduction
The goal of this lab was to learn how diodes and bipolar junction transistors (BJTs) operate in switching and current-control applications by building and analyzing several basic circuits. First, an LED was directly connected to a switch to establish baseline voltage and current measurements. The LED was then driven using a TIP31C transistor to observe how base current controls current and to measure key parameters such as VCE, VBE, IC, IB, and gain. A potentiometer was used to vary the base voltage and adjust LED brightness, allowing us to see how transistor operation changes across different regions. Finally, the transistor was used to control a DC motor to compare its performance under higher current demands. Overall, the lab demonstrated how a transistor can function as an effective electronic switch.

## Methods/Tests

### Equipment
- Digital Multimeter (DMM)  
- DC Power Supply (5 V output)  
- TIP31C transistor  
- NTE 125 diode  
- LED  
- DC motor  
- Sliding switch  
- 1 kΩ potentiometer  
- Resistors (270 Ω, 1 kΩ, 2.2 Ω)  

### General Measurement Procedure
All resistor values were verified to be within tolerance using the DMM. For every circuit, voltages at labeled test points were measured with respect to ground.  
The voltages across each component (for on and off conditions or each potentiometer setting) was calculated by subtracting node voltages:

V(component) = V(higher potential) - V(lower potential)

Current through components was then calculated using Ohm’s law across known resistor (using measured resistor value):

I = V(component)/R(measured)

## Part 1- LED Driving Circuits

### A) LED Direct Drive Current
1. Build the circuit as shown in figure 3 of the Lab 5 Manual.  
2. Provided 5V to the circuit by connecting the DC power supply.  
3. Measured the voltage using the DMM at all test points (T1, T2, T3) with respect to ground for both ON and OFF conditions.  
4. Determined voltage across each component (R1, LED, S1) by subtracting measured node voltages.  
5. Calculated LED current using voltage across R1 and measured resistance value.  

### B) LED Driven by Transistor (Fixed Base Current)
1. Constructed transistor-controlled LED circuit following figure 4 from lab 5 manual  
2. Verified correct TIP31C pin orientation.  
3. Applied a 5 V DC supply.  
4. Measured all node voltages (T2, T3 = VCE, T5 = VBE, etc.) for both switch ON and OFF.  
5. Calculate voltage across each component (R1, LED, R2, S1) by subtracting measured node voltages.  
6. Calculated collector current (IC) from voltage across R1, base current (IB) from voltage across R2, and the gain: β = I(C)/I(B)

### C) Variable LED Brightness Circuit
1. Built circuit with potentiometer controlling base voltage (T6) following figure 5 given in Lab 5 Manual.  
2. Adjusted potentiometer to be able to obtain a dim LED, 2 midpoint brightness levels, and bright LED.  
3. At each setting, we measured the node voltages (T2, T3, T5, T6).  
4. Calculated voltage across each component by subtracting node voltages.  
5. Determine IC and IB using voltage across R1 and R2.  
6. Calculate gain and record VCE at each operating point.  

## Part 2 – Motor Control Circuit
1. We used the previous circuit and replaced the LED with a DC motor and verified correct diode polarity across motor terminals  
2. Adjusted potentiometer to obtain slow motor speed, two midpoint speeds, and a fast motor speed.  
3. Measured all node voltages at each setting.  
4. Calculated voltage across each component by subtracting measured node voltages.  
5. Compute IC, IB, gain, and VCE for each condition.  

## Results


<img alt="ResistorValuesLab5" src="https://github.com/user-attachments/assets/8509a804-99f4-4dd2-90cf-8fdd0fdfc374" />

*Figure 1. Resistor Values Expected and Measured*



![Circuit1Lab5Measuring](https://github.com/user-attachments/assets/7e2b8e2c-4c30-4b14-b513-7c8a361064a8)

*Figure 2. Measuring Circuit 1 Values*



<img alt="Circuit1ValuesLab5" src="https://github.com/user-attachments/assets/65033c9c-fd47-4555-be85-4d82dc98fb16" />

*Figure 3. Circuit 1 Values*




![Circuit2Lab5Measuring](https://github.com/user-attachments/assets/6bc0f007-768d-43df-b476-af25c2bdcb61)

*Figure 4. Measuring Circuit 2 Values*



<img alt="Circuit2ValuesLab5" src="https://github.com/user-attachments/assets/e902742d-f516-431e-a38b-0da2e8c0a0a7" />

*Figure 5. Circuit 2 Values*




![Circuit3Lab5Measuring](https://github.com/user-attachments/assets/cca04f40-4d7e-4874-ab3c-18b6d24b8e9c)

*Figure 6. Measuring Circuit 3 Values*




<img alt="Circuit3ValuesLab5" src="https://github.com/user-attachments/assets/59472ee2-e5b1-4574-b91a-18b12dfc1db1" />

*Figure 7. Circuit 3 Values*




![Circuit4Lab5Measuring](https://github.com/user-attachments/assets/58190056-af26-465d-89a4-ae200e12b33c)

*Figure 8. Measuring Circuit 4 Values*



<img alt="Circuit4ValuesLab5" src="https://github.com/user-attachments/assets/8c5c17d2-a0f0-49c0-b88e-e4ef944740a6" />

*Figure 9. Circuit 4 Values*


## Discussion

**Q:** How does the current through the LED compare between circuits 1 and 2?  
**A:** The current through the LED in circuit 1 is slightly larger than the current through the LED in circuit 2. However, as the LED in circuit 2 gets brighter, its current is increasingly similar to that of the LED in circuit 1.  

**Q:** The datasheet mentions a maximum voltage drop (VCE) of 1.2V at saturation. We would like a much smaller value, such as the fraction of a volt that you measured in the first circuit across the switch, S1, when it is on. How does your measured VCE compare to the one listed in the datasheet? Do you think we are operating this transistor in the saturation region?  
**A:** Our measured VCE in circuit 2 was 0.007 V when the switch was on and 3.489 V when the switch was off. The more relevant value here is the 0.007 V, which is less than a percent of the maximum voltage drop at saturation. This means that we are acting in the saturated region because the transistor behaves similarly to an ideal closed switch.  

**Q:** What is the voltage drop (VCE) across the transistor (Q1) when the motor is in the Fast setting? How does this compare with the circuit that drove the LED?  
**A:** The VCE for Q1 would be the voltage at T3 minus the voltage at T4 (which is 0). So, the VCE for Q1 is 0.144 V. The circuit that drove the LED had a voltage drop of 0.061 V across Q1, which is 0.083 V lower than the circuit with the motor. This makes sense because a motor requires more power than an LED to run effectively.  

**Q:** How much current is going through the motor in the Fast setting? How does this compare to the current that the LED circuit used? If the switch can handle up to 200mA and 30V, could it support the motor directly or would the transistor switch be required?  
**A:** From my calculations, 2.119 A are going through the motor in the Fast setting. This is much larger than the current across the LED in the LED circuit (7.432 uA). While the 30 V capability is well over the 5 V used, the 200 mA is well under the 2.119 A required for the motor to run at a fast speed. Even for a slow speed, 0.375 A would be required. Due to the current requirements for the motor being much higher than the current that the switch can handle, the transistor switch is required.

## Conclusion
In this lab, we learned how to implement transistors into a circuit for the first time. Along with this, we learned to analyze a circuit with a transistor and under what conditions a transistor acts as an ideal closed switch. Another key discovery was the difference between current/voltage requirements for LEDs compared to motors when placed in similar positions in similar circuits. Throughout all of these things derived from the lab, we had to learn how to accurately calculate voltages and currents for more complicated circuits than we have usually seen in the past. We also had to take the challenge of constructing the circuits. Overall, we learned lots of new information and techniques on how to construct and analyze circuits that contain transistors.