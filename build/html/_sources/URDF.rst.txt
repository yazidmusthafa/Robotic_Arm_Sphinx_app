Visualizing the URDF Model in Rviz2
=====================================

.. contents:: Contents
   :depth: 2
   :local:

Introduction to URDF
------------------------
URDF (Unified Robot Description Format) is an XML format used in ROS to describe the physical configuration of a robot. It includes the robot's joints, links, and other physical properties such as mass and inertia.

- A URDF file describes the robot's structure and is essential for simulation and visualization.
- URDF files can be written manually or generated using tools like Xacro, which allows for macros and parameterized models.
- `Refer for more info on URDF. <https://docs.ros.org/en/humble/Tutorials/Intermediate/URDF/URDF-Main.html#urdf>`_
- Here, we will provide an example URDF file, along with it's Mesh files, of a 4DOF Robotic Arm.

Setting up RViz2
-------------------
1. Install RViz2 if not already installed:

.. code-block:: bash

    sudo apt install ros-humble-rviz2

2. Launch RViz2 from the terminal:

.. code-block:: bash

    rviz2

3. You can stop the node for now, by ``ctrl+c``, because we will run Rviz2 later with added configuration.

Visualizing the URDF Model in RViz2
--------------------------------------

1. Open a terminal and navigate to the Package Directory that we have created in the last section.

.. code-block:: bash

    cd ~/robo_ws/src/robotic_arm

2. Clone the `GitHub repo <https://github.com/yazidmusthafa/Robotic_Arm_development_Documentation_Files.git>`_ into the Directory and ``Build`` the Workspace.

.. code-block:: bash

    git init
    git remote add origin https://github.com/yazidmusthafa/Robotic_Arm_development_Documentation_Files.git
    git fetch origin
    git checkout -f origin/main
    cd ../..
    colcon build
    . install/setup.bash

* By doing this, the GitHub repo will be cloned into this repo by overwriting any files havig same name. (Example: CMakeLists.txt, package.xml, etc..)
* I recommend to delete the install, build and log folders from the workspace so that the colcon build will be clean.

3. Make the following change in the CMakeLists.txt, So that the folers will be visible for ros2 nodes.

.. code-block:: cmake

    install(
        DIRECTORY launch src urdf meshes
        DESTINATION share/${PROJECT_NAME}
    )

.. note::
    Before going into next Step, just go through the workflow of the Visualization and simulation process.

.. figure:: /Images/Rviz_Workflow.png
    :align: center
    :alt: rviz_visualization_workflow
    :scale: 40%

* The Diagram shows that the joint_states is handled by a plugin from gazebo. But for now, we are using a different approach.

4. Create a node that will publish the Description of Robot(URDF) into /robot_description topic. This is achieved by Providing robot_state_publisher node with the Path to the URDF. 
* This is performed so that every node can access the ''Robot Description'' by subscribing to the topic.

.. code-block:: bash

    sudo apt install ros-humble-joint-state-publisher-gui 

    ros2 run robot_state_publisher robot_state_publisher ~/robo_ws/src/robotic_arm/urdf/robotic_arm.urdf

5. Now, we have to publish the joint states which will contain the details about the postion, velocity and effort of each joint.

* For that open a new terminal and run the following:

.. code-block:: bash

    ros2 run joint_state_publisher_gui joint_state_publisher_gui 

This node will create a Graphical User Interface(GUI) where the user can move each joints upto their limits.

   
6. Now, open a new terminal and source the workspace that contain the robotic_arm package. After that Launch Rviz2.
 
.. code-block:: bash
 
    source ~/robo_ws/install/setup.bash
    rviz2

* The reason for sourcing the workspace before running Rviz is for making the Rviz2 capable of detecting the STL files in the directory.
* In RViz2, add a ``Robot Model`` display and set the ``Description Topic`` parameter to ``/robot_description`` (topic).
* Right now the robot displayed, in the Rviz, might seem broken. To fix this, change the ``Fixed Frame`` in the Global Options into ``base_link``.

7. You can now play with GUI and see the Robotic Arm moving.

.. note::

    It takes a lot of time and effort to run each node in different terminals. We can eliminate this drag, by Creating a launch file. In coming sections, we'll be creating launch files for running all our node together.
    



