
## 	What is command based programming?
- An effective way to structure code that allows users to define robot behaviors while minimizing the amount of repetition logic they must write
       
       - a user can specify that “the robot should perform an action when a condition is true”
       - Before users would need to check the button state every iteration then preform the appropriate action based on the state of the button
       - ex) 

            before:
<img width="873" alt="Screenshot 2025-01-25 at 3 22 34 PM" src="https://github.com/user-attachments/assets/1bd30c2c-e7a4-4086-83fc-fb3e204f5ab0" />

            after:
<img width="873" alt="Screenshot 2025-01-25 at 3 22 28 PM" src="https://github.com/user-attachments/assets/f0b74e24-029e-4bd5-9db8-6ece77b020e2" />


### Key Concepts
- Commands: Represent actions the robot should perform (like moving a motor, or activating a sensor). Commands run until completed or interrupted.

- Subsystems: Represent groups of related robot hardware (like motors or sensors). Subsystems manage hardware resources and prevent conflicts (e.g., two commands trying to use the same motor at once).

### How It Works
- Scheduling Commands: Commands are scheduled by the CommandScheduler. When triggered (e.g., a button press), the scheduler runs the associated command.
- Concurrency: Multiple commands can run at the same time, as long as they don’t use the same hardware (e.g., motors).
- Resource Management: Multiple commands can run concurrently, as long as they do not require the same resources on the robot.
        
                           - users will not end up with two different pieces of code attempting to set the same motor controller to different output values
### Why Use It?
- Clean Code: Commands are separate from hardware, so code is easier to manage.
- Reusability: Commands can be reused across different seasons or subsystems.
- Simple Management: The CommandScheduler takes care of when and how commands run, so you don’t have to handle the details.



