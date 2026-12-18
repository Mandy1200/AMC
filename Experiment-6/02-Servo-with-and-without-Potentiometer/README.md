# Experiment 6: Servo Motor for Light-Level Indication | 2. Servo with and without Potentiometer

Controlling Servo Motor with and without potentiometer.

## A) With potentiometer

![Objective 2A circuit](images/obj2a-circuit-with-pot.png)

```cpp
#include <Servo.h>
int potPin=A5;
int servoPin=9;
Servo myServo;
int val1;
int val2;
void setup() {
  Serial.begin(9600);
  myServo.attach(servoPin);
  pinMode(potPin,INPUT);
}
void loop() {
  val1=analogRead(potPin);
  Serial.print(val1);
  Serial.print(" ");
  val2=map(val1,0,1023,0,180);
  myServo.write(val2);
  Serial.println(val2);
  delay(500);
}
```

## B) Without potentiometer

![Objective 2B circuit](images/obj2b-circuit-without-pot.png)

```cpp
#include <Servo.h>
Servo myServo;
int servoPos=0;
int servoPin=9;
int delayTime=300;
void setup() {
  myServo.attach(servoPin);
}
void loop() {
  for(servoPos=0; servoPos<=180;servoPos+=30)
  {
    myServo.write(servoPos);
    delay(delayTime);
  }
  for(servoPos=180;servoPos>=0;servoPos-=30)
  {
    myServo.write(servoPos);
    delay(delayTime);
  }
}
```

[Back to Experiment-6](../README.md)
