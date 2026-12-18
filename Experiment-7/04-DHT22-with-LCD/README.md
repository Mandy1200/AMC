# Experiment 7: DHT22 Temperature and Humidity Sensor with LCD | 4. DHT22 with LCD

Interfacing of Temperature and humidity sensor (DHT 22) with Arduino uno and LCD.

![Objective 4 circuit and serial monitor](images/obj4-circuit.png)

```cpp
#include <LiquidCrystal.h>
#include "DHT.h"
// LCD pin configuration
int rs = 12;
int en = 11;
int d4 = 5;
int d5 = 4;
int d6 = 3;
int d7 = 2;

// Create LCD object
LiquidCrystal lcd(rs, en, d4, d5, d6, d7);
// DHT22 sensor configuration
#define DHTPIN 7
#define DHTTYPE DHT22
// Create DHT object
DHT HT(DHTPIN, DHTTYPE);
// Variables
float humidity;
float tempC;
float tempF;
void setup()
{
  // Initialize Serial Monitor
  Serial.begin(9600);
  // Initialize LCD
  lcd.begin(16, 2);
  // Initialize DHT22
  HT.begin();
  // Display starting message
  lcd.setCursor(0, 0);
  lcd.print("Temperature &");
  lcd.setCursor(0, 1);
  lcd.print("Humidity Sensor");

  delay(2000);
  lcd.clear();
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
    lcd.clear();
    lcd.setCursor(0, 0);
    lcd.print("Sensor Error!");
    Serial.println("DHT22 reading failed!");
    delay(2000);
    return;
  }
  // Display temperature on first LCD row
  lcd.setCursor(0, 0);
  lcd.print("Temp: ");
  lcd.print(tempC, 1);
  lcd.print((char)223);
  lcd.print("C   ");
  // Display humidity on second LCD row
  lcd.setCursor(0, 1);
  lcd.print("Humidity: ");
  lcd.print(humidity, 1);
  lcd.print("%   ");
  // Display readings on Serial Monitor
  Serial.print("Temperature: ");
  Serial.print(tempC, 1);
  Serial.print(" C | ");
  Serial.print(tempF, 1);
  Serial.print(" F | ");
  Serial.print("Humidity: ");
  Serial.print(humidity, 1);
  Serial.println(" %");
  // DHT22 recommended reading interval
  delay(2000);
}
```

[Back to Experiment-7](../README.md)
