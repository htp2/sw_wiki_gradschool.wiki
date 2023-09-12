# Move Continuum Manipulator Using Optical Tracker

curved_drilling/scripts/demo_atracsys_to_bend_pos.py

curved_drilling/scripts/demo_atracsys_to_bend_vel.py

These two scripts have corresponding launch files:

```roslaunch curved_drilling demo_atracsys_to_bend_pos.launch```

```roslaunch curved_drilling demo_atracsys_to_bend_vel.launch```

Both of these will read the rotation angle of an optical tracker marker and map it to either bend position or bend velocity on the continuum manipulator (CM). This is a good **simple** example of using the optical tracker and CM at the same time, and makes for a nice demo.

One thing that could be achieved with a little bit of work would be to attach the optical marker to the actuation unit, and use a slightly modified version of this code to point the CM in a constant direction (e.g. at the camera) regardless of how the actuation unit is moved