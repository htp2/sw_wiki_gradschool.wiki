A lot of these tips will likely be relevant only for a time, as things update quickly in the world of software development....

I like Visual Studio Code https://code.visualstudio.com/

Some extensions I like / have found useful:

Gitlens (This is a great opensource project that let's you see inline "blame tags" to see when/who last made changes to the current line).

Standard: C/C++, Pylance, Python, etc.

Specific: ROS (the one by Microsoft)
I don't use all of the features in this extension, but I have found that the debug configurations, especially for starting a launch file in debug mode to be very useful. for example, in VSCode, go to debug, add Configuration -> ROS launch debug 

So e.g. in the launch.json file you can put for example:

```
    "configurations": [
        {

            "name": "cd_launch",

            "type": "ros",

            "request": "launch",

            "target": "<path_to_launch_file>",

            "arguments": [<csv_list_of_args>]
        }
    ]
```