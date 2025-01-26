## Commands
- Commands represent actions the robot can take and run until interrupted or the condition is met	

      - Represented by the Command class
- Commands define their behavior through 4 methods

      - initialize(), end(), execute(), and isFinished()
            - initialize(): The initialize() method runs once every time a command starts. It sets things up for the command to work. You should use it to prepare everything the command needs, instead of doing it in the constructor, which only runs when the object is created. It’s also useful for things that only need to happen once, like turning motors on or setting a solenoid. 
- Repeatedly() decorator works with the RepeatCommand



