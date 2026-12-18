# Experiment 3: Digital and Analog Input with Push Buttons | 4. Mini Piano with Buzzer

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

[Back to Experiment-3](../README.md)
