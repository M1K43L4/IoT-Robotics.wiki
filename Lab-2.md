Dawn and Mikaela

## Introduction
We made a Raspberry Pi-based system that detects words from a wav file. The system detects words and displays it on the screen. We did not run our program on a raspberry pi, but the pi can run it on it's python software


**Hardware Used**
none, but raspberry pi can be used, as it does run python

**Software Used**
* Python 2, 3


**Workflow and Methods**
* first had to create a wav file to use in our program.
https://www.text2speech.org/  

* downloaded a library for python speech recognition
https://pypi.org/project/SpeechRecognition/  

pip install SpeechRecognition  

* converted the wav file to a text file  
https://stackoverflow.com/questions/54916400/speech-to-text-in-python-with-a-wav-file

* wrote a program that finds all instances of a word in a sentence
![](https://github.com/M1K43L4/IoT-Robotics/blob/master/Lab-2/Screnshots/findall.png)

* the final solution converted the wav file to a string, put the words it detected into a list, searched every word in the list to see how many times it occured, and if the word occured 4 or more times, it was marked as a keyword
![](https://github.com/M1K43L4/IoT-Robotics/blob/master/Lab-2/Screnshots/finalresult.png)

**Circuit Diagrams  
none

**Evaluation and Discussion:  
the hardest part was figuring out how to get the program to not search for words within words, like "is" within "this"


**Conclusion:  
Overall was a nice review of string manipulation