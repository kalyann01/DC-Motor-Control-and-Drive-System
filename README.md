# DC Motor Control and Drive System

## Project Overview
Model-based development and performance evaluation
of DC motor control systems for robotic actuators
using MATLAB and Simulink.

## Objectives
- DC motor dynamic system modeling
- Closed-loop speed control
- PI controller development
- Anti-windup compensation
- Load disturbance rejection
- Cascaded speed and current control

## Tools and Technologies
- MATLAB
- Simulink
- Control Systems
- Power Electronics
- Model-Based Design
- Simulation-Based Validation

## Phase 1: Completed
- Open-loop DC motor modeling
- Closed-loop PI control
- Actuator voltage saturation
- Integrator-clamping anti-windup
- Controller performance evaluation

## Simulation Results

| Parameter | Baseline | Anti-Windup | Reduction |
|---|---:|---:|---:|
| Recovery Time | 9.5324 s | 0.5386 s | 94.35% |
| Overshoot | 14.61% | 7.35% | 49.69% |
| IAE | 6.1127 | 0.1769 | 97.11% |

## Phase 2: In Progress
- Cascaded speed and current control
- Inner current control loop
- Outer speed control loop
- Controller performance optimization

## Future Development
- Embedded C/C++ implementation
- ARM microcontroller integration
- SIL and HIL testing
- Physical motor drive validation

## Author
Kalyan Raju
Doctor of Engineering - Electrical Engineering
Lamar University, Beaumont, Texas
