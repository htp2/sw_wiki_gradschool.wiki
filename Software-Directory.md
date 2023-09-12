# Open Source

* cm_actuation

* Continuum Manipulator Volumetric Drilling Plugin for AMBF:

https://github.com/htp2/continuum-manip-volumetric-drilling-plugin

Sophisticated toolset for simulating and evaluating robotic systems including continuum manipulators for use in orthopaedic procedures. Contains a host of helpful features for simulating continuum manipulators in a real-time physics-based simulator, for enabling those manipulators to interact with volumes segmented from medical images, and for simulating the drilling of those volumes. Includes material hardness simulation derived from medical images.

* `Lite' Wrapper for sawConstraintController: 

https://github.com/htp2/constraintControllerLite

Wrapping for the constraint controller to make implementation of new constraints and bridging of functionality to ROS more understandable to users. Allows for the configuration of constraints via a JSON file and for the specification of members that are exposed to ROS via provided interfaces.
NOTE: This has been ported into sawConstraintController devel branch https://github.com/jhu-saw/sawConstraintController

* AMBF Volume Util Plugin for 3D Slicer: 
https://github.com/htp2/ambf_util_slicer_plugin
Utilities for exporting volumes and markers from 3D Slicer to a format that can be read by the AMBF Simulator and various volumetric plugins for the AMBF Simulator. Helped to align AMBF representation to clinical standards and drastically improves usability of volumes or features from clinical images in the simulator.

* 3D Slicer Module for Injection Trajectory Planning

https://github.com/htp2/InjectionTrajectoryPlanner

Created originally for planning spine injection trajectories, this module allows for the use to set target and entry points for a trajectory and visualize on slices and a 3D rendering of anatomy. 

* AMBF Trace Plugin: 

https://github.com/htp2/ambf_trace_plugin

A plugin for the Asynchronous Multibody Framework (AMBF), that allows static traces at initialization or body traces during runtime in the AMBF simulator environment. Useful for displaying trajectories planned relative to an object (e.g., planned in the space of a clinical image) and for real-time visualization of actual performance versus a plan.

* Galil Python Wrapper

https://github.com/htp2/galil_python_wrapper

A wrapper for commands to Galil API, used in mosquito project, but generally could be used for any application with a similar Galil controller.


# Internal
* [bigssRoboticSystem](https://git.lcsr.jhu.edu/bigss/bigssRoboticSystem)

* [curved_drilling](https://git.lcsr.jhu.edu/bigss/curved_drilling)


* [bigss_spine](https://git.lcsr.jhu.edu/bigss/bigss_spine)

This repo is mostly deprecated for curved_drilling, but may be a useful reference

* [cm_xray_regi](https://git.lcsr.jhu.edu/bigss/cm_xray_regi)

*[snake](https://git.lcsr.jhu.edu/bigss/snake)
Just the dev_modernize branch, which contains the EPOS USB ROS-wrapping code, and some code for ROS-wrapping the FBG interrogator. This code really should get moved out of this legacy repository

* [bigss_snake_estimator](https://git.lcsr.jhu.edu/bigss/python/-/tree/master/bigss_snake_estimator?ref_type=heads)
Never ended up using this much after I made it, but it's there and might be useful for somebody

* [bigss_ur_kins_sup](https://git.lcsr.jhu.edu/bigss/bigss_ur_kins_supp)

* [util](https://git.lcsr.jhu.edu/bigss/util)
Try not to use explicitly much anymore (too many legacy dependencies / dead code). But there are some good thing in here that can be spun out into smaller more maintainable repos 