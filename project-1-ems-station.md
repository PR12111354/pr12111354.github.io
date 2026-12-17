---
layout: default
title: "Project 1: EMS Station"
---

# Project 1: EMS Station
## What Was Built
I designed an emergency station structure featuring a motorized garage door powered by a Position Servo. For this project, I was challenged to design and build a working model of an automated emergency response station using a Hummingbird robotics kit and Snap! programming. The goal was to create a physical structure that uses sensors to detect an emergency and automatically control motors and LEDs to open a garage door and manage nearby traffic.
 <img width="1167" height="605" alt="image" src="https://github.com/user-attachments/assets/7698424f-2f1f-47c2-a4f9-c34305a1caa1" />
 The loops run separate intertwined codes that combine together to form my entire project, the lights change depending on the sound, and the sound runs depending on the costume of a sprite.

 # The code I used
---

## Planning and Building
<img width="362" height="295" alt="image" src="https://github.com/user-attachments/assets/1a7bf39c-965e-4e0a-ae84-b0ad75376819" />

# Note list of things I had and hadn't finished yet

<img width="522" height="342" alt="image" src="https://github.com/user-attachments/assets/0d5a2289-8721-423c-b512-5a97379f910f" />

# Adding the costume transformation code

---

## How the System Works
The EMS Station operates automatically:

The traffic light blinks yellow to alert passing drivers of the nearby EMS station. When an emergency call comes in on the screen, a siren sounds. The Hummingbird's sound sensor detects the audio and triggers the servo to open the garage door.

<img width="327" height="302" alt="Screenshot 2026-12-17 12 11 28 AM" src="https://github.com/user-attachments/assets/edcad3d3-bca9-4cf1-b67e-5c82d92bd7ef" />

# What my hummingbird board looked like whilst I was assembling the pieces
This was also right before I added the position servo and right after I finished with the lights and sound sensor.

As the emergency vehicle exits the building, it passes the Light Sensor, which runs a traffic stop:  It switches the traffic light from flashing yellow to solid yellow for 2 seconds.
It switches to red in both directions to stop the traffic.
It signals the servo to close the garage door once the vehicle has cleared the area.

Once the emergency vehicle has returned to the road the light turns green before returning to its normal flashing yellow state.

---

## Issues I faced
Throughout the production of this project I faced numerous issues, mainly in the form of bugs in my code that I had to run back, find, and fix. This especially happened when I was
trying to get my traffic lights the correct colors but I had the blocks in my code mixed up with each other so the green light would flash in place of the yellow one and vice-versa.
To fix this problem I had to take time to slowly run through my code and find what mistake I made to replace my faulty sequence of blocks with a new one each time I found an issue. Another problem I faced was sending the emergency message from one sprite to another, that one was easier to fix as I immediately noticed that I had used the wrong sprite in a block which caused the message to never be received by the correct one.
<img width="422" height="325" alt="image" src="https://github.com/user-attachments/assets/1d29e28a-7f6a-4ae0-949b-c22c7e50e28f" />


## Real-World Problem Addressed
Emergency vehicles like firetrucks located along busy highways face long delays and collision risks when trying to pull out into and work around traffic. My project eliminates that issue by accurately assessing an emergency situation precisely. The lights flash the correct colors and the door opens for an emergency vehicle to be let through and solve the issue.

---

## Final Outcome
The finished station simulates reaction through digital events instead of the real thing. Once the initial emergency call is triggered on the computer screen, the sensors, motors, and LEDs communicate to:
* Open the door.
* Stop traffic.
* Close the door after emergency services leave.
* Return traffic flow.
<img width="757" height="577" alt="image" src="https://github.com/user-attachments/assets/1e2870fa-6515-4252-a3cb-a3dba8ac2bb6" />

---

## Reflection
My proudest part was getting my sound sensors to buzz at the perfect timing on my first try of coding them. My hardest part was finding the bug in the lights section as that took me a short while to fix. What I learned about inputs and outputs is that they have to be done carefully as if you have a minor issue with your input it could take a long time to find out why your output is different. For example if you accidentally input the position servo to go to 120 degrees instead of 90, your output will reflect that mistake. In the future I plan to handle these issues with more caution and take notes on the layers of code I add so if I ever make a mistake I can return to it and identify the issue immediately. I performed in this project alone and didn't need too much assistance from my classmates, designing my board and code by myself.

---

## Project Link
[https://berkeley.edu)](https://snap.berkeley.edu/snap/snap.html#present:Username=prince%20royall&ProjectName=EMS%20Project)

