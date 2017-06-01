## Cooperative Localization
The Bird's Eye View project uses cooperative localization and visual odometry (ORB-SLAM) to determine the pose of the Bebop. To run the cooperative localization package, type: 

    $ roslaunch cooperative_localization gmapping.launch
    $ roslaunch cooperative_localization cl.launch

This launches `gmapping` as well as the cooperative localization code. This code can be run either in real-time or on a recorded bag file. If using a bag file, the provided `odom_tf` node can be used to publish the odom transform, which is required by `gmapping`. This can be run using: 

    $ roslaunch odom_tf transform.launch

Alternatively, all of these nodes are launched in the `cl-complete.launch` file.

## ORB-SLAM 2

ORB-SLAM 2 can be run using:

    $ rosrun ORB_SLAM2 Mono Vocabulary/ORBvoc.txt Examples/Mono/bebop1.yaml

If run in real-time, the estimated pose from ORB-SLAM will be used by the cooperative localization code to attempt autonomous recovery should TurtleBot lose sight of the drone.