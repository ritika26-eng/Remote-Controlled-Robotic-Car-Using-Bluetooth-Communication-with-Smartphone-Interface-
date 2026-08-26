# 🚗 Remote-Controlled Robotic Car Using Bluetooth Communication with Smartphone Interface
A remote-controlled robotic car that can be operated wirelessly using Bluetooth communication and a smartphone interface. This project was developed as part of our Semester 5 Mini Project to explore embedded systems, Bluetooth communication, and motor control.
The project demonstrates wireless communication and motor control using an Arduino, Bluetooth module, and motor driver. A smartphone sends movement commands through Bluetooth to the module connected to the Arduino. The Arduino processes these commands and controls the motors accordingly.
The car can perform basic movements such as:
⬆️ Forward
⬇️ Backward
⬅️ Left
➡️ Right
🛑 Stop

## 🎯 Objectives
* To design and develop a Bluetooth-controlled robotic vehicle.
* To establish wireless communication between a smartphone and Arduino.
* To control DC motors using a motor driver.
* To develop a simple smartphone-based control interface.
* To understand the integration of hardware and software in an embedded system.

## 🛠️ Components Required
| Component              | Purpose                  |
| ---------------------- | ------------------------ |
| Arduino Uno            | Main microcontroller     |
| HC-05 Bluetooth Module | Wireless communication   |
| L298N Motor Driver     | Controls the DC motors   |
| DC Gear Motors         | Provides movement        |
| Robotic Car Chassis    | Mechanical structure     |
| Wheels                 | Vehicle movement         |
| Battery                | Power supply             |
| Jumper Wires           | Circuit connections      |
| Smartphone             | Remote control interface |

## 💻 Software Requirements
* Arduino IDE
* Arduino C/C++ programming
* Bluetooth Controller Smartphone App
* Android Smartphone

## 🔧 Technologies Used
* Arduino
* Embedded C/C++
* Bluetooth Communication
* Motor Control
* Android Smartphone Interface

## ⚙️ Working Principle
The system works in the following steps:
1. The user opens the Bluetooth control application on the smartphone.
2. The smartphone connects to the HC-05 Bluetooth module.
3. The user presses a direction button on the smartphone.
4. The corresponding command is transmitted through Bluetooth.
5. The HC-05 receives the command and sends it to the Arduino.
6. Arduino processes the received command.
7. Arduino sends appropriate control signals to the L298N motor driver.
8. The motor driver drives the DC motors according to the command.
9. The robotic car moves in the selected direction.

### 🔄 System Flow

```text
Smartphone
    │
    │ Bluetooth Commands
    ▼
  HC-05
    │
    ▼
 Arduino Uno
    │
    │ Control Signals
    ▼
 L298N Motor Driver
    │
    ▼
 DC Motors
    │
    ▼
Robotic Car Movement
```

## 🎮 Control Commands
| Command | Car Action |
| ------- | ---------- |
| `F`     | Forward    |
| `B`     | Backward   |
| `L`     | Left       |
| `R`     | Right      |
| `S`     | Stop       |

## 🚀 How to Run the Project
### Step 1 — Hardware Setup
Connect the Arduino, HC-05 Bluetooth module, L298N motor driver, DC motors, battery, and chassis according to the circuit diagram.
### Step 2 — Upload Arduino Code
1. Install and open Arduino IDE.
2. Connect Arduino Uno to the computer.
3. Open `robotic_car.ino`.
4. Select the correct board and COM port.
5. Upload the program.
### Step 3 — Bluetooth Pairing
1. Turn on the robotic car.
2. Enable Bluetooth on the smartphone.
3. Pair the smartphone with the HC-05 module.
4. Open the Bluetooth controller application.
5. Connect to the HC-05 module.
### Step 4 — Control the Car
Use the buttons on the smartphone interface to send movement commands.
```text
       FORWARD
          ↑
          F
LEFT ←         → RIGHT
 L                 R
          ↓
       BACKWARD
          B
       STOP → S
```
## ✨ Features
* Wireless control using Bluetooth
* Smartphone-based interface
* Simple and low-cost hardware
* Four-direction movement
* Motor control using L298N
* Suitable for embedded systems and IoT learning

## 🔮 Future Scope
The project can be further improved by adding:
* 📷 Live camera streaming
* 📱 Custom Android application
* 🌐 Wi-Fi-based control
* 🚨 Automatic obstacle avoidance
* 📍 GPS tracking
* 🎙️ Voice-controlled movement
* 🤖 Autonomous driving mode
* 🔋 Battery-level monitoring

## 👩‍💻 Team
**Project:** Remote-Controlled Robotic Car Using Bluetooth Communication with Smartphone Interface
**Project Type:** Semester 5 Mini Project
**Domain:** Embedded Systems / Wireless Communication

## 📚 Learning Outcomes
Through this project, we learned:
* Arduino programming
* Bluetooth serial communication
* DC motor control
* Motor driver interfacing
* Smartphone-to-hardware communication
* Basic embedded system design
* Hardware troubleshooting

## 📄 License
This project is developed for **educational and academic purposes**.


⭐ If you find this project useful, consider giving the repository a star!
