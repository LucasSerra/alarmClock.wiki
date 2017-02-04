Before assembling all the components, a series of initial tests were performed on them to verify if they work and how they work so we know how to use them in our final project.

### Grove Light Sensor test  
Using an arduino Mega 2560 and the grove base shield, we tested the Grove Light Sensor to determine a threshold value that says if the room light is on/off.  

![Light Sensor] (https://github.com/LucasSerra/alarmClock/blob/master/Images/light_sensor_test_photo.jpg "Light Sensor Test")
  
We connected the Light sensor on the analog port A0, read its value and then used a serial print to print the sensor reading. Here is a snippet of the code:  

```c  
// Light Sensor pin
const int pinLight = A0;
void setup(){
  Serial.begin(9600);
}
void loop()
{
    // Read the value of the light sensor. The light sensor is an analog sensor.
    int sensorValue = analogRead(pinLight);
    
    // Print sensorValue
    Serial.println(sensorValue);
    
}  
```
With the Serial Monitor Open, we made several measurements and established that a good threshold value was 400. Hence, if the sensor reading is greater than 400, that means the light is on, otherwise it is off. Here are some screenshots of the serial monitor:  

![Serial Monitor] (https://github.com/LucasSerra/alarmClock/blob/master/Images/MonitorSerial(luzAcessa).png "Serial Monitor Test 1")
![Serial Monitor] (https://github.com/LucasSerra/alarmClock/blob/master/Images/MonitorSerial(luzApagada).png "Serial Monitor Test 2")

### Grove Relay  test  
After testing the Light Sensor and determining the threshold value, we tested the Grove Relay to understand how it works. We used the same setup of the light sensor sensor and just added the Realy on port 8.  
  
![Relay Test] (https://github.com/LucasSerra/alarmClock/blob/master/Images/relay_test_photo.jpg "Relay Test")

To activate/deactivate the Relay, we used the light sensor and the threshold value we just obtained. If the room light is ON (sensor reading above threshold), the relay is activated. Otherwise, it is deactivated. Here is a snippet of the code:  
```c  
// Define the pins to which the sensor and relay are attached.
const int pinLightSensor = A3;
const int relayPin =  8;

// Defines the light-sensor threshold value( we obtained this value while testing the light sensor)
int thresholdvalue = 400;

void setup()
{
    // Configure the relay's pin for output signals.
    pinMode(relayPin, OUTPUT);
}

void loop()
{
    // Read the value of the light sensor.
    int sensorValue = analogRead(pinLightSensor);

    // Activate the realy if the sensor value is above threshold
    if (sensorValue > thresholdvalue)   
    {
        digitalWrite(relayPin, HIGH);
    }
    else   
    {
        digitalWrite(relayPin, LOW);
    }
    delay(10);
}
```  

When the Relay is activated, a red LED is turned ON and when the Relay is deactivated, the red LED is turned OFF. Also, whenever the Relay is activated/deactivated, it is possible to hear a switch sound. See the pictures below:  
 
![Relay On] (https://github.com/LucasSerra/alarmClock/blob/master/Images/relay_ON.jpg "Relay On")

![Relay Off] (https://github.com/LucasSerra/alarmClock/blob/master/Images/relay_OFF.jpg "Relay Off")

### Light Sensor, Relay and DC motor integration  
Now that both the Light Sensor and the Relay have been tested, we need to add a DC motor to the circuit, which will be responsible for moving the hand. To do that, we just connected the relay in series with the motor and the Power Supply. The picture below illustrates the circuit:  
![Motor Relay Sensor] (https://github.com/LucasSerra/alarmClock/blob/master/Images/motorRelaySensorPicture.jpg "Motor/Relay/Sensor")
At this point we used a fixed 5V, 3A power input because we don't have the fake hand connected to the motor yet. We will adjust it later, so the slapping hand isn't too fast or too slow.  

###Light Sensor, Relay, DC motor and Sound Buzzer integration  
Finally, we added a really annoying sound buzzer to the circuit(like a slapping hand wasn't enough already haha). The grove Sound Buzzer enables us to customize the melody, but we used the default one. The picture below illustrates the final testing circuit(note that here we are already using the Spark Core, instead of Arduino Mega):  
![soundBuzzerTestphoto] (https://github.com/LucasSerra/alarmClock/blob/master/Images/soundBuzzerTestphoto.jpg "soundBuzzerTestphoto")  

The components are:  
1. Sound Buzzer;  
2. DC motor;  
3. Relay;  
4. Light Sensor  
5. Spark Core


