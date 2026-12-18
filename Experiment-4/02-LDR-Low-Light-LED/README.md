# Experiment 4: Potentiometer and Light Sensor (LDR) | 2. LDR Low Light LED

Interfacing a Light Dependent Resistor (LDR) to turn on an LED under low light conditions and display the LDR readings on the serial monitor.

![Objective 2 circuit](images/obj2-circuit.png)
![Objective 2 serial monitor](images/obj2-serial-monitor.png)

```cpp
#define SENSOR A0
#define LED 9

int sensorValue = 0;
int threshold = 300;

void setup() {
  pinMode(LED, OUTPUT);

  Serial.begin(9600);
}

void loop() {
  sensorValue = analogRead(SENSOR);

  Serial.print("Sensor Value: ");
  Serial.print(sensorValue);

  if (sensorValue < threshold) {
    digitalWrite(LED, HIGH);

    Serial.println(" | LED Status: ON");
  }
  else {
    digitalWrite(LED, LOW);

    Serial.println(" | LED Status: OFF");
  }

  delay(500);
}
```

[Back to Experiment-4](../README.md)
