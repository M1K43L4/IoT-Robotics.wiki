**Introduction**
This is the wiki for Lab 1 for team 2 IoT.
Link to video: [Video](https://github.com/M1K43L4/IoT-Robotics/blob/master/Lab-1/Documentation/20191020_123926.mp4)

Lab 1 goal is to connect the Arduino to the io.adafruit.com website. Will upload various sensor data to the website so it can be displayed nicely. It is also to be displayed in the MIT inventor app, along with warning notifications whenever a sensor identifies dangerous data.

**Hardware Used**
* Aduino Uno with board and usb connection to a laptop
* LCD Display 
* Esp8266-01 wifi module 
* Pulse Sensor 
* Dust Sensor
* Light Sensor
* UV Sensor
* Temperature Sensor
* Barometer

**Software Used**
* Arduino IO
* Python
* IO.adafruit.com
* thingspeak.com

**Workflow and Methods**
The first step was to get the wifi module working. This was a challenge, as the module was not very stable.
We wrote code to test the wifi module.
![](https://github.com/M1K43L4/IoT-Robotics/blob/master/Lab-1/Documentation/Screenshot%20(16).png)

Once the module was working, we were able to upload data! We used a roundabout method to do this. First we sent the data to thingspeak, and using some python code, sent the data from thingspeak to adafruit.
![](https://github.com/M1K43L4/IoT-Robotics/blob/master/Lab-1/Documentation/Screenshot%20(17).png)
![](https://github.com/M1K43L4/IoT-Robotics/blob/master/Lab-1/Documentation/temp.png)

