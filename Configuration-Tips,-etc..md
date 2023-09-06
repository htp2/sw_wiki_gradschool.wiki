A lot of these tips will likely be relevant only for a time, as things update quickly in the world of software development....

# Editor, etc.

I like Visual Studio Code https://code.visualstudio.com/

## Tips
- ctrl+Shift+V shows markdown (.md) files in preview mode, i.e. in pretty mode :)

## Extensions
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

Random info about VSCode,
If you make a workspace, it will create a hidden directory .vscode which will contain several config files including launch.json (where you can specify by writing or via the Debug UI different launch/debug configurations), settings.json (specific settings to that workspace which are easiest to configure using the settings UI), and if you are using the C/C++ plugin, it will create a c_cpp_properties.json file which is where you can go to make sure that Intellisense can find all of the files on your computer being referenced by #include. (i.e. this is where you go to get rid of all the red squiggles).