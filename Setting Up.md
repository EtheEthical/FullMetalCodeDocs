---
id: "darkmode"
---

# Installing the Software
## Prerequisites:
- You **MUST** have a personal computer to use for robotics, if you don’t we have a very limited number of laptops that you can write code on, but it is highly recommended that our programmers have their own laptop.
- It is highly recommended to have a basic understanding of conditionals, variables, Java Syntax, and object-oriented programming (If you don’t know about Java, this guide is very useful!)
- Windows is preferred for FTC Code, but if you have a Mac, you can navigate to the [MacOS Installation guide](MacOS.md), which has a slightly different way of compiling code to the robot.  (If you have linux, follow the windows guide for compiling code, with any exceptions for the specific distro you are using)

## Download Links:
- [Android Studio](https://developer.android.com/studio)
- [Git](https://git-scm.com/install/windows)
- [ADB](https://developer.android.com/tools/releases/platform-tools) (MacOS)

Once you are setup with all of the software you need, sign to GitHub on Android Studio and clone the repository:

![CloneRepo](./Setting%20Up/CloneRepo.png)

*Replace ‘2026’ with the current year of the season and select YOUR TEAM’S repository, then click clone in the bottom right of the popup (The current active teams at the time of writing this are the Kestrels, Peregrines, Phoenixes, and Penguins).*


# Compiling Code to the robot
To compile code to the robot, simply plug in the orange USB-A to USB-C cable into your computer on the USB-A side, and the USB-C Side into the USB-C Port on the control hub.  Then click the reload/play button on android studio and wait 15-45 seconds for the code to compile.  
*(Mac users, please use the [MacOS Guide](./MacOS.md) for this step)*

![Compiling](./Setting%20Up/compiling.png)


*Medium Phone API 35 should say REV Control Hub once you are connected*

# Project Structure
Inside of each project, there is a branch for the current competition.  Normally there is one for qualifiers, one for regional/state competitions, and one for offseason events.

You can change your branch using the following steps:

![Branch Change](./Setting%20Up/branch.png)

To navigate to where you start writing code, go to the `TeamCode/java/org/firstinspires/ftc/teamcode` directory (on Android Studio, the directory with one folder in them will show as one folder, with a period in between the folder names).

![paths](./Setting%20Up/paths.png)


Here is where you make your different OpModes and Configuration files.  **You almost never need to leave this directory.**


Once you are in here, you can right click on the org.firstinspires.ftc.teamcode click create, Java Class, and name it to start writing code (you do not need to add the .java extension at the end of the filename, Android Studio will do it for you)

![Creating a Class](./Setting%20Up/CreateClass.png)


After you have your file setup, you can start writing code!
- [TeleOp Guide](TeleOp.md)
- [Autonomous Guide](Autonomous.md)
