# Experiment 4: Potentiometer and Light Sensor (LDR) | 4. Light Synchronized Buzzer Sound

Implementation of a synchronized audible sound with the variation of light.

![Objective 4 circuit](images/obj4-circuit.png)
![Objective 4 serial monitor](images/obj4-serial-monitor.png)

```cpp
int sensor = A0;
int buzzer = 7;

int valor = 0;
int frequency = 0;

void setup() {
  Serial.begin(9600);
  pinMode(buzzer, OUTPUT);

  Serial.println("LDR Sound Synchronization");
}

void loop() {
  valor = analogRead(sensor);

  // Convert light reading into sound frequency
  frequency = map(valor, 0, 1023, 100, 2000);

  // Generate sound
  tone(buzzer, frequency);

  Serial.print("LDR Value: ");
  Serial.print(valor);

  Serial.print(" | Frequency: ");
  Serial.print(frequency);
  Serial.println(" Hz");

  delay(200);
}
```

[Back to Experiment-4](../README.md)
