# WPILib Reference 

## Commands vs Subsystems

In recent years, the way Subsystems and Commands have been used in WPILib have changed. Using them the old way is inefficient and can lead to errors and crashes with command loops running too frequently.

**Subsystems:** Subsystems describe a feature of the robot, ie: a shooter, elevator, or climber. They should initialized the motors and contain methods regarding how they should be controlled. For example: in a shooter subsystem, you would have a method for stopping the motors that would look something like this

```java
public Command stopMotors(){
   return this.runOnce(()->{
      flyWheel.set(0);
   })
}
```

You use lambdas to return commands, as in robotContainer, you can easily map a button to this task without a loop repeatedly running checking if a button is pressed. In `robotContainer.java`, you would say something like:

```java
   controller.x().onTrue(shooter.stopMotors());
```
Not only is this more readable, allowing you to better understand what button does what keeping everything together in one file, it is more efficient as explained above.

Some good practices when using this is to be cautious with parameter use, and making methods private if needed, and incorporating frequent error handling throughout your code. To combat the issue with parameter use, instead of making a method to spin to any speed, you could making one to just spin the flywheel up to speed on how fast it should be.

**Commands:** Commands should only be used when combining the functionality of multiple subsystems together.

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
