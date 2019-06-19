After the installation and the configuration of the XBotControl package as described [here](https://github.com/ADVRHumanoids/XBotControl/wiki/Install,-Configure,-Uninstall), a set of ready to use robot model and plugins will be available on your system.

# Basic Centauro Homing Example

A starting point can be the Centauro robot, whose basic config file can be set in this way:

```
set_xbot_config /opt/xbot/build/install/share/xbot/configs/CentauroConfig/centauro_basic.yaml
```

As first thing you should run [roscore](http://wiki.ros.org/roscore):

```
roscore
```

Later on you can start the XBotCore in "dummy" mode in another terminal (more information [here](https://github.com/ADVRHumanoids/XBotControl/wiki/Quick-XBotCore-Start)) in this way:

```
XBotCore -D
```

In another terminal you can use the [RViZ](http://wiki.ros.org/rviz) tool to visualize the kinematic simulation of the robot by running:

```
rviz
```
and adding a _"RobotModel"_ with the following Robot Description: _xbotcore/robot_description_
Remind to select "world" for "Fixed Frame" in "Global Options".

This should be the visualization:

![XBotCore basic example with Centauro](https://github.com/ADVRHumanoids/XBotControl/blob/master/xbotcore_centauro_basic.png)

You are now able to command the HomingExample plugin, which will send a reference to the robot in a similar way as described in [here](https://github.com/ADVRHumanoids/tutorial_iros2018/blob/master/plugins/SimpleHoming/src/SimpleHoming_plugin.cpp) in the XBotControl tutorial.

The plugin is easy to start thanks to a ready to use ROS service:

```
rosservice call /xbotcore/HomingExample_switch 1
```

The following command should give you back the message:

```
success: True
message: ''
```

And on RViZ you should have the Centauro moving towards required homing configuration:

![XBotCore basic Centauro HomingExample](https://github.com/ADVRHumanoids/XBotControl/blob/master/xbot_centauro_basic_homing.png)

You are now able to go ahead either with:

- [Quick Start](Quick-XBotCore-Start): XBotCore simple usage.

or:

XBotControl tutorial:
 - [Tutorial IROS 2018](https://github.com/ADVRHumanoids/tutorial_iros2018): Repository with the source code of the XBotControl tutorial (Website available here: [Tutorial IROS 2018 Website](https://xbotcoretutorial.weebly.com/)) 

