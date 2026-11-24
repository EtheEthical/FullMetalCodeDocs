---
id: "darkmode"
---

# Autonomous Guide
In autonomous pathing, we use PedroPathing and other resources to convert the field into a 2D plane where we can write code to have the robot follow paths from different points/poses on the plane, and complete actions.  All without going off track.

## Poses
Poses are single points on the field with three attributes:
- x (double)
- y (double)
- heading (double, radians)

Each pose should be a single point where you 100% want the robot to be, for example, having a shoot pose, park pose, or intake pose would be ideal, having a pose for each point on the path is not what points are for.

You can create a point with the following code (which is also an example autonomous file)

```java
package org.firstinspires.ftc.teamcode;

import com.pedropathing.follower.Follower;
import com.pedropathing.math.Pose;
import com.qualcomm.robotcore.eventloop.opmode.Autonomous;
import com.qualcomm.robotcore.eventloop.opmode.OpMode;

@Autonomous(name="Autonomous")
public class blank extends OpMode {

    Pose startPose = new Pose(30, 7, Math.toRadians(90));
    Pose shootPose = new Pose(60, 25, Math.toRadians(100));
    Pose endPose = new Pose(8, 92, Math.toRadians(0));

    Follower follower;

    @Override
    public void init() {
        follower.setPose(startPose);

    }

    @Override
    public void loop() {

    }
}
```

