# **About**
keyboard_action is a ROS package used to communicate with the motion_control package to send distance or velocity commands. the motion_control package then converts it to motor commands and writes it using Proto.

The package accomplishes the following:

|Axis | Joint | Key | Direction of axis |
| --- | --- | --- | --- | 
| 1 | Waist | Q | +ve | 
|   |       | W | -ve |
| 2 | Shoulder 1 | A   | +ve 
|   |  | S   | -ve 
| 3 | Shoulder 2 | Z   | +ve 
|   |  | X   | -ve 
| 4 | Elbow      | E   | +ve 
|   |  | R   | -ve 
| 5 | Wrist 1    | D   | +ve 
|   |  | F   | -ve 
| 6 | Wrist 2    | C   | +ve 
|   |   | V   | -ve 
   
 The default speed is 500 steps/s and the default distance is 800 steps. When the axis key is pressed in conjunction with one of the keys below, higher velocity/distance can be published
  * L.cmd / R.cmd - Distance = 2048 steps
  * L.opt / R.opt - Distance = 8192 steps
  * L.ctl / R.ctl - Speed + 1 = 4000 steps/s
  * L.shift / R.shift - Speed + 2 = 8000 steps/s

# **Launch File**
key_control.launch launches the following packages:
* keyboard_action
* keyboard
* motion_control  

# **Associated Packages**
* This package is dependent on the ROS [keyboard package](http://wiki.ros.org/keyboard). The ROS keyboard package originally publishes a key up and key down topic but the package has been modified for the use of the keyboard_action package to support only key_down topic.
* This package also publishes to the motion_control package. The motion_control package converts the sent velocity or distance commands (called segment commands) to motor commands and writes it to the Arduino serial port via Proto.

# **Associated Message Files**
Publishes segment command messages to SegmentCommand message file. 







