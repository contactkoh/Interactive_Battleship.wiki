# Project Idea:  _**Interactive Battleship**_

## Team: 
* Chris Brownell	       ckb77
* Hongyun(Kevin) Oh          ho247

## Rough form: 
- We aim to create a fun and interactive battleship game. 
- Using rows and columns of LED lights (E.g. 10x10) that represent the target board). 
- Using Pan and Tilt Servo motored Laser Beam (as a toy) that can be interacted by the players. 
- Using Proximity and Ambient sensor for interacting with the game environment. 
![1](https://github.com/contactkoh/Interactive_Battleship/blob/master/20181031_155513.jpg)
![2](https://github.com/contactkoh/Interactive_Battleship/blob/master/20181031_155715.jpg)
![3](https://github.com/contactkoh/Interactive_Battleship/blob/master/20181031_160942.jpg)
![4](https://github.com/contactkoh/Interactive_Battleship/blob/master/20181104_094734.jpg)
![5](https://github.com/contactkoh/Interactive_Battleship/blob/master/20181104_095201.jpg)
![6](https://github.com/contactkoh/Interactive_Battleship/blob/master/20181104_123956.jpg)
![11](https://github.com/contactkoh/Interactive_Battleship/blob/master/20181103_130751.jpg)

## Expected parts: 
- 10x10 (current plan) LEDs representing the targets. The set of LED lights will represent a display of the targets(hit/miss/unexplored)
- A Case or frame that can hold the LEDs
- Pan and Tilt Servo motors. Buttons. Proximity & Ambient sensor
- Arduino Uno
- Batteries (9v) 
- Laser beam holder or casing (current plan is to use a robot action figure head or a beam rifle held by a robot or a battleship.  The head of the robot will likely be a popular Japaneses animation robot character Zaku or Gundam plamodel head part purchased, which we will customize (drill/resize/reshape to embed our electronic parts) . The torso of the robot or turret can house the arduino board and electronics. We may laser cut or 3d print the casing.

One idea is to have the laser pointer mounting servo (pan and tilt) as a plamodel-like shoulder mounted rifle beam.
Ideas also came from below-google search results,

![5](https://github.com/contactkoh/Interactive_Battleship/blob/master/20181101_104032.jpg)

as well as some personal collection.

<img src="https://github.com/contactkoh/Interactive_Battleship/blob/master/20180729_225711.jpg" width="350">

<img src="https://github.com/contactkoh/Interactive_Battleship/blob/master/20180703_114648.jpg" width="350">

## Interaction plan: 
- People can play the popular game (rules similar to the Battleship) using our interactive Target board(e.g. 10x10 LED lights) gets hit by the laser pointer beam (mounted on the pan and tilt servo motors) controlled by the players. 
Our current plan includes use of voice recognized command to control the laser pointer beam or other means (e.g. two potentiometer, joystick, etc). 
- The player is able to hit the target LED lights on the target board by pressing the button to aim & shoot at particular LED targets. Where the player has pointed the laser pointer may be recognized for instance by the pre-defined coordinates on the servo motors that holds the laser pointer. (e.g.  Pan and tilt angle @ 90 degree corresponding to the center LED light (5,5) in 10x10 LEDs target).
- Different events can be implemented (E.g. Sound at firing the laser pointer, and hit on the LED). 
- Different Items can be sold separately. e.g. The Laser beam can be activated with the separately sold Activator units, such as a Robot head containing the proximity sensor and radar-like mono-eye, a Battleship Turret containing the proximity sensor and battleship radar.  These Activator units could activate the laser beam only at certain distances from the target LED board, making the use of the laser beam restricted to aim at the provided-game board and at certain distances. 
- Video of core function work-in-progress:  [working progress](https://youtu.be/lUcewR1_Qn4 )

## Prioritized Tasks
1. Arduino code to handle 3 states: Waiting for command; Repositioning laser; Shoot & Respond
* For shoot and respond effect, we wanted to add some authentic feel. First, we will use a Serial MP3 player module that hooks up to our arduino.  We set the serial ports up and add the sound files (free sound files) onto the microSD card. (Reference: http://acoptex.com/project/235/basics-project-051a-serial-mp3-player-module-by-catalex-at-acoptexcom/#sthash.JNcHNTMu.03IrlyVR.dpbs   Source code: https://github.com/contactkoh/Interactive_Battleship/blob/master/serialAudio.ino) 
 We also add recoil action when the shooting is emulated. We do this by rotating the tilting servo up (e.g. by 10 ) and down to the same position.  We will also add a blink LED upon shooting event. 
1. Android code to get cell target, send via bluetooth to Arduino
1. Mapping of cell address to servo x,y for laser
1. Mapping of "hit" vs "miss" on board
1. Physical laser enclosure 
1. Create 10x10 LED Matrix