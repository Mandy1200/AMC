# Experiment 5: Temperature, Tilt and Soil Moisture Sensors | 4. Soil Moisture Sensor

To interface a soil moisture sensor with Arduino UNO, measure the moisture level of soil, and display the corresponding moisture status on the Serial Monitor.

![Objective 4 circuit](images/obj4-circuit.png)
![Objective 4 serial monitor](images/obj4-serial-monitor.png)

```cpp
int soilSensorPin = A0;
int soilValue;
void setup() {
  Serial.begin(9600);
}
void loop() {
  // Read the analog value from soil moisture sensor
  soilValue = analogRead(soilSensorPin);
  // Display the value in Serial Monitor
  Serial.print("Soil Moisture Value: ");
  Serial.println(soilValue);
  delay(1000);
}
```

[Back to Experiment-5](../README.md)
