## Commands
- Commands represent actions the robot can take and run until interrupted or the condition is met	
      - Represented by the Command class

### The Structure of a Command
- Commands define their behavior through 4 methods

      - initialize(), end(), execute(), and isFinished()
            - initialize(): The initialize() method runs once every time a command starts. It sets things up for the command to work. You should use it to prepare everything the command needs, instead of doing it in the constructor, which only runs when the object is created. It’s also useful for things that only need to happen once, like turning motors on.
            - execute(): This method runs repeatedly while the command is active. It is used for actions that need to happen continuously, like adjusting a motor based on joystick input.
            - end(): This method is called when the command ends. It’s used to clean up, like stopping a motor.
            - isFinished(): This method checks if the command is done. If it returns true, the command will stop.
### Command Properties
- In addition to the four lifecycle methods described above, each Command also has three properties, defined by getter methods that should always return the same value with no side affects.

            - getRequirements(): This helps the robot know which parts it needs to use while the command is running. It makes sure that two commands don't try to use the same part of the robot at the same time.
            - runsWhenDisabled(): By default, commands stop when the robot is disabled. But sometimes, you might want a command to run even when the robot is disabled
            - getInterruptionBehavior(): the get interrupted 
