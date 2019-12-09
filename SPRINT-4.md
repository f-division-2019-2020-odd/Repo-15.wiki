# BUILDING PHASE
## a)SUBSYSTEM NAME:INDICATION UNIT
## b)FABRICATION PLAN
* this includes a LED which is made to blink and a buzzer which is made to beep after the cup is crushed as an indication for the user.
* this is process is controlled by arduino.

## C)INTERACTION ASPECT DETAILS

4.INDICATION UNIT

|--|INPUT UNIT|DISPENSING AND STORING UNIT|CRUSHING UNIT|
|--|--|--|--|
|ENERGY|no|no|no|
|MATERIAL|no|no|no|
|DATA|yes|yes|yes|
|SPATIAL|no|no|no|

## d)code

int buzzer = 8;

void setup() {

  // put your setup code here, to run once:

pinMode(10,OUTPUT);

  Serial.begin(9600);

}

void loop()

{

digitalWrite(10,HIGH);

  delay(1000);

  tone(buzzer, 450);

  delay(500);

  noTone(buzzer);

  digitalWrite(10,LOW);

  delay(1000);

}
