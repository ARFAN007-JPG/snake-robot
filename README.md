# Snake Robot

A jointed, wheeled robot shaped like a snake, built to look into places that are hard for people to reach. Final year **team project**, 2026. **Status: assembled and in testing.**

**My role:** depth estimation and object identification, plus my own version of the controller and dashboard.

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

My controller version is designed to stop the motors if it hears nothing for half a second, and to slow to zero before reversing.

## My role in the team

The robot was built by a team. My main work is its vision:

- **Depth estimation:** judging how far away obstacles are, from the camera feed
- **Object identification:** recognising what the camera sees, using YOLO

I also built a version of the ESP32 controller and laptop dashboard. My teammates made their own as well.

![On uneven stones](images/sn2.jpg)

![Full body](images/sn3.jpg)

This page shows the project; the code is not published here.
