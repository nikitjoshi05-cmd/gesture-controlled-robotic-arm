# gesture-controlled-robotic-arm
A computer vision based robotic arm that translates hand gestures into real-time servo motor movements using OpenCV and Arduino.

Overview

This project implements a gesture-controlled robotic arm using computer vision and embedded hardware. A webcam captures real-time hand movements, and the system detects finger gestures using OpenCV and MediaPipe. The detected gestures are converted into commands and transmitted to an Arduino Uno, which controls servo motors to move the robotic arm.

The project demonstrates how computer vision can be integrated with microcontrollers to create intuitive human–machine interaction systems.

System Architecture
Camera
   ↓
OpenCV + MediaPipe
   ↓
Hand Landmark Detection
   ↓
Finger Count / Gesture Recognition
   ↓
Python Command Generation
   ↓
Serial Communication (USB)
   ↓
Arduino Uno
   ↓
PWM Signals
   ↓
Servo Motors
   ↓
Robotic Arm Movement
Features

Real-time hand gesture recognition

Finger counting using MediaPipe hand landmarks

Serial communication between Python and Arduino

Smooth servo motor control

Modular software architecture

Low-cost robotics implementation

Gesture Mapping
Gesture	Robotic Arm Action
1 Finger	Rotate base
2 Fingers	Rotate base opposite direction
3 Fingers	Shoulder joint up
4 Fingers	Shoulder joint down
Technologies Used

Python

OpenCV

MediaPipe

Arduino Uno

Servo Motors

Serial Communication

Project Structure
robotic-arm-opencv
│
├── finger_detection.py
├── arduino_control.py
├── main.py
└── arduino_code
    └── robotic_arm_control.ino
How It Works

The webcam captures live video of the user's hand.

OpenCV processes the frames and MediaPipe detects hand landmarks.

The system calculates the number of raised fingers.

Each gesture is mapped to a robotic arm movement command.

Python sends the command via serial communication to the Arduino.

The Arduino generates PWM signals to drive the servo motors.

The robotic arm performs the corresponding movement.

Applications

Human–robot interaction

Educational robotics projects

Gesture-based control systems

Computer vision robotics demonstrations

Future Improvements

Add more robotic arm degrees of freedom

Implement continuous gesture tracking for smoother control

Integrate object detection for pick-and-place tasks

Add machine learning based gesture recognition
