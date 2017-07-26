# **About**
The motor_cmd package publishes motor command messages to a message file and unlike the motion_control package's controller.py, does not write it to an Arduino serial using Proto. The package's motor_cmd_pub.py accomplishes this. The motor_command_sim.py is a script that subscribes to the motor command messages published by motor_cmd_pub and sends it as joint position commands to the V-REP simulation. It requires an IP address of the system on the network on which the simulation runs.
# **Launch File**
The motor_sim.launch file launches the following packages and scripts:
* keyboard_action_sub.cpp from the keyboard_action package
* keyboard.cpp from the keyboard package
* motor_cmd_pub.py from the motor_cmd package
* motor_command_sim.py from the motor_cmd package

The launch file requires the Ip address of the machine in which the V-REP simulation is running as a parameter. This can be given as such:  
`roslaunch motor_cmd motor_sim.launch vrep_ip:=ip address`

# **Associated Packages**
* The motor_cmd_pub script depends on the trajectory package as it creates segments and uses the segment list function.
* This package also depends on the motion_control package as it subscribes to SegmentCommand queue and publishes to the MotorControl queue.
* The motor_command_sim.py depends on the vrep.py script and the V-REP remote API libraries and it has to be made sure that the remoteApi.so and vrep.py files are located in ~/ros_idx6dof/src/motor_cmd/src.

# **Associated Message Files**
Publishes motor command messages to the MotorCommand message file

