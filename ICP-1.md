ICP 1 Welcome to the CS-490-5/IoT-Robotics Wiki 1)Introduction This is the first project for group which includes Tarik Salay: https://github.com/tariksalay Mikaela Cubon : https://github.com/M1K43L4 Osama Alhaiki: https://github.com/oalhaiki

2)Objectives
It is a basic IoT project where you are going to design and program the circuit as follows: • Three LED’s • Green LED on • Button press • Two other LED’s starts blinking • Change the delay and compare the difference • Report it to your TA.

3)Approaches/Methods
We used a bread board to connect the 3 LEDs and switch to the Arduino, all 4 components required resistors to adjust the amps from the 5V power source ( 270 Ohm resistors for the LEDs, and 10 KOhm resistors for the switch).

4)Workflow
It was my first time using Arduino after almost 4 years, even though class sounded scary I've enjoyed it so much. I have been coding for long time but I never was able to see my code “living”. So, at first we made the connections of the cable as we saw in the word document picture and it did not work. Later we figured it out that resistors were upside down. Then professor asked us to make the light bulbs blink like they do with the traffic lights, and that part more fun for me.

5)Circuit Diagram.-
![](https://github.com/M1K43L4/IoT-Robotics/blob/master/ICP-1/Documentation/Circuit%20Diagram%20(1).png)

6)Parameters
None.

7)Evaluation
Images of our set up and how we connected the Arduino board and the breadboard with the resistors and switcher can be found below.

![](https://github.com/M1K43L4/IoT-Robotics/blob/master/ICP-1/Documentation/IMG_6039.jpg)
![](https://github.com/M1K43L4/IoT-Robotics/blob/master/ICP-1/Documentation/IMG_6040.jpg)
![](https://github.com/M1K43L4/IoT-Robotics/blob/master/ICP-1/Documentation/IMG_6041.jpg)
![](https://github.com/M1K43L4/IoT-Robotics/blob/master/ICP-1/Documentation/IMG_6043.PNG)

[Video](https://vimeo.com/355772347)
8)Conclusion
We had to change the code, each pinmode was a diffent bulb and by setting their value HIGH or LOW you can turn them on or off. So, first I made the red bulb high rest low, delay for some time, yellow and finally green for the same thing. Last part was to make it go forever because it was stopping after going once. After adding start and goto start it was running as a loop.