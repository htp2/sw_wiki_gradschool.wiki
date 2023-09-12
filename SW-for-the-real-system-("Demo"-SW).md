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
The handeye routine utilizes an axxb solver from (I think?) Ryan Murphy, it's also had some work by (Shahriar?/Rachel?) to make it more "friendly" (it uses Eigen for some of the calculations internally.) As such, the routine runs in c++. There's a launch file that will run it for you. You might need to change hardcoded names, num markers, etc. in the launch file. It will prompt you to move the robot around manually, and collect data at each point. A file handeye_X.txt and handeye_data.txt are created. X gives you the transformation from robot eef to the tool marker. 

Thanks to work by Yaqian (Lucy) Chen, there is an option to reload the data and re-run the handeye routine and/or add data. This also lets you manually remove bad data points.
```roslaunch curved_drilling demo_handeye_calibration.launch```

These files are also useful for calculating the "Y" matrix. Another script Lucy developed can be run as below. The "Y" matrix points from the robot base to the optical base marker

```python3 /home/henry/bigss/catkin_ws/src/bigss_spine/spine_python/base_marker_calibration_read_from_datatxt.py <config_directory>```

How to check your work? You can visualize the frames in rviz
rosrun rviz rviz
Change Fixed Frame to base and turn on TF

start robot and atracsys

show robot eef relative to base (just makes a tf static transform from the ur topic):
```python3 /home/bigss/BIGSS/catkin_ws/src/curved_drilling/scripts/utility_measured_cp_to_tf.py -n /bayview_ur10e/measured_cp```

show where camera, tool_marker, base_marker are relative to base (i.e. in robot frame): Also shows where the ur_eef is estimated to be based on the optical tracker measurements and handeye only (you can compare to that from the FK above)

```roslaunch curved_drilling demo_estimate_camera_location_from_cal.launch ```

Note: This is also super handy for debugging anytime because it also visualizes where the computer thinks the camera is in the scene!!

# Demo: Match / Follow EEF orientation to marker orientation
The idea here is to show an integration of the robot and optical tracker, it also requires handeye calibration to be completed. You will choose a marker body to act as the "goal" orientation for the robot, and then the robot will try to match that orientation as you move it around. The position will not move. 

You run the launch file, then you will be prompted to get the reference / "zero" alignment and press enter to collect that. After that, pressing enter again will start robot movement. 

NOTE: for most transparent results, try to align the initial orientation of the robot eef with the marker body. This will make it easier to visualize the orientation matching. An rviz window will open to help you visualize the robot eef and the marker body and be sure all the frames are present and correct. Several of the utility scripts above will be used for visualization and/or to close the loop for tf.

```roslaunch curved_drilling demo_match_eef_orientation_to_marker.launch```

# Pivot calibration
```roslaunch curved_drilling demo_pivot_calibration.launch```

Currently, this will provide the location of the pivot point in the camera frame, as well as the location of the pivot point relative to the marker frame. 

The marker frame pivot point can be added to the "pivot" in the json config file for the tool. This would make the pointer tip location the new (0,0,0). I used the medtronic pointer tool, which already had a nearly (0,0,0) tip, but was a bit bent/out of spec so I adjusted it by a few mm / parts of mm if you want to look at the config file, you can see that. 

You can pass in some other reference frame (e.g. the robot base frame, or another marker) as long as tf knows about it.

Also, the best reference for pivot cal is Russ' slides https://ciis.lcsr.jhu.edu/lib/exe/fetch.php?media=courses:455-655:lectures:calibration.pdf



# Rot Axis Calibration
```roslaunch curved_drilling demo_rot_axis_calibration.launch```

The idea is that you want to determine where a rotation axis is relative to some base frame. I suppose this could work for anything attached to a rotating axis, but the idea was to put a marker on a tool, and then spin the tool around a fixed axis (e.g. if inserted in a hole/drill guide). The axis should be output relative to the base frame., as well as the location of the center of the circle that rotating object's origin makes. There are also some nice graphs/code for circle fitting from a source I found online (link in the code)







TODO: Finish

# Actuation unit using CAN

Make sure CAN cable plugged in and can bus on

sudo ip link set can0 up type can bitrate 1000000

To help debug can stuff
https://sgframework.readthedocs.io/en/latest/cantutorial.html

roslaunch cm_actuation bigss_act_unit.launch

To open up a handy gui for the unit 
python3 roll_act_simple_ros_ui.py -n act_unit

