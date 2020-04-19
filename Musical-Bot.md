# 1.Problem Definition
**Need Statement:**  For an upcoming event in KLE TECH, there is a need for a robot which can play musical instruments to entertain the audience.
## 1.1 Questions and Answers
|Questions|Answers|Objective/Functions/Constraints|
|---------|-------|-------------------------------|
|1. Which type of instrument do you want the machine to play?|Drums.|Objective|
|2. What should be the dimensions of the machine?|1.5 to 2 feet in length breadth and height.|Constraint|
|3. What else do you want the machine to do?|It should repeat the tune until it is switched off|Function|
|4. How do you want to on/off the machine?|It should have a switch to on/off|Function|
|5. What is your budget?|Not more than Rs.4000|Constraint|
|6. What must be the weight of the machine?|Less than 5 kg|Constraint|
|7. How many types of tune do you want the machine to play?|It should play 1 or 2 tunes|Constraint|
|8. Do you want the machine to be portable or fixed?|It should be portable|Objective|
## 1.2 Basic survey and requirements
|Observation from the survey|Requirements|
|---------------------------|------------|
|1. Weight of the machine|It should be easy to carry and portable|
|2.Cost|The budget of the machine should be minimum|
|3.No of tunes to be played|The machine should play 1 or 2 tunes|
|4.Materials to be used|The materials to be used must be light weight and smooth|
## 1.3 Identifying client's objectives
|Sl.no|Objectives|
|-----|----------|
|1|Semi automatic robot|
|2|Portable|
|3|User friendly|
|4|Play tunes using drums|
|5|Quick movement of arms to play melodious tunes|

**Problem definition version 1.1:-** Design a semi automatic musical bot, which uses drums to play the tunes. It should be portable and user friendly.
## 1.4 Identify constraints
|Sl. no|Constraints|
|------|-----------|
|1|Must weigh less than 5 kg's|
|2|Budget of the machine should be less than Rs.4000|
|3|Dimensions should be around 1.5 to 2 feet in length,breadth and height|
|4|It should play 1 or 2 tunes| 

**Problem definition version 1.2:-** Design a semi automatic musical bot, which uses drums to play the tunes. It should be portable and user friendly. Machine must weigh less than 5 kg's and its dimensions should be around 1.5 to 2 feet.It should play 1 or 2 tunes and the budget to build the machine should be less than Rs.4000.

## Establish functions
|Sl. no|Functions|
|------|---------| 
|1|It should keep repeating the tunes until it is switched off|
|2|It should have a on/off switch|
|3|It should move sticks according to tunes|
|4|It should have a steady base|

**Problem definition version 1.3:-** Design a semi automatic musical bot, which uses drums to play the tunes. It should be portable and user friendly. Machine must weigh less than 5 kg's and its dimensions should be around 1.5 to 2 feet.It should play 1 or 2 tunes and the budget to build the machine should be less than Rs.4000.The machine should keep repeating the tune until the user switches it off and it should have an on/off switch.

# 2. Conceptual Design and Product Architecture
## Establishing Functions
|Sl. no|Functions|
|------|---------|
|1|It should have a button for on and off|
|2|It should sense weather the instrument is placed in the correct position|
|3|It should have a steady and stationary base|
|4|Hold drum sticks firmly|
|5|Arms must align with position of the drums|
|6|Must have stable arm joints|
|7|Must maintain a steady beat in the song|
|8|Must repeat the tunes|
|9|Movement of arms must be smooth and in controlled manner so that it doesn't disturb elasticity of the spring|

