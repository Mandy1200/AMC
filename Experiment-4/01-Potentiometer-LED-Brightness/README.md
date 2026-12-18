# Experiment 4: Potentiometer and Light Sensor (LDR) | 1. Potentiometer LED Brightness

Interfacing a potentiometer to control the LED brightness in proportion to the potentiometer reading.

![Objective 1 circuit](images/obj1-circuit.png)
![Objective 1 serial monitor](images/obj1-serial-monitor.png)

```cpp
#define POT A0
#define LED 2

int potValue = 0;
int brightness = 0;

void setup() {
  pinMode(LED, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  potValue = analogRead(POT);

  brightness = map(potValue, 0, 1023, 0, 255);

  analogWrite(LED, brightness);

  Serial.print("Potentiometer: ");
  Serial.print(potValue);

  Serial.print(" Brightness: ");
  Serial.println(brightness);

  delay(10);
}
```

[Back to Experiment-4](../README.md)
