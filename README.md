# robot-arm-control
robot arm coontrol using html,css and javascript

# 🤖 Automatic Robotic Arm Control System

## 📌 Project Overview

The Automatic Robotic Arm Control System is a web-based application developed using HTML, CSS, and JavaScript.

It provides an interactive interface to visualize and control a 4-axis robotic arm. The system demonstrates automatic pick-and-place operations through predefined movement sequences.

The robotic arm performs systematic movements such as rotating, lowering, picking up an object, lifting, transferring, placing, and returning to its home position.

## 🎯 Objectives

- Develop an interactive robotic arm control interface.
- Simulate automatic robotic arm movements.
- Demonstrate systematic pick-and-place operations.
- Provide individual motor angle settings.
- Implement automatic and manual operating modes.
- Understand the integration of web applications with robotics.

## ✨ Features

1. **Automatic Mode**
   - Performs predefined movements automatically.
   - Supports repeated pick-and-place cycles.

2. **Manual Mode**
   - Allows individual motor angle adjustments.
   - Provides control over each robotic joint.

3. **Motor Configuration**
   - Base motor.
   - Shoulder motor.
   - Elbow motor.
   - Gripper motor.

4. **Movement Settings**
   - Adjustable movement speed.
   - Configurable step delay.
   - Adjustable pickup and destination positions.

5. **Home Position**
   - Saves the current position as the home position.
   - Returns the arm to its saved home position.

6. **Safety Controls**
   - Stop and pause controls.
   - Software angle limits.
   - Emergency-stop simulation.

7. **Live Visualization**
   - Displays robotic arm movements.
   - Shows current motor positions.
   - Displays the current operation and cycle count.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Webpage structure |
| CSS3 | Interface design |
| JavaScript | Movement logic and animation |
| HTML Canvas | Robotic arm visualization |
| Web Serial API | Initial USB communication interface |

## 🦾 Robotic Arm Configuration

The project uses a conceptual 4-axis robotic arm.

| Joint | Function |
|---|---|
| Base | Rotates the arm |
| Shoulder | Moves the upper arm |
| Elbow | Controls the lower arm |
| Gripper | Picks and releases objects |

## ⚙️ Automatic Movement Sequence

The robotic arm follows these steps:

1. Initialize the home position.
2. Rotate towards the pickup location.
3. Lower the shoulder joint.
4. Reach the object.
5. Close the gripper.
6. Lift the object.
7. Rotate towards the destination.
8. Lower the arm.
9. Open the gripper and release the object.
10. Return to the home position.

The sequence can repeat automatically based on the selected cycle setting.

## 📂 Project Structure

```text
Automatic-Robotic-Arm/
│
├── index.html
├── README.md
└── assets/
    └── screenshots/
```

## 🚀 How to Run the Project

### Method 1: Using a Browser

1. Download or clone the repository.
2. Open the project folder.
3. Locate `index.html`.
4. Double-click the file.
5. Open it in Google Chrome or Microsoft Edge.
6. Select Automatic Mode.
7. Click START to begin the robotic arm simulation.

### Method 2: Using VS Code

1. Install Visual Studio Code.
2. Open the project folder.
3. Open `index.html`.
4. Install the Live Server extension.
5. Right-click `index.html`.
6. Select Open with Live Server.
7. Use the control panel to operate the simulation.

## 🎮 Available Controls

| Control | Function |
|---|---|
| START | Starts automatic movement |
| PAUSE | Temporarily pauses movement |
| STOP | Stops the current operation |
| RESET | Resets the simulation |
| Set Home | Saves the current home position |
| Go Home | Returns to the saved position |
| Apply Motor Settings | Applies manual joint positions |

## 🔌 Hardware Integration – Future Enhancement

The current implementation is a browser-based robotic arm simulation.

Future development can integrate the web interface with:

- Arduino Uno or Arduino Mega.
- ESP32 microcontroller.
- Servo motors.
- PCA9685 servo driver.
- External servo power supply.
- Physical robotic arm frame.

The web interface can communicate with the microcontroller through USB Serial, Bluetooth, or Wi-Fi with suitable controller firmware.

**Note:** The current version does not directly control physical motors. Hardware communication and motor-control firmware must be implemented separately.

## 🔮 Future Enhancements

- Physical robotic arm integration.
- AI-based object detection.
- Camera-based object tracking.
- Voice-controlled robotic arm.
- Real-time motor feedback.
- Obstacle detection.
- Intelligent path planning.
- Computer vision-based pick-and-place operations.

## 📚 Learning Outcomes

- Understanding HTML, CSS, and JavaScript.
- Learning robotic joint movements.
- Understanding automatic movement sequences.
- Implementing interactive control panels.
- Understanding the fundamentals of robotics and automation.
- Exploring hardware and software integration.

## 👩‍💻 Project Category

**Domain:** Robotics and Automation  
**Project Type:** Web-Based Robotic Arm Simulation  
**Control System:** Automatic and Manual  
**Number of Axes:** 4

## 📄 License

This project is developed for educational and internship purposes.

---

**Developed as part of an internship project on Robotic Arm Automation.**

## 👨‍💻 Author

*Name:* Mydeen Rihana S
*Department:* Information technology
*College:* Sairam Engineering College
