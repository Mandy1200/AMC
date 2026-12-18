# Experiment 5: Temperature, Tilt and Soil Moisture Sensors

**Aim:** Measurement of temperature, soil moisture with suitable sensors and tilt sensor interfaced with an Arduino UNO and display the readings on the serial monitor.

## Objective 1

Familiarization of Temperature sensor (TMP36) and interfacing it with Arduino uno. Display the Temperature on the Serial Monitor.

![Objective 1 circuit](images/obj1-circuit.png)
![Objective 1 serial monitor](images/obj1-serial-monitor.png)

```cpp
// C++ code

const int inPin = A0; // analog pin
const int ledPin = 13;
const int threshold = 80; // Turn on the LED over 80F
void setup()
{
  Serial.begin(9600);
}
void loop()
{
  int value = analogRead(inPin);
  // Use 3300 instead of 5000 for 3.3V boards
  float millivolts = (value / 1024.0) * 5000;
  // 10mV per degree Celsius with a 500mv offset
  float celsius = (millivolts - 500) / 10;
  float fahrenheit = (celsius * 9)/ 5 + 32;
  Serial.print("C:");
  Serial.print(celsius);
  Serial.print(",");
  Serial.print("F:");
  Serial.println( fahrenheit ); // converts to fahrenheit
  if (fahrenheit > threshold){ // is the temperature over the threshold?
    digitalWrite(ledPin, HIGH); // if it is turn on the LED
  } else {
    digitalWrite(ledPin, LOW); // if it isn't turn the LED off
  }
  delay(1000); // wait for one second
}
```

## Objective 2

Introduction to TILT switch. Interfacing tilt sensor with Arduino.

![Objective 2 circuit](images/obj2-circuit.png)

```cpp
int tiltPin=2;
int tiltVal;
void setup()
{
  pinMode(tiltPin,INPUT);
  Serial.begin(9600);
  digitalWrite(tiltPin,HIGH);
}
void loop()
{
  tiltVal=digitalRead(tiltPin);
  Serial.println(tiltVal);
}
```

## Objective 3

To build a visual indicator, in which in the upright position, the Green LED is illuminated. If the system is tilted, then the red LED is illuminated.

![Objective 3 circuit](images/obj3-circuit.png)

```cpp
int tiltPin=2;
int tiltVal;
int redPin=7;
int greenPin=6;
void setup()
{
  // put your setup code here, to run once:
  pinMode(tiltPin,INPUT);
  pinMode(redPin,OUTPUT);
  pinMode(greenPin,OUTPUT);
  digitalWrite(tiltPin,HIGH);
  Serial.begin(9600);
}
void loop()
{
  // put your main code here, to run repeatedly:
  tiltVal=digitalRead(tiltPin);
  Serial.println(tiltVal);
  if (tiltVal==0)
  {
    digitalWrite(greenPin,HIGH);
    digitalWrite(redPin,LOW);
  }
  if (tiltVal==1)
  {
    digitalWrite(greenPin,LOW);
    digitalWrite(redPin,HIGH);
  }
}
```

## Objective 4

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
