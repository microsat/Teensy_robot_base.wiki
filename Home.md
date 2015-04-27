# Welcome to the Teensy_robot_base wiki!

This part of Programming Robots Study Group at [Robot Garden](http://www.robotgarden.org/wiki/robotics/)

Robots are coming! Let’s be ready to program them :)
This study group is ROS centric. Class material will be based upon Ubuntu 14.04, ROS Indigo and Android. Other operating systems may work but we chose Ubuntu as it is ROS’ supported platform.

We’re targeting a simple, inexpensive platform titled ROS ROV Rev 1. This name is filled with acronyms. Expanding the acronyms leaves you with quite a mouthful: Robot Operating System Remote Operated Vehicle Revision 1.

***

## Chassis 

The magician chassis is simple, inexpensive and easy to assemble. It’s sufficient for an initial platform. 



***

Base Controller

We’re starting by using the Teensy USB Development Board is a complete USB-based microcontoller development system. It’s an inexpensive, low power controller and is also compatible with many Arduino libraries. A great way to start learning Arduino programming and DC electronics. Arduino’s are used in many robots, both as the primary computing platform and as sensor and actuator controller.

So the Teensy going to be our controller for base of our robot.


***
### Motor driver

The SN754410 is a quadruple high-current half-H driver designed to provide bidirectional drive currents up to 1 A at voltages from 4.5 V to 36 V. The device is designed to drive inductive loads such as relays,solenoids, DC and bipolar stepping motors, as well as other high-current/high-voltage loads in positive-supply applications.

This is a pin to pin compatible replacement for the L293D.
***
### Encoder
Encoders are based on [Magnetic Encoder Pair Kit ](https://www.pololu.com/product/2598)for Micro Metal Gearmotors, 12 CPR, from Pololu.

Now these units are designed for the Micro Metal Gearmotors which are small than the one being use in Programming Robots Study Group