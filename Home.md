Welcome to the BAE305-SP25-Lab4 wiki!
# Lab 4 - Go Big: Operational Amplifiers 

Jilly Fortwengler and Lauren Kargas

2/24/2025
# Introduction 
In this lab, we studied operational amplifiers (op-amps). Op-amps amplify the voltage difference between two input signals. The Op Amps must be powered by two separate power supplies, one positive and one negative voltage, to work correctly. We analyzed different op amp circuits in this lab that includes: unity gain inverting op amp, moderate fain inverting op amp, high gain op amp, voltage follower op amp, integration op amp, and differentiating op amp circuit. By building these different circuits using the LM741 operational amplifier we were able to compare gain in each circuit. 

# Methods 
## Instruments and Components:
* A Bread Board
* Two DC Power supplies
* A Function Generator
* An Oscilloscope
* Resistors: 1 kΩ, 4.7 kΩ, 8.2 kΩ, 22 kΩ, two 68 kΩ, 220 kΩ, 330 kΩ, 1.5 MΩ
* Capacitors: 1nF and 100 nF
* An LM741 Op Amp
* A 10 kΩ trimmer potentiometer
## Part 1 - Limits of Op Amps
To begin, construct the unity gain inverting op amp circuit shown in Figure 2. Connect the positive and negative voltage supplies to drive the voltage divider. Collect voltage data shown in Table 1. To change the input voltage while collecting data, adjust the potentiometer (this adjusts the resistance). Voltage out should be measured at nine increments from -15 to 15 Volts shown in Table 1. Using this data, create graph for the expected gain as shown in Figure a. 

