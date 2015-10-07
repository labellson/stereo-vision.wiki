##Usage
Before to run a program, you can run with -h argument to see the manual.

All the arguments surrounded by **\<arg\>** are obligatory, and all surrounded by **[arg]** are optionals
####VideoCapture
This program will capture video from two cameras. It can be used to calculate the framerate of the two cameras.
```
./VideoCapture <camera0> <camera1> [-s <width> <height>] [-t]

-t    Starts the test mode. The program runs 100 loops and calculate the framerate.
```
####calibrateStereo
This program is used to calibrate a stereo system using a calibration pattern. A chessboard is used on this software as a calibration pattern.

When the software is runing, it ask you some questions:

1. Number of horizontal corners of the pattern
1. Number of vertical corners of the pattern
1. Size of the squares of the pattern (on milimeters)
1. Number of snapshots to take
1. Number of the left and right camera

In order to calibrate the stereo system, you must show the pattern to the cameras. Then the cameras detect the corners of the pattern. With the space bar you can save the snapshot of the corners and continue the proccess.

![Detecting the corners](http://i.imgur.com/NlWLSlX.png)

When all the snapshots are captured, the software calculate the intrinsics and extrinsics parameters of the stereo system and save a calibration file in the same folder. The calibrate file name depends of the resolution of the cameras, and is called `stereo_calib_resolutionHeight.yml`

The results of the calibration are the following:



