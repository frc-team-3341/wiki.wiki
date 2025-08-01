**Steps:**
1. Connect to the robot wifi
2. Open VSCode (make sure it's the WPILib one, not the normal one)
3. Open Driver Station (input team number by clicking on the gear on the left side - make sure it's 3341 like in the image)
<img width="1274" height="295" alt="image" src="https://github.com/user-attachments/assets/b320b8d9-4ddd-402a-afa9-739b8b4f0d7c" />
4. Press on the little WPILib icon on the top right corner in VSCode, then select "deploy code" in the dropdown or search it in the panel (you will see once the code has been pushed to the robot in the terminal)
<img width="1289" height="184" alt="image" src="https://github.com/user-attachments/assets/e51c8a4d-330f-49d8-b3bc-5d6a2ca68a17" />
5. Now, select tele-op or auto on your driverstation, but before that, make sure no one can get hurt and yell "ROBOT HOT!!!"

***

**Checking Joysticks**
Click on the second to last button on the left to see all the joysticks that are connected. If you don't see the joystick you just plugged in, press rescan and it should pop up (give it a bit of time if it doesn't but it's usually very quick). Make sure the port number shown on the driver station for some Controller A is the same in the code. For example: `private final CommandXboxController drivingXbox = new CommandXboxController(0);` - here the port is 0 so it should be 0 on controller listing as seen in the image below. 

You can also click on each controller and press buttons and move the joystick to see which button is which (TODO: need to update image for a better visual).

<img width="788" height="316" alt="image" src="https://github.com/user-attachments/assets/a9787cf1-c5ff-44af-9434-a04b0ca3cf79" />
