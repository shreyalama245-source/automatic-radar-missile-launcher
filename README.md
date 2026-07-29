# Automatic Radar Missile Launcher

## Overview
The Automatic Radar Missile Launcher is an Arduino-based embedded systems project developed for educational purposes. The system detects nearby objects using an HC-SR04 ultrasonic sensor and automatically simulates target tracking and launching using servo motors. It demonstrates concepts of automation, sensor integration, and embedded systems.

## Features
- 180° object scanning using a servo-mounted ultrasonic sensor
- Automatic object detection within a 30 cm range
- LED and buzzer alerts when a target is detected
- Servo-controlled launcher mechanism
- Automatic reset and continuous scanning after firing

## Hardware Components
- Arduino Uno
- HC-SR04 Ultrasonic Sensor
- SG90 Servo Motors (2)
- Breadboard
- Jumper Wires
- LED
- Buzzer
- Resistor
- Cardboard Structure
- Rubber Bands

## Software Used
- Arduino IDE
- Embedded C/C++

## How It Works
1. The ultrasonic sensor scans the surroundings by rotating from 0° to 180°.
2. The Arduino continuously measures the distance to nearby objects.
3. When an object is detected within 30 cm, the system stops scanning.
4. The LED and buzzer are activated.
5. The launcher servo releases the rubber-band mechanism.
6. The system resets and resumes scanning.

## Team Contribution
This project was completed as a group project. My contributions included:
- Project planning and component selection
- Defining system requirements and objectives
- Preparing the project documentation, including the Background, Further Work, and Conclusion sections

## Future Improvements
- Camera-based target identification
- Wi-Fi connectivity using ESP8266
- Bluetooth mobile application control
- Improved sensor accuracy using IR or LiDAR

## Author
Shreya Lama
