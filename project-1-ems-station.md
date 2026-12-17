---
layout: default
title: "Project 1: EMS Station"
---

# Project 1: EMS Station
## What Was Built
 I designed an emergency station structure featuring a motorized garage door powered by a Position Servo.

---

## How th e System Works
The EMS Station operates automatically:

The traffic light blinks yellow to alert passing drivers of the nearby EMS station. When an emergency call comes in on the screen, a siren sounds. The Hummingbird's sound sensor detects the audio and triggers the servo to open the garage door.

As the emergency vehicle exits the building, it passes the Light Sensor, which runs a traffic stop:  It switches the traffic light from flashing yellow to solid yellow for 2 seconds.
It switches to red in both directions to stop the traffic.
It signals the servo to close the garage door once the vehicle has cleared the area.

Once the emergency vehicle has returned to the road the light turns green before returning to its normal flashing yellow state.

---

## Issues I faced
Throughout the production of this project I faced numerous issues, mainly in the form of bugs in my code that I had to run back, find, and fix. This especially occured when I was
trying to get my traffic lights the correct colors but I had the blocks in my code mixed up with each other so the green light would flash in place of the yellow one and vice-versa.
To fix this problem I had to take time to slowly run through my code and find what mistake I made to replace my faulty sequence of blocks with a new one each time I found an issue.

## Real-World Problem Addressed
Emergency vehicles like fireturks located along busy highways face long delays and collision risks when trying to pull out into and manuever traffic. 

---

## Final Outcome
The finished station simulates reaction through digital events instead of the real thing. Once the initial emergency call is triggered on the computer screen, the sensors, motors, and LEDs communicate to:
* Open the door.
* Stop traffic.
* Close the door after emergency services leave.
* Return traffic flow.

---

## Project Link
[https://berkeley.edu)](https://snap.berkeley.edu/snap/snap.html#present:Username=prince%20royall&ProjectName=EMS%20Project)

