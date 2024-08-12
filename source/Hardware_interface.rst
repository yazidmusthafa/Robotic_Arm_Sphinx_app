Hardware Interface
====================

.. contents:: Contents
   :depth: 2
   :local:

Introduction to Hardware Interface
----------------------------------

A hardware interface in ROS2 provides a bridge between the robot's hardware components and the ROS2 control framework. It allows for seamless communication and control of the robot's actuators and sensors.

- The hardware interface defines how commands are sent to and read from the robot's hardware.
- It involves writing custom drivers or using existing ones to interact with the robot's components.

Configuring the Hardware Interface
----------------------------------

1. Define the hardware interface in the `ros2_control` configuration file (`robotic_arm.ros2_control.xacro`):

.. code-block:: xml
   
   <ros2_control name="${name}" type="system">
      <hardware>
            <plugin>robotic_arm/RobotSystem</plugin>
            <param name="device">/dev/ttyUSB0</param>
            <param name="baud_rate">115200</param>
            <param name="timeout_ms">1000</param>
      </hardware>

2. Implement the necessary hardware interface methods in your custom driver (Refer folder `hardware` in the repo):
    - `read()`: Read sensor data from the hardware.
    - `write()`: Send actuator commands to the hardware.
    - `configure()`: Set up the hardware interface.
    - Detailed steps are given below.

.. note::

   Make sure that `robotic_arm.xml file` is present in the directory of the package.

Writing a Hardware Component
------------------------------

.. note::

   We will only explain specifics for this task. Refer `official documentation <https://control.ros.org/humble/doc/ros2_control/hardware_interface/doc/writing_new_hardware_component.html#writing-a-hardware-component>`_ for more.

* There is are HPP files which will contain the declerations of the variables and functions. Refer `hardware -> include -> robotic_arm`

Initialization
^^^^^^^^^^^^^^^^^

The `on_init` method is called to initialize the hardware interface. It assigns the size and initial values to joint positions, velocities, and command positions, and reads hardware parameters from the `info` object.
* We can decide to run the Robotic System in simulation or real hardware, using USE_SIM Environment Variable.
* The procedure of setting this environment Variable will be given at the end of this session.

.. code-block:: cpp

    hardware_interface::CallbackReturn RobotSystem::on_init(const hardware_interface::HardwareInfo & info)
    {
      if (hardware_interface::SystemInterface::on_init(info) != CallbackReturn::SUCCESS)
      {
        return CallbackReturn::ERROR;
      }

      // robot has 4 joints and 2 interfaces
      joint_position_.assign(4, 0);
      joint_velocities_.assign(4, 0);
      joint_position_command_.assign(4, 0);

      cfg_.device = info_.hardware_parameters["device"];
      cfg_.baud_rate = std::stoi(info_.hardware_parameters["baud_rate"]);
      cfg_.timeout_ms = std::stoi(info_.hardware_parameters["timeout_ms"]);

      // To get the environment variable Determining the mode of execution
      const char* use_sim_env = std::getenv("USE_SIM");
      use_sim = use_sim_env != nullptr && std::string(use_sim_env) == "true";

      for (const auto & joint : info_.joints)
      {
        for (const auto & interface : joint.state_interfaces)
        {
          joint_interfaces[interface.name].push_back(joint.name);
        }
      }

      return CallbackReturn::SUCCESS;
    }

.. note::

   In our case we are not using velocities as command or feedback.

State Interfaces
^^^^^^^^^^^^^^^^^^

The `export_state_interfaces` method exports the state interfaces (feedback signals from sensors or encoders) for the hardware. It creates state interfaces for joint positions and velocities.

.. code-block:: cpp

    std::vector<hardware_interface::StateInterface> RobotSystem::export_state_interfaces()
    {
      std::vector<hardware_interface::StateInterface> state_interfaces;

      int ind = 0;
      for (const auto & joint_name : joint_interfaces["position"])
      {
        state_interfaces.emplace_back(joint_name, "position", &joint_position_[ind++]);
      }

      return state_interfaces;
    }

