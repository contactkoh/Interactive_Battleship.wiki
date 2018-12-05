# Building Final Product:  _**Interactive Battleship**_

To bring everything together, we needed to combine the following:
* LED Game Board (see full details on [page 2](https://github.com/contactkoh/Interactive_Battleship/wiki/Creating-the-LED-Array))
* Laser Robot (see full details [page 3](https://github.com/contactkoh/Interactive_Battleship/wiki/Creating-the-Laser-Robot))
* Physical circuit including sound module and bluetooth module
* Arduino code to control servos, sound, and game board
* Android tablet app for end users to guess the spaces they wanted to shoot

## The Circuit
For the circuit, we connected the servo motors, robot-arm LEDs, bluetooth HC-06 module, and MP3 module to the arduino micro-controller we have been using throughout the course. We also connected a portable speaker to play the game's music via the MP3 module:

![circuit](https://github.com/contactkoh/Interactive_Battleship/blob/master/CBPhotos/IMG_4743.JPG)

## Arduino Code
The arduino code (found [here](https://github.com/contactkoh/Interactive_Battleship/blob/master/Final_Proj_2/Final_Proj_2.ino)) is the brains behind our Interactive Battleship game. It includes:
* X and Y coordinates of each space on the game board, with corresponding servo positions so that the robot is looking in the right direction when a user makes a guess
* The hard-coded game-board, including where each ship is located
* Ship status tracking so that we can know which ships have been fully "sunken" at any point in time
* Ability to receive bluetooth instructions over serial to target a specific space on the game board
* 2 sound clips, one of which is randomly selected to play whenever the robot is positioning ("target in sight" and "open fire")
* 2 sound clips, one of which is randomly selected to play whenever the robot is shooting (laser gun sound and machine gun sound)
* Color control for the game board (initially, all spaces are blue; shots that are a HIT turn orange; shots that are a MISS turn white; boats that are fully sunk turn red)

## Android Tablet App
The Android app (code found [here](https://github.com/contactkoh/Interactive_Battleship/tree/master/DIDAndroidApp_v2/app/src/main)) is based on the Simple Bluetooth app from Justin Bauer (see source repo [here](https://github.com/bauerjj/Android-Simple-Bluetooth-Example)). We added battleship-themed splash and background images, and 20 buttons that allow the end user to select a space on the board and then fire at that space. When the user presses "Fire" the app simply sends the command "c" followed by the numeric ID of the space "myGuess" via Bluetooth to the paired HC-06 module, which is communicating to our Arduino over serial pins 0 and 1.

```
 mFire.setOnClickListener(new View.OnClickListener(){
                @Override
                public void onClick(View v){
                    String fullGuess = "c" + String.valueOf(myGuess) + "\n";
                    if(mConnectedThread != null) //First check to make sure thread created
                        mConnectedThread.write(fullGuess);
                    myGuess = 0;
                }
            });
```
![1](https://github.com/contactkoh/Interactive_Battleship/blob/master/splash.jpg)
![3](https://github.com/contactkoh/Interactive_Battleship/blob/master/main2.jpg)

## The Completed Product

Final Product as Demonstrated on December 4th at the Interactive Devices Fair: 
[Video](https://youtu.be/aWbdIgJDJ4g)

![pic](https://github.com/contactkoh/Interactive_Battleship/blob/master/CBPhotos/IMG_6606.JPG)





