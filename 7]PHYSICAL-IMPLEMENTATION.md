# SPRINT 1

## A] SUBSYSTEM NAME:INSERTION

***

##  B]FABRICATION PLAN

***

##  C]INTERACTION ASPECT DETAILS
|Interactions|Presence(Yes) or Absent(No)|
|------------|---------------------------|
|Energy      |         Yes               |
|Material    |         Yes               |
|Data        |         No                |

***

## D]PROGRAM
* void setup() {
*   // put your setup code here, to run once:
* pinMode(4,OUTPUT);
* pinMode(5,OUTPUT);
* }

* void loop() {
*   // put your main code here, to run repeatedly:
* {
*   digitalWrite(4,LOW);
*   digitalWrite(5,HIGH);
*   delay(5000);
*   digitalWrite(4,LOW);
*   digitalWrite(5,LOW);
*   delay(1000);
* }
* }

***

## E]BUILT SUBSYSTEM IMAGE


***
# SPRINT 2

## A] SUBSYSTEM NAME:GLUING AND FOLDING

***
## B]FABRICATION PLAN
After the insertion of paper the paper moves to gluing section.Gluing on the paper is done by flow of diluted glue which flows under the action of gravity.To stop the glue we have placed the placed the servo motor which rotates 0 to 90 degree after certain delay. Next to gluing section their is a folding mechanism for this we have used foam sheet as a plank and aluminium hollow rod as a connector between  dc motor and plank.After certain delay palnk rotates clockwise for 1 second and stops 1 second. after rotates 1 second anticlock wise and stops.Thus gluing and folding of paper is done.

***
## C]INTERACTION ASPECT DETAILS
|Interactions|Presence(Yes) or Absent(No)|
|------------|---------------------------|
|Energy      |         Yes               |
|Material    |         Yes               |
|Data        |         No                |

***

## D]PROGRAM
* void setup() {
*   // put your setup code here, to run once:
* pinMode(6,OUTPUT);
* pinMode(7,OUTPUT);
* }

* void loop() {
*   // put your main code here, to run repeatedly:
* digitalWrite(6,LOW);
* digitalWrite(7,HIGH);
* delay(1000);
* digitalWrite(6,LOW);
* digitalWrite(7,LOW);
* delay(5000);
* digitalWrite(6,HIGH);
* digitalWrite(7,LOW);
* delay(1000);
* digitalWrite(6,LOW);
* digitalWrite(7,LOW);
* delay(1000);
* }

***

 ## E]BUILT SUBSYSTEM



***
# SPRINT 3
## A] SUBSYSTEM NAME:PUNCHING

***

##  B]FABRICATION PLAN

***

##  C]INTERACTION ASPECT DETAILS
|Interactions|Presence(Yes) or Absent(No)|
|------------|---------------------------|
|Energy      |         Yes               |
|Material    |         Yes               |
|Data        |         No                |

***
## D]PROGRAM
* void setup() {
*   // put your setup code here, to run once:
* pinMode(8,OUTPUT);
* pinMode(9,OUTPUT);
* }

* void loop() {
*   // put your main code here, to run repeatedly:
* digitalWrite(8,LOW); 
*   digitalWrite(9,HIGH);
*   delay(4000);
*   digitalWrite(8,LOW);
*   digitalWrite(9,LOW);
*   delay(1000);
*   digitalWrite(8,HIGH);
*   digitalWrite(9,LOW);
*   delay(4000);
*   digitalWrite(8,LOW);
*   digitalWrite(9,LOW);
*   delay(10000);
* }

***
## E]BUILT SUBSYSTEM

***
# SPRINT 4

## A] SUBSYSTEM NAME:DESPENSION

***

##  B]FABRICATION PLAN

***

##  C]INTERACTION ASPECT DETAILS
|Interactions|Presence(Yes) or Absent(No)|
|------------|---------------------------|
|Energy      |         Yes               |
|Material    |         Yes               |
|Data        |         No                |

***

## D]PROGRAM
* void setup() {
*   // put your setup code here, to run once:
* pinMode(10,OUTPUT);
* pinMode(11,OUTPUT);
* }

* void loop() {
*   // put your main code here, to run repeatedly:
* {
*   digitalWrite(10,LOW);
*   digitalWrite(11,HIGH);
*   delay(5000);
*   digitalWrite(10,LOW);
*   digitalWrite(11,LOW);
*   delay(10000);
* }
* }

***