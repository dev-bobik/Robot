# Modular Tracked Robot

A fully self-built, modular tracked robot controlled from a phone over WiFi. Every part of this project — mechanical design, electronics, soldering, and software — is built from scratch by me, using a 3D printer, a soldering iron, and Python. Nothing is a kit.

## Concept

The robot is built from **three independent modules** that can be physically detached from each other and even run on their own:

1. **Chassis + brain** — a four-track drive base (four independently driven tracks for stability and traction), the main controller, the power system for the whole robot, and an FPV camera.
2. **Lifting platform** — a double scissor-lift mechanism driven by a single linear actuator, which raises the arm so it can reach objects on a table.
3. **Robotic arm** — a multi-joint arm with its own dedicated brain (an ESP32), so it can operate while attached to the robot *or* completely standalone on a desk.

Modules connect through standardized connectors: XT60 for power and JST-XH for signal. This means any module can be unplugged and reused independently — the arm, for example, runs from its own logic and can be controlled directly from a phone even when removed from the robot.

## Chassis (Module 1)

The chassis is powered by four JGA25-370 12V geared motors (625 RPM, metal gearbox), driven by two dual H-bridge motor driver boards. Steering is tank-style: the two left tracks move together, the two right tracks move together. The brain is a **Raspberry Pi Zero 2W** running a **Python Flask web server** that hosts a WiFi control page. I open this page in my phone's browser and drive the robot using on-screen buttons — pressing a direction drives the motors, releasing stops them. The whole robot is powered by an 11.1V 3S LiPo battery, with a buck converter stepping voltage down to 5V for the Raspberry Pi.

## Arm (Module 3)

The arm is controlled by an **ESP32** driving servos through a PCA9685 PWM driver over I2C. On startup the ESP32 checks for the robot's WiFi hotspot: if it finds it, it takes commands from the Pi; if not, it creates its own hotspot so it can be controlled directly. This makes the arm a self-contained robot in its own right.

## Build approach

Everything structural is **3D printed** — the chassis, motor mounts, and the flexible TPU tracks themselves. All wiring is **hand-soldered**, and all software is **written by me in Python**. The project is designed to be built incrementally: each module is tested on its own before being combined, so the base can drive long before the platform and arm are finished.

## Status

The drive base is working: the Raspberry Pi boots, hosts the control page, and all four motors respond to phone commands over WiFi. Next steps are the scissor-lift platform and the robotic arm, plus adding the FPV camera stream.

## Tech stack

- **Compute:** Raspberry Pi Zero 2W (chassis), ESP32 (arm)
- **Language:** Python (Flask web server), microcontroller code for the ESP32
- **Drive:** 4× JGA25-370 12V motors, 2× dual H-bridge drivers
- **Power:** 3S 11.1V LiPo, LM2596 buck converter to 5V
- **Fabrication:** 3D printing (PLA / PETG / TPU), hand soldering
