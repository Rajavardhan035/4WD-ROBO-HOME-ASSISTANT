# 4WD Robo Home Assistant

**A Raspberry Pi robot for exploring how a home assistant can move, sense its surroundings, and respond to people.**

The first milestone is working. The four-wheel-drive chassis moves forward, reverses, turns left and right, and stops on command. The next step is to mount a distance sensor on a servo so the robot can check the space around it before turning.

> **Build status** — Manual movement tested on hardware. Autonomous navigation and voice interaction are still in development. This repository currently documents the build. The control scripts have not been published yet.

## The idea behind the robot

A desktop assistant can answer a question, but it stays at the desk. I wanted to explore what changes when an assistant can move around a room.

Imagine asking the robot to come closer. It needs to understand the request, check whether the path is clear, and stop if something gets in the way. That example guides the build order. First make the wheels respond predictably, then add sensing, and finally connect voice commands to the tested movement controls.

## Hardware

| Component | Role in the build |
| --- | --- |
| Raspberry Pi 4 Model B, 4 GB | Runs the control logic and sends direction signals through GPIO |
| L298N dual motor driver | Controls the left and right motor pairs |
| Four DC motors and a 4WD chassis | Move and turn the robot |
| Three-cell 18650 battery holder and switch | Supply the motor driver during drive tests |
| 5.1 V USB-C adapter | Powers the Raspberry Pi separately during bench tests |
| Servo motor and ultrasonic sensor | Planned scanning head for distance measurements |

## How the drive system works

The Raspberry Pi sends four direction signals to the L298N. One driver channel controls the left pair of motors and the other controls the right pair. Changing how the two sides move lets the chassis turn without a steering linkage.

```mermaid
flowchart LR
    A[Movement command] --> B[Raspberry Pi 4]
    B -->|GPIO| C[L298N motor driver]
    C -->|Channel A| D[Left motor pair]
    C -->|Channel B| E[Right motor pair]
```

### GPIO connections used in the prototype

The physical pin number identifies the position on the Pi header. The BCM number identifies the GPIO signal used in software.

| Pi physical pin | BCM signal | L298N input |
| --- | --- | --- |
| 11 | GPIO 17 | IN1 |
| 13 | GPIO 27 | IN2 |
| 15 | GPIO 22 | IN3 |
| 16 | GPIO 23 | IN4 |
| 6 | Ground | GND |

The Pi and motor driver shared a ground during testing. The Pi used its own USB-C supply while the battery pack powered the motors. This table records the drive prototype only. The servo and sensor connections are still being worked out.

## What we learned while building

**Motor direction had to be checked one wheel at a time.** We used the battery end of the chassis as the front. One rear motor had different wire colors, so matching the leads by color alone would have sent a wheel in the wrong direction. We tested the rotation of each motor before grouping the wheels by side.

**Checking the signals separately helped isolate problems.** We used a multimeter to check all four GPIO outputs before testing the full drive system. The measured high levels were 3.26–3.27 V, and the low levels were 0 V.

## Movement tests

| Command | Observed result | Status |
| --- | --- | --- |
| Forward | Chassis moved toward the battery end | Passed |
| Reverse | Chassis moved backward | Passed |
| Left | Chassis turned left | Passed |
| Right | Chassis turned right | Passed |
| Stop | Motors stopped on command | Passed |

These tests confirmed basic movement. They did not measure stopping distance or verify automatic obstacle avoidance.

## Next milestones

- [ ] **Scan the surroundings.** Test the servo on its own, then compare ultrasonic readings to the left, center, and right.
- [ ] **Avoid obstacles.** Stop when the path is blocked, compare the available directions, and test what happens when a reading is missing.
- [ ] **Add voice control.** Map spoken requests to the five tested movement commands.
- [ ] **Explore camera features.** Test person detection and following in a controlled space.
- [ ] **Connect home controls.** Add a mobile interface for remote movement and smart-home actions.

## Project author

[Rajavardhan Perugu](https://github.com/Rajavardhan035) · AI, embedded systems, and robotics
