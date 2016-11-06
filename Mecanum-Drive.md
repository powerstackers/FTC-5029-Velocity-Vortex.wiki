# Mecanum Drive
This year, our robot is using a mecanum drive system. In mecanum drive, the robot has four wheels with rollers on them, where the rollers are angled at 45 degrees. This allows the robot to move in any direction, as well as rotate. We think this drive system will give us an advantage in this year's game.

## Reason for this method
You may be wondering: "Why did you take this complicated math-ey route of controlling your motors? Isn't there a much simpler way of getting values for each motor that doesn't involve all this math?" The answer is yes, there is a much easier way. However, the way our code works has one advantage: by separating out the direction, we can change the direction coming from the joysticks based on some other input. So, for example, we could add a gyroscope to our robot and make it so that the joysticks are locked to the orientation of the *field*, rather than to the robot. Meaning, pushing the stick forward made the robot move away from the driver, not necessarily forward relative to itself. We're not even sure if we're going to use this feature, but it's pretty nifty to have nonetheless. And since we've abstracted away the joysticks themselves, it makes the robot much easier to move in autonomous as well.

# How it works
## Inside the robot
Our system is based off of a document written by Ian McInerny of FRC team 2022, which you can read [here](http://thinktank.wpi.edu/resources/346/ControllingMecanumDrive.pdf). The code for controlling the wheels is found in `com.powerstackers.velocity.common.VelRobot`.

The `setMovement()` method is where all the magic happens. The concept is to use vector addition and trigonometry. We are given a direction, magnitude, and spin speed, and must calculate the settings for each motor. That's handled by this chunk of code:

    double multipliers[] = new double[4];
    multipliers[0] = (speed * Math.sin(angle + (Math.PI/4))) + rotation;
    multipliers[1] = (speed * Math.cos(angle + (Math.PI/4))) + rotation;
    multipliers[2] = (speed * -Math.cos(angle + (Math.PI/4))) + rotation;
    multipliers[3] = (speed * -Math.sin(angle + (Math.PI/4))) + rotation;

This records a multiplier for each motor, a ratio telling us how fast that motor should be spinning. They are calculated by taking the x or y component of the movement vector (direction and speed together) and assigning part of the vector to each motor.

The problem with this method is that the multiplier values range from -2:2, where the actual motor settings can only go from -1:1. So, we have to normalize the multipliers. We need to keep the ratio from one multiplier to another, but they all can't go over 1 in either direction. The way we handle this is by dividing each multiplier by the absolute value of the largest multiplier. Then, the largest number will have a magnitude of 1, and all the numbers will maintain the same ratio with each other.

    double largest = abs(multipliers[0]);
    for (int i = 1; i < 4; i++) {
        if (abs(multipliers[i]) > largest)
            largest = abs(multipliers[i]);
    }

    for (int i = 0; i < 4; i++) {
        multipliers[i] = multipliers[i] / largest;
    }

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

The direction is the hardest part, and this involves a little trigonometry. We are given the x and y coordinates of our joystick, and we must figure out what angle those coordinates are pointing to (on our assumed unit circle). We can use the inverse tangent function to do this for us, but that function will return a value between 45 and -45 degrees, which excludes half of the possible angles. So, we've got a little bit of logic built in that will determine what quadrant our angle should be in, and adds the value needed to correct it. Everything in radians, of course.

    public static double mecDirectionFromJoystick(Gamepad pad) {
        double x = pad.left_stick_x;
        double y = -pad.left_stick_y;   // The Y stick is inverted

        // If x is exactly 0, atan will be undefined. In that case, our angle is either 90 or 270.
        if (x == 0) {
            return ((y > 0)? Math.PI / 2 : (Math.PI * 3) / 2);
        } else {
            double atan = Math.atan(y / x);

            // Make sure the angle is in the right quadrant.
            if (x > 0) {
                return ((y > 0)? atan : atan + (Math.PI * 2));
            } else {
                return atan + Math.PI;
            }
        }
    }

# Example
Since *some* among us can't figure it out exactly, here's what it will look like when you call it. This assumes you've created a `VelRobot` object inside an `Opmode` class.

    robot.setMovement( VelRobot.mecDirectionFromJoystick(this.gamepad),
        VelRobot.mecSpeedFromJoystick(this.gamepad),
        VelRobot.mecSpinFromJoystick(this.gamepad));