Syst​​​em States
​

What states does the system need to have? To figure this out, let's put the input and output states into a table.  

 

The nRF52 microcontroller is going to read the state (ON or OFF) of the four switches on a "joyswitch" (an arcade-style joystick that has 8 possible positions around a center all-OFF position). We're going to name the switches "North", "South", "East", and "West". Let's call the positions: N, NW, W, SW, S, SE, E, NE.  



Then, for outputs (valve solenoids), Robin has provided a "fingering" chart for the 3 valves. 

 

Each of the valve combinations in the chart can be used to play more than one note, thanks to the amazing Physics of Brass instrument harmonics and skilled lip buzzing and lip placements ("embouchure").  
 

https://www.northernbeachesbrass.com/fingering​




We could use a bunch of if...then or switch...case statements to control the output states, but there is a better way to do it. For future-proofing and re-use in other projects (might use capacitive touch or other types of switches where all 16 combinations of 4 switches are possible), I'd rather do it as a 2D action array. The array will have 16 rows, and 3 columns (for the 3 valve solenoids). The index into the array will be a number that we calculate from the 4 switch inputs (each switch can be 1 for ON or 0 for OFF): 
 

index = (North*8)+(East*4)+(West*2)+(South) 

 


 

​NOTES 
 

joy

switch 

North 
 

East 
 

West 
 

South 
 

index  

Valve  
1 
 

Valve  
2 
 

Valve  
3 
 

Bb, F, Bb, D#, F, Ab, Bb 
 

center 

0 

0 

0 

0 

0 

0 

0 

0 

Ab, Eb, Ab, C, Eb, F#, Ab 
 

N 

1 

0 

0 

0 

8 

1 

0 

0 

A#, E#, A#, Db, E#,G, A# 
 

NE 

1 

1 

0 

0 

12 

0 

1 

0 

not used 
 

E 

0 

1 

0 

0 

4 

x0 

x0 

x0 

F#, Db, F#, Bb, Db, E#, F# 
 

SE 

0 

1 

0 

1 

5 

0 
 

1 

1 

F, C, F, A#, C, Gb, F 
 

S 

0 

0 

0 
 

1 
 

1 

1 

0 

1 

E, B#, E, Ab, B, D, E 
 

SW 

0 

0 

1 

1 

3 

1 

1 

1 

not used 
 

W 

0 

0 

1 
 

0 

2 

x0 

x0 

x0 

G, D#, G, B#, D#, F, G 
 

NW 

1 

0 

1 

0 

10 

1 

1 

0 

NA 
 

  

0  

1 

1 

0 

6  

0 

0 

0 

NA 
 

  

0 

1 

1 

1 

7  

0 

0 

0 

NA 
 

  

1 

0 

0 

1 

9 

0 

0 

0 

NA 

  

1  

0 

1 

1  

11  

0 

0 

0 

NA 
 

  

1 

1 

0  

1 

13 

0 

0 

0 

NA 

  

1 

1 

1 

0 

14 

0 

0 

0 

NA 

  

1 

1 

1 

1 

15 

0 

0 

0 


 
 

So, after we put our index in order, the Action Array looks like this (unused input states default to all solenoids OFF): 
 

boolean statetable[INPUTSTATES][VALVES] = { 
    { 0, 0, 0 }, 
    { 1, 0, 1 }, 
    { 0, 0, 0 }, 
    { 1, 1, 1 }, 
    { 0, 0, 0 }, 
    { 0, 1, 1 }, 
    { 0, 0, 0 }, 
    { 0, 0, 0 }, 
    { 1, 0, 0 }, 
    { 0, 0, 0 }, 
    { 1, 1, 0 }, 
    { 0, 0, 0 }, 
    { 0, 1, 0 }, 
    { 0, 0, 0 }, 
    { 0, 0, 0 }, 
    { 0, 0, 0 } 
   }; 

 
 


 

PWM frequency 

 

https://github.com/adafruit/Adafruit_nRF52_Arduino 
 

The Feather nRF52 can do fast hardware PWM on any of its GPIO pins. It has 2 timers: HwPWM0 and HwPWM1. Each timer can run up to 4 PWM outputs.  
 

https://github.com/adafruit/Adafruit_nRF52_Arduino/blob/master/libraries/Bluefruit52Lib/examples/Hardware/hwpwm/hwpwm.ino 
 

We set the PWM frequency to 15.625 kHz by using: 
 

HwPWM0.setResolution(10) 
 

HwPWM0.setClockDiv(PWM_PRESCALER_PRESCALER_DIV_1); // freq = 16Mhz 
 

