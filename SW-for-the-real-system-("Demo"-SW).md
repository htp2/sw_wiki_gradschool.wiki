NOTE: Almost all of these scripts have things print to the terminal and/or require keyboard presses
Sometimes when you start a launch file with many things in it, it can be hard to see these messages.
If you run into this issue, remove the demo script from the launch file, and then run it in a different terminal

# Getting Started:
The most complete version of SW that runs on the real system is in the curved_drilling repo (https://git.lcsr.jhu.edu/bigss/curved_drilling)
As of writing the newest version of the code was in a branch called simple_handoff, but that may have been pushed to main by the time you see this. Go through the README.md to pull all of the dependencies and get started.

# System Components

## Continuum Manipulator (CM) Actuation
We will control the actuation unit (as well as the roll actuator if desired) via a CAN serial interface. See this page:
https://github.com/htp2/sw_wiki_gradschool/wiki/CAN-Interface-(CM-actuation)

## Optical Tracker
See this page:
https://github.com/htp2/sw_wiki_gradschool/wiki/Optical-tracking-%E2%80%90-Atracsys

## UR Robots
Without exaggeration, there are probably at least 10 different ways you can control the UR robots. Nowadays with ROS2 there is pretty good support directly from the company for control, this wasn't the case when the original BIGSS SW was written or later with ROS1 implementation. Previous folks in the lab (e.g. I think Ryan Murphy primarily) did their own CISST-based interface with the CB2 UR Robots (it lives in https://git.lcsr.jhu.edu/bigss/util/-/tree/devel/universalRobot). However, I switched over to using the sawUniversalRobot package (for which there is both a ROS1 and ROS2 implementation). This was written primarily by (and actively maintained) by Dr. Kazanzides and has worked well for me (https://github.com/jhu-saw/sawUniversalRobot). It uses the crtk convention for topic naming, which is very useful.

As an example, see the following for how to set params such as ip address, rate, etc.

```roslaunch curved_drilling bayview_ur10e.launch```

Cartesian and joint level commands and info are exposed to ros topics using the crtk convention (https://github.com/collaborative-robotics/documentation/wiki/Robot-API)

NOTE: On the newer e-series robots, the robot state information will always be able to be read and published no matter the robot mode, however, in order to issue commands to the robot, it must be in the Remote Control mode (as opposed to "local") which can be set via the teach pendant. If you change the mode, you likely will need to restart the ROS node.

# Handeye calibration

[Handeye Calibration](https://github.com/htp2/sw_wiki_gradschool/wiki/Handeye-Calibration)

# Other Calibrations

[Other Calibration Routines](https://github.com/htp2/sw_wiki_gradschool/wiki/Other-Calibration-Routines)

# Demos

## Demo: Match / Follow EEF orientation to marker orientation
The idea here is to show an integration of the robot and optical tracker, it also requires handeye calibration to be completed. You will choose a marker body to act as the "goal" orientation for the robot, and then the robot will try to match that orientation as you move it around. The position will not move. 

You run the launch file, then you will be prompted to get the reference / "zero" alignment and press enter to collect that. After that, pressing enter again will start robot movement. 

NOTE: for most transparent results, try to align the initial orientation of the robot eef with the marker body. This will make it easier to visualize the orientation matching. An rviz window will open to help you visualize the robot eef and the marker body and be sure all the frames are present and correct. Several of the utility scripts above will be used for visualization and/or to close the loop for tf.

```roslaunch curved_drilling demo_match_eef_orientation_to_marker.launch```

# Demo: Depth to bend

Idea here is to set the bend angle of the CM based on the current depth of the tracked tool (either via a marker on handheld unit or the insertion depth from the robot). Currently these were implemented linearly, but any function/behavior could be put in its place.

demo_depth_to_bend.py

roslaunch curved_drilling demo_depth_to_bend_handheld.launch
roslaunch curved_drilling demo_depth_to_bend_robot.launch

## TODO: Other demos
* demo_arc_commands.py

Basically g-code for go to a depth, go to bend, etc. can put a button interrupt from joystick in there as well 

* demo_servo_depth.py

Same as above except we can set cartesian velocity on depth, useful for having parts of traj be faster than others (e.g. peck drilling)

* demo_axial_insertion_tracking.py
TODO: did I use this?


* demo_match_eef_orientation_to_marker.py

Simple demo to get the end-effector of robot to follow the orientation of some marker body, which you can have someone pivot around and have the robot follow. Pretty safe since only orientation should change

* demo_move_robot_slt.py


