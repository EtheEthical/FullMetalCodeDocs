---
id: "darkmode"
---

# MacOS Installation Guide
- First, you need to download Android Studio, Git, and ADB (Android Debugging Bridge) from the [Setting Up Page](Setting%20Up.md)

- Unarchive the ADB Archive and place the folder somewhere memorable (such as Documents)

- Continue using the guide on the Setting Up Page to continue and write your code normally.  Compiling code to the robot is where MacOS becomes annoying to use.

*You can now continue following along in [Setting Up](./Setting%20Up.md) starting at the repository cloning step.*

# Compiling Code on MacOS
To compile code to the robot on MacOS, first you have to build the code and download all of the dependencies by pushing the `gradle sync` button and `build project` button *(order shown below)*

![CloneRepo](./MacOS/Compile.png)

*Note that you only have to do this step after modifying the dependencies or gradle config*

Once you have successfully synced and built the project, you can finally push the code onto the robot.  (This downloads the dependences needed from the internet, which you cannot do while connected to the robot’s WiFi, but you can on windows)

Connect to the robot’s WiFi network via turning on the robot, and entering the password (The password for each robot should be written on the workshop door)

Then you have to open the terminal and run `cd /path/to/your/adb/folder/` (note that ‘cd’ stands for ‘change directory’) once you are in the adb folder, run the command `./adb connect 192.168.43.1:5555` in the terminal.  
If you would like, you can create a simple `./connect.sh` script to auto run this so you don’t have to have the IP memorized.

You should see “Connection Successful” or something similar in the terminal window, once you see this you can head over to android studio and click the play/reload button

![Pusher](./MacOS/Pusher.png)


*Medium Phone API 35 should say REV Control Hub once you are connected*

Wait 15-60 seconds until it says compile successfully in the bottom right and you’ve successfully compiled code to a robot!

Disconnecting From the Robot
This step is very important otherwise you might have to completely restart the robot and your computer before you can compile code again.

Before turning off the robot, switching WiFi networks, or closing the terminal, run the command `./adb disconnect` in the terminal.  If you do not do this next time you try to connect in the terminal it will say “already connected” and you have to restart your computer and the robot to reconnect.

