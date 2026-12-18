# Experiment 5: Temperature, Tilt and Soil Moisture Sensors | 2. Tilt Switch Interfacing

Introduction to TILT switch. Interfacing tilt sensor with Arduino.

![Objective 2 circuit](images/obj2-circuit.png)

```cpp
int tiltPin=2;
int tiltVal;
void setup()
{
  pinMode(tiltPin,INPUT);
  Serial.begin(9600);
  digitalWrite(tiltPin,HIGH);
}
void loop()
{
  tiltVal=digitalRead(tiltPin);
  Serial.println(tiltVal);
}
```

[Back to Experiment-5](../README.md)