You can also easily get the specific rough estimate points of a path by going to the [Pedropathing Visualizer](https://visualizer.pedropathing.com/) and dragging the robot to a point, this is also where you can make full autonomous paths and put the points into your autonomous file.

## Paths
Paths combine two or more points together to create a smooth trajectory for the robot to follow, you can create a path as follows

The two types of paths are lines and curves, both of which are seen in the example below.

```java
package org.firstinspires.ftc.teamcode;

import com.pedropathing.follower.Follower;
import com.pedropathing.math.Pose;
import com.qualcomm.robotcore.eventloop.opmode.Autonomous;
import com.qualcomm.robotcore.eventloop.opmode.OpMode;

@Autonomous(name="Autonomous")
public class blank extends OpMode {

    Pose startPose = new Pose(20, 50, Math.toRadians(90));
    Pose shootPose = new Pose(50, 60, Math.toRadians(80));
    Pose parkPose = new Pose(90, 40, Math.toRadians(0));

    // Heading is irrelevenat here
    Pose shootPoseControlPoint = new Pose(16, 50, 0);

    Path startToShoot;
    Path shootToPark;

    Follower follower;

    @Override
    public void init() {
        follower.setPose(startPose);
        
        // Straight line that starts from the startPose and moves to the shootPose
        startToShoot = line(startPose, shootPose)
            .linear(startPose, shootPose);

        // Curved path that starts from shootPose and ends at parkPose, using a control point
        shootToPark = curve(shootPose, shootPoseControlPoint, parkPose)
            .linear(shootPose, parkPose);
        
    }

    @Override
    public void loop() {

    }
}
```

Lines are simply straight lines from point A to B, Curves use one or more control points, which are points used in a [bezier curve](https://en.wikipedia.org/wiki/B%C3%A9zier_curve) formula to generate a curve.  Most people generate their control points in the [PedroPathing Visualizer](https://visualizer.pedropathing.com/).

The `.linear(Pose A, Pose B)` code at the end of each path is just the control of the heading of the robot throughout the path.  For almost every single purpose, you want to use the `.linear()` method, and passing through the first pose in the path, and the last pose in the path as parameters.

## Following the paths

But of course, just creating these paths isn't enough, so we use switch cases, which are like if statements repeated if you don't already know, to execute code sequentially following the paths, in the order we decide.

The format for the switch cases is an integer variable, which is used to determine the current path state (often called `pathState`), and in each individual case, you write: ` if (!follower.isBusy()) { // Your code here }`, this is to prevent yourself from running a path before the previous path is complete.  After your switch case is done, you should set your path state variable equal to `-1`, the sentinal value to prevent any more unwanted code from running.

```java
package org.firstinspires.ftc.teamcode;

import com.pedropathing.follower.Follower;
import com.pedropathing.math.Pose;
import com.qualcomm.robotcore.eventloop.opmode.Autonomous;
import com.qualcomm.robotcore.eventloop.opmode.OpMode;

@Autonomous(name="Autonomous")
public class blank extends OpMode {

    Pose startPose = new Pose(20, 50, Math.toRadians(90));
    Pose shootPose = new Pose(50, 60, Math.toRadians(80));
    Pose parkPose = new Pose(90, 40, Math.toRadians(0));

    // Heading is irrelevenat here
    Pose shootPoseControlPoint = new Pose(16, 50, 0);

    Path startToShoot;
    Path shootToPark;

    Follower follower;

    @Override
    public void init() {
        follower.setPose(startPose);
        
        // Straight line that starts from the startPose and moves to the shootPose
        startToShoot = line(startPose, shootPose)
            .linear(startPose, shootPose);

        // Curved path that starts from shootPose and ends at parkPose, using a control point
        shootToPark = curve(shootPose, shootPoseControlPoint, parkPose)
            .linear(shootPose, parkPose);
        
    }

    @Override
    public void loop() {
        int pathState = 0;

        switch (pathState) {
            case 1:
                if (!follower.isBusy()) {
                    follower.follow(startToShoot);
                    pathState = 2;
                }
                break;
            case 2:
                if (!follower.isBusy()) {
                    // run launcher code here (in next section)
                    case = 3;
                }
                break;
            case 3:
                if (!follower.isBusy()) {
                    follower.follow(shootToPark);
                    case = -1
                }
                break;
                
        }

    }

}
```

## Actions

You can also use other TeleOp methods inside of autonomous.  You can use these methods to, for example, run flywheels, intakes, control servos, and more.  A full example of an autonomous is below, you can use this as a refernce for writing your own autonomous paths.

```java
package org.firstinspires.ftc.teamcode;

import com.pedropathing.follower.Follower;
import com.pedropathing.math.Pose;
import com.qualcomm.robotcore.eventloop.opmode.Autonomous;
import com.qualcomm.robotcore.eventloop.opmode.OpMode;


@Autonomous(name="Autonomous")
public class blank extends OpMode {

    DcMotor flyWheel, intake;

    Pose startPose = new Pose(20, 50, Math.toRadians(90));
    Pose shootPose = new Pose(50, 60, Math.toRadians(80));
    Pose parkPose = new Pose(90, 40, Math.toRadians(0));

    // Heading is irrelevenat here
    Pose shootPoseControlPoint = new Pose(16, 50, 0);

    Path startToShoot;
    Path shootToPark;

    Follower follower;

    @Override
    public void init() {
        follower.setPose(startPose);
        
        // Straight line that starts from the startPose and moves to the shootPose
        startToShoot = line(startPose, shootPose)
            .linear(startPose, shootPose);

        // Curved path that starts from shootPose and ends at parkPose, using a control point
        shootToPark = curve(shootPose, shootPoseControlPoint, parkPose)
            .linear(shootPose, parkPose);

        flyWheel = (DcMotor) hardwareMap.dcMotor.get("flywheel");
        intake = (DcMotor) hardwareMap.dcMotor.get("intake");
        
    }

    @Override
    public void loop() {
        int pathState = 0;

        switch (pathState) {
            case 1:
                if (!follower.isBusy()) {
                    follower.follow(startToShoot);
                    pathState = 2;
                }
                break;
            case 2:
                if (!follower.isBusy()) {
                        flyWheel.setPower(1);
                        intake.setPower(1);
                        case = 3;
                    }
                    break;
                break;
            case 3:
                if (!follower.isBusy()) {
                    follower.follow(shootToPark);
                    case = -1
                }
                break;
                
        }

    }

}
```

This code does have an error though, it spins the flywheel and intake for a single tick before moving onto the next case, we can easily fix this by using timers, something very important for autonomous pathing.

## Timers
Timers are very simple, they count miliseconds, a very simple documentation table can be found below for how they work.

| Method | Parameters | Return |
| --- | --- | --- |
| `ElapsedTime.reset()` | *None* | *void*
| `ElapsedTime.seconds()` | *None* | double seconds
| `ElapsedTime.milliseconds()` | *None* | double miliseconds

```java
import com.qualcomm.robotcore.util.ElapsedTime;

ElapsedTime timer;
```

Example code can be found below using timers inside of an autonomous

```java
package org.firstinspires.ftc.teamcode;

import com.pedropathing.follower.Follower;
import com.pedropathing.math.Pose;
import com.qualcomm.robotcore.eventloop.opmode.Autonomous;
import com.qualcomm.robotcore.eventloop.opmode.OpMode;
import com.qualcomm.robotcore.util.ElapsedTime;


@Autonomous(name="Autonomous")
public class blank extends OpMode {

    DcMotor flyWheel, intake;

    ElapsedTime timer;

    Pose startPose = new Pose(20, 50, Math.toRadians(90));
    Pose shootPose = new Pose(50, 60, Math.toRadians(80));
    Pose parkPose = new Pose(90, 40, Math.toRadians(0));

    // Heading is irrelevenat here
    Pose shootPoseControlPoint = new Pose(16, 50, 0);

    Path startToShoot;
    Path shootToPark;

    Follower follower;

    @Override
    public void init() {
        follower.setPose(startPose);
        
        // Straight line that starts from the startPose and moves to the shootPose
        startToShoot = line(startPose, shootPose)
            .linear(startPose, shootPose);

        // Curved path that starts from shootPose and ends at parkPose, using a control point
        shootToPark = curve(shootPose, shootPoseControlPoint, parkPose)
            .linear(shootPose, parkPose);

        flyWheel = (DcMotor) hardwareMap.dcMotor.get("flywheel");
        intake = (DcMotor) hardwareMap.dcMotor.get("intake");
        
    }

    @Override
    public void loop() {
        int pathState = 0;

        switch (pathState) {
            case 1:
                if (!follower.isBusy()) {
                    follower.follow(startToShoot);
                    pathState = 2;
                }
                break;
            case 2:
                if (!follower.isBusy()) {
                    timer.reset();
                    if (timer.seconds() <= 4.5) {
                        flyWheel.setPower(1);
                        intake.setPower(1);
                    }
                    else {
                        flyWheel.setPower(0);
                        intake.setPower(0);
                        case = 3;
                    }
                    break;
                }
                break;
            case 3:
                if (!follower.isBusy()) {
                    follower.follow(shootToPark);
                    case = -1
                }
                break;
                
        }

    }

}
```

## Other Override methods

There are also more override methods, just like loop() and init(), but just not required for a program to run.  These methods are as follows:
| Method | Runtime |
| --- | --- |
`public void start() { // Your code here }` | Once, immediently after init finished and before loop starts.
`public void init_loop() { // Your code here }` | Runs every single tick while Init is active.

the `start()` method is mostly used for resetting the timer, however there are some more cases where this can be useful.

The `init_loop()` method is useful for creaing controller user interfaces on the Driver Station by using TeleOp code to modify telemetry values displayed on the control hub.

## Go Code!
What you know know after reading this guide is everything you need to start writing autonomous code.  Use this as a guide, debug everything, and remember to have fun!