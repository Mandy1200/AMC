# Experiment 2: Interfacing of LEDs with Arduino Uno | 3. Knight Rider LEDs

Design a Knight Rider using Arduino.

![Objective 3 circuit](images/obj3-circuit-a.png)
![Objective 3 circuit running](images/obj3-circuit-b.png)

```cpp
int leds[] = {3,5,6,9,10};
int numLEDs = 6;
void setup() {
  for (int i = 0; i < numLEDs; i++) {
    pinMode(leds[i], OUTPUT);
  }
}
void loop() {
  for (int i = 0; i < numLEDs; i++) {
    digitalWrite(leds[i], HIGH);
    delay(1000);
    digitalWrite(leds[i], LOW);
  }
  for (int i = numLEDs - 2; i > 0; i--) {
    digitalWrite(leds[i], HIGH);
    delay(1000);
    digitalWrite(leds[i], LOW);
  }
}
```

[Back to Experiment-2](../README.md)
