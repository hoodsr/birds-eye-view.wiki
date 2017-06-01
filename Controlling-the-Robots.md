The goal of this project is for the TurtleBot and the Bebop to work together autonomously. As a result, the two robots are primarily controlled through code which instructs the TurtleBot to explore and the Bebop to follow the TurtleBot around. This code can be run by typing

    $ roslaunch afrl_driver driver.launch
    $ roslaunch bebop_tag_tracking controller.launch

The first line starts the exploration code on the TurtleBot, and the second starts tag following on the Bebop. Note that these commands must be run on the GCS in terminal with an open SSH session to the TurtleBot PC.

However, in order to get the Bebop into position above the TurtleBot, it can be controlled using the joystick controller. These controller layout is specified in the `bebop_tools/config/log710.launch` file (or a similar file). The code listed below can be modified to assign the buttons to their functions.

    teleop:
      piloting:
        type: topic
        message_type: "geometry_msgs/Twist"
        topic_name: cmd_vel
        deadman_buttons: [7]
        axis_mappings:
	  -
	  axis: 3  # Right thumb stick (up/down)
	  target: linear.x
	  scale: 1.0
	  offset: 0.0
	  -
	  axis: 2  # Right thumb stick (left/right)
	  target: linear.y
	  scale: 1.0
	  offset: 0.0
	  -
	  axis: 1  # Left thumb stick (up/down)
	  target: linear.z
	  scale: 1.0
	  offset: 0.0
	  -
	  axis: 0  # Left thumb stick (left/right)
	  target: angular.z
	  scale: 1.0
	  offset: 0.0

A deadman's switch can be set, preventing any velocity commands from being sent unless the button is held. By default this is the right trigger. To identify which button is which, run the command

    $ sudo jstest /dev/input/jsX

where jsX is the device ID of the joystick identified previously.

Further details on controlling the TurtleBot can be found in the paper by Adem Coskun or on the ROS TurtleBot wiki [here](http://wiki.ros.org/Robots/TurtleBot#turtlebot.2BAC8-Tutorials.2BAC8-indigo-1.Navigation).

