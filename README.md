# arduino-smart-door-lock

🔐 Smart Door Lock Security System (Arduino)
🏆 2nd Place Winner – Tinkercad Competition (JMC, 8-10 October 2025)

Overview

This project is a microcontroller-based smart door lock system developed using Arduino Uno, integrating keypad authentication, motion detection, and automatic security lockout mechanisms.

The system is designed to simulate a real-world home security solution, combining embedded programming, hardware integration, and security logic.
This project was created and tested in Tinkercad simulation and awarded 2nd place in a competitive engineering contest.

Problem Statement
Conventional door locking systems are vulnerable to:
Unauthorized access
Brute-force password attempts
Lack of real-time alerts when suspicious activity occurs
This project addresses those issues by implementing:
PIN-based authentication
Motion-triggered alerts
Automatic lockout after repeated failed attempts

System Features:

🔑 PIN Authentication via 4×4 keypad
🚶 Motion Detection using PIR sensor
🚨 Alarm System with buzzer
🔒 Anti-Brute-Force Lockout after 3 failed attempts
🔄 Auto Locking Mechanism using servo motor
💡 Visual Status Indicators (LED)

Hardware Components
-	Arduino Uno
-	4×4 Keypad
-	PIR Motion Sensor
-	Servo Motor
-	Buzzer
-	Red & Green LEDs
-	Breadboard & Jumper Wires

System Workflow:
1. Motion Detection
PIR sensor monitors movement near the door
When motion is detected
Buzzer activatesRed & green LEDs turn on
Alarm runs for ~10 seconds automatically
2. Keypad Authentication
User enters a 4-digit PIN
Default PIN: 1234


If PIN is correct:
Green LED turns on
Servo rotates to unlock the door (180°)
Door automatically locks again after 3 seconds

If PIN is incorrect:
Red LED turns on
Buzzer sounds as a warning
3. Security Lockout System
After 3 consecutive incorrect PIN attempts:
System enters lockout mode
Keypad input is disabled for 3 minutes
Door remains locked
Alarm activates for extended duration
System automatically resets after lockout period

Technical Implementation:
Written in C++ (Arduino)
Uses non-blocking timing (millis()) instead of delay()
State-based logic for:
authentication
alarm timing
door control
lockout management

Key libraries:
Servo.h
Keypad.h

Simulation & Design
Circuit design and testing conducted in Tinkercad
Includes keypad matrix wiring, sensor integration, and actuator control
Designed to be directly transferable to real hardware
Why This Project Matters (For Recruiters & Clients)

This project demonstrates:
Embedded systems programming
Hardware–software integration

Security-oriented system design
Clean state management logic
Competition-level problem solving
Although built for a contest, the system reflects real-world IoT and smart home use cases.
Potential Enhancements
RFID / fingerprint authentication
ESP32 integration for IoT connectivity
Mobile or web-based monitoring
Cloud logging & access analytics
AI-based access pattern analysis

Use Cases
This system can be adapted for:
Smart home prototypes
Educational kits
IoT security demonstrations
Custom Arduino-based automation projects

Achievement
🏆 2nd Place Winner – Tinkercad Competition by JMC (8-10 October 2025)

📌 Notes
This project was developed for educational and competitive purposes using simulation tools and can be deployed on physical hardware with minimal modification.
