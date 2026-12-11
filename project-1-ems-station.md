---
layout: default
title: "Project 1: EMS Station"
---

# Project 1: EMS Station
## What Was Built
 I designed an emergency station structure featuring a motorized garage door powered by a **Position Servo**.

---

## How the System Works
The EMS Station operates automatically:

The traffic light blinks yellow to alert passing drivers of the nearby EMS station. When an emergency call comes in on the screen, a siren sounds. The Hummingbird's sound sensor detects the audio and triggers the servo to open the garage door.

As the emergency vehicle exits the building, it passes the Light Sensor, which runs a traffic stop:  It switches the traffic light from flashing yellow to **solid yellow** for 2 seconds.
It switches to red in both directions to halt traffic.
It signals the servo to close the garage door once the vehicle has cleared the bay.

Once the emergency vehicle has returned to the road the light turns green before returning to its normal flashing yellow state.

---

## Real-World Problem Addressed
Emergency vehicles (such as ambulances and fire trucks) located along busy highways face long delays and collision risks when trying to pull out into and manuever traffic. 

---

## 🎯 Project Goals & Final Outcome
The finished system demonstrates a **fully automated, hands-free chain reaction** bridging digital events and physical hardware. Once the initial emergency call is triggered on the computer screen, the sensors, motors, and LEDs communicate seamlessly to:
* Open the station bay door automatically.
* Safely halt highway traffic in both directions.
* Close the station door after departure.
* Restore normal traffic flow without manual intervention.

---

## 🔗 Project Links
* **Live Snap! Project:** [View on Snap!](https://berkeley.edu)
* **Curriculum Reference:** BJC Unit 1 Lab 5R – EMS Station Activity
