### Sample run
```
$ ./delta-calib --arm 250 --bed 90 --port /dev/ttyUSB0 --baud 115200 --lasers /dev/ttyUSB1
Homing printer... done.
Hold the chessboard up to the camera and press Enter.
Do this 9 more times... done.
Calculating camera intrinsics... done.
Place the chessboard on the print bed, face-up, and press Enter.
Calculating camera location... done.
Place a clean, flat sheet of paper on the print bed.
Calculating laser positions.
Press Enter if the print head is within 2-3 inches of the print bed.
Calculating relative positions of lasers... done.
Sampling several XY locations across the print bed... done.
Finding best-fit curve for measurements... done.
Minimizing error... done.
Uploading results to printer... done.
Testing whether results are acceptable... done.
Congratulations! Your printer has been calibrated.
For future reference, the parameters are: --arm 249.6 --bed 91.5
```