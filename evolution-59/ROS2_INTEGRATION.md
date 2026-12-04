# ROS 2 integration — BLOCKED

ROS 2 (and Gazebo) are not installed on this host and this session installs no system packages. No ROS 2 adapter
was written: an adapter that cannot be run would only be a stub. Intended shape: an action server in front of
`ros2_control`/MoveIt 2 that plays the gateway role (holds the controller interface, re-checks the permit against the
`FollowJointTrajectory` goal digest, pulls clearance from the safety PLC), with SROS2 for transport identity.
