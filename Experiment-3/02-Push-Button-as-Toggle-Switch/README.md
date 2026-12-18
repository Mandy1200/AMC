# Experiment 3: Digital and Analog Input with Push Buttons | 2. Push Button as Toggle Switch

To utilize the push button as a toggle switch.

![Objective 2 circuit](images/obj2-circuit.png)

```cpp
int pushButtonPin=12;
int redLEDPin=8;
int delayTime=250;
int pushButtonRead;
int LEDState=0;
int buttonOld=1;
int buttonNew;
void setup() {
  Serial.begin(9600);
  pinMode(pushButtonPin,INPUT);
  pinMode(redLEDPin,OUTPUT);
}
void loop() {
  buttonNew=digitalRead(pushButtonPin);
  if(buttonOld==0 && buttonNew==1)
  {
    if(LEDState==0)
    {
      digitalWrite(redLEDPin,HIGH);
      LEDState=1;
    }
    else{
      digitalWrite(redLEDPin,LOW);
      LEDState=0;
    }
  }
  buttonOld=buttonNew;
  delay(delayTime);
}
```

[Back to Experiment-3](../README.md)
