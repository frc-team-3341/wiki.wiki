### This uses the 2.4ghz band on the radio which is prone to signal drop off and poor connection at school because of other device interference.
### Either use a different radio for testing or set up an access point

Wiki for new radios https://frc-radio.vivid-hosting.net/getting-started/usage/programming-your-radio
Chief Delphi post https://www.chiefdelphi.com/t/2024-champs-radio-at-home/464481

**Step One:**
Unplug/Power down the radio

**Step Two:**
Remove the sticker from the back of the radio covering the dip switches.
![image](https://github.com/user-attachments/assets/8c472753-0957-4c98-8bea-f9fe712bc3f1)

**Step Three:**
Flip dip switch 3 to the on position. (This will allow the robot to make an access point in 2.4 ghz channel)
![image](https://github.com/user-attachments/assets/1edc2e7a-e1b9-43a5-bdf9-faab30a624e8)

**Step Four:**
Plug in and boot your radio

**Step Five:**
Plug in your pc to the DS port and go to [http://10.33.41.1](http://10.33.41.1/) in a web browser (if this doesn't work try 192.168.69.1 or radio.local). Then ensure that you are in “Robot Radio Mode”, team number is 3341, and assign two WPA Keys (Please use option16) (one for 6ghz connection and one for 2.4ghz access point) and “configure” the radio. Once the settings are applied you may need to reboot your radio.
<img width="914" alt="image" src="https://github.com/user-attachments/assets/cca8d7f2-2414-4f1b-a476-ddff62c4b3f4">

**Step Six:**
You should be able to connect to your robot under the wifi name FRC-3341 with the password you assigned under WPA key for 2.4ghz access point(option16)

### Connection Issues
If you are having trouble connecting to the admin page go to window settings -> ethernet -> network under ip settings click edit (windows 10). Set these values
![image](https://github.com/user-attachments/assets/aa2a08d6-04ec-4bfc-b8f1-2241f7c0f650)
