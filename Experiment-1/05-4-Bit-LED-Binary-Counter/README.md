# Experiment 1: Interfacing of LEDs with Arduino Uno | 5. 4 Bit LED Binary Counter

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

[Back to Experiment-1](../README.md)
