# Handeye
[Handeye Calibration](https://github.com/htp2/sw_wiki_gradschool/wiki/Handeye-Calibration)

# Pivot
utility_pivot_calibration.py

```roslaunch curved_drilling utility_pivot_calibration.launch```

This will use the optical tracker (e.g. atracsys). In the launch file you can specify the base and tool transform topic names and an output directory. The output will provide the location of the pivot point in the base frame as well as the vector from the tool transform to the pivot point. 

To use this, follow the instructions that print out to the commandline. It should ask you to press a button to start collection. Then pivot the marker tool about a single point in the workspace.

With the atracsys, you can put the output pivot value (i.e. the vector from the tool marker origin to the pivot point) into the ini/json file for that tool as the "pivot" value, which will then shift the reported origin of the marker to be at the pivot point of the tool (i.e. at its tip).

NOTE: You can use **_any_** frame that tf knows about (as long as it is connected to the optical tracker marker) as the base. So if you have done handeye and use e.g. the demo_estimate_camera_location_from_cal.launch utilities, you can find a pivot point in the robot base frame.

Also, the best reference for pivot cal is Russ' slides https://ciis.lcsr.jhu.edu/lib/exe/fetch.php?media=courses:455-655:lectures:calibration.pdf

``` roslaunch curved_drilling curved_drilling utility_pivot_calibration_in_robot_frame.launch```

# Rotation Axis
utility_rot_axis_calibration.py

```roslaunch curved_drilling utility_rot_axis_calibration.launch```
You can specify the optical marker that will be rotating with -t and the frame you want the rotation axis relative to with -b. Output will provide a vector and point. The vector is a normal vector that defines the direction of the rotation axis. The point denotes a point on the axis (the circle center that the rotation is around).

As we saw with the pivot calibration, the base frame can be any frame tf knows about that is connected to the optical tracker frame. The launch file above includes the robot and atracsys, assumes you have handeye_Y so that the robot base frame can be designated as the reference frame for your axis, but you can remove this if you want e.g. the camera frame or another

To use this, follow the instructions that print out to the commandline. You will rotate some body with an optical tracker marker attached about an axis. The rotation does not need to be full. A circle will be fit and visualized. You may need to close graphs to continue.

```roslaunch curved_drilling utility_rot_axis_calibration_handheld.launch```

You don't need to start up the robot, etc. so this launch file is much simpler, but the instructions will otherwise be the same.

NOTE: the handheld launch file uses insertion_axis_calibration.py, which is an older file with some hardcoded values as compared to the more general rot_axis_calibration launch which uses utility_rot_axis_calibration.py which has a better input arg interface for general use. Such an input arg interface could be added like that in utility_rot_axis_calibration.py file with a little bit of work. The difference is that the insertion_axis_calibration, after calibrating will begin to output the depth of the optical tracker marker relative to the point where the rotation axis calibration occurred. Instead, utility_rot_axis_calibration just outputs the vector and point to be used in another script.

# Manually find robot straight line
utility_train_robo_slt.py

follow instructions from the terminal. Basically, you will manually move the robot over a straight line (e.g. with some attached tool passing through a guide). A line will be fit and the vector and point in the robot base frame that defines this will be output for you to use in other scripts. 

NOTE: The graph does not have equal length scales, so be mindful of that if the fit looks bad :)

# Continuum Manipulator Freespace
utility_cm_freespace_calibration.py

```roslaunch curved_drilling demo_cm_freespace_calibration.launch```

Follow the printed instructions in the commandline. Recommended to use the auto mode.

This will bend the CM tip over several iterations (as set in the "auto" inside), moves a bit, collects optical tracker data (from a marker on the tip relative to one stationary e.g. on the actuation unit). Will ultimately output a calibration matrix that corresponds to the 3rd order polynomial fitting from bend motor input ("l") to pose in the bend plane ("x","z","th_y")

