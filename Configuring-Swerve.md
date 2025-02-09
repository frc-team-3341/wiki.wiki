## Swerve Can Ids
Try and configure the can ids individually since sometimes the factory defaults to can id 0 and multiple modules will resolve to the same can id. To fix this isolate one module at a time and configure. Make sure to update all software for SparkMax and Cancoder to the latest version.
The following table will show our can id numbering protocol. It is important we follow this for all swerve chassis. Make sure to create labels to put on the physical modules to show the can id
 
| Module Location | Drive SparkMax | Turn SparkMax | CanCoder |
| --------------- | -------------- | ------------- | -------- |
| Front Left      | 1              | 2             | 9        |
| Front Right     | 3              | 4             | 10       |
| Back Right      | 5              | 6             | 11       |
| Back Left       | 7              | 8             | 12       |

The PDH should be set to can id 15. Other can ids required for other subsystems should start at 20.

## Finding CanCoder Offsets
Put the swerve modules up on blocks and use some metal or wood to completely straighten out the wheels to make sure they all facing front parallel. 
![image](https://github.com/user-attachments/assets/1745503d-2ae1-42b3-890e-a4e6cb546531)

Open up phoenix turner x and connect to the robot. Select a module and go to the output tab. You should be able to read the value of the cancoder. It will oscillate a little bit so do the best to find the average value. At the time of writing the offsets are displayed in rotations. Make note of this value and repeat for all 4 modules.
