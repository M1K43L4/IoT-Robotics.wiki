**Introduction**
This is the wiki for Lab 1 for team 2 IoT.
Link to videos: [Temperature Sensor](https://github.com/M1K43L4/IoT-Robotics/blob/master/Lab-1/Documentation/Temp_Sensor.mp4) ; 
[Light Sensor](https://github.com/M1K43L4/IoT-Robotics/blob/master/Lab-1/Documentation/Light_sensor.mp4) ; 
[Weather Station](https://www.youtube.com/watch?v=Kqu2jLuD5gQ&feature=youtu.be)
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

*Circuit Diagrams
![](https://github.com/M1K43L4/IoT-Robotics/blob/master/ICP-3/Documentation/Temperature.jpg)
![](https://github.com/M1K43L4/IoT-Robotics/blob/master/Lab-1/Documentation/wifi_connect.png)

*Evaluation and Discussion:
Most of the time spent was in trying to get our wifi module to work properly. Due to time constraints, we were not able work much on the MIT part. Our focus was on getting sensor data successfully uploaded to adafruit.

*Conclusion:
Overall, the assignment was a success. Some parts were incomplete, but this was partially due to some issues outside of our control. When the wifi module would randomly stop working, we would have to spend extra time just to get it to work again, costing us time we could have spent elsewhere.