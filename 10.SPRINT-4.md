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

## TESTING PHASE
1.functionality test report:the indication unit has a buzzer and an led for which we had initially planned to use IR Sensor to sense the cups but then we realised that the IR sensor needs more than 1 second to sense the obstacle which might not be great idea for a cup falling under gravity to get sensed and the IR sensor detects the object at a distance of 5.5cm to 6cm and it is so sensitive that it even senses the sunlight sometimes due to these problems we decided not to use IR sensor but rather program it in such a way that it should indicate as soon as it is crushed and we were sucessful in doing so.

2.integration test result:the IR sensor and buzzer are programmed in such a way that it after the cup is crushed the light blinks and then buzzer beeps along with it this is done through the microcontroller arduino mega 2560.

3.performance test result:the indication unit is working absolutely flawless after we made these small changes.
