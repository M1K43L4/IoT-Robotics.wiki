ICP 2
Welcome to the CS-490-5/IoT-Robotics Wiki
1)Introduction
This is the second project for group which includes 
Tarik Salay: https://github.com/tariksalay
Mikaela Cubon : https://github.com/M1K43L4
Osama Alhaiki: https://github.com/oalhaiki

2)Objectives
These project consisted of three parts and a bonus part as follow below:

Part 1: •Create a heartbeat module which should display heartbeats on LCD. •Change the delay between heartbeats and compare the results.

Part 2: •Connect Wifi Module which should be able to transmit the data to cloud. •Using ThingSpeak API key, try to fetch the sensor data. •Using ThingSpeak, visualize the data.

Part 3: •Integrate project 1 with the current. •If the heartbeat goes above 170, the red LED light should blink. •If it drops below 100, the green light should blink. •Have three functioning buttons. One to to reset, one to turn it off, and one to turn on the LCD.

ICP Bonus Points: •When there is no finger on the pulse sensor the reading should be reset to zero. For example if the BPM drops below 50 or boosts above 300 the BPM rate should be reset to zero or you can make your own scenario according to your feasibility.

3)Approaches/Methods
We used a bread board to connect the 3 LEDs and switch to the Arduino, all 4 components required resistors to adjust the amps from the 5V power source ( 270 Ohm resistors for the LEDs, and 10 KOhm resistors for the switch).

4)Workflow
- wire the heartbeat sensor, make sure it is on.
- wire the lcd. 
- confirm lcd displays a heartbeat
- wire the wifi module, confirm connection
- transfer hearbeat sensor data through the wifi module
- collect ehe hearbeat sensor data through thinkspeak

5)Circuit Diagram.-
![](https://github.com/M1K43L4/IoT-Robotics/blob/master/ICP-2/Documentation/Circuit%20Diagram.png)

6)Parameters
None.

7)Evaluation
![](https://github.com/M1K43L4/IoT-Robotics/blob/master/ICP-2/Documentation/Image%201.jpg)

8)Conclusion
I have used LEDs once or twice before for simple applications, but I never really knew what I was doing, and since so many projects on instructables use LEDs, I thought I might as well teach myself and post about it too. I did not even know which one was positive and negative. The beginning was pretty easy, we made the connections like we did last week. We checked internet to see how we can solve the problem with wifi connection, and saw some codes online for the Arduino.