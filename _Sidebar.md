###code
/ will hold the delay times for various beats int fastbeat = 0;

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




2.