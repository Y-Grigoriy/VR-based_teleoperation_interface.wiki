Welcome to the VR-based-teleoperation-interface wiki!

Controlled 4-DoF manipulator consists of three motors in articulated joints (Dynamixel servomotors MX-106T, MX-64T and AX-12 in the shoulder, elbow and wrist joints respectively), two links, one servomotor for the grip rotation (Dynamixel AX-12) and the grip with 1-DoF (Futuba S9156). The connection of motors and sensors to MATLAB is performed via board OpenCM 9.04. Wireless control of the robotic arm is carried out by Bluetooth module HC-05. Additionally, the gripper is equipped with compact digital camera, ultrasonic sensor HC-SR04, and 2 force resistive sensors.

MATLAB file [Manipulator_v21.m](https://github.com/Y-Grigoriy/VR-based-teleoperation-interface/blob/main/Manipulator_v21.m) contains code of GUI to control manipulator. Using the GUI, we can conveniently configure the robot and observe the real-time manipulator behavior using a computer. Depending on the manipulator components, GUI provides information about the work area of the manipulator and the required torques of servomotors. It also displays information about the current technical parameters of servomotors (voltage, speed, PID coefficients) and sensor data (force resistive and ultrasound sensors).

IMU-based wearable interface includes 3 IMU sensors GY-91 controlled by Arduino Nano with usage multiplexer TCA95448A. The data exchange between these
components is carried out using I2C protocol with usage [library for IMU sensors](https://github.com/Y-Grigoriy/VR-based-teleoperation-interface/tree/main/MPU9250_Madg). Raw data from the sensors are very noisy, therefore we applied [a Madgwick filter](https://github.com/Y-Grigoriy/VR-based-teleoperation-interface/tree/main/MadgwickAHRS_Troyka). Using IMU-based wearable interface the robotic arm attached to the quadrotor can reproduce movements of the operator hand.

The more detailed information about the project can be found in [the published paper](https://ieeexplore.ieee.org/abstract/document/8981574) and [my PhD thesis](https://www.skoltech.ru/app/data/uploads/2020/12/thesis1.pdf).

Note: VR part of the project will be added later.