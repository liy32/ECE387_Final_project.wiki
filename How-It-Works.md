###Working principles
For safety alarm system, it is controlled by Arduino UNO, but I use two Arduino UNO to control GPS module and pulse sensor respectively because we may need to use two serial monitor to know heart rate and coordinate of location at the same time. 
In pulse sensor part, as I introduced in chip part, just put pulse sensor in the finger, it can measure the user's BPM and display in serial monitor. The normal range for BPM is 60 to 120 that can be adjusted in Arduino code, once BPM over or below this range, a connected buzzer will produce sound. Since value of BPM could also determine if coordinate of user's location display, we use Arduino with pulse sensor to control another Arduino connected with GPS module. Similarly, if BPM beyond normal range, it will send a signal to Arduino with GPS module, only if it receives this signal, coordination of location in longitude and latitude could display in serial monitor, which are showed below. 

Block Diagram

![block diagra](http://i.imgur.com/u9TVyYk.png)

GPS module serial monitor

![GPS module](http://i.imgur.com/gL3Hjmq.png)

BPM display

![BPM](http://i.imgur.com/vJIFdIm.png)
