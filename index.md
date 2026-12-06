# Arduino Light-Tracking Platform 
Riley Gardner

## Check-in-1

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

My original goal was to build a platform that follows a flashlight left and right and stops when it faces the light. I built a cardboard platform with two photoresistors, a divider, and a servo. When light comes from one side, the divider shades the opposite sensor. The Arduino compares the two readings and turns the servo one degree at a time toward the brighter side. Once the readings are within 30 counts of each other, the platform holds its position.

[Watch my final demo](./final-demo.mp4)

### What Went Well and What I Learned

The tracker followed the flashlight in both directions, and the cardboard divider helped the sensors detect which side was brighter. The hardest part was getting the servo to turn the platform with the Arduino and breadboard on it. I moved both to the base and used jumper wires to connect the sensors. I learned how much the weight of the moving parts matters, even on a small build. I also learned to check each sensor in the Serial Monitor, which helped me figure out whether the problem was the sensor reading or the servo movement.

### Improvements and Real-World Use

With more time, I’d turn this into a tracker for a small solar panel so it could follow the sun throughout the day. Commercial solar trackers use the same basic idea to keep a panel facing the sun. I’d add a second pair of light sensors and a second servo so the panel could tilt up and down as well as turn left and right. For outdoor use, I’d replace the cardboard with a weather-resistant frame, protect the electronics, and choose motors strong enough to move the panel.

### Circuit Diagram

![My hand-drawn light tracker circuit diagram](./circuit-diagram.jpeg)

Each photoresistor forms a voltage divider with a 2 kΩ resistor. The Arduino reads the left sensor on A0 and the right sensor on A1, then sends the servo signal through D9.