This is high enough frequency that the solenoids don't cause an audible buzz or whine. 
 

Code


 Here's the Arduino code for the nRF52:




/*************************************************** 

Joystick-Adapted Euphonium 
uses the Adafruit Feather nRF52 board designed by Limor Fried (Ladyada) for Adafruit Industries 
  
  1) reads digital inputs at pins A0, A1, A2, A3 (joystick switches "North, East, West, South")
  2) maps to output state using hardware PWM on port pins 7, 11, 27
  which control MOSFET drivers for solenoids on euphonium valves "1", "2" and "3"

  no switch debounce (doesn't seem to be needed)
  
 coded by John Gale in 2019

 ****************************************************/
#include <Arduino.h>

#define VALVES 3
#define SWITCHES 4
#define INPUTSTATES 16

#define FULLPOWER 1023
#define PUSHPOWER 1023 // 
#define HOLDPOWER 600 // 
#define FREQUENCY 15625 // Hz
#define STARTHOLD 160 // ms

bool statetable[INPUTSTATES][VALVES] = {
    { 0, 0, 0 },
    { 1, 0, 1 },
    { 0, 0, 0 },
    { 1, 1, 1 },
    { 0, 0, 0 },
    { 0, 1, 1 },
    { 0, 0, 0 },
    { 0, 0, 0 },
    { 1, 0, 0 },
    { 0, 0, 0 },
    { 1, 1, 0 },
    { 0, 0, 0 },
    { 0, 1, 0 },
    { 0, 0, 0 },
    { 0, 0, 0 },
    { 0, 0, 0 }
   };

unsigned long first_millis[3] = {0, 0, 0};
// using port pins 7, 11, 27 for PWM outputs 0, 1, 2
int pwmch[3] = {7, 11, 27};
bool pwmch_state[3] = {false, false, false};

int A0North = 0;
int A1East  = 0;
int A2West  = 0;
int A3South = 0;
int statetableindex = 0;

 
void setup() {

  Serial.begin(9600);
  
  // set pins A0, A1, A2, A3 to be digital inputs with a pullup
  pinMode(A0, INPUT_PULLUP); // North
  pinMode(A1, INPUT_PULLUP); // East
  pinMode(A2, INPUT_PULLUP); // West
  pinMode(A3, INPUT_PULLUP); // South

  // Add port pins 7, 11, 27 to PWM0
  HwPWM0.addPin(  7 );
  HwPWM0.addPin( 11 );
  HwPWM0.addPin( 27 );
  
  HwPWM0.begin();
  HwPWM0.setResolution(10); // for max value 1023 with PWM freq 15.625 kHz
  HwPWM0.setClockDiv(PWM_PRESCALER_PRESCALER_DIV_1); // 16 MHz
  
  delay(100);  // give it a little time to combobulate itself 

}


void loop() {

  // read the inputs
  A0North = !digitalRead(A0);
  A1East  = !digitalRead(A1);
  A2West  = !digitalRead(A2);
  A3South = !digitalRead(A3);

  statetableindex = (A0North * 8) + (A1East * 4) + (A2West * 2) + A3South;
  Serial.print(statetableindex);
  Serial.print(" ");
  
  for (int i=0; i<VALVES; i++) {
    if (statetable[statetableindex][i]) { 
      if (!pwmch_state[i]) {
        pwmch_state[i] = true;
        first_millis[i] = millis();
          
          // Serial.print(" ");
          // Serial.print(i);
          // Serial.print(" ");
          // Serial.println(first_millis[i]);          
      }
      
      if (millis() < first_millis[i]+STARTHOLD) {
        // full on 
        HwPWM0.writePin(pwmch[i], PUSHPOWER, false);
      }
      else {
        // hold on
        HwPWM0.writePin(pwmch[i], HOLDPOWER, false); 
      }
    }
    else {
      pwmch_state[i] = false;
      // full off
      HwPWM0.writePin(pwmch[i], 0, false);
      
    }
  }
 
}



nRF52 Feather Pinout


microcontrollers_Feather_NRF52_Pinout_v1.2-1.png



The nRF52 Feather board controls 3 MOSFET boards, which do the high-current switching to drive the solenoids. We're using this board:

    https://github.com/technerdchris/boards/tree/master/D4184


  ​
Test
 
Visual Inspection 

Check for boards and wires.

 
 

Low Voltage Tests 

