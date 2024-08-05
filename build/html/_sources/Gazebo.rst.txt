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

3. Configure Gazebo to work with your ROS2 environment by sourcing the setup files.

Launching the URDF Model in Gazebo
-------------------------------------
1. Create a launch file to load the URDF model into Gazebo:

 .. code-block:: python

    from launch import LaunchDescription
    from launch.actions import IncludeLaunchDescription
    from launch.launch_description_sources import PythonLaunchDescriptionSource
    from launch_ros.actions import Node
    import os

    def generate_launch_description():
        return LaunchDescription([
            IncludeLaunchDescription(
                PythonLaunchDescriptionSource(os.path.join(
                    get_package_share_directory('gazebo_ros'), 'launch', 'gazebo.launch.py'))
            ),
            Node(
                package='robot_state_publisher',
                executable='robot_state_publisher',
                output='screen',
                parameters=[{'robot_description': '<URDF content here>'}]
            )
        ])

2. Run the launch file to spawn the model in Gazebo:

 .. code-block:: bash

    ros2 launch your_package your_gazebo_launch_file.launch.py


Interacting with the Model in Gazebo
---------------------------------------
1. Use the Gazebo GUI to interact with the URDF model by moving joints, adding sensors, and running simulations.
2. Test basic functionalities like joint movements and collision detection.
