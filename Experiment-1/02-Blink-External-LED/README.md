# Experiment 1: Interfacing of LEDs with Arduino Uno | 2. Blink External LED

To build our first external circuit and control it from the Arduino.

![Objective 2 circuit, LED off](images/obj2-circuit-a.png)
![Objective 2 circuit, LED on](images/obj2-circuit-b.png)

```cpp
int LED=8;
void setup()
{
  pinMode(LED, OUTPUT);
}
void loop()
{
  digitalWrite(LED, HIGH);
  delay(1000);
  digitalWrite(LED, LOW);
  delay(1000);
}
```

[Back to Experiment-1](../README.md)
