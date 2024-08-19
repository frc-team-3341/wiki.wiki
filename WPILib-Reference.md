# WPILib Reference 

## Commands vs Subsystems

**Subsystems:** They represent a physical part of the robot, from the drivetrain, to a mechanism, it is a class that holds all hardware components that are part of the physical component. This is like the talons of the drivetrain part of the subsystem, as well as methods for getting/setting data such as getting encoder ticks, or setting motor power.

**Commands:** Commands allow you to combine multiple subsystems if needed, but are mainly used to implement a function of the robot. For example, actually controlling the drivetrain, via autonomous control or a physical controller would be done through a command which relys on the information from the subsystem as well as expanded logic.

## Hardware Interfacing
The following will explain with words (and some code snippets), how to connect to various parts of the robots hardware with code

### Encoders

### Limit Switches

### Controllers