Disconnect the DeWalt 20V battery. 
Verify the jumper wires from joystick input connector to microcontroller, and microcontroller to solenoid driver boards. The colors on the "Fritzing" diagram image may not be right, so count pin positions carefully. 
Connect the joystick and the 5V USB power bank, and switch on the 5V USB power bank. 
Move the joystick through the 8 positions and verify that the 3 solenoid driver LEDs are lighting up appropriately. Each one should light up brightest when first activated, and then (after 1/10 second) dim down a little bit. 
Verify that the fan is on.
 
 

Solenoid Diodes 

Disconnect all 3 solenoid red/black cables from control box XT60 connectors. (always pull on the connector shell, not the wire) 
Verify:  
red wire of the diode connects to the red wire of the solenoid  (the one that goes to the red wire of the XT60 connector of the solenoid red/black cable, which is also the most square end of the connector). 
black wire of the diode connects to the black wire of the solenoid red/black cable.  
Disconnect one side of Valve 1 solenoid diode. 
Using the "diode test" setting on your multimeter, connect the meter across the diode, and check the reading in both directions across the diode. On my meter, it is "open" when the meter red/black wires connect to diode red/black, and 0.283 when the meter red/black wires connect to diode black/red. 
Reconnect the Valve 1 solenoid diode. 
Repeat steps 2.1 - 2.5 for Valve 2 and Valve 3.
 
 Solenoids

 

Reconnect all 3 solenoid red/black cables to the control box XT60 connectors.
Using the "ohms"(resistance) setting at the lowest range on your meter, measure resistance at the "Vout" side of each of the 3 solenoid driver boards. It should read about 1.5 ohms. 
Disconnect all 3 solenoid red/black cables from the control box. 
 
 

High Voltage Wiring

 

Using the "ohms"(resistance) setting at the highest range on your meter, measure resistance at the XT60 battery input connector on the control box. This will check for any accidental short circuits between red and black in the internal high voltage wiring, or at the Vin screw terminals on the solenoid driver boards, or internally in a damaged solenoid driver board. It should read "open" (infinite resistance). On my meter, on the highest range, it read about a megaohm (1,000,000 ohms!) which is OK. 
 

Don't connect the DeWalt 20V battery to the controller box yet. Switch the battery on, and using the "DC voltage" setting on your meter, measure the voltage at the XT60 connector of the battery. It should be about 20V. Switch the battery off. 

OK, now is the first possible explodey step. 

Connect the DeWalt 20V battery to the control box XT60 connector. 

Switch the battery on. 

Still there? Good. 

Using the "DC voltage" setting on your meter, measure the voltage at the "Vin" side of each of the 3 solenoid driver boards. It should be 20V. 
 

For each of the 3 solenoid driver boards: 
 

Using the "DC voltage" setting on your meter, measure the voltage at the "Vout" side. It should be 0V. 

Move the joystick to a position that lights up the LED on the solenoid driver board. The voltage should jump to 20V for about 1/10 second (maybe too fast to see on the meter), and then settle to about 12V. 



Time to connect the solenoids (also this is the second possible explodey step): 

Switch off DeWalt 20V battery. 

Connect Valve 1 solenoid red/black cable to the control box Valve 1 XT60 connector. 

Switch on DeWalt 20V battery. 

Move the joystick to a position that lights up the LED on the solenoid driver board. and hold for about 6 seconds. The solenoid should pull in fast, and then hold. 
 

Still there? Good. 

Switch off DeWalt 20V battery. 

Touch the solenoid, the solenoid diode, and the heat sinks on the solenoid driver board. They should be close to room temperature, maybe slightly warmer. 

Repeat substeps 2-7 

 
 

Page Break
 

If we got this far, there are a couple of things we can do to help the solenoid driver boards stay cooler and avoid thermal runaway: 

 
 

Heat builds up the longer a valve is held down. The future new control box will use more robust solenoid driver boards, but I need to fix my 3D printer first so I can make the connector mounting parts. 

 
 

For the present control box, the heatsinks help, but a fan, even a very small quiet one, will help even more.  

 
 

We can also try using the DeWalt 20V battery with the DC-DC 13.5V converter module that I sent, which drops the 20V to 13.5V (the full-charge voltage of a '12V' lead acid gel cell battery), I tested that here, and it worked fine, and it kept everything cooler by reducing the current through the system, and the solenoids had more than enough oomph at the ~7V hold-in voltage to keep the solenoid held in. It's straightforward to try: connect the DeWalt 20V battery to the DC-DC module, and connect the module to the control box.  

 
 

The extra microcontroller board that I sent has a slight code change that reduces the hold-in current even more, and that might be worth trying. The jumper wires should connect exactly the same as the present microcontroller board. 



 