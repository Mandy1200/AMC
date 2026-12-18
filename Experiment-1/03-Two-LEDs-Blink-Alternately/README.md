# Experiment 1: Interfacing of LEDs with Arduino Uno | 3. Two LEDs Blink Alternately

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

[Back to Experiment-1](../README.md)
