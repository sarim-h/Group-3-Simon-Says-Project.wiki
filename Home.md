## Welcome to our guide to building a Simon Says game using an Arduino UNO board!

**Introduction:**

Our group designed a Simon Says game using an Arduino UNO board. Simon says is a game that generates random sequences of lights and tones and asks the user to repeat them in the order displayed. If the user gets the sequence right, the game progressively gets more difficult. If the user gets the order wrong, they fail and the game ends.

**Summary of how the game works:**

The circuit we built utilizes 3 different colored LEDs (red, green, blue) and their corresponding buttons as well as a buzzer for the tones. The sequence starts with 1 random LED turning on and its corresponding tone. The user presses the correct button for the LED then the sequence is incremented by one and it continues. Once the user gets the input wrong, all 3 LED lights flash a few times and a buzzer tone is played to indicate failure.

***

**Parts list:**

![](https://i.imgur.com/DlAbhBx.png?1)

***

**Code:**

You can find this code in the Code section but we just added a copy of it here as well.

```C
const int buttonPinR = 4; //button for the red led on pin 4
const int ledPinR =  13; //red led on pin 13
const int buttonPinG = 3; //button for the red led on pin 3
const int ledPinG =  12; //green led on pin 12
const int buttonPinB = 2; //button for the red led on pin 2
const int ledPinB =  11; //blue led on pin 11
const int buzzer = 9; //buzzer on pin 9
int rnd = -1;
int i, j;
const int max = 20; //the max dificulty for the simon says game

int buttonStateR = 0;
int buttonStateG = 0;
int buttonStateB = 0;

void setup() {
  pinMode(ledPinR, OUTPUT);
  pinMode(buttonPinR, INPUT);
  pinMode(ledPinG, OUTPUT);
  pinMode(buttonPinG, INPUT);
  pinMode(ledPinB, OUTPUT);
  pinMode(buttonPinB, INPUT);
  pinMode(buzzer, OUTPUT);
  Serial.begin(9600); //in case we wanted to debug with serial output which we did use
  randomSeed(analogRead(0)); //initialize the random number generator
}

void loop() {
  for (i = 0; i < max; i++) { //outer loop for simon says dificulty
    int rngArr[i];
    for (j = 0; j < i; j++) { //show the user the sequence they need to follow
      rnd = random(3);
      if (rnd == 0)
        red();
      if (rnd == 1)
        green();
      if (rnd == 2)
        blue();
      rngArr[j] = rnd; //keep the sequence in an array for reference
      //Serial.println(rnd);
    }

    for (j = 0; j < i; j++) {
      //Code below is for user input

      int currInput = -1;

      buttonStateR = digitalRead(buttonPinR);
      buttonStateG = digitalRead(buttonPinG);
      buttonStateB = digitalRead(buttonPinB);

      while ( digitalRead(buttonPinR) == LOW && digitalRead(buttonPinG) == LOW
              && digitalRead(buttonPinB) == LOW )//while we wait for the user to input something
        delay(20);//debounce

      while (digitalRead(buttonPinR) == HIGH) {
        digitalWrite(ledPinR, HIGH);
        tone(buzzer, 100);
        currInput = 0;
      }
      digitalWrite(ledPinR, LOW);
      noTone(buzzer);

      while (digitalRead(buttonPinG) == HIGH) {
        digitalWrite(ledPinG, HIGH);
        tone(buzzer, 250);
        currInput = 1;
      }
      digitalWrite(ledPinG, LOW);
      noTone(buzzer);

      while (digitalRead(buttonPinB) == HIGH) {
        digitalWrite(ledPinB, HIGH);
        tone(buzzer, 500);
        currInput = 2;
      }
      digitalWrite(ledPinB, LOW);
      noTone(buzzer);

      if (currInput != rngArr[j]) { //if the user enters an incorrect input it goes into a fail sequence
        fail();
      }
    }// inner for
    delay(500); //wait in between trials
  } // outer for
}//loop

/*Simple functions that make the leds and corresponding sounds go off
they are only used for showing the user the sequence 
*/
int red() {
  digitalWrite(ledPinR, HIGH);
  tone(buzzer, 100); // Send 100Hz sound signal...
  delay(750);        // ...for .75 sec
  noTone(buzzer);     // Stop sound
  digitalWrite(ledPinR, LOW);
  delay(750);        // wait
  return 0;
}

int green() {
  digitalWrite(ledPinG, HIGH);
  tone(buzzer, 250); // Send 250Hz sound signal...
  delay(750);        // ...for .75 sec
  noTone(buzzer);     // Stop sound
  digitalWrite(ledPinG, LOW);
  delay(750);        // wait
  return 1;
}

int blue() {
  digitalWrite(ledPinB, HIGH);
  tone(buzzer, 500); // Send 500Hz sound signal...
  delay(750);        // ...for .75 sec
  noTone(buzzer);     // Stop sound
  digitalWrite(ledPinB, LOW);
  delay(750);        // wait
  return 2;
}

//function that is called when the user enters an incorrect input
void fail() {
  digitalWrite(ledPinB, HIGH);
  digitalWrite(ledPinG, HIGH);
  digitalWrite(ledPinR, HIGH);
  tone(buzzer, 1500); // Send 1.5KHz sound signal
  delay(350);
  digitalWrite(ledPinB, LOW);
  digitalWrite(ledPinG, LOW);
  digitalWrite(ledPinR, LOW);
  delay(350);
  digitalWrite(ledPinB, HIGH);
  digitalWrite(ledPinG, HIGH);
  digitalWrite(ledPinR, HIGH);
  delay(350);
  digitalWrite(ledPinB, LOW);
  digitalWrite(ledPinG, LOW);
  digitalWrite(ledPinR, LOW);
  delay(350);
  digitalWrite(ledPinB, HIGH);
  digitalWrite(ledPinG, HIGH);
  digitalWrite(ledPinR, HIGH);
  delay(350);
  digitalWrite(ledPinB, LOW);
  digitalWrite(ledPinG, LOW);
  digitalWrite(ledPinR, LOW);
  noTone(buzzer);
  delay(350);
  exit(0);

}
```

***

**Final Simon Says Schematic:**

This is a schematic of the final circuit we had for the Arduino-based Simon Says game.

![](https://i.imgur.com/zx2cYi1.png)

***

**TinkerCAD screenshots and instructions:**

Before we built our Simon Says Arduino game, we ran simulations on the TinkerCAD website first. You can build your own circuits and simulate them here: [TinkerCAD](https://www.tinkercad.com)

Now we'll show you how to build the circuit step by step. First, we'll start off with just a simple LED and button setup. As you can see, the LEDs will be using the 330 ohm resistors whereas the buttons will be using the 10K ones. Just ground them and get power from the 5V as shown. You can test your setup by running a simple LED and button code.

![](https://i.imgur.com/Rf6iROC.png)


Now that you have that part working, add the remaining LEDs and buttons to the circuit as well. We color-coded the wires for your convenience so that you can see which components the wires correspond to. The LED and their buttons have the same color as them, the brown represents ground and black is for power. You can move the components around as you wish on your breadboard as long as they are connected properly. You don't need to use the same pins we did either -- just remember to change that part in the code if you do.

![](https://i.imgur.com/lVilv2Q.png)


Last thing you need to do is add the Piezo buzzer (wires color-coded pink). Like I said before, you can choose to have different pins for it as long as you connect it properly. You can build a simple circuit with just the buzzer to test if it works or not first. Just have it connected to a pin and ground it, then write code for it to produce some tone. We tested each component we had before implementing the final version of the game. That's how our circuit looked but you can design it differently if you want as long as you make the right connections for the components. Now all you have to do is upload the code to your Arduino from the Sketch IDE and you're good to go!

![](https://i.imgur.com/pycmP01.png)

***

**Issues/Conclusion:**

For the project we started with a model that was made and ran perfectly on TinkerCAD. The circuitry was then built on the physical Arduino. The code was put into the sketch IDE, but there were many errors that resulted from the code compiling. The code was changed many times and so was the circuitry due to undefined behavior from the Arduino. The way to fix the errors was to create a whole new file and copy and paste the code over to it. For most cases this solved the issues. At this point the past code we used and edits had become a bit hard to track.

Seeing that the code worked on TinkerCAD we decided to go back to the original design and code and start fresh with a new file for the code. For some reason this decided to work.
