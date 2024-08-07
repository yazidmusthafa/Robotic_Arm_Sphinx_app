Integrating MoveIt2
======================

.. contents:: Contents
   :depth: 2
   :local:

Introduction to MoveIt
----------------------

MoveIt is a powerful motion planning framework for ROS2. It provides tools and libraries for kinematics, planning, manipulation and control.

- MoveIt can be used to plan and execute motion trajectories for robotic arms.
- It integrates with various robot description formats and hardware interfaces.

Setting up Robotic Arm using MoveIt Setup Assistant
---------------------------------------------------

1. Install the MoveIt2 (Binary):

..  code-block:: bash

    sudo apt install ros-humble-moveit

.. note::
    If you want to install Moveit2 from source then refer `this. <https://moveit.picknik.ai/humble/doc/tutorials/getting_started/getting_started.html#getting-started>`_

2. Launch the Setup Assistant:

..  code-block:: bash

    ros2 launch moveit_setup_assistant setup_assistant.launch.py

3. Follow the on-screen instructions to configure the robotic arm:
    - Load the URDF model.
    - Configure the planning groups.
    - Set up the end effectors.
    - Generate the MoveIt configuration package.
    - Refer this `link <https://youtu.be/8Znr7Zg7FFQ?si=fa14DVkhRw23TDzB>`_ to have a broad understanding

.. note::

    While Generating the package in `moveit_setup_assistant` Generate the package into a new package, in the ``src`` of same workspace(robo_ws), with a new name, Example: ``moveit_robotic_arm``.  

Understanding Configuration Files
---------------------------------

- `robotic_arm.urdf.xacro`: Contains the URDF model of the robotic arm.
- `moveit_controllers.yaml`: Defines the controllers used by MoveIt.
- `kinematics.yaml`: Specifies the kinematic solver settings for the robotic arm.

Understanding demo.launch.py
----------------------------

Break down the ``demo.launch.py`` file to understand its components and purpose:

- Initialize the Move Group node.
- Load the robot's description and semantic description.
- Configure the planning pipeline and controllers.

Planning and Executing Trajectory Motions in RViz2
--------------------------------------------------

1. Launch the MoveIt demo:

.. code-block:: bash

    cd ~/robo_ws
    colcon build
    . install/setup.bash
    ros2 launch moveit_robotic_arm demo.launch.py

* Change the name of `moveit_robotic_arm` according to the package name you have given.

2. Use the RViz2 interface to plan and execute trajectories:
    - Select target poses for the end effector, by moving the Interactive Marker.
    - Plan and visualize the trajectory.
    - Execute the planned trajectory.
    - If you can't move the robot using interactive marker, Select the Approx IK Solutions in Rviz ``motion Planning`` Panel.
