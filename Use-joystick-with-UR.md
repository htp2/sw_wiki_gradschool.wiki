utility_joy_to_depth_vel.py

This will take left joystick vertical position and output it to servo_depth_vel topic with scaling as specified. This is a short file. Very useful, but also easy to quickly change the parameters inside. 

There is a deadzone implemented to stop movement with small amounts of noise/drift on the joystick

The joy package only publishes new messages when values change, so this is taken care of so that the same velocity will be sent continuously between published messages from joy.