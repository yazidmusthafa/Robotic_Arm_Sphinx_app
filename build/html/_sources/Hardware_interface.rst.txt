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

1. Define the hardware interface in the `ros2_control` configuration file (`ros2_controllers.yaml`):

 .. code-block:: yaml
   
   hardware:
      plugins:
      - {type: "ros2_control/YourHardwareInterface", name: "your_hardware_interface"}

2. Implement the necessary hardware interface methods in your custom driver:
    - `read()`: Read sensor data from the hardware.
    - `write()`: Send actuator commands to the hardware.
    - `configure()`: Set up the hardware interface.

Writing a Hardware Component
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

1. Create a custom hardware component for the robotic arm by implementing the hardware interface:

 .. code-block:: c++

   #include <hardware_interface/robot_hardware.hpp>
   #include <rclcpp/rclcpp.hpp>

   class YourHardwareInterface : public hardware_interface::RobotHardware
   {
   public:
      YourHardwareInterface() = default;
      hardware_interface::return_type configure(const hardware_interface::HardwareInfo &info) override;
      hardware_interface::return_type start() override;
      hardware_interface::return_type stop() override;
      hardware_interface::return_type read() override;
      hardware_interface::return_type write() override;
   };

Setting up Arduino Communication File (.hpp)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

1. Create a header file for Arduino communication:

 .. code-block:: c++
      
   #ifndef ARDUINO_COMMUNICATION_HPP
   #define ARDUINO_COMMUNICATION_HPP

   #include <rclcpp/rclcpp.hpp>
   #include <serial/serial.h>

   class ArduinoCommunication
   {
   public:
      ArduinoCommunication();
      void initialize();
      void sendCommand(const std::string &command);
      std::string receiveResponse();

   private:
      serial::Serial arduino_;
   };

   #endif // ARDUINO_COMMUNICATION_HPP
      
2. Implement the methods to handle communication with Arduino:

 .. code-block:: c++

   #include "arduino_communication.hpp"

   ArduinoCommunication::ArduinoCommunication()
      : arduino_("/dev/ttyACM0", 9600, serial::Timeout::simpleTimeout(1000)) {}

   void ArduinoCommunication::initialize()
   {
      if (!arduino_.isOpen())
      {
            arduino_.open();
      }
   }

   void ArduinoCommunication::sendCommand(const std::string &command)
   {
      arduino_.write(command);
   }

   std::string ArduinoCommunication::receiveResponse()
   {
      return arduino_.readline();
   }

Connecting to the Physical Robot
--------------------------------

1. Connect the physical robotic arm to your computer using the appropriate hardware interfaces (e.g., USB, Ethernet).
2. Launch the hardware interface node to start communicating with the robot:
    ```bash
    ros2 run your_package your_hardware_interface_node
    ```
