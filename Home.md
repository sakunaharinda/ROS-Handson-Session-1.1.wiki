# Introduction to ROS - Hands-on Session - Activity 1

## 1. Problem description
</br>
In this exercise, we will create two ROS nodes, a talker node and a listener node. The talker node is a publisher node which will broadcast two random integers at a specified rate on a selected ROS topic called “two_ints”. The listener node is a subscriber node which subscribes to that particular ROS topic and listens to the two integers published. Then it will publish the sum of the two integers on a different ROS topic called “sum”. 
</br>
</br>

## 2. Creating a ROS package for activity 1
</br>
In the ROS-DS environment catkin_ws workspace is already available. The contents of a ROS workspace are organized as ROS packages. Each package is dedicated to a certain task. Each ROS package has a CMakeLists.txt file and package.xml file describing the package. Every ROS package has a CMakeLists.txt and a package.xml file which describes that package. To create a ROS package inside the workspace, browse to the src folder and use the catkin create pkg command as follows.
</br>
</br>

```
$ cd ~/catkin_ws/src
# catkin_create_pkg <package_name> [depend1] [depend2] [depend3]
```

</br>

Here you have to set the name of the ROS package as activity_1 with the dependencies std_msgs, rospy and roscpp.
You can later add or modify package dependencies by modifying the package.xml file.

</br>
</br>







