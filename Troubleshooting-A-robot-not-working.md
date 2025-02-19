# Old Tank Drive Chasis
## Are all the wires plugged in?
Motors should be plugged into talon with wires on the m- m+ sides. Talon v+ and gnd side should be plugged into PDP board into a wire that leads into a 40 amp port.

Can bus should go from roborio to talon to talon to PDP board.

Signal light should be plugged into to RSL port on roborio.

Turn on the robot.
## Do the lights turn on?
If not check battery connection
## Do the talon lights blink orange?
If not check each can bus wire with a multimeter.
## Does a wifi signal appear?
Make sure there is a blue light under the power light and an orange light under the wifi light.
![image](https://github.com/user-attachments/assets/af376e8c-7a09-4e39-829e-4a3d9147e844)


# Swerve Chasis

# Software Issues
### I am able to successfully push code through vs code but it shows no robot code in frc driver station.
Reimage roborio and try again
TBD

### I keep getting gradle errors
Make sure that the folder you have opened is the one containing your project. You shouldn't have a parent folder opened.

 
<img width="244" alt="Screenshot 2025-01-03 at 1 16 42 PM" src="https://github.com/user-attachments/assets/d77fe937-e06b-4d84-b9c0-600ff1525c22" />

This is incorrect


<img width="244" alt="Screenshot 2025-01-03 at 1 17 07 PM" src="https://github.com/user-attachments/assets/3a33a203-7ae0-4846-a401-861f6b41b452" />

This is correct

### Gradle "classnotfound" error

Try to reimport the project into your current version of WPILIB. Afterwards you will have to manually import the nescessary vendordeps

# Issues with sparkmax

### How to put the spark maxes in recovery mode

push down on the mode hole(say mode next to it) then plug the orange c-cable in the computer and sparkmax(while pushing down on the mode hole, then on rev hardware client you will see it and be able to update, if this doesn't work then retry but with you being in admin mode in rev hardware client.

# Other Basic Issues
1. Check Battery Voltage (make sure it's above 11)
2. Check if you're on the right Alliance
3. Check if the robot type is correct (check in constants)