# Command based programming:

## 	What is command based programming?
- An effective way to structure code that allows users to define robot behaviors while minimizing the amount of repetition logic they must write
       
       - a user can specify that “the robot should perform an action when a condition is true”
       - Before users would need to check the button state every iteration then preform the appropriate action based on the state of the button
       - ex) 

            before:
<img width="873" alt="Screenshot 2025-01-25 at 3 22 34 PM" src="https://github.com/user-attachments/assets/1bd30c2c-e7a4-4086-83fc-fb3e204f5ab0" />

            after:
<img width="873" alt="Screenshot 2025-01-25 at 3 22 28 PM" src="https://github.com/user-attachments/assets/f0b74e24-029e-4bd5-9db8-6ece77b020e2" />

- Multiple commands can run concurrently, as long as they do not require the same resources on the robot.
- Multiple commands can run concurrently
        
      - users will not end up with two different pieces of code attempting to set the same motor controller to different output values

