Spawning Model in Gazebo
=============================

.. contents:: Contents
   :depth: 2
   :local:

Setting up Gazebo
--------------------
1. Install Gazebo and ROS2 Gazebo packages:

.. code-block:: bash

    sudo apt install ros-humble-gazebo-ros-pkgs
    
2. Launch Gazebo from the terminal:
    
.. code-block:: bash

    gazebo

3. If Gazebo is not loading, put following line in the ``bashrc``.

.. code:: bash

    source /usr/share/gazebo-11/setup.bash

Launching the URDF Model in Gazebo
-------------------------------------

1. Create a folder ``launch`` in the package.

2. Create a launch file (gazebo.launch.py) to load the URDF model into Gazebo:

.. code-block:: python

    import os
    from ament_index_python.packages import get_package_share_directory
    from launch import LaunchDescription
    from launch.actions import IncludeLaunchDescription, DeclareLaunchArgument
    from launch.launch_description_sources import PythonLaunchDescriptionSource
    from launch.substitutions import Command, LaunchConfiguration
    from launch_ros.actions import Node
    from launch_ros.parameter_descriptions import ParameterValue

    import xacro

    def generate_launch_description():

        gazebo = IncludeLaunchDescription(
            PythonLaunchDescriptionSource([os.path.join(
                get_package_share_directory('gazebo_ros'), 'launch'), '/gazebo.launch.py']), 
        )
            
        package_path = os.path.join(
            get_package_share_directory('robotic_arm'))
        
        # Use xacro to process the file
        urdf_file = os.path.join(package_path,'urdf','robotic_arm.urdf')

        doc = xacro.parse(open(urdf_file))
        xacro.process_doc(doc)
        params = {'robot_description': doc.toxml()}

        # Configure the node
        node_robot_state_publisher = Node(
            package='robot_state_publisher',
            executable='robot_state_publisher',
            output='screen',
            parameters=[params]
        )

        spawn_entity = Node(package='gazebo_ros', executable='spawn_entity.py',
                        arguments=['-topic', 'robot_description',
                                    '-entity', 'robotic_arm'],
                        output='screen')

        # Run the node
        return LaunchDescription([
            gazebo,
            node_robot_state_publisher,
            spawn_entity
        ])


3. Run the launch file to spawn the model in Gazebo:

.. code-block:: bash

    ros2 launch robotic_arm gazebo.launch.py


* The Model might be useless at the moment. The scope of this page is limited to spawning URDF in Gazebo. We will integrate moveit in next section.
