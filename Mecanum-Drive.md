# Mecanum Drive
This year, our robot is using a mecanum drive system. In mecanum drive, the robot has four wheels with rollers on them, where the rollers are angled at 45 degrees. This allows the robot to move in any direction, as well as rotate. We think this drive system will give us an advantage in this year's game. This page goes through our method for controlling the robot, line-by-line. The code can be found in `com.powerstackers.velocity.common.VelRobot.setMovement()`.

## Reason for this method
You may be wondering: "Why did you take this complicated math-ey route of controlling your motors? Isn't there a much simpler way of getting values for each motor that doesn't involve all this math?" The answer is yes, there is a much easier way. However, the way our code works has one advantage: by separating out the direction, we can change the direction coming from the joysticks based on some other input. So, for example, we could add a gyroscope to our robot and make it so that the joysticks are locked to the orientation of the *field*, rather than to the robot. Meaning, pushing the stick forward made the robot move away from the driver, not necessarily forward relative to itself. We're not even sure if we're going to use this feature, but it's pretty nifty to have nonetheless. And since we've abstracted away the joysticks themselves, it makes the robot much easier to move in autonomous as well.

## Inside the robot
### Normalizing and Basic Values
We need to do some conditioning on the values that are fed into our method when it's first called. For starters, the angle we are given will be slightly wrong for our drive configuration. It would be fine if we had a cross layout, where the motors turn on the x and y axes. However, we are set up with an X layout, where all the wheels are offset by 45 degrees. We can fix this problem by adding `PI/4` radians to the angle.

    angle += PI/4;

Next, we cut the rotation value in half. We don't need to spin *quite* that fast.

    rotation *= 0.5;

The next thing to do is to fix the speed so that moving forwards moves at full speed. If we didn't do this, we would only be able to move at 0.707 our top speed, since we are rotated 45 degrees.

    speed *= sqrt(2);

The last values to calculate are the sine and cosine of the angle. We will use these to get back the x and y components of the joystick and determine how fast to move the robot's wheels.

    double sinDir = sin(angle);
    double cosDir = cos(angle);


### Motor Multipliers
To calculate the speed for each motor, we need to get back either the x or y part of the joystick value. Since sine and cosine are both y or x divided by the hypotenuse, and the speed *is* the hypotenuse, multiplying the speed by either sine or cosine will give us back our y or x. Additionally, motors that are diagonally from each other will need to spin in opposite directions from each other (assuming that none are set to be "reversed"), so the back 2 motors need to be multiplied by -1. Finally, the rotation is added to each multiplier.

    double multipliers[] = new double[4];
    multipliers[0] = (speed * sinDir) + rotation;
    multipliers[1] = (speed * cosDir) + rotation;
    multipliers[2] = (speed * -cosDir) + rotation;
    multipliers[3] = (speed * -sinDir) + rotation;

### Normalizing Motor Speeds
The problem with this method is that the motor values must be between 1 and -1, but the multipliers could go outside that range. So, we have to normalize the multipliers. We need to keep the ratio from one multiplier to another, but they all can't go over 1 in either direction. The way we handle this is by dividing each multiplier by the absolute value of the *largest* multiplier. Then, the largest number will have a magnitude of 1, and all the numbers will maintain the same ratio with each other. 

    double largest = abs(multipliers[0]);
    for (int i = 1; i < 4; i++) {
        if (abs(multipliers[i]) > largest)
            largest = abs(multipliers[i]);
    }

    // Only normalize multipliers if largest exceeds 1.0
    if(largest > 1.0) {
        for (int i = 0; i < 4; i++) {
            multipliers[i] = multipliers[i] / largest;
        }
    }

**NOTE**: This only happens when one of the values goes over the maximum. If we don't make this distinction, then at least one of the values will *always* be 1, which causes our robot to move faster than we want.
Now all that's left is to assign the multiplier value to each motor, and we're done! This method gets called over and over as the robot runs, constantly recalculating the motor settings.

## Inside the joystick
The joystick needs to be able to provide us with three values: a direction (in radians), a translation speed, and a rotation speed. But, we only have two joysticks with x/y coordinate values. So, we need some kind of method that will translate the x/y values from the joystick into the vector components that we need.

The rotation speed is the simplest one; we simply take the x component of the right stick, which ranges from -1:1, exactly what we need. There is nothing special there.

    public static double mecSpinFromJoystick(Gamepad pad) {
        return (double) pad.right_stick_x;
    }

For the movement speed, we have a similarly easy time. If we assume that the joystick value will never be more than one unit away from the center, we can use the Pythagorean theorem to determine the movement speed. The speed result will always be positive, since we square both the x and y values.

    public static double mecSpeedFromJoystick(Gamepad pad) {
        return Math.sqrt((pad.left_stick_y * pad.left_stick_y)
                + (pad.left_stick_x * pad.left_stick_x));
    }

The last part to take care of is the direction. If we use the joystick x and y positions as inputs to an inverse tangent function, we can get the angle of the joystick in return. We had previously implemented this ability ourselves, but then we discovered that Java will handle it for us.

    public static double mecDirectionFromJoystick(Gamepad pad) {
        return Math.atan2(-pad.left_stick_y, pad.left_stick_x);
    }

# Example
Since *some* among us can't figure it out exactly, here's what it will look like when you call it. This assumes you've created a `VelRobot` object inside an `Opmode` class.

    robot.setMovement( VelRobot.mecDirectionFromJoystick(this.gamepad),
        VelRobot.mecSpeedFromJoystick(this.gamepad),
        VelRobot.mecSpinFromJoystick(this.gamepad));

# References
Some of our code was borrowed from [this method](https://robotpy.readthedocs.io/en/2015.0.2/_modules/wpilib/robotdrive.html#RobotDrive.mecanumDrive_Polar) in RobotPy WPILib. We had tried to make one originally, and gotten pretty close, but made some mistakes. :(

Our original code is based off of a document written by Ian McInerny of FRC team 2022, which you can read [here](http://thinktank.wpi.edu/resources/346/ControllingMecanumDrive.pdf).