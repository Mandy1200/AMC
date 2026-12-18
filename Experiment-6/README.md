# Experiment 6: Servo Motor for Light-Level Indication

**Aim:** To interface and control a servo motor with Arduino for light-level indication.

## Objective 1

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

## Objective 2

Controlling Servo Motor with and without potentiometer.

### A) With potentiometer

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

### B) Without potentiometer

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

## Objective 3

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
