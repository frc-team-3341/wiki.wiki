# WPILib Reference 

## Commands vs Subsystems

***

**Subsystems:** They represent a physical part of the robot, from the drivetrain, to a mechanism, it is a class that holds all hardware components that are part of the physical component. This is like the talons of the drivetrain part of the subsystem, as well as methods for getting/setting data such as getting encoder ticks, or setting motor power.

**Commands:** Commands allow you to combine multiple subsystems if needed, but are mainly used to implement a function of the robot. For example, actually controlling the drivetrain, via autonomous control or a physical controller would be done through a command which relys on the information from the subsystem as well as expanded logic.

## Documentation Quick Links

[CTRE Documentation](https://api.ctr-electronics.com/phoenix/release/java/)

[WPILIB Documentation](https://first.wpi.edu/wpilib/allwpilib/docs/release/java/edu/wpi/first/wpilibj/package-summary.html)

## Hardware Interfacing
The following will explain with words (and some code snippets), how to connect to various parts of the robots hardware with code

### Encoders
When configuring your talons, you can access the encoders by calling [`configSelectedFeedbackSensor()`](https://store.ctr-electronics.com/content/api/java/html/classcom_1_1ctre_1_1phoenix_1_1motorcontrol_1_1can_1_1_talon_f_x.html?srsltid=AfmBOooopU1LwC75blwS4Y_A4eGrxLWm19lRubaJJzRg_c5R4r-_hWsm#aab7da0d16f37575e16c9a9ed6e7ba728) on the talons.

`FeedbackDevice.CTRE_MagEncoder_Relative` for Magnetic Encoders

**Other useful methods:**

[`getSelectedSensorPosition()`](https://store.ctr-electronics.com/content/api/java/html/interfacecom_1_1ctre_1_1phoenix_1_1motorcontrol_1_1_i_motor_controller.html#a5d133443b5901b3c2e8e71909b25e6f9) - Getting encoder information 

[`setSelectedSensorPosition()`](https://store.ctr-electronics.com/content/api/java/html/interfacecom_1_1ctre_1_1phoenix_1_1motorcontrol_1_1_i_motor_controller.html#a3e00b8df6cc58cb9577116ed116998b6) - Setting encoder information

### Limit Switches
For initializing a limit switch, call [`configReverseLimitSwitchSource()`](https://store.ctr-electronics.com/content/api/java/html/interfacecom_1_1ctre_1_1phoenix_1_1motorcontrol_1_1_i_motor_controller.html#a85b1ea29021107f055bd899d04c172ad) on the talon.

`LimitSwitchSource.FeedbackConnector` - Limit switch type

`LimitSwitchNormal.NormallyClosed` - Option 16 ALWAYS uses Normally Closed Limit Switches

Calling `TALON.isRevLimitSwitchClosed()` or `TALON.isFwdLimitSwitchClosed()` can get limit switch information

### Controllers

The old Logitech controllers can be configured as a [`Joystick()`](https://first.wpi.edu/wpilib/allwpilib/docs/release/java/edu/wpi/first/wpilibj/Joystick.html) object.

**Other useful methods:**

[`JOYSTICK.getRawAxis()`](https://first.wpi.edu/wpilib/allwpilib/docs/release/java/edu/wpi/first/wpilibj/GenericHID.html#getRawAxis(int)) - Gets Controller Axis information

[`JOYSTICK.getRawButton()`](https://first.wpi.edu/wpilib/allwpilib/docs/release/java/edu/wpi/first/wpilibj/GenericHID.html#getRawButton(int)) - Gets Controller Button information
