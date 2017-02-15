The **Spark Core** and other Particle products are designed be easy to work with for anyone that has any experience with other electronic projects. Therefore, it uses the same type of instructions as Arduino boards, including code layout. Although, Particle has it's own libraries that allows to implement functionalities that are only allowed due do the Spark Core's web access. 

##IDE
The firmware was written and tested on Particle's online development environment, which automatically deploys the code to the device registered to the current project. 

![Particle Cloud IDE](https://github.com/LucasSerra/alarmClock/raw/master/Images/Particle%20Cloud%20IDE.png)

##Source Code

Here we will go trough the key aspects of the firmware source code. 

Below we first attach a specific function in the code to a function used called via the Particle Cloud API.

```
void setup()
{
  Particle.function("alarm", setAlarm);
```

Then we can specify what the function will do

```
//This method sets the alarm to the given time. This is the method that is executed when we make a call for the cloud
int setAlarm(String aux)
{
    alarmTime = aux;
    alarmEnabled = true;
    return 1;
}
```

Since the device does not have a battery to keep time always current, we have a specific function to sync the device time with the cloud.
```
//This method returns a string of the current time in the format hh:mm
String getCurrentTime()
{
    String currTime = "";
    String hour = String(Time.hour());
    String minute = String(Time.minute());
    
    if(hour.length() < 2){
        currTime.concat("0");
        currTime.concat(hour);
    }else{currTime.concat(hour);}
    currTime.concat(":");
    if(minute.length() < 2){
        currTime.concat("0");
        currTime.concat(minute);
    }else{currTime.concat(minute);}
    
    return currTime;
} 
```

Then, the code that actually activates the alarm in the _loop_ when it's time, is quite simple:
```
void loop()
{
    //Checks if the alarm is set
    if(alarmEnabled){
        //If alarm is set -> get current time
        currentTime = getCurrentTime();
        //When its time to get slapped.Opsss,  I mean, wake up...
        if(alarmTime == currentTime){
```