Troubleshooting and FAQs
============================

.. contents:: Contents
   :depth: 2
   :local:

Common Issues and Solutions
---------------------------

- **Issue**: RViz2 Interective Marker Cannot move the robot.
   - **Solution**: Turn on the Approx IK solver.

- **Issue**: Gazebo fails to load the URDF model.
   - **Solution**: Check the URDF file for syntax errors and ensure all referenced files (e.g., meshes, textures) are correctly specified.

Frequently Asked Questions
--------------------------

- **Question**: How do I update the robot description parameter in RViz2?
   - **Answer**: You can update the `robot_description` parameter by editing the launch file or using the parameter server in ROS2.

- **Question**: How do I add a new planning group in MoveIt Setup Assistant?
   - **Answer**: Open the MoveIt Setup Assistant, load your existing configuration, and navigate to the Planning Groups section to add a new group.
