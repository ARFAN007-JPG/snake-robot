# Snake Robot

A jointed, wheeled robot shaped like a snake, built to look into places that are hard for people to reach. Final year team project, 2026. **Status: assembled and in testing.**

![Snake robot over a rock](images/sn1.jpg)

## What it does

- Drives on 7 DC motors and bends with 6 servos
- Steers left and right, and lifts its body up and down
- Streams live video from its camera to a laptop
- Finds obstacles and estimates how far away they are

## How it works

| Part | Job |
|---|---|
| Raspberry Pi 5 and USB camera | Streams video to the laptop |
| Laptop | Runs depth estimation and YOLO detection |
| ESP32 | Receives drive commands over Wi-Fi |
| BTS7960 | Drives the wheel motors |
| PCA9685 | Drives the servos |

The controller is designed to stop the motors if it hears nothing for half a second, and to slow to zero before reversing.

## My part

The vision system, the robot controller and the control dashboard.

![On uneven stones](images/sn2.jpg)

![Full body](images/sn3.jpg)

This page shows the project; the code is not published here.
