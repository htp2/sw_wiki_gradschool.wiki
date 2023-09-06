I got into the habit of almost always adding commandline argument parsing to scripts / executables.

This is nice because it makes it easier for other people to use someday, but also because you will find yourself wanting to change things like topic names, or file locations, etc. and this prevents you from having to change the source code. It's also a nice way to implicitly tell users (including yourself in 2 months) what inputs are needed to run certain code. 

# C++ / BOOST
In C++, I find using the Boost argument parser to be the easiest. This is a fairly ubiquitous library used by developers in C++ which has many many more features, though it was used more heavily pre C++/11 or so before C++ finally added a lot of things like smart pointers, etc. into the standard library. However, this argument tool is very robust, ubiquitous, and there is no standard library equivalent at the moment at least. 

It is called boost program_options
As an example from cm_actuation/code/bigss_maxon_can_ros_node.cpp
```
  namespace po = boost::program_options;
    po::options_description desc("Allowed options");
    desc.add_options()
        ("help", "produce help message")
        ("can_device_name,c", po::value<std::string>()->default_value("can0"), "can device name")
        ("supported_actuator_name,a", po::value<std::string>()->default_value("roll_act"), "supported actuator name")
        ("pub_hz,p", po::value<double>()->default_value(500.0), "publish rate (hz)");

    po::variables_map vm;
    po::store(po::parse_command_line(argc, argv, desc), vm);
    po::notify(vm);

    // parse command line options
    if (vm.count("help"))
    {
        std::cout << desc << "\n";
        return 1;
    }

    std::string can_device_name = vm["can_device_name"].as<std::string>();
    std::string supported_actuator_name = vm["supported_actuator_name"].as<std::string>();
    double pub_hz = vm["pub_hz"].as<double>();
```
To take this apart a bit
```("can_device_name,c", po::value<std::string>()->default_value("can0"), "can device name")```
* Here "can_device_name" is the "long name" so you would in commandline do --can_device_name <arg>
* "c" is the short name, so you do -c <arg>
* po::value<std::string>() is the way the arg gets interpreted (here a string)
* default_value("can0") is pretty intuitive
* "can device name" help text that comes up with -h

# Python argparser

In Python, I like to use argparser which is a bit easier to work with given it is scripted
As an example: from curved_drilling/scripts/utility_cm_freespace_calibration.py

```
    parser = argparse.ArgumentParser(description='Subscribe to a PoseStamped topic and send to tf')
    parser.add_argument('--base_frame_topic', '-b', type=str, default= '/atracsys/temp_drill_guide/measured_cp',
                        help='base frame topic name')
    parser.add_argument('--tip_frame_topic', '-t', type=str, default='/atracsys/CM_tip/measured_cp',
                        help='target frame topic name')
    parser.add_argument('--motor_pos_topic', '-m', type=str, default='/act_unit/measured_js/',
                        help='motor position topic name')
    parser.add_argument('--motor_cmd_topic', '-c', type=str, default='/act_unit/move_jp/',
                        help='motor command topic name')
    

    # parse known and unknown arguments
    args, unknown = parser.parse_known_args()
```
The formulation follows that above for Boost, though perhaps a bit more explicitly with type=, defulat= help= etc.
NOTE: I always like to add parsing known and unknown args, b/c otherwise it can get mad if a program such as ROS has other args that are included behind the scenes ```args, unknown = parser.parse_known_args()```
NOTE: Generally, these additional args are processed and removed when you init the ros node, but it's easier to just not have to worry about order :)


# Etc.

The "lazy" way to do it in C++ is as follows: 
```
const std::string base_marker_topicname        = argv[1];
const std::string tool_marker_topicname        = argv[2];
const std::string robot_topicname              = argv[3];
const std::string output_dir              = argv[4];
```
This is good for quick code, but quickly you run into issues of 1) not having a help function accessible at runtime, 2) order matters b/c there are no tags, 3) there is no warnings, parsing, etc. 4) programs such as ROS love to hide args e.g. when using launch files, so you can end up with unexpected results if you don't parse in the correct order, etc.