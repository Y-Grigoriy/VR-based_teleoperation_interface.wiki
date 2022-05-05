Welcome to the VR-based-teleoperation-interface wiki!

Controlled 4-DoF manipulator consists of three motors in articulated joints (Dynamixel servomotors MX-106T, MX-64T and AX-12 in the shoulder, elbow and wrist joints respectively), two links, one servomotor for the grip rotation (Dynamixel AX-12) and the grip with 1-DoF (Futuba S9156). The connection of motors and sensors to MATLAB is performed via board OpenCM 9.04. Wireless control of the robotic arm is carried out by Bluetooth module HC-05. Additionally, the gripper is equipped with compact digital camera, ultrasonic sensor HC-SR04, and 2 force resistive sensors.

![Manipulator scheme](https://github.com/Y-Grigoriy/VR-based_teleoperation_interface/blob/main/Schemes/Manipulator_scheme.png)
<img src="https://github.com/Y-Grigoriy/VR-based_teleoperation_interface/blob/main/Schemes/Manipulator_scheme.png" width="48" />

IMU-based wearable interface includes 3 IMU sensors GY-91 controlled by Arduino Nano with usage multiplexer TCA95448A. The data exchange between these
components is carried out using I2C protocol with usage [library for IMU sensors](https://github.com/Y-Grigoriy/VR-based-teleoperation-interface/tree/main/MPU9250_Madg). Raw data from the sensors are very noisy, therefore we applied [a Madgwick filter](https://github.com/Y-Grigoriy/VR-based-teleoperation-interface/tree/main/MadgwickAHRS_Troyka). Using IMU-based wearable interface the robotic arm attached to the quadrotor can reproduce movements of the operator hand.

[DroneArm_v10](https://github.com/Y-Grigoriy/VR-based_teleoperation_interface/tree/main/DroneArm_v10) script communicates with computer via a UART protocol using string commands:
* 's' - data reading from sensors,
* 'z' - data reading from the manipulator servomotors,
* 'm θ β α_p α_r γ' - moving the manipulator to the target position (e.g., -180.0 -1.0 -90.0 -90.0 65.0),
* 'l' - moving the manipulator under the robot (landing position: 'm -180.0 -1.0 -90.0 -90.0 65.0').

Example of the procedure for VR teleoperation of the aerial manipulator is as follows:
- turning on the power of the robot,
- running ROS nodes on the microcomputer of the robot,
- launch VR application,
- equipping the operator with HMD and controllers,
- connection to the robot,
- robot take off,
- flight to the target,
- manipulator activation,
- perform manipulation tasks,
- landing of the robot (the manipulator automatically turns off and folds),
- disable VR application,
- turn off the robot.

MATLAB file [Manipulator_v21.m](https://github.com/Y-Grigoriy/VR-based-teleoperation-interface/blob/main/Manipulator_v21.m) contains code of GUI to control manipulator. Using the GUI, we can conveniently configure the robot and observe the real-time manipulator behavior using a computer. Depending on the manipulator components, GUI provides information about the work area of the manipulator and the required torques of servomotors. It also displays information about the current technical parameters of servomotors (voltage, speed, PID coefficients) and sensor data (force resistive and ultrasound sensors).

The more detailed information about the project can be found in [the published paper](https://ieeexplore.ieee.org/abstract/document/8981574) and [my PhD thesis](https://www.skoltech.ru/app/data/uploads/2020/12/thesis1.pdf).