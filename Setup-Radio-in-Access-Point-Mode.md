Make sure you have a vh-109 radio and rh-113 radio with all dip switches off and with the latest firmware.

1. Connect VH-109 radio to robot roborio and give it power. Connect to radio admin page, select **robot radio mode** , put **3341** in team number, keep SSID suffix empty, set password as **option16**. Then apply the configuration and give it about 10 seconds then power off.
2. Connect VH-113 radio to provide power over ethernet with wall adapter. Connect to radio admin page, select **access point mode** , put **3341** in team number, set password as **option16**, select any number from list. Apply configuration.

Once both radios are configured make sure the robot is off and the vh-113 access point radio is on. Wait for sys light to stop blinking and be solid. Then turn on robot and wait for sys light to stop blinking and be solid and the 6 ghz light is a solid blue. This means the robot radio has connected to the access point. Connect ethernet from laptop to access point radio and confirm communications through driver station. You might need to disconnect from other wifi in order for it to work.

If power is ever lost to the vh-113 access point radio you will need to turn off the robot and restart the above process. It is not able to regain connection as of writing.