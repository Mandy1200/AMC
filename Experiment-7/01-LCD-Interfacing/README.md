# Experiment 7: DHT22 Temperature and Humidity Sensor with LCD | 1. LCD Interfacing

Introduction to Liquid Crystal Display (LCD). Interfacing LCD with Arduino.

![Objective 1 circuit](images/obj1-circuit.png)

```cpp
#include <LiquidCrystal.h>

LiquidCrystal lcd(12, 11, 5, 4, 3, 2);

void setup() {
  lcd.begin(16, 2);
  lcd.print("Hello Students");
  lcd.setCursor(0, 1);
  lcd.print("Arduino UNO");
}

void loop() {
}
```

[Back to Experiment-7](../README.md)
