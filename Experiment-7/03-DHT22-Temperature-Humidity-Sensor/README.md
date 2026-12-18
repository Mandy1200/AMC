# Experiment 7: DHT22 Temperature and Humidity Sensor with LCD | 3. DHT22 Temperature Humidity Sensor

Familiarization of Temperature and humidity sensor (DHT 22) and interfacing DHT 22 with Arduino uno.

![Objective 3 circuit and serial monitor](images/obj3-circuit.png)

```cpp
#include "DHT.h"
// Define sensor type and data pin
#define Type DHT22
#define sensePin 2
// Create DHT sensor object
DHT HT(sensePin, Type);
// Variables to store sensor readings
float humidity;
float tempC;
float tempF;
int setTime = 500;
int dt = 1000;

void setup()
{
  Serial.begin(9600);
  // Initialize DHT22 sensor
  HT.begin();
  delay(setTime);
}

void loop()
{
  // Read humidity
  humidity = HT.readHumidity();
  // Read temperature in Celsius
  tempC = HT.readTemperature();
  // Read temperature in Fahrenheit
  tempF = HT.readTemperature(true);
  // Check sensor readings
  if (isnan(humidity) || isnan(tempC) || isnan(tempF))
  {
    Serial.println("DHT22 Sensor Error!");
    delay(dt);
    return;
  }

  // Print humidity
  Serial.print("Humidity: ");
  Serial.print(humidity);
  Serial.print(" %");
  // Print Celsius temperature
  Serial.print(" Temperature: ");
  Serial.print(tempC);
  Serial.print(" C");
  // Print Fahrenheit temperature
  Serial.print(" ");
  Serial.print(tempF);
  Serial.println(" F");
  // Wait before next reading
  delay(dt);
}
```

[Back to Experiment-7](../README.md)
