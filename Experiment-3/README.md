# Experiment 3: Digital and Analog Input with Push Buttons

**Aim:** Working with Digital and analog Input and Implementation of LED circuits using push buttons.

## Objective 1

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

## Objective 2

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

## Objective 3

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

## Objective 4

Implementation of a mini piano using push buttons and Buzzer.

![Objective 4 circuit](images/obj4-circuit.png)

```cpp
int cPin=9 , dPin=8 , ePin=7 , fPin=6 , gPin=5 , aPin=4 ;
int duration = 200;

void setup() {
  pinMode(13 , OUTPUT);
  pinMode(cPin , INPUT_PULLUP);
  pinMode(dPin , INPUT_PULLUP);
  pinMode(ePin , INPUT_PULLUP);
  pinMode(fPin , INPUT_PULLUP);
  pinMode(gPin , INPUT_PULLUP);
  pinMode(aPin , INPUT_PULLUP);
}

void loop() {
  if(digitalRead(cPin)==LOW){
    tone(13,261,duration); // C
    delay(600);
  }
  if(digitalRead(dPin)==LOW){
    tone(13,293,duration); // D
    delay(600);
  }
  if(digitalRead(ePin)==LOW){
    tone(13,329,duration); // E
    delay(600);
  }
  if(digitalRead(fPin)==LOW){
    tone(13,349,duration); // F
    delay(600);
  }
  if(digitalRead(gPin)==LOW){
    tone(13,392,duration); // G
    delay(600);
  }
  if(digitalRead(aPin)==LOW){
    tone(13,440,duration); // A
    delay(600);
  }
}
```
