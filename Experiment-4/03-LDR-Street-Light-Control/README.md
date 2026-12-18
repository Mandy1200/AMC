# Experiment 4: Potentiometer and Light Sensor (LDR) | 3. LDR Street Light Control

Practical application of LDR in street light control. If the light is on, the green LED is turned on. If the light is off, the red LED is on.

![Objective 3 circuit](images/obj3-circuit.png)
![Objective 3 serial monitor](images/obj3-serial-monitor.png)

```cpp
#define LDR A0
#define RED 9
#define GREEN 8

int sensorValue = 0;
int threshold = 500;

void setup() {
  pinMode(RED, OUTPUT);
  pinMode(GREEN, OUTPUT);

  Serial.begin(9600);
}

void loop() {
  sensorValue = analogRead(LDR);

  Serial.print("LDR Reading: ");
  Serial.print(sensorValue);

  if (sensorValue < threshold) {
    // Darkness: Red LED ON
    digitalWrite(RED, HIGH);
    digitalWrite(GREEN, LOW);

    Serial.println(" | DARK | Red LED ON");
  }
  else {
    // Brightness: Green LED ON
    digitalWrite(RED, LOW);
    digitalWrite(GREEN, HIGH);

    Serial.println(" | BRIGHT | Green LED ON");
  }

  delay(300);
}
```

[Back to Experiment-4](../README.md)
