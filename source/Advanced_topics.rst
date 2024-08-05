Advanced Topics
==================

.. contents:: Contents
   :depth: 2
   :local:

Adding Sensors to the URDF Model
--------------------------------

1. Extend the URDF model to include sensors such as cameras, LIDARs, and IMUs:

 .. code-block:: xml

   <robot name="robotic_arm">
      <!-- Existing joints and links -->

      <link name="camera_link">
      <inertial>
         <origin xyz="0 0 0" rpy="0 0 0"/>
         <mass value="0.1"/>
         <inertia ixx="0.001" ixy="0.0" ixz="0.0" iyy="0.001" iyz="0.0" izz="0.001"/>
      </inertial>
      <visual>
         <origin xyz="0 0 0" rpy="0 0 0"/>
         <geometry>
            <box size="0.05 0.05 0.05"/>
         </geometry>
         <material name="grey">
            <color rgba="0.5 0.5 0.5 1.0"/>
         </material>
      </visual>
      <collision>
         <origin xyz="0 0 0" rpy="0 0 0"/>
         <geometry>
            <box size="0.05 0.05 0.05"/>
         </geometry>
      </collision>
      </link>
   </robot>

Advanced Motion Planning with MoveIt
------------------------------------

Explore advanced motion planning techniques in MoveIt to enhance the robot's capabilities.

Cartesian Trajectory Planning
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

1. Set up Cartesian trajectory planning for the robotic arm:

 .. code-block:: c++
   
   #include <moveit/move_group_interface/move_group_interface.h>

   void planCartesianPath(moveit::planning_interface::MoveGroupInterface &move_group)
   {
      std::vector<geometry_msgs::msg::Pose> waypoints;
      geometry_msgs::msg::Pose target_pose = move_group.getCurrentPose().pose;

      target_pose.position.z -= 0.1;
      waypoints.push_back(target_pose);

      target_pose.position.y += 0.2;
      waypoints.push_back(target_pose);

      target_pose.position.x -= 0.1;
      waypoints.push_back(target_pose);

      moveit_msgs::msg::RobotTrajectory trajectory;
      const double jump_threshold = 0.0;
      const double eef_step = 0.01;
      double fraction = move_group.computeCartesianPath(waypoints, eef_step, jump_threshold, trajectory);

      RCLCPP_INFO(rclcpp::get_logger("tutorial"), "Cartesian path (%.2f%% acheived)", fraction * 100.0);
   }

Optimizing the Hardware Interface
---------------------------------

Optimize the hardware interface for better performance by reducing latency and improving communication efficiency.
