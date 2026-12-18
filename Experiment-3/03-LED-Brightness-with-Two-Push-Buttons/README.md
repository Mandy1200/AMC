# Experiment 3: Digital and Analog Input with Push Buttons | 3. LED Brightness with Two Push Buttons

To control the variation in brightness in LED by using two push buttons (increment in the brightness through one push button and decrement the brightness through other push button).

![Objective 3 circuit](images/obj3-circuit.png)

```cpp
int pushButtonPin1=12;
int pushButtonPin2=11;
int redLEDPin=3;
int buzzPin=2;
int buttonRead1;
int buttonRead2;
int LEDBright=0;
int delayTime=500;
void setup() {
  pinMode(pushButtonPin1,INPUT);
  pinMode(pushButtonPin2,INPUT);
  pinMode(redLEDPin,OUTPUT);
  pinMode(buzzPin,OUTPUT);
  Serial.begin(9600);
}
void loop() {
  buttonRead1=digitalRead(pushButtonPin1);
  buttonRead2=digitalRead(pushButtonPin2);
  Serial.print("Button 1 = ");
  Serial.print(buttonRead1);
  Serial.print(" , ");
  Serial.print("Button 2 = ");
  Serial.println(buttonRead2);
  delay(delayTime);
  if(buttonRead1==0)
  {
    LEDBright=LEDBright+5;
  }
  if(buttonRead2==0)
  {
    LEDBright=LEDBright-5;
  }
  Serial.println(LEDBright);
  if(LEDBright>255)
  {
    LEDBright=255;
    digitalWrite(buzzPin,HIGH);
    delay(delayTime);
    digitalWrite(buzzPin,LOW);
    Serial.println(" Buzz is ON");
  }
  if(LEDBright<0)
  {
    LEDBright=0;
    digitalWrite(buzzPin,HIGH);
    delay(delayTime);
    digitalWrite(buzzPin,LOW);
    Serial.println(" Buzz is OFF");
  }
  analogWrite(redLEDPin,LEDBright);
}
```

[Back to Experiment-3](../README.md)
