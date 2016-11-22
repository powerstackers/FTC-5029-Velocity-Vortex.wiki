# How distances are calculated

Judging distances in autonomous can be tricky, especially with mecanum drive. The math we use involves the motor encoders, the wheels themselves, and the input from the method call do decide how far the robot has moved.

The encoders on the AndyMark Neverest motors output 28 "ticks" per revolution of the *actual motor shaft*, not including the gearbox. With a 40:1 reduction gearbox, that translates to 1120 ticks per revolution of the motor's output shaft. This is the value we use in our calculations, and it would be different if we used 60:1 or 20:1 motors instead.

Additionally, we need to factor in the gear ratio between our motors and our gears. On our robot this year, we have a 2:3 gear ratio on our drive wheels; one rotation of the motor gives 1.5 rotations for the wheel. This increases the distance we travel with each turn of the motor by 50%, so it needs to be taken into account.

The distance traveled per one wheel rotation is a simple PI * diameter. Not hard at all.

In the code, this stuff is handled by a function called `cmToTicks`, which translates a distance in cm to the number of encoder ticks we would have to count to go that distance. This only works for straight forward and backwards, since you do not necessarily travel one wheel-circumference of distance per rotation when you are strafing with mecanum drive. The mathematical model for this is still in the works.

# BIG DISCLAIMER
Our current code is HELLA BROKEN. We haven't completely figured this all out yet, so our code is super janky and doesn't follow most of the math in here at all. We still haven't figured out how to calculate distances when moving in any direction other than straight forward or backward. We may just use an accelerometer and call it a day.