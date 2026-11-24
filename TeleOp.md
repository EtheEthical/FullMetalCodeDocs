---
id: "darkmode"
---

# Creating the TeleOp

Inside of a TeleOp, there need to be 4 things or else the code will not compile.  These things are a decorator, OpMode extension, init method, and loop method.

A completely blank TeleOp will look like this
 
```java
package org.firstinspires.ftc.teamcode;

import com.qualcomm.robotcore.eventloop.opmode.OpMode;
import com.qualcomm.robotcore.eventloop.opmode.TeleOp;

@TeleOp(name="TeleOp")
public class blank extends OpMode {
    @Override
    public void init() {

    }
    @Override
    public void loop() {

    }
}
```


Inside of a TeleOp file, it is also recommended to have a Pose object, the alliance color, and some basic drive code
```java
package org.firstinspires.ftc.teamcode;

import com.pedropathing.follower.Follower;
import com.pedropathing.math.Pose;
import com.qualcomm.robotcore.eventloop.opmode.OpMode;
import com.qualcomm.robotcore.eventloop.opmode.TeleOp;

import org.firstinspires.ftc.teamcode.pedro.Constants;

@TeleOp(name="TeleOp")
public class blank extends OpMode {
    Follower follower;
    Pose robotPose;
    boolean isBlueTeam;

    @Override
    public void init() {
        // Creates the follower from the motors/servos/sensors in the Control Hub
        follower = Constants.create(hardwareMap);
        follower.setPose(new Pose(20, 20, 90));
        boolean isBlueTeam = false;
    }

    @Override
    public void loop() {
        // Drive Code
        follower.manual(
                -gamepad1.left_stick_y, // Forward / Backwards
                gamepad1.left_stick_x, // Lateral Movement
                gamepad1.right_stick_x // Turn
        );

        // Change Team
        if (gamepad1.backWasPressed()) {
            isBlueTeam = !isBlueTeam;
        }

        // Update the pose object and have the follower update
        robotPose = follower.pose();
        follower.update();
    }
}
```



The code inside the init method will run once when you press init on the driver station, and the loop method runs once a tick while the OpMode is active.  This is the same for all OpModes


# Controlling Mechanical Parts

To control things such as servos, extra motors, and any other non-drive mechanical part.  You have to do the following:

```java
dataType name;

init() {
    name = (dataType) hardwareMap.dataTypeExtention.get(“Name on control hub”);
}

loop() {
    name.method(parameters);
}
```

The following table has the necessary information to declare and use most of the GoBilda parts, for a part that is not on this table, google the information with “GoBilda code docs” in the search bar.


| DataType | DataType Extension | Method (Parameter) |
| --- | --- | --- |
`Servo` | `servo` | `setPosition(double);` (0.0 - 1.0)
`DcMotor` | `dcMotor` | `setPower(double);` (-1.0 - 1.0)

# Using the controllers
To map the different actions to a game controller, you can use the gamepad1 and gamepad2 boolean methods from the gamepads.

When plugged into the Driver Station, gamepad1 can be activated by pressing START+A, and gamepad2 can be activated by pressing START+B.

gamepad1 is often the Driver and gamepad2 is often the operator.  The role of the driver is to drive and focus on potential defensive/offensive opportunities.  The role of the operator is to control any non-driving mechanisms depending on what the driver seems to want (ex: intaking, shooting, locking onto target), this requires some chemistry and practice between the driver and operator.

To get the different booleans can be used to detect what gamepad button has been pushed, which is what lets you use if statements to map controls to each controller, use the following table:

| Button | Boolean expression (returns true/false) |
| --- | --- |
A | `gamepad1.aWasPressed();`
B | `gamepad1.bWasPressed();`
X | `gamepad1.xWasPressed();`
Y | `gamepad1.yWasPressed();`
D-Pad Up | `gamepad1.dpadUpWasPressed();`
D-Pad Down | `gamepad1.dpadDownWasPressed();`
D-Pad Left | `gamepad1.dpadLeftWasPressed();`
D-Pad Right | `gamepad1.dpadRightWasPressed();`
Start | `gamepad1.startWasPressed();`
Back | `gamepad1.backWasPressed();`
Right Bumper | `gamepad1.right_bumper;`
Left Bumper | `gamepad1.left_bumper;`


The triggers and joysticks return double values instead, which can be converted into a boolean equation, but they are mostly used for other code, which requires a double input, such as controlling an arm, flywheel RPM, or any other variables that need to be changed on the fly.


| Keymapping | Method / Variable | Return Value |
| --- | --- | --- |
Left Joystick Y (up/down) | `gamepad1.left_stick_y` | between -1.0 and 1.0, default is 0.0
Left Joystick X (left/right) | `gamepad1.left_stick_x` | between -1.0 and 1.0, default is 0.0
Right Joystick Y (up/down) | `gamepad1.right_stick_y` | between -1.0 and 1.0, default is 0.0
Right Joystick X (left/right) | `gamepad1.right_stick_x` | between -1.0 and 1.0, default is 0.0
Right Trigger | `gamepad1.right_trigger` | between 0.0 and 1.0, default is 0.0
Left Trigger | `gamepad1.left_trigger` | between 0.0 and 1.0, default is 0.0

*Note: To use right/left trigger in a boolean expression, use a comparison to `(gamepad.right_trigger >= 0.2)`, this is a large enough value so it doesn’t get activated by accident, and a small enough value so it's easy to activate.*

# Telemetry
Telemetry is a very simple concept, it is what is displayed on the Control Hub, which is very useful for getting values needed for autonomous, debugging, and Controller Interfaces.

To use telemetry, you just have to add a line of telemetry (in `loop()`):
```java
telemetry.addData("Robot X", follower.pose.x());
telemetry.addData("Robot Y", follower.pose.y());
```
Output:
```
Robot X: 20.43
Robot Y: 39.95
```

Remember to call `telemetry.update()` once in your `loop()` with the rest of your update methods or **telemetry will not update**.

# Rules / Debugging
When programming, there are a few mandatory rules that must be followed or your code will not compile, run properly, or be actually used and not thrown out by a better programmer.  These rules are as follows:

- **NEVER USE A LOOP**, looping inside of a method will cause nothing else in the program to run while that loop is active, which in turn will cause a ton of headaches in the long run.
- **FORMAT YOUR CODE**, formatting your code is very simple, just use proper indentation, some comments when needed, and just keep your code clean.  This isn’t that big of an issue, but if you don’t keep your codebase clean, you will pay the price at one point or another.
- **NAME YOUR VARIABLES**, using variable names such as `a` or `thing` are **NOT VALID** and you will get your right to code revoked if you use these variable names, be descriptive, and do not name your variable something stupid.

Debugging a program is likely simpler than you might think, some common practices you can use are incremental development, listening to Android Studio, and remembering your semicolons.  While programming, you have likely gotten this error or something similar:

![ErrorNoImport](./TeleOp/ErrorNoImport.png)

This error just means that you don’t have an import, to fix this simply click over one of the errors in the text editor, and click the ‘import class’ button, and if it prompts you, click the one from pedropathing.

![FixThat](./TeleOp/FixThat.png)

If you cannot import the class properly, then you should compare your `build.gradle` and `build.dependencies.gradle` to another team's repository, or the current [PedroPathing Quickstart Repository](https://github.com/Pedro-Pathing/Quickstart).

If you come across any errors you cannot fix, consult someone who knows more than you, and if they can’t fix it, keep testing, programming is not a linear job.  You are going to come across issues, and you might not have all the answers, it's your job to come up with the answers and fix your own problems.  Do your research, **DO NOT VIBECODE**, and good luck!
