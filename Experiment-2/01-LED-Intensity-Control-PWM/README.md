# Experiment 2: Interfacing of LEDs with Arduino Uno | 1. LED Intensity Control PWM

Create an Arduino Sketch to control the intensity of one or more LEDs.

## 1a. Low to high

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

## 1b. High to low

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

[Back to Experiment-2](../README.md)
