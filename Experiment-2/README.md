# Experiment 2: Interfacing of LEDs with Arduino Uno

**Aim:** Interfacing of LEDs with Arduino Uno.

## Objective 1

Create an Arduino Sketch to control the intensity of one or more LEDs.

### 1a. Low to high

![Objective 1a circuit](images/obj1a-circuit.png)
![Objective 1a serial monitor](images/obj1a-serial-monitor.png)

```cpp
int led=9;
void setup()
{
  pinMode(led, OUTPUT);
  Serial.begin(9600);
}
void loop()
{
  for(int i=0;i<=255;i++){
    analogWrite(led,i);
    Serial.println(i);
    delay(10);
  }
}
```

### 1b. High to low

![Objective 1b circuit](images/obj1b-circuit.png)
![Objective 1b serial monitor](images/obj1b-serial-monitor.png)

```cpp
int led=9;
void setup(){
  pinMode(led, OUTPUT);
  Serial.begin(9600);
}
void loop()
{
  for(int i=255;i>=0;i--){
    analogWrite(led,i);
    Serial.println(i);
    delay(10);
  }
}
```

## Objective 2

SOS LED Signaling using Arduino.

![Objective 2 circuit](images/obj2-circuit-a.png)
![Objective 2 circuit running](images/obj2-circuit-b.png)

```cpp
int led = 9;
void setup() {
  pinMode(led, OUTPUT);
}
void loop() {
  for (int i = 0; i < 3; i++) {
    digitalWrite(led, HIGH);
    delay(200);
    digitalWrite(led, LOW);
    delay(200);
  }
  for (int i = 0; i < 3; i++) {
    digitalWrite(led, HIGH);
    delay(600);
    digitalWrite(led, LOW);
    delay(200);
  }
  for (int i = 0; i < 3; i++) {
    digitalWrite(led, HIGH);
    delay(200);
    digitalWrite(led, LOW);
    delay(200);
  }
  delay(2000);
}
```

## Objective 3

Design a Knight Rider using Arduino.

![Objective 3 circuit](images/obj3-circuit-a.png)
![Objective 3 circuit running](images/obj3-circuit-b.png)

```cpp
int leds[] = {3,5,6,9,10};
int numLEDs = 6;
void setup() {
  for (int i = 0; i < numLEDs; i++) {
    pinMode(leds[i], OUTPUT);
  }
}
void loop() {
  for (int i = 0; i < numLEDs; i++) {
    digitalWrite(leds[i], HIGH);
    delay(1000);
    digitalWrite(leds[i], LOW);
  }
  for (int i = numLEDs - 2; i > 0; i--) {
    digitalWrite(leds[i], HIGH);
    delay(1000);
    digitalWrite(leds[i], LOW);
  }
}
```
