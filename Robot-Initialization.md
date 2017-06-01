
Now that the required software is all installed and compiled, the robots can be initialized. Because this project heavily depends on the network connection between the two robots, initializing the networking will be discussed first, followed by a brief explanation of initializing the Bebop and TurtleBot.

## Networking
The Bird's Eye View project requires two PCs, a Ground Control Station (GCS) and a TurtleBot PC. The TurtleBot PC is placed on the TurtleBot and is connected to the TurtleBot and Hokuyo laser scanner via Ethernet. A portable router and power source (for the router) are also placed on the TurtleBot. The specific router used in this project is the TP-Link 150Mbps Wireless-N Nano Pocket Router. The TurtleBot PC should be connected to this router using an Ethernet cable. The Ground Control Station should then connect wirelessly via WiFi to the router. These two connections allow the TurtleBot PC and GCS to communicate with each other.

Next the TurtleBot PC should connect to the Bebop's on-board network via WiFi. This connection allows the TurtleBot PC to communicate with the drone. Since the TurtleBot PC can be controlled wirelessly using the GCS, the GCS can now be used to control both the Bebop and the TurtleBot. The GCS must be kept within range of the portable router in order for both robots to operate correctly. All components of the Bird's Eye View network are shown in the diagram below [\ref{fig:network}]. The joystick controller should be connected to the TurtleBot PC.

To control both robots from the Ground Control Station, 

    $ ssh user@ipaddress

must be run on the GCS, where user is your username on the TurtleBot PC, and ipaddress is the IP address of the TurtleBot PC's wireless adapter. This can be found by running the command 

    $ ifconfig

and locating the IP address associated with the WiFi adapter.

Currently the GUI graphics provided by `bebop_autonomy` are not forwarded via SSH, so will only appear on the TurtleBot laptop. As a result, before initializing the Bebop, the command

     $ export DISPLAY=:0

must be run.

## Bebop and TurtleBot
To initialize the TurtleBot, first power the robot up using the power switch on the bottom right of the robot. Next plug the Hokuyo Ethernet and TurtleBot USB into ports on the TurtleBot laptop. Move the TurtleBot to its starting position. Then from the Ground Control station, which should be connected to the TurtleBot PC through SSH, run the following command:

    $ roslaunch afrl_driver turtlebot-20-hokuyo.launch

This will initialize the TurtleBot and the Hokuyo laser.

To initialize the Bebop, first insert a battery and secure it in place. Then, if flying indoors, the robot's rotors can be protected with a guard. From the GCS, run 

    $ roslaunch ar_tag_following bebop.launch

after ensuring that the TurtleBot PC is connected to the Bebop's WiFi. This command initializes the joystick controller, the `ar_track_alvar` fiducial tag tracking, and the `bebop_autonomy` package. Alternatively, 

    $ roslaunch bebop_tools bebop_nodelet_iv.launch
    $ roslaunch bebop_tools joy_teleop.launch

can be run. If it is not done automatically by the code controlling the drone, you must ensure that flat trim has been called. This can be done by using the joystick controller. To properly initialize ORB-SLAM, after first taking off the robot should fly up a meter and then back down a meter to allow ORB-SLAM to take keyframes. Both robots are now ready to begin exploring the surrounding area.
