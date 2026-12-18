# Experiment 5: Temperature, Tilt and Soil Moisture Sensors | 3. Tilt Visual Indicator

To build a visual indicator, in which in the upright position, the Green LED is illuminated. If the system is tilted, then the red LED is illuminated.

![Objective 3 circuit](images/obj3-circuit.png)

```cpp
int tiltPin=2;
int tiltVal;
int redPin=7;
int greenPin=6;
void setup()
{
  // put your setup code here, to run once:
  pinMode(tiltPin,INPUT);
  pinMode(redPin,OUTPUT);
  pinMode(greenPin,OUTPUT);
  digitalWrite(tiltPin,HIGH);
  Serial.begin(9600);
}
void loop()
{
  // put your main code here, to run repeatedly:
  tiltVal=digitalRead(tiltPin);
  Serial.println(tiltVal);
  if (tiltVal==0)
  {
    digitalWrite(greenPin,HIGH);
    digitalWrite(redPin,LOW);
  }
  if (tiltVal==1)
  {
    digitalWrite(greenPin,LOW);
    digitalWrite(redPin,HIGH);
  }
}
```

[Back to Experiment-5](../README.md)