## 2.2 Function tree
![Function Tree](https://github.com/O-Division-2019-2020-Even/Repo-04/blob/master/Screenshot%20(11).png?raw=true)

## 2.3 Functional Clustering
![Function Clustering](https://github.com/O-Division-2019-2020-Even/Repo-04/blob/master/Screenshot%20(12).png?raw=true)

### 2.3.1 Sub systems identified
1. Arm movement unit
2. Indicating unit
3. Casing

## 2.4 Establishing means-Morphological Chart
![Morphological Chart](https://github.com/O-Division-2019-2020-Even/Repo-04/blob/master/Morph%20chart.PNG?raw=true)
## 2.5 Concept Generation

### 2.5.1 Concept 1
![Concept 1](https://github.com/O-Division-2019-2020-Even/Repo-04/blob/master/WhatsApp%20Image%202020-02-04%20at%2011.13.20%20PM.jpeg?raw=true)

### 2.5.2 Concept 2
![Concept 2](https://github.com/O-Division-2019-2020-Even/Repo-04/blob/master/WhatsApp%20Image%202020-02-04%20at%2011.12.35%20PM.jpeg?raw=true)

### 2.5.3 Concept 3
![image](https://user-images.githubusercontent.com/59999251/73901126-d94ae280-48b7-11ea-9933-4464e805249b.png)

### 2.5.4 Concept 4
![image](https://user-images.githubusercontent.com/59999251/73901413-b5d46780-48b8-11ea-9658-0bdbbc5c66d0.png)

## 2.6 Concept Selection
### 2.6.1 Weightage to objective

|Sl.no| Objectives|Weightages|
|-----|-----------|----------|
|1|Semi Automatic|8|
|2|Portability|7|
|3|User friendly|6|
|4|Play tunes using drums|9|
|5|Two armed robot|5|

### 2.6.2 Pugh Chart
|Objectives|Concept 1|Concept 2|Concept 3|Concept 4|
|----------|---------|---------|---------|---------|
|Semi Automatic|Datum|++|-|+|
|Portability|Datum|-|+|-|
|User Friendly|Datum|++|-|+|
|Play tunes using drums|Datum|0|0|0|
|Two armed robot|Datum|++|-|+|
|+ score|0|38|7|14|
|- score|0|7|19|12|
|Total|0|31|-12|2|

### 2.6.3 Justification
|Concepts|Objectives|Score given|Justification|
|--------|----------|-----------|-------------|
|Concept 1||||
||Semiautomatic|0|It is taken as datum|
||Portability|0|It is taken as datum|
||User friendly|0|It is taken as datum|
||Play tunes using drums|0|It is taken as datum|
||Two armed robot|0|It is taken as datum|
|Concept 2||||
||Semiautomatic|16|It does not require much user input|
||Portability|-7|It requires more precise placement for portability|
||User friendly|12|Drums can be drummed with it easily|
||Play tunes using drums|0|It plays the tunes using drums|
||Two armed robot|0|It has two arm like sticks which beats the drums|
|Concept 3||||
||Semi automatic|-8|It requires some user input|
||Portability|7|It is easily portable|
||User friendly|-6|The placement of the drums plays a major role to play|
||Play tunes using drums|0|It plays the tunes using drums|
||Two armed robot|-5|It is just a single armed robot|
|Concept 4||||
||Semi automatic|8|It does not require much of user input|
||Portability|-7|It is not easy to carry|
||User friendly|6|It is easy to use and has no problem with placement of drums|
||Play tunes using drums|0|It plays the tunes using drums|
||Two armed robot|5|Since it has two arm like sticks to beat the drums|

### 2.6.4 Selected Design
![Concept 2](https://github.com/O-Division-2019-2020-Even/Repo-04/blob/master/WhatsApp%20Image%202020-02-04%20at%2011.12.35%20PM.jpeg?raw=true)

### 3 Circuit diagram:
![](https://github.com/O-Division-2019-2020-Even/Repo-04/blob/master/circuit.jpeg)

### Flowchart
![](https://github.com/O-Division-2019-2020-Even/Repo-04/blob/master/flow%20chart.jpeg)







### code.
// will hold the delay times for various beats
int fastbeat = 0;

int beat = 0;

int slowbeat = 0;

// Software by Ponytrap / Quentin and Hilary Thomas-Oliver

void setup() {

pinMode(7, OUTPUT); // set the output pins

pinMode(8, OUTPUT); // make sure these pin numbers match your wiring

// set the delay times

fastbeat = 150 - striketime;

beat = 300 - striketime;

slowbeat = 600 - striketime;

}

void loop() {

digitalWrite(7, HIGH);

delay(striketime);

digitalWrite(7, LOW);

delay(fastbeat);

digitalWrite(8, HIGH);

delay(striketime);

digitalWrite(8, LOW);

delay(fastbeat);

digitalWrite(7, HIGH);

delay(striketime);

digitalWrite(7, LOW);

delay(beat);

digitalWrite(8, HIGH);

delay(striketime);

digitalWrite(8, LOW);

delay(fastbeat);

digitalWrite(7, HIGH);

delay(striketime);

digitalWrite(7, LOW);

delay(fastbeat);

digitalWrite(8, HIGH);

delay(striketime);

digitalWrite(8, LOW);

delay(beat);

digitalWrite(7, HIGH);

delay(striketime);

digitalWrite(7, LOW);

delay(fastbeat);

digitalWrite(8, HIGH);

delay(striketime);

digitalWrite(8, LOW);

delay(fastbeat);


digitalWrite(7, HIGH);

delay(striketime);

digitalWrite(7, LOW);

delay(beat);

digitalWrite(8, HIGH);

delay(striketime);

digitalWrite(8, LOW);

delay(beat);

digitalWrite(7, HIGH);

delay(striketime);

digitalWrite(7, LOW);

delay(slowbeat);

}


 
2]  BEAT NAME=FIX NO ONE

int striketime = 100; // striketime must be less than 190 for this beat to work properly
int fastbeat = 0;

int beat = 0;


int slowbeat = 0;


// Software by Ponytrap / Quentin and Hilary Thomas-Oliver

void setup() {

pinMode(7, OUTPUT);

pinMode(8, OUTPUT);

fastbeat = 190 - striketime;

beat = 380 - striketime;

slowbeat = 570 - striketime;

}

void loop() {

digitalWrite(7, HIGH);

delay(striketime);

digitalWrite(7, LOW);


delay(fastbeat);

digitalWrite(8, HIGH);

delay(striketime);

digitalWrite(8, LOW);

delay(fastbeat);

digitalWrite(7, HIGH);

delay(striketime);

digitalWrite(7, LOW);

delay(slowbeat);

digitalWrite(8, HIGH);

delay(striketime);

digitalWrite(8, LOW);

delay(beat);

digitalWrite(7, HIGH);

delay(striketime);

digitalWrite(7, LOW);

delay(fastbeat);

digitalWrite(8, HIGH);

delay(striketime);

digitalWrite(8, LOW);

delay(beat);

digitalWrite(7, HIGH);

delay(striketime);

digitalWrite(7, LOW);

delay(beat);

digitalWrite(8, HIGH);

delay(striketime);

digitalWrite(8, LOW);

delay(beat);

digitalWrite(7, HIGH);

delay(striketime);

digitalWrite(7, LOW);

delay(beat);

}
 