Command Interfaces
^^^^^^^^^^^^^^^^^^^^

The `export_command_interfaces` method exports the command interfaces for the hardware (Command data for performing an action by the hardware). It creates command interfaces for joint positions.

.. code-block:: cpp

    std::vector<hardware_interface::CommandInterface> RobotSystem::export_command_interfaces()
    {
      std::vector<hardware_interface::CommandInterface> command_interfaces;

      int ind = 0;
      for (const auto & joint_name : joint_interfaces["position"])
      {
        command_interfaces.emplace_back(joint_name, "position", &joint_position_command_[ind++]);
      }
      return command_interfaces;
    }

Configuration
^^^^^^^^^^^^^^^^

The `on_configure` method, if USE_SIM = true, configures the hardware by connecting to the device using the provided configuration parameters.

.. code-block:: cpp

   hardware_interface::CallbackReturn RobotSystem::on_configure(
      const rclcpp_lifecycle::State & /*previous_state*/)
      {
      if (use_sim == false){ 

         RCLCPP_INFO(rclcpp::get_logger("RobotSystem"), "Configuring ...please wait...");
         if (comms_.connected())
         {
            comms_.disconnect();
         }
         comms_.connect(cfg_.device, cfg_.baud_rate, cfg_.timeout_ms);
         RCLCPP_INFO(rclcpp::get_logger("RobotSystem"), "Successfully configured!");

      }
      else{
         RCLCPP_INFO(rclcpp::get_logger("RobotSystem"), "Robotic System started as Simulation.......!!");
      }

      return hardware_interface::CallbackReturn::SUCCESS;
      }

Reading from Hardware
---------------------

The `read` method reads sensor values from the hardware and updates the internal state.
* if USE_SIM = false, then the `joint_position_` (which will be accessed by ros2_control as Feedback from Hardware(sensors)) will return the same value as the value send by ros2_control through `joint_position_command_`

.. code-block:: cpp

   hardware_interface::return_type RobotSystem::read(const rclcpp::Time & /*time*/, const rclcpp::Duration & period)
   {
      if (use_sim == false)
      { 
         if (!comms_.connected())
         {
            return hardware_interface::return_type::ERROR;
         }

         comms_.read_servo_values(joint_position_, joint_position_command_);
      }   
      else{
         for (auto i = 0ul; i < joint_position_command_.size(); i++)
         {
            joint_position_[i] = joint_position_command_[i];
         }
      }

      // RCLCPP_INFO(rclcpp::get_logger("RobotSystem"), "joint_position_command_: %f, joint_position_: %f",joint_position_[2]*180/3.14159265359, joint_position_command_[2]*180/3.14159265359);

      return hardware_interface::return_type::OK;
   }

* The function `comms_.read_servo_values(joint_position_, joint_position_command_);` will be explained in the next topic.

Writing to Hardware
-------------------

The `write` method sends command values to the hardware.

.. code-block:: cpp

    hardware_interface::return_type RobotSystem::write(const rclcpp::Time &, const rclcpp::Duration &)
    {
     if (!comms_.connected())
      {
        return hardware_interface::return_type::ERROR;
      }

      return return_type::OK;
    }

* But in our scenario, we are performing the writing in the `arduino_comms.hpp` file in the include folder.

