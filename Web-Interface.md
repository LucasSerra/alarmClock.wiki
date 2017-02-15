## Introduction
The web page is one of the two possible interfaces to set the aSlap alarm(the other one is the android app). It's supported by any web browsers you might prefer. You can access it [here](https://lucasserra.github.io/alarmClock/firmware/setAlarm/index.html).

![page in google chrome for desktop](http://i.imgur.com/kGyoM8e.png)

## Code
The source code contains an HTML part, which uses bootstrap to be responsive. You can learn more from bootstrap [here](https://www.getbootstrap.com).  
Asides, we have some javascript code, which includes the following scripts:
* date_time: to show the time on the screen for the user
* aSlap: to send the information to Spark Core using it's own methods
* concatenate: to put hour, minute and second from the given alarm time togheter to sendo it to spark core