##Introduction##
The **aSlap alarm** is an internet connected alarm clock based on the [Particle](https://www.particle.io/) (former Spark) platform. The device was built with the idea of being a project that mixes microcontrollers, IoT (Internet of Things) and innovative functionalities. It allows for the alarm time to be set online (on multiple interfaces), uses a motor to _slap_  the user to wake up, and only turn's off when the light in the room is switched on.  

![Final device photo](https://github.com/LucasSerra/alarmClock/raw/master/Images/FinalDevice.jpg)

##Schematics##

![Schematics representing the device setup](https://github.com/LucasSerra/alarmClock/raw/master/Images/aSlapSchematics.png)

##Components##
A list explaining the basic components used to build the device:  

###DC Motor
We use a standard 5v DC motor to spin the alarm's "arm" and slap the users until it awaken's them. The motor is powered by the lab's standard power supply and activated by a digital output port on the Particle Core.

###Spark Core (Particle)
This device is a microcontroller similar do a basic Arduino board, but with the added function of being connected to the internet via a proprietary cloud platform.

###Light sensor
This basic kit light sensor is used to detect when the user turns on the light in the room. 

###Buzzer
This adds an extra element to wake up the user, besides the main "arm slap".

##User Interface##
The user can set the alarm time from a webpage or an Android App, allowing great flexibility. 