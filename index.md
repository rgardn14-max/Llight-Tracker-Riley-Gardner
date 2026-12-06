# Arduino Light-Tracking Platform Check-in 1
Riley Gardner

I built a platform that turns to follow a flashlight. Two photoresistors
measure the light on each side of a cardboard divider. The Arduino compares
the readings and moves the servo toward the brighter side. When the
readings are close, the platform holds its position.

![My Arduino light tracker with two photoresistors on a servo-mounted cardboard platform](./light-tracker.jpeg)

## Demo
[Watch the light tracker follow a flashlight](./demo.mp4)


## Arduino Code
[Download my Arduino sketch](./Light-Tracker-code.ino)

## Check-in 2 – Building the Platform

I built a cardboard platform for the light tracker. At first, I tried putting the Arduino and breadboard on the platform, but the servo struggled to turn the extra weight. I moved the Arduino and breadboard back to the base and used jumper wires to connect the two photoresistors to the moving platform. Now the servo only has to turn the cardboard, sensors, and their wires.

I added a cardboard divider between the photoresistors so light coming from one side casts a shadow on the other sensor. I also used the Serial Monitor to check each sensor reading after extending the wires.

[Watch my Check-in 2 progress video](./check-in-2.mp4)

## Final Project – Light-Tracking Platform

For my final build, I mounted the cardboard platform on the servo and kept the Arduino and breadboard on the base. The video shows how the platform responds as I move the flashlight from side to side.

[Watch my final demo](./final-demo.mp4)

### Circuit Diagram

![My hand-drawn light tracker circuit diagram](./circuit-diagram.jpeg)

The Arduino reads the left photoresistor on A0 and the right one on A1. Each photoresistor is paired with a 2 kΩ resistor. Pin D9 sends the signal that turns the servo.
