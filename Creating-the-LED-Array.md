## Our Concept for the Game Board

To replicate the 10x10 game board from the classic board game Battleship, we wanted to create a sleek board that looked professional and engaging. We found a [tutorial](https://www.instructables.com/id/Make-Your-Own-10x10-LED-Matrix/) online and used it as the basis for our design. Below is a walkthrough of our process.

Materials used:
* HKBAYI 4M WS2812B 5050 SMD Built-in WS2811 IC Black board LED strip lights ([Amazon](https://www.amazon.com/gp/product/B00JYPJAL2/ref=od_aui_detailpages00?ie=UTF8&psc=1))
* 3mm blue acrylic sheet from Canal Plastics
* 1mm translucent white acrylic sheet from Canal Plastics
* Hardboard/fiberboard found in the Maker Lab
* White foamboard from Duane Reade
* Numerous wires from the class cart

## 1. Laser Cutting the Board

For this game board, we needed a 24.5 cm x 24.5 cm square, on which we could mount the LEDs. We knew we needed holes in the board for wiring, so we cut 6 holes for each of the 100 LEDs, evenly spaced on a 24.5x24.5 square.

We began using cardboard:

![Cardboard](https://github.com/contactkoh/Interactive_Battleship/blob/master/CBPhotos/IMG_4764.JPG)

Once the cardboard had been cut, we mounted one LED with hot glue, and provided power and data, to ensure everything would work properly. We used the Android app we were working on to send a bluetooth command to the Arduino, which would light up the LED red. Success!

![Cardboard](https://github.com/contactkoh/Interactive_Battleship/blob/master/CBPhotos/IMG_5294.JPG)

Once we had proven that the core functionality worked, we cut the same pattern (see svg [here](https://github.com/contactkoh/Interactive_Battleship/blob/master/CBPhotos/LED_Board_Final.svg)) out of hardboard that we found in the Maker Lab's "cast-off materials" box, and glued on a row of 10 RGB LEDs:

![Cardboard](https://github.com/contactkoh/Interactive_Battleship/blob/master/CBPhotos/IMG_2953.JPG)

We also laser cut the following:
* A blue acrylic housing for the board (svg [here](https://github.com/contactkoh/Interactive_Battleship/blob/master/CBPhotos/bluebox_DID.svg))
* A white acrylic covering for the LEDs (svg [here](https://github.com/contactkoh/Interactive_Battleship/blob/master/CBPhotos/whitebox_DID.svg))
* An inner grid of foam board to support the white acrylic cover (svg [here](https://github.com/contactkoh/Interactive_Battleship/blob/master/CBPhotos/innergrid_DID.svg))

## 2. Soldering and Wiring

The most time-intensive step of creating the LED Array was the wiring and soldering of the 100 LEDs. Each LED needed 4 connections:
* Power
* Ground
* Data In
* Data Out

We ran these connections beneath the board, and soldered them together. See here for a work in progress picture of the first row of 10:

![Cardboard](https://github.com/contactkoh/Interactive_Battleship/blob/master/CBPhotos/IMG_9776.JPG)

Once the first row was complete, we ran the Neopixel strandtest code with great success!

![Cardboard](https://github.com/contactkoh/Interactive_Battleship/blob/master/CBPhotos/IMG_6429.JPG)

At this point, we wanted to ensure that the translucent acrylic was going to be effective at diffusing the LED light, so we placed the foamboard inner grid on top of this first row of LEDs:

![Cardboard](https://github.com/contactkoh/Interactive_Battleship/blob/master/CBPhotos/IMG_1694.JPG)

![Cardboard](https://github.com/contactkoh/Interactive_Battleship/blob/master/CBPhotos/GridTest.png)

Satisfied with the look of our first row, we continued with the soldering. This effort took several more days in the Maker Lab, but at the end of it all, we had:
* glued 10 power rails and 10 ground rails onto the back of the board, connected with red and black color-coded connectors
* run 9 row-connecting wires (color-coded blue) from LED 10 of each row to LED 1 of the next
* connected 100 LEDs to the closest power and ground rails
* soldered 90 in-row LED connections

The net result was the following:

![Cardboard](https://github.com/contactkoh/Interactive_Battleship/blob/master/CBPhotos/IMG_6905.JPG)

To complete the board, we needed to enclose everything in the blue acrylic box, and glue the box together. 

![Cardboard](https://github.com/contactkoh/Interactive_Battleship/blob/master/CBPhotos/IMG_9798.JPG)

## 3. The Final Board

Once all the laser cutting, soldering, testing, and gluing was done, we had a working 10x10 LED matrix with the ability to send any color value to any individual diode. 

![Cardboard](https://github.com/contactkoh/Interactive_Battleship/blob/master/CBPhotos/IMG_7515.JPG)


## Up Next
[3. Creating the Laser Robot](https://github.com/contactkoh/Interactive_Battleship/wiki/Creating-the-Laser-Robot)






