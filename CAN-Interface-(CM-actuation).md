The code that implements the interfacing over CAN with Maxon motors for controlling the CM actuation unit and roll actuator can be found at (https://github.com/htp2/cm_actuation/blob/main/README.md). There is a lot of documentation there which I will not reiterate.

The code is implemented at 3 levels:
* CAN-only level which has no ROS
* ROS-wrapped level which doesn't add new logic, it just adds subs/pubs and services for everything
* Actual ROS node (very small file)

There is also a simple (but very stress-tested) GUI that uses PyQt5 and interfaces via ROS.

At the CAN-only level, there is no loop, these are just the functions that will get called to send/parse info.

At the ROS-wrapped level, there are 3 timers that run 
- Pub timer (how often will we tell the world what the current motor values are
- Read timer (how often will we look on the CAN bus for new data) - this should essentially be done at as high of a rate as possible
- RTR timer (this sends a message over CAN to tell the motor to please send state data back) - by default it would only send back on state change, but this ensures that no messages are missed and acts as a sort of "heartbeat"

To say another way, the RTR timer is how often we request new data to be sent to us (this is essentially a minimum update rate), the read timer is how often we check to see if there are new messages. Since there will be more than one message per publication loop (there are multiple values coming from potentially multiple motors), we want to try to read as often as possible, since this thread can just wait until the next message shows up.

(NOTE: As in the given node, you will absolutely need to multithread in order for this to work)

Note: Not all low level Maxon commands are currently implemented at the CAN level and/or wrapped at the ROS level. However, the "skeleton" for doing so is mostly in place, if someone finds the need to do that for their project.

## GUI
cm_actuation/scripts/roll_act_simple_ros_ui.py
Note: you will likely need to pass in the correct namespace for the actuator you are using (see the help using -h)

One way to get the actuation unit running (with the gui) is with 

```roslaunch curved_drilling demo_act_unit_w_gui.launch ```

## Network Interface

CAN devices are exposed as network devices in Linux, and can be found via

```ip a```

Unlike traditional network adapters (ethernet, wifi), CAN interfaces are not enabled (brought up) upon computer startup.  The following command brings up the can0 interface at a bit rate of 1 Mbps, which allows it to be accessed by the code.

```sudo ip link set can0 up type can bitrate 1000000```

