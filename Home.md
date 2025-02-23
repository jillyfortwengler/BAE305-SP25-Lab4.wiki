Welcome to the BAE305-SP25-Lab4 wiki!
# Lab 4 - Go Big: Operational Amplifiers 

Jilly Fortwengler and Lauren Kargas

2/24/2025
## Introduction 
In this lab, we studied operational amplifiers (op-amps). Op-amps amplify the voltage difference between two input signals. The Op Amps must be powered by two separate power supplies, one positive and one negative voltage, to work correctly. We analyzed different op amp circuits in this lab that includes: unity gain inverting op amp, moderate fain inverting op amp, high gain op amp, voltage follower op amp, integration op amp, and differentiating op amp circuit. By building these different circuits using the LM741 operational amplifier we were able to compare gain in each circuit. 

## Methods (schematics, drawings, pictures)
### Instruments and Components:
* A Bread Board
* Two DC Power supplies
* A Function Generator
* An Oscilloscope
* Resistors: 1 kΩ, 4.7 kΩ, 8.2 kΩ, 22 kΩ, two 68 kΩ, 220 kΩ, 330 kΩ, 1.5 MΩ
* Capacitors: 1nF and 100 nF
* An LM741 Op Amp
* A 10 kΩ trimmer potentiometer
### Part 1 - Limits of Op Amps
To begin, construct the unity gain inverting op amp circuit shown in Figure 2. Connect the positive and negative voltage supplies to drive the voltage divider. Collect voltage data shown in Table 1. To change the input voltage while collecting data, adjust the potentiometer (this adjusts the resistance). Voltage out should be measured at nine increments from -15 to 15 Volts shown in Table 1. Using this data, create graph for the expected gain. 

![image](https://github.com/user-attachments/assets/3458e21a-1414-49c0-a089-20e2155a6c05)

Next, a moderate gain inverting op amp should be built as shown in Figure 3. Set the function generator to 100mV and 2kHz and connect it to Voltage in (Vi). Using the oscilloscope, plot Vi and Vo to calculate the gain of the circuit (Vo/Vi).

![image](https://github.com/user-attachments/assets/bf5d9c9a-cae6-4998-ab12-7b0447d3aaa9)

The third circuit to be built is the high-gain inverting op amp circuit shown in Figure 4. Set the function generator to 10mV and 2kHz and connect it to Vi. Using the oscilloscope, plot Vi and Vo to calculate the gain of the circuit (Vo/Vi). 

![image](https://github.com/user-attachments/assets/b0f41ac1-52f7-4579-8bb9-cf2969354505)

### Part 2 - Op Amps and Frequency Response 
Build a voltage follower op amp circuit as shown in Figure 5. Set the function generator to 1V and 2kHz. Confirm the input and output voltage is the same and collect Vo vs. Vi data using the oscilloscope. Adjust the frequency to see how the circuit behaves and determine the frequency limit for the 741 op amp. 

![image](https://github.com/user-attachments/assets/ffe78c50-f07c-4140-9cf6-85b92adecf2a)

Next, build an integrating op amp circuit as shown in Figure 6. Set the function generator to 4kHz, 1v peak to peak, sine wave, triangle wave, and square wave. Observe and take note of differences while changing the voltage and frequency. 

![image](https://github.com/user-attachments/assets/22958556-308c-4a15-95d9-46bf32c52a3f)

Finally, build a differentiating op amp as shown in Figure 7. Set the function generator to 1kHz, 2Vp-p, sine, square, and triangle waves. Note the differences while changing the voltage and frequency. 

![image](https://github.com/user-attachments/assets/a05dfd73-604e-495b-8f17-f07d6284592f)




## Results (data or outcome tables, drawings, pictures)

## Discussion (what to learn from results and discussion questions)

## Conclusion (most important things learned from the lab)