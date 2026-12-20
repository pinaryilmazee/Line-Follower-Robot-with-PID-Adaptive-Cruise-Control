# STM32 PID Line Follower Robot

An embedded systems project implementing an autonomous line-following robot using an STM32F103C8T6 microcontroller, PID control, and ultrasonic distance sensing.

## Overview

This project focuses on designing and implementing an autonomous robot capable of following a black line on a white surface while maintaining a predefined distance from obstacles.
The system uses an **STM32F103C8T6** microcontroller programmed in C at the register level. A PID controller processes real-time sensor feedback to adjust DC motor speeds and improve tracking accuracy and stability.
In addition to line tracking, an HC-SR04 ultrasonic sensor provides distance measurements, allowing the robot to dynamically regulate its speed according to obstacle distance.

## Hardware Components

| Component | Purpose |
| STM32F103C8T6 | Main microcontroller (ARM Cortex-M3) |
| QTR-8RC | 8-channel infrared reflectance sensor array |
| HC-SR04 | Ultrasonic distance measurement |
| L298N | Dual H-bridge motor driver |
| DC Gear Motors | Robot movement |
| 3 × 4.2V Li-ion Batteries | Power supply |

## Technical Implementation

### 1. PID-Based Line Following

The QTR-8RC sensor array detects the position of the black line relative to the robot.

- Calculates the positional error using sensor readings.
- Implements Proportional, Integral, and Derivative control.
- Dynamically adjusts left and right motor speeds.
- Uses PID tuning to improve tracking stability and reduce oscillations.

### 2. Ultrasonic Distance Control

The HC-SR04 sensor measures the distance between the robot and obstacles.

- Generates a trigger pulse through GPIO.
- Measures echo pulse duration using timer functionality.
- Calculates distance using ultrasonic time-of-flight measurements.
- Uses a second PID control loop to regulate the robot's base speed.
- Targets a predefined distance of 60 cm.

### 3. Low-Level STM32 Programming

Peripheral configurations are implemented through direct register access rather than relying on high-level hardware abstraction libraries.

Key implementations include:

- GPIO configuration and digital input reading.
- Timer configuration for precise delays and pulse measurements.
- PWM generation for DC motor speed control.
- Real-time sensor data processing.
- Motor direction and speed control through the L298N driver.

## Software & Development Tools

- **Programming Language:** Embedded C
- **IDE:** Keil µVision
- **Microcontroller:** STM32F103C8T6
- **Architecture:** ARM Cortex-M3
- **Programming Approach:** Bare-metal / Register-level programming
- **Control Algorithm:** PID

## Results

The developed robot successfully demonstrated:

- Autonomous black-line tracking on a white surface.
- Dynamic motor speed adjustment based on sensor feedback.
- PID-based correction during turns and positional deviations.
- Ultrasonic distance measurement and speed regulation.
- Integration of multiple peripherals using low-level STM32 programming.

The project provided practical experience in embedded software development, peripheral configuration, timer-based operations, PWM motor control, and closed-loop control systems.

## Learning Outcomes

- Bare-metal programming on STM32 microcontrollers.
- Understanding and implementation of PID control algorithms.
- Working with GPIO, timers, and PWM peripherals.
- Integration of infrared and ultrasonic sensors.
- Real-time embedded control and hardware-software integration.

---

**Platform:** STM32F103C8T6 | **IDE:** Keil µVision | **Language:** Embedded C