![image](https://github.com/user-attachments/assets/3458e21a-1414-49c0-a089-20e2155a6c05)

Next, a moderate gain inverting op amp should be built as shown in Figure 3. Set the function generator to 100mV and 2kHz and connect it to Voltage in (Vi). Using the oscilloscope, plot Vi and Vo to calculate the gain of the circuit (Vo/Vi).

![image](https://github.com/user-attachments/assets/bf5d9c9a-cae6-4998-ab12-7b0447d3aaa9)

The third circuit to be built is the high-gain inverting op amp circuit shown in Figure 4. Set the function generator to 10mV and 2kHz and connect it to Vi. Using the oscilloscope, plot Vi and Vo to calculate the gain of the circuit (Vo/Vi). 

![image](https://github.com/user-attachments/assets/b0f41ac1-52f7-4579-8bb9-cf2969354505)

## Part 2 - Op Amps and Frequency Response 
Build a voltage follower op amp circuit as shown in Figure 5. Set the function generator to 1V and 2kHz. Confirm the input and output voltage is the same and collect Vo vs. Vi data using the oscilloscope. Adjust the frequency to see how the circuit behaves and determine the frequency limit for the 741 op amp. 

![image](https://github.com/user-attachments/assets/ffe78c50-f07c-4140-9cf6-85b92adecf2a)

Next, build an integrating op amp circuit as shown in Figure 6. Set the function generator to 4kHz, 1v peak to peak, sine wave, triangle wave, and square wave. Observe and take note of differences while changing the voltage and frequency. 

![image](https://github.com/user-attachments/assets/22958556-308c-4a15-95d9-46bf32c52a3f)

Finally, build a differentiating op amp as shown in Figure 7. Set the function generator to 1kHz, 2Vp-p, sine, square, and triangle waves. Note the differences while changing the voltage and frequency. 

![image](https://github.com/user-attachments/assets/a05dfd73-604e-495b-8f17-f07d6284592f)

# Results 
## Part 1 - Limits of Op Amps
### Circuit 1: Unity Gain Inverting Op Amp
![image](https://github.com/user-attachments/assets/724102cc-1b25-4957-b4a7-8346c6d6f4b6)
![image](https://github.com/user-attachments/assets/1e602820-e28b-460a-b270-d6dddd295538)

### Circuit 2: Moderate Gain Inverting Op Amp
The gain for Circuit 2 is Voltage out divided by Voltage in.
(Vo/Vi)=(2)/(0.05)= 40. This value can be checked by dividing the resistor values (330/8.2)=40.24. 

### Circuit 3: High Gain Inverting Op Amp
The gain for Circuit 3 is Voltage out divided by Voltage in.
(Vo/Vi)=(13.2)/(0.008)= 1650. This value can be checked by dividing the resistor values (1500000/1000)=1500. 

## Part 2 - Op Amps and Frequency Response
### Circuit 4: Voltage Follower Op Amp
The input and output voltage is the same. The gain can be estimated to equal one because the voltages are equal. The frequency limit is around 100K Ohms. At this point the oscilloscope readings were illegible.

### Circuit 5: Integration Op Amp
![IMG_2109](https://github.com/user-attachments/assets/455e4f76-37a4-476f-b031-b60ff15d3883)
![IMG_2110](https://github.com/user-attachments/assets/fa6d7ce2-34e8-463a-993d-6f2579c20d65)
Upon increasing the frequency, Vin stayed constant while Vout decreased. The amplitude of both waves increased when the voltage was increased and decreased when voltage was decreased. 

### Circuit 6: Differentiating Op Amp
![IMG_2117](https://github.com/user-attachments/assets/0cc86e17-9bb9-421e-bc4f-8a2b744c90b5)
By using the rate of change of Vin, the differentiating op amp can convert the original wave into a more erratic complimentary wave. 
<img width="576" alt="image" src="https://github.com/user-attachments/assets/56182cf7-f875-436c-a56d-439d6907c431" />


# Discussion 
## Part 1 - Limits of Op Amps
**a. Compare the performance of each amplifier circuit to its expected theoretical performance with regard to gain.**

* The unity gain inverting op amp doesn't amplify. The gain is equal to 1 as shown in Figure a where there is a constant slope of approximately 1.  
* The moderate gain inverting op amp has a calculated gain of 40. This was found using the formula Vo/Vi. The gain was checked by calculating gain using the resistor values -(R2/R1)=40. 
* The high gain inverting op amp has a calculated fain of 1650. The check calculation of resistors (R2/R1) is (1.5M/1k)=1500. Our measured gain was higher than the calculated gain using the values of the resistor. 

Each amplifier circuit was measured to match its expected theoretical performance in relation to gain. The first circuit had the smallest gain of 1, the moderate gain was 40 and the high gain was 1650. 


**b. Comment on the limits of op-amp circuits with respect to maximum output voltage.**

The maximum output voltage of an op amp circuit is limited by the power supply. The output voltage cannot be greater than the positive voltage supply or less than the negative voltage supply. The voltage must fall within that range. 

**c. Are the LM741 op amps symmetric i.e. does the positive voltage performance equal the negative voltage performance?**

For the most part, the op amps are symmetric. This is due to the fact that they are intended to be symmetric by design; however, there are slight differences between voltages that may be attributed to inconsistencies in production of the components.

## Part 2 - Op Amps and Frequency Response 
**d. Did the integrating and differentiating circuits perform the mathematical operations expected? Explain.**

Yes, the two circuits performed as expected. The integrating circuit (via the oscilloscope) showed the integral of the input voltage, whereas the differentiating circuit showed the derivative of the input voltage. 

# Conclusion 
In this lab, students learned how to implement an 8 pin op amp into basic amplifying and signal conditioning circuits. The lab was split into 
two parts: the first part encompassing the first four circuits, and the second part including the last two. Circuit one looked at the effectiveness of op amps at different voltages, and found that they are the most effective between 12V and -12V. This is demonstrated by the fact that the circuit 1 data readings show the output equaling the input in almost all cases except within that range. The oscilloscope was used to read the next five circuits, with results displayed in the pictures shown above. Circuits 2 and 3 are similarly built, except with circuit 2 having a moderate gain and circuit 3 having a high gain. The end goal of these circuits is to display how an inverting op amp changes the voltage from positive to negative, which is displayed in the results. Circuit 4 investigated the gain of a voltage follower, and results indicated that the gain was 1 due to the similarity in height between the waves for Vin and Vout. Circuit 5 illustrates how the integrating op amp changed the Vin from a sine wave to a cosine wave by integrating it. Finally, circuit 6 converts the Vin's square wave into a more erratic wave by producing an output voltage that is directly proportional to the rate of change of the input voltage - hence the name, differentiating op amp. Overall, this lab effectively prepares students to work with operational amplifiers in the engineering sector, and provides an effective introduction to the practical concept. 