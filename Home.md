# Lab 6 - Simple Robot Sensing and Movement

# By: Whitney Phelps, Cameron Magolan, & Katie Ricciardi

# Summary
The point of this lab was to code the Arduino and get the additional components, such as an actuator, width modulation pulse, and line sensors, to be controlled and move in a specific way. Actuators are a type of motor that is responsible for moving a system. 

Width Modulation Pulse width modulation (PWM) is a means for generating an analog signal from a digital code. A PWM output consists of a series of alternating high and low signals, with the “on” and “off” durations being varied to modify the signal’s duty cycle. 

The line sensors are active sensors and not a simple system. They incorporate an infrared light source and a detector. They differentiate between the black electrical tape and white tile floors by the reflectance from that light source. 

# Materials
- Robot Constructed in Lab 2 (see Lab 2 for specifics)

# Assembly Procedures
_Disclaimer:_ The robot should have been set up in Lab 2. Make sure the wires follow the wiring diagram pictured in Lab 2. 

### Part 1: Reading the Sensors

1. Write a script to read both light sensors and display them on the serial monitor in separate columns. (Our script converts to display voltages from 0-5V). 

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab6/blob/master/Screen%20Shot%202019-02-21%20at%202.59.39%20PM.png" align="center" height="400"  ></a>

2. Modify this code to display an "X" before the sensor value if the sensor is over the tape and an "O" if it is not. Our cutoff value was approximately 4.5V. We used two separate "if" statements, one for each sensor, to determine if an "X" or an "O" needed to be printed in front of the sensor value. 

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab6/blob/master/Screen%20Shot%202019-02-21%20at%203.24.19%20PM.png" align="center" height="400"  ></a>

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab6/blob/master/Screen%20Shot%202019-02-21%20at%203.24.36%20PM.png" align="center" height="400"  ></a>

### Part 2: Motor Control

1. Write a code to move the bot forward at three different speeds.
- Our code initializes and then has three different speeds (fast, medium, slow @ 255, 170, 90 respectively). This code runs each speed for two seconds then stops the motors for two seconds before starting again. 
<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab6/blob/master/Screen%20Shot%202019-02-21%20at%204.20.30%20PM.png" align="center" height="400"  ></a>
<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab6/blob/master/Screen%20Shot%202019-02-21%20at%204.20.38%20PM.png" align="center" height="400"  ></a>

2. Make the robot drive in a square. This code has the same initializing as above, but the loop is slightly different. It runs both wheels at full speed for one second, then slows the left one down dramatically for 0.35 seconds to allow the robot to pivot on its left wheel, thus turning. It repeats this loop indefinitely moving around in a square to the left. If you wanted to turn the other direction, you could switch the analogWrite commands near the bottom of the script to have (PWMA, 255) and (PWMB, 25). 

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab6/blob/master/Screen%20Shot%202019-02-21%20at%204.33.55%20PM.png " align="center" height="400"  ></a>

3. Have the robot travel 10 feet forward and then backwards ten feet using the data collected on speeds. (See data in results). Again, the code initialization is the same as before. At max speed (255), it takes our robot about 5.2 seconds to travel 10 feet, thus our delay was set for 5200. 

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab6/blob/master/Screen%20Shot%202019-02-21%20at%204.47.08%20PM.png " align="center" height="400"  ></a>

4. Develop code to have the robot drive straight until it drives over a piece of electrical tape. We were given a distance estimate of about 5 feet therefore the delay in the program is no more than 5 seconds (half the amount of time to travel at the medium speed). We didn't want to run the robot too quickly and overshoot the line. 

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab6/blob/master/Screen%20Shot%202019-02-21%20at%204.47.08%20PM.png " align="center" height="400"  ></a>


# Test Equipment
- Arduino IDE
List multimeters and other equipment used for testing and creating results.


# Test Procedures
How did you test the system to get your results





- We used this code and modified it (by changing the analogWrite(PWMA, _) command) to test how long it took our robot to travel ten feet at the three varying speeds. 
<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab6/blob/master/Screen%20Shot%202019-02-21%20at%204.20.45%20PM.png" align="center" height="400"  ></a>

# Test Results
What are your results?


# Discussion
Did you make any design decisions that had an impact on the results? How did they impact the results? What do the results mean?