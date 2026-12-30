# Joystick-Controlled Robotic Arm

## Project Overview

This project involved the collaborative design and construction of a low-cost, 3D-printed robotic arm controlled by a joystick. The system utilized a Raspberry Pi Pico microcontroller and MicroPython to translate user inputs into mechanical movements through four servo motors.

This project was completed as part of my ECE 1000 coursework at Tennessee Technological University.

## Project Objectives

- Develop a functional, low-cost robotic arm.
- Implement joystick-based movement control.
- Utilize PWM signals to control servo motor positions.
- Integrate mechanical, electrical, and software components.
- Construct and test a physical prototype.

## Hardware Components

| Component | Quantity | Purpose |
|---|---:|---|
| Raspberry Pi Pico | 1 | Microcontroller |
| MG995 Servo | 1 | Base rotation |
| SG90 Servo | 1 | Shoulder rotation |
| SG90 Servo | 2 | Claw operation |
| Joystick Module | 1 | User input |
| 3D-Printed Chassis | 1 | Mechanical structure |

## System Functionality

The Raspberry Pi Pico reads analog signals from the joystick through its analog-to-digital converter (ADC). These inputs are converted into corresponding servo angles and subsequently into pulse-width modulation (PWM) signals.

The joystick controls three primary movements:

- X-axis: Base rotation (yaw)
- Y-axis: Shoulder rotation (pitch)
- Push button: Opening and closing the claw

## Hardware Implementation

The robotic arm was assembled using a custom 3D-printed chassis designed to accommodate the selected servo motors and electronic components.

<img width="1260" height="1098" alt="20261228_220735000_iOS" src="https://github.com/user-attachments/assets/413d517c-17e4-45ba-9826-60c3a27f5bc5" />

## Demonstration

<img width="420" height="747" alt="e540dbf1-dfa1-4b83-b97c-817c1425ef8e" src="https://github.com/user-attachments/assets/99510500-8aab-4a8d-8861-4c4c1d341b57" />


## Testing and Results

The completed robotic arm successfully responded to joystick inputs and performed its intended base, shoulder, and claw movements.

The final prototype demonstrated smooth movement and responsive controls with an estimated component cost of $35.86.

## Individual Contributions

As a member of a four-person engineering team, my primary contributions included:

- Physical assembly of the robotic arm.
- Assistance with MicroPython software development.
- Writing a substantial portion of the technical project report.

## Technical Skills Demonstrated

- MicroPython programming
- Microcontroller-based systems
- Pulse-width modulation (PWM)
- Analog-to-digital conversion (ADC)
- Servo motor control
- Electromechanical system integration
- Hardware assembly
- Engineering teamwork
- Technical documentation

## Repository Notes

This repository serves as technical documentation of the completed academic project. The original source code and CAD files are not currently available.
