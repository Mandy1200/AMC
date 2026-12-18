# Experiment 3: Digital and Analog Input with Push Buttons | 1. Push Button with Pull Up Pull Down

To understand the concept of pull-up and pull-down resistor and interfacing a push button to control an LED.

![Objective 1 circuit](images/obj1-circuit.png)

```cpp
int LEDPin=8;
int buttonPin=12;
int buttonRead;
int dt=100;
void setup() {
  // put your setup code here, to run once:
  Serial.begin(9600);
  pinMode(LEDPin, OUTPUT);
  pinMode(buttonPin, INPUT);
}
void loop() {
  // put your main code here, to run repeatedly:
  buttonRead=digitalRead(buttonPin);
  Serial.println(buttonRead);
  delay(dt);
  if(buttonRead==1){
    digitalWrite(LEDPin,LOW);
  }
  if(buttonRead==0){
    digitalWrite(LEDPin, HIGH);
  }
}
```

[Back to Experiment-3](../README.md)
