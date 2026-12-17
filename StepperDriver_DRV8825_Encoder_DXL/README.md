# Overview
A custom STM32-based stepper motor driver designed to provide closed-loop position and velocity control using a DRV8825 motor driver and an AS5047 magnetic encoder.

The project aims to develop a compact embedded motion-control platform that combines motor driving, encoder feedback, and ROS2 communication through micro-ROS.

## Hardware Architecture
The main components of the system are:
| Component | Description |
|---|---|
| STM32F103C8T6 | Main microcontroller |
| DRV8825 | Stepper motor driver |
| AS5047D | 14-bit magnetic rotary encoder |
| MAX485 | RS-485 communication interface |
| ACS712 | Current sensing |
| L7805 | 12V to 5V voltage regulator |
| 3.3V Regulator | MCU and logic power supply |

### PCB Design
![PCB Design](1.png)
![PCB Design](2.png)
![PCB Design](3.png)

## Planned Features
- PID-based motion control.
- Missed-step detection and position correction.
- Disturbance rejection.
- Configurable microstepping.
- ROS2 integration through micro-ROS.
- Encoder-based motor monitoring.

## Future Development
Future development will focus on:
1. STM32 firmware development.
2. DRV8825 configuration and motor control.
3. AS5047D SPI communication and encoder calibration.
4. Closed-loop position and velocity control.
5. micro-ROS integration.
6. Testing motion accuracy and disturbance rejection.

## Tools and Technologies
- KiCad
- STM32
- Embedded C/C++
- SPI
- UART / RS-485
- DRV8825
- AS5047D
- ROS2
- micro-ROS

---
