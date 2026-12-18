# Experiment 4: Potentiometer and Light Sensor (LDR)

**Aim:** Reading the analog values and interfacing of potentiometers and light-detecting sensors using Arduino Uno.

## Objective 1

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

## Objective 2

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

## Objective 3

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

## Objective 4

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
