###Connection 
For GPS module, there are four pins in it. The TX and RX pin is to receive data, connect them with digital pin.(Arduino1)

VCC---5V

GND---GND

TX---10

RX---11

For pulse sensor(Arduino 2):

VCC---5V

GND---GND

S---A0

Pulse sensor should connect with analog pin in arduino.

Buzzer(Arduino 2):

+---10

GND---GND

To use Arduino 2 to control Arduino 1, pulse sensor will disable PWM output on pin 3 and 11, so connect their pin 8 with each other. 

pin8(Arduino 2)---pin8(Arduino 1)

![Connection](http://i.imgur.com/M9iLtQh.png)
