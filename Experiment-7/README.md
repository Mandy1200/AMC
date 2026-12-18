# Experiment 7: DHT22 Temperature and Humidity Sensor with LCD

**Aim:** Interfacing of Temperature and humidity sensor (DHT 22) with Arduino uno and LCD.

## Objective 1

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

## Objective 2

To create and display custom characters in LCD using Arduino.

![Objective 2 circuit](images/obj2-circuit.png)

```cpp
#include <LiquidCrystal.h>

int rs = 12;
int en = 11;
int d4 = 5;
int d5 = 4;
int d6 = 3;
int d7 = 2;

LiquidCrystal lcd(rs, en, d4, d5, d6, d7);

byte Heart[] = { B00000, B01010, B11111, B11111, B01110, B00100, B00000, B00000 };
byte Bell[] = { B00100, B01110, B01110, B01110, B11111, B00000, B00100, B00000 };
byte Alien[] = { B11111, B10101, B11111, B11111, B01110, B01010, B01010, B11011 };
byte Check[] = { B00000, B00001, B00011, B10110, B11100, B01000, B00000, B00000 };
byte Speaker[] = { B00001, B00011, B01111, B01111, B01111, B00011, B00001, B00000 };
byte Sound[] = { B00001, B00011, B00101, B01001, B01001, B01011, B11011, B11000 };
byte Skull[] = { B00000, B01110, B10101, B11011, B01110, B01110, B00000, B00000 };
byte Lock[] = { B01110, B10001, B10001, B11111, B11011, B11011, B11111, B00000 };

void setup()
{
  lcd.begin(16, 2);

  // Create custom characters
  lcd.createChar(0, Heart);
  lcd.createChar(1, Bell);
  lcd.createChar(2, Alien);
  lcd.createChar(3, Check);
  lcd.createChar(4, Speaker);
  lcd.createChar(5, Sound);
  lcd.createChar(6, Skull);
  lcd.createChar(7, Lock);

  lcd.clear();

  lcd.setCursor(0, 0);
  lcd.print("Custom Character");
}

void loop()
{
  // Display Heart
  lcd.setCursor(0, 1);
  lcd.write(byte(0));

  // Display Bell
  lcd.setCursor(2, 1);
  lcd.write(byte(1));

  // Display Alien
  lcd.setCursor(4, 1);
  lcd.write(byte(2));

  // Display Check
  lcd.setCursor(6, 1);
  lcd.write(byte(3));

  // Display Speaker
  lcd.setCursor(8, 1);
  lcd.write(byte(4));

  // Display Sound
  lcd.setCursor(10, 1);
  lcd.write(byte(5));

  // Display Skull
  lcd.setCursor(12, 1);
  lcd.write(byte(6));

  // Display Lock
  lcd.setCursor(14, 1);
  lcd.write(byte(7));
}
```

## Objective 3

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

## Objective 4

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
