# Experiment 6: Servo Motor for Light-Level Indication | 3. LDR Servo Light Dial

Implementation of a visual Dial which indicates the environmental light conditions.

![Objective 3 circuit](images/obj3-circuit.png)

```cpp
#include <Servo.h>
int servoPin=9;
int ldrPin=A5;
int lightVal;
int delayTime=250;
int angleServo;
Servo myServo;
void setup() {
  Serial.begin(9600);
  pinMode(ldrPin,INPUT);
  myServo.attach(servoPin);
}
void loop() {
  lightVal=analogRead(ldrPin);
  delay(delayTime);
  angleServo=(-16./63.)*lightVal+160.*(26./21.);
  myServo.write(angleServo);
  Serial.println(angleServo);
}
```

[Back to Experiment-6](../README.md)
