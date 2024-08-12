Launch File and Workflow
============================

.. contents:: Contents
   :depth: 2
   :local:

Overview of Launch Files
------------------------

Launch files in ROS2 are used to start multiple nodes and configure their parameters. They are essential for setting up simulations and running complex systems.

- Launch files are written in Python and use the `launch` library.
- They can include other launch files, set parameters, and define node configurations.

Getting Ready
--------------

* Before we start, we have to clone some files from a repo, so that we'll have evrything to do our next steps.

.. code-block:: bash
   
   # Change the package name according to your setup while Configuring moveit using Setup_Assistant.
   cd ~/robo_ws/src/moveit_robotic_arm

.. code-block:: bash

   git init
   git remote add origin https://github.com/yazidmusthafa/Launch_and_Hardware_Interface_Files_for_Documentation.git
   git fetch origin
   git checkout -f origin/main
   cd ../..
   colcon build
   . install/setup.bash

Writing Launch File for Simulation
----------------------------------

Create a comprehensive launch file that includes all necessary nodes and configurations for simulating the robotic arm.

* Complete launch file is available in the `GitHub repo. <https://github.com/yazidmusthafa/Launch_and_Hardware_Interface_Files_for_Documentation.git>`_

Configuring Moveit2
^^^^^^^^^^^^^^^^^^^^

This configuration is made from the demo.launch.py produced my moveit_setup_assistant.

.. code-block:: python

   from moveit_configs_utils import MoveItConfigsBuilder

   moveit_config = (
      MoveItConfigsBuilder("robotic_arm", package_name="robotic_arm")
      .robot_description(file_path="config/robotic_arm.urdf.xacro")
      .trajectory_execution(file_path="config/moveit_controllers.yaml")
      .robot_description_kinematics(file_path="config/kinematics.yaml")
      .to_moveit_configs()
   )

   # Load  ExecuteTaskSolutionCapability so we can execute found solutions in simulation
   move_group_capabilities = {
      "capabilities": "move_group/ExecuteTaskSolutionCapability"
   }


Starting Move Group Node
^^^^^^^^^^^^^^^^^^^^^^^^

1. Include the Move Group node in the launch file:

.. code-block:: python

   from launch_ros.actions import Node

   move_group_node = Node(
      package='moveit_ros_move_group',
      executable='move_group',
      output='screen',
      parameters=[
            {'robot_description': '<URDF content>'},
            {'robot_description_semantic': '<SRDF content>'},
            {'kinematics.yaml': '<kinematics config>'},
            {'moveit_controllers.yaml': '<controllers config>'}
      ]
   )

Configuring RViz2 with MoveIt
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

1. Set up RViz2 to work with MoveIt:
    
.. code-block:: python

   rviz_config_file = '<path to moveit.rviz>'
   rviz_node = Node(
      package='rviz2',
      executable='rviz2',
      arguments=['-d', rviz_config_file],
      parameters=[
            {'robot_description': '<URDF content>'},
            {'robot_description_semantic': '<SRDF content>'},
            {'kinematics.yaml': '<kinematics config>'},
            {'moveit_controllers.yaml': '<controllers config>'}
      ]
   )

Setting Up Static TF
^^^^^^^^^^^^^^^^^^^^

1. Include a static transform publisher in the launch file:

.. code-block:: python

   static_tf = Node(
      package='tf2_ros',
      executable='static_transform_publisher',
      name='static_transform_publisher',
      arguments=['--frame-id', 'world', '--child-frame-id', 'base_link']
   )

Publishing Robot State
^^^^^^^^^^^^^^^^^^^^^^

1. Use the `robot_state_publisher` to publish the robot's state:

.. code-block:: python

   robot_state_publisher = Node(
      package='robot_state_publisher',
      executable='robot_state_publisher',
      name='robot_state_publisher',
      parameters=[{'robot_description': '<URDF content>'}]
   )

Using ros2_control with FakeSystem
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

1. Set up `ros2_control` with a fake system for simulation:

.. code-block:: python

   ros2_controllers_path = '<path to ros2_controllers.yaml>'
   ros2_control_node = Node(
      package='controller_manager',
      executable='ros2_control_node',
      parameters=[ros2_controllers_path],
      remappings=[
            ('/controller_manager/robot_description', '/robot_description')
      ]
   )

Loading Controllers
^^^^^^^^^^^^^^^^^^^

1. Load the necessary controllers for the robotic arm:

.. code-block:: python

   load_controllers = []
   for controller in ['arm_controller', 'joint_state_broadcaster']:
      load_controllers.append(
            ExecuteProcess(
               cmd=['ros2 run controller_manager spawner', controller],
               shell=True,
               output='screen'
            )
      )

.. Changes in CMakeLists.txt
.. ^^^^^^^^^^^^^^^^^^^^^^^^^^^
.. Changes in CMakeLists.txt
.. ^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. .. note::

..    The changes suggested below is only necessary if your original files of URDF and meshes is present is this package.

.. .. code-block:: cmake

..    install(
..    DIRECTORY launch urdf meshes
..    DESTINATION share/${PROJECT_NAME}
..    )
.. .. note::

..    The changes suggested below is only necessary if your original files of URDF and meshes is present is this package.

.. .. code-block:: cmake

..    install(
..    DIRECTORY launch urdf meshes
..    DESTINATION share/${PROJECT_NAME}
..    )

.. Launching Gazebo
.. ^^^^^^^^^^^^^^^^

.. 1. Include Gazebo launch commands to run the simulation:

.. .. code-block:: python

..    from launch.actions import IncludeLaunchDescription
..    from launch.launch_description_sources import PythonLaunchDescriptionSource
..    from ament_index_python.packages import get_package_share_directory
..    import os

..    gazebo = IncludeLaunchDescription(
..       PythonLaunchDescriptionSource(
..             os.path.join(get_package_share_directory('gazebo_ros'), 'launch', 'gazebo.launch.py')
..       )
..    )

Combining all these components into a single launch file will allow you to simulate the robotic arm in a comprehensive manner.

