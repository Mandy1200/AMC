# Experiment 5: Temperature, Tilt and Soil Moisture Sensors | 1. TMP36 Temperature Sensor

Familiarization of Temperature sensor (TMP36) and interfacing it with Arduino uno. Display the Temperature on the Serial Monitor.

![Objective 1 circuit](images/obj1-circuit.png)
![Objective 1 serial monitor](images/obj1-serial-monitor.png)

```cpp
// C++ code

const int inPin = A0; // analog pin
const int ledPin = 13;
const int threshold = 80; // Turn on the LED over 80F
void setup()
{
  Serial.begin(9600);
}
void loop()
{
  int value = analogRead(inPin);
  // Use 3300 instead of 5000 for 3.3V boards
  float millivolts = (value / 1024.0) * 5000;
  // 10mV per degree Celsius with a 500mv offset
  float celsius = (millivolts - 500) / 10;
  float fahrenheit = (celsius * 9)/ 5 + 32;
  Serial.print("C:");
  Serial.print(celsius);
  Serial.print(",");
  Serial.print("F:");
  Serial.println( fahrenheit ); // converts to fahrenheit
  if (fahrenheit > threshold){ // is the temperature over the threshold?
    digitalWrite(ledPin, HIGH); // if it is turn on the LED
  } else {
    digitalWrite(ledPin, LOW); // if it isn't turn the LED off
  }
  delay(1000); // wait for one second
}
```

[Back to Experiment-5](../README.md)
