# Lab 6 - Simple Robot Sensing and Movement

# By: Whitney Phelps, Cameron Magolan, & Katie Ricciardi

# Summary
The point of this lab was to code the Arduino and get the additional components, such as an actuator, width modulation pulse, and line sensors, to be controlled and move in a specific way. Actuators are a type of motor that is responsible for moving a system. Width Modulation Pulse width modulation (PWM) is a means for generating an analog signal from a digital code. The line sensors incorporate an infrared light source and a detector and then differentiate between the black electrical tape and white tile floors by the reflectance from that light source. We put all these systems together on our robot to find how much voltage was needed to make the robot move, and then how fast it took the robot to move ten feet. We first found that ambient light and holding a flash light up to the sensors required the most voltage. We also found that it took more on the black tape than the while tile for the robot to move. Finally, we discovered that going at a speed of 255 it took about 5.14 seconds to travel 10 feet, at speed 170 it took about 8.6 seconds, and at speed 90 about 17.25 seconds. 

# Materials
- Robot Constructed in Lab 2 (see Lab 2 for specifics)
- Black Electrical Tape (Placed on white tiles)
- Micro USB

# Assembly Procedures
_Disclaimer:_ The robot should have been set up in Lab 2. Make sure the wires follow the wiring diagram pictured in Lab 2. 

### Part 1: Reading the Sensors

1. Write a script to read both light sensors and display them on the serial monitor in separate columns. (Our script converts to display voltages from 0-5V). 

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab6/blob/master/Screen%20Shot%202019-02-21%20at%202.59.39%20PM.png" align="center" height="400"  ></a>

2. Modify this code to display an "X" before the sensor value if the sensor is over the tape and an "O" if it is not. Our cutoff value was approximately 4.5V. We used two separate "if" statements, one for each sensor, to determine if an "X" or an "O" needed to be printed in front of the sensor value. 

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab6/blob/master/Screen%20Shot%202019-02-21%20at%203.24.19%20PM.png" align="center" height="400"  ></a>

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab6/blob/master/Screen%20Shot%202019-02-21%20at%203.24.36%20PM.png" align="center" height="300"  ></a>

### Part 2: Motor Control

1. Write a code to move the bot forward at three different speeds.
- Our code initializes and then has three different speeds (fast, medium, slow @ 255, 170, 90 respectively). This code runs each speed for two seconds then stops the motors for two seconds before starting again. 

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab6/blob/master/Screen%20Shot%202019-02-21%20at%204.20.30%20PM.png" align="center" height="350"  ></a>
<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab6/blob/master/Screen%20Shot%202019-02-21%20at%204.20.38%20PM.png" align="center" height="400"  ></a>

2. Make the robot drive in a square. This code has the same initializing as above, but the loop is slightly different. It runs both wheels at full speed for one second, then slows the left one down dramatically for 0.35 seconds to allow the robot to pivot on its left wheel, thus turning. It repeats this loop indefinitely moving around in a square to the left. If you wanted to turn the other direction, you could switch the analogWrite commands near the bottom of the script to have (PWMA, 255) and (PWMB, 25). 

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab6/blob/master/Screen%20Shot%202019-02-21%20at%204.33.55%20PM.png" align="center" height="420"  ></a>

3. Have the robot travel 10 feet forward and then backwards ten feet using the data collected on speeds. (See data in results). Again, the code initialization is the same as before. At max speed (255), it takes our robot about 5.2 seconds to travel 10 feet, thus our delay was set for 5200. 

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab6/blob/master/Screen%20Shot%202019-02-21%20at%204.47.08%20PM.png" align="center" height="400"  ></a>

4. Develop code to have the robot drive straight until it drives over a piece of electrical tape. We used the medium speed in order to make sure we didn't overshoot the tape. Once the motors turn off, we have ten seconds to manually power off the robot before it runs the loop again.

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab6/blob/master/Capture.PNG" align="center" height="480"  ></a>


# Test Equipment
- Arduino IDE
- Laptop
- Fluke Multimeter
- Stopwatch

# Test Procedures
In part two we found the voltage across each sensor using the multimeter placed in parallel with the sensor. We took three separate measurements for each sensor.

In part 3 we used the multimeter again to find the voltage across each sensor while it was on the tape and while it was on the white tile. 

 
Finally, We used and modified the following code (by changing the analogWrite(PWMA, _) command) to test how long it took our robot to travel ten feet at the three varying speeds using 10 floor tiles and a stopwatch.

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab6/blob/master/Screen%20Shot%202019-02-21%20at%204.20.45%20PM.png" align="center" height="400"  ></a>  

Much of our testing was simply making various trial runs using the coding from Parts 1-3 outlined in Assembly Procedures. After multiple tests the bot ran accordingly and the data from the tests are recorded in Test results. 

# Test Results

In Part 2, we found how much voltage our system sends to the motor based on if the driver sensors read ambient light, a flashlight, or are covered.  
   
<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab6/blob/master/Cap1.JPG" align="center" height="110"  ></a>  

In Part 3, we found the voltage sent to the motors when the driver sensors read white tile or black tile.

<a href="url"><img src="https://raw.githubusercontent.com/clma259/BAE305_sp19_Lab6/master/Cap2.JPG" align="center" height="90"  ></a>

Also in Part 3, we took multiple trials of the car driving for ten feet and timed how long it took to cover the distance.

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab6/blob/master/Cap3.JPG" align="center" height="170"  ></a>

During this entire process, we found that the minimum speed for the wheels to spin was 15, and the speed needed to be 35 to propel the robot on the ground.


# Discussion
For part 1 we used public Arduino code so that made this part of lab easier to start and modify since a majority of the code was already made. For the second part, we had trouble figuring out which speed was needed to make the robot move. Once that was determined we played around with other speeds to use for our medium and high speed that wouldn't go too fast but would be good speeds for acquiring out data.   
  
For Part 2:  
Question: What is the minimum output for the robot to move forward?   
The minimum output speed for the robot to move was 15. 