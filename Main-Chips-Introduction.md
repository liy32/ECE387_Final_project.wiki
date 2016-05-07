##Main chips
For safety alarm system, two main function is measure human's heart rate and get coordinate of user's location. Therefore, the main chips are GPS Module and Pulse Sensor.

##How chips work
###GPS module
GPS module, actually, it is a GPS receiver, which receives data from GPS satellites. The data received from each GPS satellites contains current location in longitude and latitude and time. So that GPS could calculate the moving speed. As a GPS module, it should receive signal fast enough to display location in a 2s time delay. Thus, the signal moves in a light speed to reach GPS receiver. In order to make data to be more accurate, the GPS receiver will receive data from at least four GPS satellites. The accuracy of GPS module could reach +/-10m. 

The signal transmitted to receiver are two radio signal L1 and L2, since signal travels by line of sight, it could not cross building, which makes GPS module work worse indoor. 

When I use GPS module, use Arduino UNO to extract the signal of location and convert into the specific longitude and latitude value and then displayed in the serial monitor. 

More information about GPS module are listed in this website:[GPS module](http://www.pocketgpsworld.com/howgpsworks.php) 

![Gps module](http://zedomax.com/image/200611/parallax_gps.gif)
![GPS satellite](http://www.pocketgpsworld.com/reviews/howgpsworks/gps2.jpg)

###Pulse Sensor


