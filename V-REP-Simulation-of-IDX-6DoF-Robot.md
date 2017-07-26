# **About**
[V-REP](http://www.coppeliarobotics.com/features.html) is a robotic simulator with different physics engines. The IDX 6 axis robot was modeled in Autodesk Inventor 2016 and was assembled in V-REP. 

# **Joints**

V-REP requires the robot to have a base and since the IDX robot's base is the structure it is fixed to, the 'Resizable Floor Element' is set as the base of the robot. The Waist joint is the one attached to the table or the floor (in the simulation). 

The hierarchy of the joints is as follows:  
Floor => Waist => Shoulder 1 => Shoulder 2 => Elbow => Wrist 1 => Wrist 2

# **Physics of the Simulation**
As of Jul 26, 2017, the physics of the robot is not accurate. The mass of the parts needs to be changed to be closer to the actual mass of the parts of the robot. In the Torque/Force mode, the torque setting of the motor plays an important role in the simulation of the robot.The torque setting had to be adjusted so that the robot held itself together (otherwise it would fall apart). The torque setting might not match that of the actual robot arm.

# **Controlling the Simulation**
The simulation can be controlled in many ways as V-REP supports different languages and platforms. While the Lua language is recommended by V-REP, a Python script was used as it is compatible with ROS. While, there is a ROS interface that is supported with V-REP, it works only with a backdated version of ROS (ROS Indigo). Hence a separate Python API was written and the robot is controlled via this. The motor_cmd package's motor_command_sim.py does this. 






