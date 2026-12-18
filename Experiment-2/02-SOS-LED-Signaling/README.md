# Experiment 2: Interfacing of LEDs with Arduino Uno | 2. SOS LED Signaling

SOS LED Signaling using Arduino.

![Objective 2 circuit](images/obj2-circuit-a.png)
![Objective 2 circuit running](images/obj2-circuit-b.png)

```cpp
int led = 9;
void setup() {
  pinMode(led, OUTPUT);
}
void loop() {
  for (int i = 0; i < 3; i++) {
    digitalWrite(led, HIGH);
    delay(200);
    digitalWrite(led, LOW);
    delay(200);
  }
  for (int i = 0; i < 3; i++) {
    digitalWrite(led, HIGH);
    delay(600);
    digitalWrite(led, LOW);
    delay(200);
  }
  for (int i = 0; i < 3; i++) {
    digitalWrite(led, HIGH);
    delay(200);
    digitalWrite(led, LOW);
    delay(200);
  }
  delay(2000);
}
```

[Back to Experiment-2](../README.md)
