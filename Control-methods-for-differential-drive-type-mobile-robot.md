# 1. Goal of this experiment
To understand principle behind autonomous navigation of a differential drive type robot.
Also, to get familiar with actual development of the robot by building software and navigate the robot.

# 2. Basic knowledge
## 2.1. Differential drive type
The mobile robot used in this experiment has two drive wheels, each of which is driven by its own motor, and steers by adjusting the rotational speed of the motors. The configuration like this robot is called the differential drive type. The differential drive type is different from a car-like drive type which utilizes one motor for two wheels and another motor for a steering mechanism. The differential drive type is commonly used for mobile robots thanks to the following advantages over the car-like drive type.

* can spin without changing its position
* simple configuration because no steering system is required

However, it has disadvantage such as the stability on straight-traveling.

## 2.2. Kinematics
To control the motion of the mobile robot, the control reference would be the velocity of the robot.
On the other hand, the rotation of the wheels is actually required to move the robot. 
Therefore, the control of the mobile robot must contain a model of relationship between the velocity of the robot and the rotational velocity of the wheels. To describe the former by using the latter is called "forward kinematics" or simply "kinematics," and to describe the latter by using the former is called "inverse kinematics."

We can describe the (forward) kinematics of the differential drive type robot by the following equations.

[[https://github.com/yoshito-n-students/j2_textbook/blob/master/figs/kinematics.gif]]

Furthermore, we can estimate the pose (position and orientation) of the robot by integrating the robot velocity.
This integration is called "odometry."
Although odometry is not so accurate because it does not consider slip between the wheels and the ground, it is widely used as a basic position estimation method for mobile robots.

[[https://github.com/yoshito-n-students/j2_textbook/blob/master/figs/odometry.gif]]

## 2.3. Path following control

If we implement the kinematics and odometry to estimate the robot pose, and the inverse kinematics to accept the reference value of the robot velocity, we can navigate the robot along a reference path.
One typical control method for navigation is "path following control" [1].
The path following control determines the reference value of the robot angular velocity to reduce the angular and Euclidean difference between the path and the robot.

[[https://github.com/yoshito-n-students/j2_textbook/blob/master/figs/path_following_control.gif]]

## 2.4. Costmap and path planning

If we notify the goal point and give environmental information to the robot, the robot can plan the path to the given goal point by itself.
In addition, if the robot is able to follow the planned path, the robot can reach the goal point by autonomously following the path.

One typical method to represent environmental information required in the path planning is "costmap."
The costmap represents a space as grids, and stores a numerical score (cost) to each grid.
The cost represents the difficulty to place the robot's center on the grid (greater cost means greater difficultly).
For example, we can set costs to grids on the basis of the following rules.

* Infinite cost to girds which contains an obstacle
* Infinite cost to grids which close to the obstacle and must cause collision with it
* Positive cost to other grids according to navigation difficulty or priority

Once the costmap is given, the robot can plan a reasonable path to the goal point by finding a path which minimize the sum of costs along it.
We can utilize known path-finding algorithms such as the Dijkstra's algorithm which can guarantee to find a path with the minimum costs, or the A* algorithm which can find a path with low costs in shorter time.

[[https://github.com/yoshito-n-students/j2_textbook/blob/master/figs/costmap_example_small.png]]

**Fig. 1. Costmap and path planning**

## 2.5. Example software for autonomous navigation

By modularizing each function introduced in Sec. 2.2 to 2.4 and combining these modules, we can configure software for the differential drive type robot which can autonomously plan and follow a path to a goal point given by the human user.
Like this software, to combine simple software modules is a common approach in robotic development to realize an advanced function.

[[https://github.com/yoshito-n-students/j2_textbook/blob/master/figs/node_graph_small.png]]

**Fig. 2. Autonomous navigation software for this experiment**

# 3. Experiment setup
The experiment devices consists of a mobile robot [2] and a laptop PC which runs an user interface software.
The robot and the laptop are connected via wireless LAN.

The left and right wheels of the robot are independently driven by DC motors.
Each DC motor is equipped with rotary-encoders to measure the rotational speed of a wheel which is required in the kinematics calculation.
Also, because a feedback control for the rotational speed of the wheel is implemented in the firmware of the motor driver, the robot can realize the reference rotational velocity of wheels.
In this experiment, we use two servo-motors each of which consists of a  motor, encoder, and motor driver.

The left and right servo-motors are wired to a single board computer (SBC) via an interface board.
The OS of SBC is Ubuntu Linux and a middleware installed in SBC is ROS Kinetic [3].
The SBC runs the motor interface software module introduced as the lowest layer in Fig. 2.

[[https://github.com/yoshito-n-students/j2_textbook/blob/master/figs/turtlebot3_small.png]]

**Fig. 3. Configuration of mobile robot (edited an image in [2])**

# 4. Exercises
## Ex.1. Inverse kinematics
Build a program which calculates wheel rotational velocity which realizes the desired value of the robot velocity by the inverse kinematics calculation. Also, configure a teleoperation system for the robot by combining your program and another software which generates the desired robot speed according to the joystick input.

## Ex.2. Kinematics and odometry
Build a program which calculates robot velocity from the actual wheel speed by the kinematics calculation. Also, build a program which calculates robot position and orientation by integrating the robot velocity by odometry calculation. Finally, configure a pose estimation system by combining your program and another software which visualize the estimated pose.

## Ex.3. Path following
Tune the gains of the path following control and navigate the robot along a given path. Also, try improper gains and observe the robot motion.

## Ex.4. Costmap and path planning
Build a program which set costs on a known map. Also, try several cost-setting policies and navigate the robot along (1)
 a shortest path, (2) a path apart from walls as much as possible, and (3) a path passing a corridor rather than rooms.

# 5. Assignments
## Asg.1
Because the robot pose estimation by the kinematics and odometry assumes perfect grip between the wheels and ground, it is likely to produce estimation error when slip happens. To solve this problem, propose (1) slip estimation method, or (2) alternative position estimation method. Also, for (1), introduce the type of sensor(s) you use and its model number, and discuss the accuracy of slip estimation expected from the sensor specs. For (2), introduce the type of sensor(s) you use and details of position estimation method.

## Asg.2
Compare kinematics (forward and inverse) of the differential drive type robot and robot arm (manipulator), and emphasize their difference.

## Asg.3
Compare the differential drive type vehicle and a car-like vehicle, emphasizing their advantage and disadvantage.

## Asg.4
The differential drive mechanism can be considered as "non-holonomic" mechanism. On the other hand, there is "holonomic" mechanism. Introduce their definition and difference.

# Reference
1. S.Iida, and S.Yuta, “Vehicle Command System and Trajectory Control for Autonomous Mobile Robots,” Proc. of Intl. Workshop on Intelligent Robots and Systems, 1999
1. TurtleBot3 Official Wiki, http://emanual.robotis.com/docs/en/platform/turtlebot3/overview/
1. ROS Wiki: Documentation, http://wiki.ros.org/