We use the ros-wrapped sawAtracsysFusionTrack. It's really easy, has nice features, pubs to topics and tf! https://github.com/jhu-saw/sawAtracsysFusionTrack

**IMPORTANT: USE THE DEVEL BRANCHES**

The README there does a great job walking you through the setup, configuring the IP addresses, etc. so I won't repeat that.

One important note: You need to pass it json config files, not ini. It's easy to do the conversion. ini are text files so you can open and copy/paste. Just look at an example and you can figure it out quickly (either here or in the shared folder in that repo)

I encourage use of the saw packages for working with optical trackers (whether it be the older Polaris trackers (https://github.com/jhu-saw/sawNDITracker) or the new Atracsys). These are maintained by Anton in the LCSR. They require CISST as a dependency, but make use of the cisst-ros bridge to act to a user as if they are just ros nodes / components.

I was finishing up just as ROS2 was taking precedence over ROS1, so most of my examples use ROS1. However, they could be easily converted, and one nice thing about these saw packages for the optical tracker is that there is both a ros1 and ros2 cisst bridge, so you can use it pretty easily with both old and new software! NOTE: If a specific saw package does not have a ROS2 equivalent, it likely can be *VERY* easily done with a kind ask to the maintainer (e.g. Anton) or by looking at another saw package that has both ROS1 and ROS2 versions (e.g. the sawNDITracker) if you want/need to do it yourself.

# Basic Info
The saw package has a ros node which can be started with:

```rosrun atracsys_ros atracsys_json```

You will have to pass in some information like the config file or ip address if you are using a non-standard one, use the ```-h``` help tag for more info.

# Tool Maker

There is a tool_maker.py script in the sawAtracsysFusionTrack repo that can be useful for making very quick config files. I wouldn't recommend using them for real experiments, but they can be useful for testing. The script is in the scripts folder of the repo. 

It requires that no markers are seen but the ones that will be in the tool. These will show up in the "Stray Markers" section of the gui.

There is a launch file called demo_tool_maker.launch which wraps this and also starts the atracsys collection for you. You might need to change hardcoded names, num markers, etc. in the launch file.

You can specify num markers, if planar, output location, etc.

```roslaunch curved_drilling demo_tool_maker.launch```
