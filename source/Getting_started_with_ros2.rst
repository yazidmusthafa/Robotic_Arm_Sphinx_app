
Getting Started
==================

.. contents:: Contents
   :depth: 2
   :local:

.. _installing_ros2:

Installing ROS2
-----------------

1. Follow the `Official ROS2 installation guide <https://docs.ros.org/en/humble/Installation.html>`_ to install ROS2 humble on your system.
2. Set up your ROS2 environment by sourcing the ROS2 setup script:

.. code-block:: bash

    source /opt/ros/humble/setup.bash

3. Install additional ROS2 tools and dependencies if required:

.. code-block:: bash

    sudo apt update
    sudo apt install python3-colcon-common-extensions


.. note::

    The main focus of this Documentation is to Equip the reader to perform the Mentioned Task. ie; There won't be very much of basic Tutorials after this section.


Setting up the Workspace
----------------------------
1. Create a new ROS2 workspace:

.. code-block:: bash

    mkdir -p ~/robo_ws/src
    cd ~/robo_ws
    colcon build

2. Source the workspace to overlay it with your environment:

.. code-block:: bash

    source ~/robo_ws/install/setup.bash

3. Add the workspace source command to your `.bashrc` for automatic sourcing:

.. code-block:: bash

    echo "source ~/robo_ws/install/setup.bash" >> ~/.bashrc


Creating a ROS2 Package
---------------------------
1. Create a new ROS2 package within your workspace:

.. code-block:: bash

    cd ~/robo_ws/src
    ros2 pkg create --build-type ament_cmake robotic_arm --dependencies rclcpp std_msgs sensor_msgs

2. Modify the `package.xml` file to include necessary dependencies and metadata. `Click here for more info <https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Creating-Your-First-ROS2-Package.html#customize-package-xml>`_.
3. Edit the `CMakeLists.txt` file to configure the build process for your package. `For reference <https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Cpp-Publisher-And-Subscriber.html#cmakelists-txt>`_.
4. Build the package:

.. code-block:: bash

    cd ~/robo_ws
    colcon build

5. Source the workspace again to include the new package:

.. code-block:: bash

    . install/setup.bash

