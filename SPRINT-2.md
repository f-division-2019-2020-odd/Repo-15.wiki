# BUILDING PHASE
## a)SUBSYSTEM NAME:CRUSHING UNIT
## b)FABRICATION PLAN
* This includes a dc motor attached to a rack and pinion and the rack is again attached to a frictionless part containing ball bearing to make a smooth movement.
* a box like compartment is made at the place where the cup is crushed so that the cup doesnt fall out before getting crushed.
## c)INTERACTION ASPECT DETAILS
2.CRUSHING UNIT

|--|INPUT UNIT|DISPENSING AND STORING UNIT|INDICATION UNIT|
|--|--|--|--|
|ENERGY|yes|yes|no|
|MATERIAL|yes|yes|no|
|DATA|no|no|yes|
|SPATIAL|yes|yes|no|

## D)CODE

void setup() 
{
  Serial.begin(9600);
  pinMode(2,OUTPUT);
  pinMode(3,OUTPUT);
}

void loop() 
{
  digitalWrite(2,HIGH);
  digitalWrite(3,LOW);
  delay(6000);


  digitalWrite(2,LOW);
  digitalWrite(3,HIGH);
  delay(6000);
}

## e)IMAGE OF THE BUILT SUBSYSTEM
![](https://github.com/f-division-2019-2020-odd/Repo-15/blob/master/CRUSHINGIMAGE.jpeg?raw=true)

