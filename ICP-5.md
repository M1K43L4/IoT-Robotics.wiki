ICP 5
Welcome to the CS-490-5/IoT-Robotics Wiki 
1)Introduction 
This is the fifth project for group 2 which includes 
Tarik Salay: https://github.com/tariksalay
Mikaela Cubon : https://github.com/M1K43L4 
Osama Alhaiki: https://github.com/oalhaiki

2)Objectives
- Create your own credentials for openweather map and twitter web service
- Wire the necessary nodes for building the flow and post the weather details on twitter

3)Approaches/Methods
- Building Sample Flow on NodeRed and accessing webservice
- [NodeRed Server](http://127.0.0.1:1880/)

4)Workflow
- Introduction to Node Red
The first part was to get familiar with using node red, to understand how the software itself works. [The Node Red Guide ](http://noderedguide.com/) was used for this.
- Building the Desktop Weather Flow
Once familiar with the software, the first flow built was one to show the weather on the node-red screen, without interacting with any websites, to ensure it worked.
![](https://github.com/M1K43L4/IoT-Robotics/blob/master/ICP-5/Documentation/Screenshot%20(3).png)

- Editing the flow
The flows built for the email and twitter updates were very similar, with a function node being added in.
![](https://github.com/M1K43L4/IoT-Robotics/blob/master/ICP-5/Documentation/Screenshot%20(4).png)
![](https://github.com/M1K43L4/IoT-Robotics/blob/master/ICP-5/Documentation/Screenshot%20(5).png)


5)Evaluation
Images of our final outcome


7)Conclusion
We had to change the code, each pinmode was a diffent bulb and by setting their value HIGH or LOW you can turn them on or off. So, first I made the red bulb high rest low, delay for some time, yellow and finally green for the same thing. Last part was to make it go forever because it was stopping after going once. After adding start and goto start it was running as a loop.