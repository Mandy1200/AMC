# Experiment 6: Servo Motor for Light-Level Indication | 1. Servo Motor Interfacing

Familiarization of Servomotor, Comparison with other motors, and Interfacing of servo motor with Arduino.

![Objective 1 circuit](images/obj1-circuit.png)

```cpp
#include <Servo.h>
int servoPin=9;
int delayTime=4000;
Servo myServo;
void setup() {
  myServo.attach(servoPin);
  Serial.begin(9600);
}
void loop() {
  myServo.write(0);
  delay(delayTime);
  myServo.write(30);
  delay(delayTime);
  myServo.write(45);
  delay(delayTime);
  myServo.write(90);
  delay(delayTime);
  myServo.write(120);
  delay(delayTime);
  myServo.write(135);
  delay(delayTime);
  myServo.write(150);
  delay(delayTime);
  myServo.write(180);
  delay(delayTime);
}
```

[Back to Experiment-6](../README.md)
