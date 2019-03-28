Lab 8- Transistors and Transistor Switches

By: Katelyn Rice and Collin O'Donnell

**Summary:** The purpose of this lab is to learn more practical uses of transistors as switches and current control devices. We learned the basics of coding our robot with arduino to make use of transistors in circuits. Throughout the lab, it was a lot of troubleshooting to figure out the codes needed for each circuit. This lab required us to use our problem solving skills. We used our circuits to tabulate several data calculations in terms of voltage to allow us to have a clearer perspective in where exactly voltage drops occur throughout circuits. In summary, this lab was constructed in order to allow us to become familiarized with the incorporating transistors into given circuits to do different tasks such as change the speed of a fan. 

**Materials** 

Multimeter

Robot

Computer

MicroUSB cord

Arduino

Resistors

Wires

LED

Power Supply

Potentiometer


**Assembly Procedures**

Step 1.) Gather all materials needed for lab, robot should already be built

Step 2.)  Measure precise resistor values with multimeter


**Test Equipment**

Same as Materials

**Test Procedures** 

Step 1.)Build each circuit according to the schematics in our printed lab manual

Step 2.) Measure the voltage at each location as displayed in the lab manual, record data.

Step 3.) Repeat for if the switch was off. For parts 4 and 6, take 4 midpoints data as well. 

Step 4.) Use recorded voltage data to determine the voltage across various components

Step 5.) Using V=IR, calculate the voltage through the specified components in the lab manual

**Test Results**

Arduino codes approved by Robby in person. The LED blinked appropriately, as well as dimming and brightening. Our fan performed accurately in terms of winding up to a set speed then winding down over the course of a predetermined time frame within Arduino.



4e.)
The reason we did 3 separate graphs is because all 3 graphs are all very different. The 1st graph shows how tiny the currents were for Ib and Ic. If we did everything on one graph, the gain would be the only change you see while everything else would be nearly on the bottom of the graph looking like 0. 


The 2nd graph shows the voltage at point T3 or Vce. On all of our graphs, our first point is with the Voltage Dim and the 2nd point is with Voltage Bright. All points after that is midpoint values. THIS IS APPLIED TO ALL 3 GRAPHS. 

The last graph shows the gain, percentage wise. When the light was dim, there was a very large gain, but when the light was bright, the gain was nearly 0. 





Circuit 3.

**Lab Questions**
3.d.) The current through the button in circuit 2 is higher than circuit 1 because the Voltage is higher in 2 than 1. Since V=IR, whichever Voltage is higher, and they have the same resistance, that current will be higher.

3.e.) The voltage drop for our Vce was 1.52V. Our Vce is value is a little bit higher than the ideal and maximum listed in the database. I believe this is because every LED is not the same, ours could have a lower internal resistance. Could also be because our actual resistor values are lower than our ideal resistor values.

5.a.) Assuming a couple of things here, circuit 4 is when the switch is off because then we have a higher Voltage through the transistor, and were comparing to the Voltage in Circuit 3. That happens when the the light is the dimmest, for us to have the highest Voltage going through the transistor. So, our Voltage through the transistor for circuit 4 was 3.96 V while the highest for the LED was 2.85 V. I believe the motor has a higher Voltage across the transistor because of the resistor value before the motor/LED.

5.b.) The current going through the motor is much higher than the current through the LED. This is because more Voltage goes through the motor, therefore will have more current. The current is  nearly 40 times higher in the motor than the LED. If the switch was only just barely able to meet the current requirements of the LED,  we WOULD still need the transistor. This is because it will then give us a gain we can use. Also it would not give us good Voltage outputs. 



6e.)
The reason we did 3 separate graphs is because all 3 graphs are all very different. The 1st graph shows how tiny the currents were for Ib and Ic. If we did everything on one graph, the gain would be the only change you see while everything else would be nearly on the bottom of the graph looking like 0. 
The 2nd graph shows the voltage at point T3 or Vce. On all of our graphs, our first point is with the Voltage Dim and the 2nd point is with Voltage Bright. All points after that is midpoint values. THIS IS APPLIED TO ALL 3 GRAPHS. If we point our 2nd point at the end, then we would always have an upwards or downwards sloping graph.


The last graph shows the gain, percentage wise. This time, we had very large gains which is what we wanted. 
Circuit 5.



**Discussion**
During this lab, our group got the chance to experiment with our arduino and transistors more in depth and see more accurately how it can be used in real life applications. We had a couple issues setting up some circuits; no connection to ground on accident, an LED in the wrong way, pins connected to the wrong pins of the potentiometer, etc. However, we managed to troubleshoot and eventually get these figured out to create fully functioning circuits. Throughout the lab, our group had fun refreshing our programming skills and brainstorming to determine the most efficient way to code our circuit to perform the tasks we were assigned. The most difficult part of this lab was remembering our previous coding skills from freshman year and being able to apply them to carry out these various tasks. Subpar materials made this lab more difficult, our fan was iffy on how much power it needed to start. During some trials, the fan would work great and carry out the code adequately, however, during some trials, the fan wouldn’t start on its own, or it would get stuck, or the batteries would start to die. These small malfunctions made the lab very frustrating when trying to successfully code the fan to start, wind up, and stop. In the end, however, we did manage to have a few good runs. 

