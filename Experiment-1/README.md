# Experiment 1: Interfacing of LEDs with Arduino Uno

**Aim:** Interfacing of LEDs with Arduino Uno.

## Objective 1

To familiarize with Arduino UNO Microcontroller: The Brain of an Embedded System.

![Arduino UNO board](images/obj1-arduino-uno-board.png)

## Objective 2

To build our first external circuit and control it from the Arduino.

![Objective 2 circuit, LED off](images/obj2-circuit-a.png)
![Objective 2 circuit, LED on](images/obj2-circuit-b.png)

```cpp
int LED=8;
void setup()
{
  pinMode(LED, OUTPUT);
}
void loop()
{
  digitalWrite(LED, HIGH);
  delay(1000);
  digitalWrite(LED, LOW);
  delay(1000);
}
```

## Objective 3

To create a two-LED circuit that blinks alternatively.

![Objective 3 circuit](images/obj3-circuit-a.png)
![Objective 3 circuit running](images/obj3-circuit-b.png)

```cpp
int LED=8;
int LED2=7;
void setup()
{
  pinMode(LED, OUTPUT);
  pinMode(LED2, OUTPUT);
}
void loop()
{
  digitalWrite(LED, HIGH);
  delay(1000);
  digitalWrite(LED, LOW);
  delay(1000);
  digitalWrite(LED2, HIGH);
  delay(1000);
  digitalWrite(LED2, LOW);
  delay(1000);
}
```

## Objective 4

Create an Arduino Sketch to light up three LEDs in sequence for one second.

![Objective 4 circuit](images/obj4-circuit-a.png)
![Objective 4 circuit running](images/obj4-circuit-b.png)

```cpp
int LED=8;
int LED2=7;
int LED3=2;
void setup()
{
  pinMode(LED, OUTPUT);
  pinMode(LED2, OUTPUT);
  pinMode(LED3, OUTPUT);
}
void loop()
{
  digitalWrite(LED, HIGH);
  delay(1000);
  digitalWrite(LED, LOW);
  delay(1000);
  digitalWrite(LED2, HIGH);
  delay(1000);
  digitalWrite(LED2, LOW);
  delay(1000);
  digitalWrite(LED3, HIGH);
  delay(1000);
  digitalWrite(LED3, LOW);
  delay(1000);
}
```

## Objective 5

Adaptation of a simple 4-bit LED binary counter.

![Objective 5 circuit](images/obj5-circuit-a.png)
![Objective 5 circuit running](images/obj5-circuit-b.png)

```cpp
int LED1 = 8;
int LED2 = 7;
int LED3 = 2;
int LED4 = 4;
void setup()
{
  pinMode(LED1, OUTPUT);
  pinMode(LED2, OUTPUT);
  pinMode(LED3, OUTPUT);
  pinMode(LED4, OUTPUT);
}
void loop()
{
  for (int count = 0; count < 16; count++)
  {
    digitalWrite(LED1, (count >> 0) & 1);
    digitalWrite(LED2, (count >> 1) & 1);
    digitalWrite(LED3, (count >> 2) & 1);
    digitalWrite(LED4, (count >> 3) & 1);
    delay(1000);
  }
}
```