.. code-block:: cpp

   void read_servo_values(std::vector<double> &joint_position_, std::vector<double> joint_position_command_)
   {
      std::string temp_data = "{\"servo1\":" + std::to_string(std::round(joint_position_command_[0]*180/3.14159265359)+90) +
                              ",\"servo2\":" + std::to_string(std::round(joint_position_command_[1]*180/3.14159265359)+90) +
                              ",\"servo3\":" + std::to_string(std::round(joint_position_command_[2]*180/3.14159265359)+90) + "}";

      if(temp_data != data){

         data = "{\"servo1\":" + std::to_string(std::round(joint_position_command_[0]*180/3.14159265359)+90) +
               ",\"servo2\":" + std::to_string(std::round(joint_position_command_[1]*180/3.14159265359)+90) +
               ",\"servo3\":" + std::to_string(std::round(joint_position_command_[2]*180/3.14159265359)+90) + "}";


         std::string response = send_msg(data + "\n");

         // RCLCPP_INFO(rclcpp::get_logger("RobotSystem_2w"), "%s", response.c_str());

         joint_position_[0] = (getValueFromJson(response, "servo1")-88)* 3.14159265359/180;
         joint_position_[1] = (getValueFromJson(response, "servo2")-89)* 3.14159265359/180;
         joint_position_[2] = (getValueFromJson(response, "servo3")-89)* 3.14159265359/180;
      }
   }

.. note::

   We are performing both, reading the Feedback from sensors and writing Motor position values, in the function `read_servo_values()`.


Plugin Registration
-------------------

The `RobotSystem` class is registered as a plugin.

.. code-block:: cpp

    #include "pluginlib/class_list_macros.hpp"

    PLUGINLIB_EXPORT_CLASS(
      robotic_arm::RobotSystem, hardware_interface::SystemInterface)

Changes on CMakeLists.txt
---------------------------

* To make the Hardware Plugin to work and be visible the following changes are required.

.. note::

   Detailed Explanation of the changes made will be added later in this page. Stay Tuned.....!!

.. code-block:: cmake
      
   # find dependencies
   set(HW_IF_INCLUDE_DEPENDS
   pluginlib
   rcpputils
   hardware_interface
   )

   foreach(Dependency IN ITEMS ${HW_IF_INCLUDE_DEPENDS})
   find_package(${Dependency} REQUIRED)


.. code-block:: cmake

   add_library(
   robotic_arm
   SHARED
   hardware/r6bot_hardware.cpp
   )

.. code-block:: cmake

   target_compile_features(robotic_arm PUBLIC cxx_std_17)
   target_include_directories(robotic_arm PUBLIC
   $<BUILD_INTERFACE:${PROJECT_SOURCE_DIR}/hardware/include>
   $<INSTALL_INTERFACE:include/robotic_arm>
   )

   ament_target_dependencies(
   robotic_arm PUBLIC
   ${HW_IF_INCLUDE_DEPENDS}
   )

* A Library that is required to communicate through the Arduino serial.

.. code-block:: cmake

   target_link_libraries(robotic_arm PUBLIC serial)    #####

.. code-block:: cmake

   pluginlib_export_plugin_description_file(hardware_interface robotic_arm.xml)

   install(
   DIRECTORY hardware/include/
   DESTINATION include/robotic_arm
   )

   install(TARGETS robotic_arm
   EXPORT export_robotic_arm
   ARCHIVE DESTINATION lib
   LIBRARY DESTINATION lib
   RUNTIME DESTINATION bin
   )


.. code-block:: cmake

   ament_export_targets(export_robotic_arm HAS_LIBRARY_TARGET)
   ament_export_dependencies(${HW_IF_INCLUDE_DEPENDS})

Connecting to the Physical Robot
--------------------------------

1. Build and source the workspace.
2. Connect the physical robotic arm to your computer using the appropriate hardware interfaces (e.g., USB, Ethernet).
3. Launch the robot.launch.py for performing the Tajectory planning with new `Hardware interface plugin`:

.. code-block:: bash
   
   export USE_SIM=false

   ros2 launch robotic_arm robot.launch.py

* `export USE_SIM=false` will set the mode of execution of the hardware interface plugin to use Real Hardware.

.. note::

   If you don't have necessary Hardware, then you can set the `USE_SIM=true` in the export area. By doing that, the Execution of hardware interface plugin will be using Fake Hardware (Simulation).

.. code-block:: bash
   
   export USE_SIM=true

   ros2 launch robotic_arm robot.launch.py
