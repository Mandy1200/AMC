# Experiment 1: Interfacing of LEDs with Arduino Uno | 4. Three LEDs in Sequence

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

[Back to Experiment-1](../README.md)
