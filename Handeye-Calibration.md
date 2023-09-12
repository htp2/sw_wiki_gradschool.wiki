TODO: Put into the real sw later

# Everything related to handeye calibration:

We are looking at code in the ```curved_drilling``` repository: https://git.lcsr.jhu.edu/bigss/curved_drilling

If you cannot find it, you might need to look in ```simple_handoff``` branch (though it should eventually be pushed to main

## Calibration data collection
```/code/handeye_calibration.cpp```

The handeye routine utilizes an AX=XB solver that used to live in ```bigss/util``` from (I think?) Ryan Murphy, it's also had some work by (Shahriar?/Rachel?) to make it more "friendly" (it uses Eigen for some of the calculations internally.) As such, the routine runs in c++. There's a launch file that will run it for you. You might need to change hardcoded names, num markers, etc. in the launch file. It will prompt you to move the robot around manually, and collect data at each point. A file handeye_X.txt and handeye_data.txt are created. X gives you the transformation from robot eef to the tool marker. 

This doesn't use the BOOST commandline arg program options, but just uses

```
    const std::string base_marker_topicname   = argv[1];
    const std::string tool_marker_topicname   = argv[2];
    const std::string robot_topicname         = argv[3];
    const std::string output_dir              = argv[4];
```
The assumption is that you will use an optical tracker (e.g. the atracsys/polaris) where base_marker_topicname refers to an optical marker rigidly attached to the base of the robot, and the tool marker is rigidly attached to the end effector. There is a launch file for example 

```roslaunch curved_drilling demo_handeye_calibration.launch```

Essentially, you start this, it will have a commandline interface asking you to indicate if you want to collect points, reuse previous data, etc. Lucy did some great work allowing the data to be loaded/saved between sessions which lets you e.g. combine multiple collections or manually remove bad data. 

Collect many points, then run the fit routine to get the matrix "X" which solves the handeye AX=XB problem where X is the transformation from robot end-effector to the tool marker.

Thanks to work by Yaqian (Lucy) Chen, there is an option to reload the data and re-run the handeye routine and/or add data. This also lets you manually remove bad data points.

### Output:
handeye_X.txt
This is a transformation matrix expressed as [R p] as space/tab separated values that represents the robot end effector to tool marker frames

## Getting the base transformation matrix
You probably also will want the "Y" matrix. i.e. the transformation from the robot base to the base marker. You can do this as a separate data collection using ```scripts/base_marker_calibration.py``` but the easiest way will be to use ```/home/bigss/BIGSS/catkin_ws/src/curved_drilling/scripts/utility_calculate_handeyeY_from_saved_data.py ```
This just computes an estimate for Y from the data you collect using the handeye_calibration routine above.

Really, at some point, someone should just integrate these two features into a single script. ( If you want to run the new data collection method, you can use launch file 
demo_basemarker_calibration.launch)

scripts:
base_marker_calibration.py
A quick way to approximate the transform from robot base frame to a marker attached to robot base, already knowing the hand-eye calibration matrix between the UR EEF and a marker attached to UR EEF. This requires you to collect new data. You should really use the below, if you have the handeye data saved. However, this script is nice to maintain b/c it allows you to calculate the approx. transformation over several collections of any two collected frames. For example, I used it at times to get a more robust estimate between the tool marker frame and the marker body used for free space calibration of the CM at its straight configuration. 

```curved_drilling/scripts/utility_calculate_handeyeY_from_saved_data.py```
A quick way to approximate the transform from UR base frame to a marker attached to UR base already knowing the hand-eye calibration matrix between the UR EEF and a marker attached to UR EEF Much of this code was written by Yaqian (Lucy) Chen, based on some scripts by Henry Phalen

```python3 <location>/curved_drilling/scripts/utility_calculate_handeyeY_from_saved_data.py <prefix_to_handeyeX.txt>```

### Output
handeye_Y.txt
This is a transformation matrix expressed as [R p] as space/tab separated values that represents the transformation between the robot base to base marker frames

## Using / Testing Handeye Values
I made some scripts that allow you to "close the loop" using the handeye_Y transformation to put any newly tracked marker in the same reference frame as the robot. 
``` roslaunch curved_drilling demo_estimate_camera_location_from_cal.launch```

This launch file is meant to be run as an addition to any other launch file that brings up the robot and atracsys separately (e.g. for testing you can just use the handeye_cal launch file).

This uses:  
* curved_drilling/code/tf_estimator_optical_tracker_location.cpp
This uses the handeye_Y data to estimate where the camera is relative to the robot, and then closes the kinematic loop for any new tracker body the camera sees
* curved_drilling/scripts/utility_estimate_eef_from_optical_cal.py
This uses handeye_X to show you where the optical tracker detects the end-effector of the robot to be. This can be compared to where the robot thinks its end effector is to determine how good the handeye is as you can detect the error between the robot FK and the FK using the handeye cal using some method such as ```rosrun tf_echo ur_eef ur_eer_from_optical```

* utility_measured_cp_to_tf.py puts the outputs of the universal robot FK in tf for ease of comparison with atracsys/polaris (which do this by default)

All of these transformations go to tf , which can be easily viewed in rviz.

Note: This is also super handy for debugging anytime because it also visualizes where the computer thinks the camera is in the scene!!