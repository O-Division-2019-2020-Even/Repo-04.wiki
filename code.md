### code 1:
// will hold the delay times for various beats int fastbeat = 0;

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


### code 2:
int striketime = 100; // striketime must be less than 190 for this beat to work properly int fastbeat = 0;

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

