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
The costmap represents a space as grids, and stores a numerical score to each grid.
The score represents the difficulty to place the robot's center on the grid (greater score means greater difficultly).
For example, we can set scores to grids on the basis of the following rules.

* Infinite score to girds which contains an obstacle
* Infinite score to grids which close to the obstacle and must cause collision with it
* Positive score to other grids according to navigation difficulty or priority

Once the costmap is given, the robot can plan a reasonable path to the goal point by finding a path which minimize the sum of scores along it.
We can utilize known path-finding algorithms such as the Dijkstra's algorithm which can guarantee to find a path with the minimum score, or the A* algorithm which can find a path with low score in shorter time.

[[https://github.com/yoshito-n-students/j2_textbook/blob/master/figs/costmap_example_small.png]]

**Fig. 1. Costmap and path planning**

## 2.5. Example software for autonomous navigation

[[https://github.com/yoshito-n-students/j2_textbook/blob/master/figs/node_graph_small.png]]

**Fig. 2. Autonomous navigation software for this experiment**

# 3. Experiment setup

# 4. Exercises
## Ex.1. Inverse kinematics
## Ex.2. Kinematics and odometry
## Ex.3. Path following
## Ex.4. Costmap and path planning

# 5. Assignments
## Asg.1
## Asg.2
## Asg.3
## Asg.4

# Reference
