## Concept Drawing:
![Pic](https://github.com/contactkoh/Interactive_Battleship/blob/master/CBPhotos/IMG_6072top.jpeg)

## Rough form: 
- We aim to create a fun and interactive battleship game. 
- Using rows and columns of LED lights (E.g. 10x10) that represent the target board). 
- Using Pan and Tilt Servo motored Laser Beam (as a toy) that can be interacted by the players. 
- Using Proximity and Ambient sensor for interacting with the game environment. 

## Prototyping Photos:

Testing our pan and tilt servos and how to point the laser at a vertical game board:
![3](https://github.com/contactkoh/Interactive_Battleship/blob/master/20181031_160942.jpg)

Testing a new pan and tilt servo that may provide more consistent positioning:
![4](https://github.com/contactkoh/Interactive_Battleship/blob/master/20181104_094734.jpg)

Our prototype circuit allows us to engage the pan/tilt servos based on proximity, then control the direction using X and Y potentiometers:
![6](https://github.com/contactkoh/Interactive_Battleship/blob/master/20181104_123956.jpg)

Sketches of our ideas for the robot laser gun:
![11](https://github.com/contactkoh/Interactive_Battleship/blob/master/20181103_130751.jpg)

Video of Laser Beam shooting prototype game board: [Prototype Video](https://youtu.be/lUcewR1_Qn4)

## Expected parts: 
- 10x10 (current plan) LEDs representing the targets. The set of LED lights will represent a display of the targets(hit/miss/unexplored)
- A Case or frame that can hold the LEDs
- Pan and Tilt Servo motors 
- Buttons and Proximity & Ambient Light sensor, to engage and control the robot
- Arduino Uno
- Batteries (9v) 
- Laser beam holder or casing (current plan is to use a robot action figure head or a beam rifle held by a robot or a battleship.  The head of the robot will likely be a popular Japanese animation robot character Zaku or Gundam, which we will customize (drill/resize/reshape to embed our electronic parts) . The torso of the robot or turret can house the arduino and electronics. We may laser cut or 3d print the casing.

One idea is to have the laser pointer mounted within a laser gun that is held by a toy robot:
<img src="https://github.com/contactkoh/Interactive_Battleship/blob/master/20180729_225711.jpg" width="350">
<img src="https://github.com/contactkoh/Interactive_Battleship/blob/master/20180703_114648.jpg" width="350">

## Interaction plan: 
- People can play the popular game (rules similar to the Battleship) using our Interactive Target board (e.g. 10x10 LED lights). The players select a space on the board they want to shoot, at which point the laser beam (mounted on the pan and tilt servo motors) hits that space and the board reveals whether it is a HIT or a MISS. 
- Our current plan includes use of voice recognized command to control the laser pointer beam or other means (e.g. buttons, joystick). 
- Different events can be implemented (E.g. Play a sound when firing the laser pointer, play a different sound when the LED on the game board lights up). 
- Different items can be sold separately. e.g. the laser beam can be activated with the separately sold Activator units, such as a Robot head containing the proximity sensor and radar-like mono-eye, a Battleship Turret containing the proximity sensor and battleship radar.  These Activator units could activate the laser beam only at certain distances from the target LED board, making the use of the laser beam restricted to aim at the provided-game board and at certain distances. 

## Prioritized Tasks
1. Arduino code to handle 3 states: Waiting for command; Repositioning laser; Shoot & Respond
1. For shoot and respond effect, add some authentic feel using sound. First, we will use a Serial MP3 player module that hooks up to our arduino.  We set the serial ports up and add the sound files onto the microSD card.    [Source Code](https://github.com/contactkoh/Interactive_Battleship/blob/master/serialAudio.ino); [Sound Source](https://freesound.org/)
1. Android code to get cell target, and then send the target via bluetooth to the Arduino
1. Mapping of cell address to servo x,y to ensure laser is pointing to proper cell
1. Mapping of "hit" vs "miss" on board
1. Physical laser enclosure 
1. Physical 10x10 LED Matrix

## Up Next
[2. Creating the LED Array](https://github.com/contactkoh/Interactive_Battleship/wiki/Creating-the-LED-Array)