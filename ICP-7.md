ICP 7
md56n edited this page 10 hours ago · 3 revisions
Introduction
We used Node RED to create a temperature converter, and Node Red and an Arduino to simulate a traffic light

Objectives
Build a flow on Node RED to convert temperature from Celsius to Fahrenheit. Build a flow on Node RED to control LED lights from an Arduino.

Methods and Workflow
Write a function that converts Celsius temperature to Fahrenheit. 

![](https://github.com/M1K43L4/IoT-Robotics/blob/master/ICP-7/Documentation/Converter%20Function.png)

Connect the temperature converter node to openweathermap for current temperatures.  

![](https://github.com/M1K43L4/IoT-Robotics/blob/master/ICP-7/Documentation/Flow%20Diagram.png)
![](https://github.com/M1K43L4/IoT-Robotics/blob/master/ICP-7/Documentation/Output.png)

Write a function to switch LED lights from green to yellow to red. 

![](https://github.com/M1K43L4/IoT-Robotics/blob/master/ICP-7/Documentation/Toggle%20Output%20on%20Input.png)

Use a switch and the function node to control the Arduino. 

![](https://github.com/M1K43L4/IoT-Robotics/blob/master/ICP-7/Documentation/Flow%20Diagram.png)

Circuit Diagrams
![](https://github.com/M1K43L4/IoT-Robotics/blob/master/ICP-7/Documentation/Circuit%20Diagram%20(1).png)

Videos

[Traffic Signals](https://www.youtube.com/watch?v=CXVhB6wqZX0&feature=youtu.be)

Parameters:
We had to code in a language we were not familiar with.

Evaluation & Discussion:
Most of our time was spent figuring out how to write the traffic light code and how to upload the code to the Node RED website.

Conclusion:
We were able to make a temperature converter and a flow to control LED lights.