# Quanser Aero-2 System Modelling and Control

## Overview

This project investigated the modelling and control of a Quanser Aero-2 laboratory test rig, configured to operate in one degree of freedom (pitch). The aim was to develop mathematical models of the system's rotor and pitch dynamics, design suitable feedback controllers, and evaluate their performance through simulation and practical implementation.

The work was completed as part of the Control Engineering (Aerospace) module at the University of Manchester.

## Objectives

- Develop mathematical models describing the rotor and pitch dynamics.
- Identify system parameters using experimental response data.
- Design and tune PI and PID controllers to achieve specified performance requirements.
- Implement and test the controllers using MATLAB, Simulink and QUARC.
- Compare simulated and experimental responses to assess model accuracy and controller performance.

## Methodology

### 1. System Modelling and Identification

Developed first-order and second-order dynamic models to represent the rotor and pitch behaviour.

Experimental step-response and free-oscillation data were used to estimate system parameters, including motor gain, time constant, natural frequency and damping ratio.

The identified rotor transfer function was:

\[
G(s)=\frac{18.23}{0.173s+1}
\]

### 2. Controller Design

Designed a PI controller for rotor speed regulation and a PID controller for pitch control.

Controller tuning considered the effects of proportional, integral and derivative gains on:
- Rise and peak response times
- Overshoot and damping
- Steady-state error
- Integral wind-up

### 3. Simulation and Experimental Validation

Used MATLAB and Simulink to simulate the system and evaluate controller performance against specified response requirements.

The controllers were also implemented on the physical Aero-2 rig using QUARC. Simulated and experimental responses were compared to investigate differences between theoretical predictions and real system behaviour.

## Results and Evaluation

The rotor PI controller achieved a simulated overshoot of approximately 7.7%, close to the 7% target, with a peak time of approximately 0.52 seconds against a 0.55-second target.

The pitch PID controller achieved a hardware peak time of approximately 5.1 seconds against a 5-second target. However, the measured hardware overshoot was approximately 16.7%, exceeding the 10% target.

Differences between simulation and hardware performance highlighted the influence of practical factors such as friction, noise, actuator saturation and modelling assumptions.

## Tools and Technologies

- MATLAB
- Simulink
- QUARC
- Dynamic system modelling
- System identification
- PI and PID control
- Simulation and experimental validation

## Key Learning Outcomes

This project developed practical experience in dynamic system modelling, control system design, simulation and hardware testing. It also demonstrated the importance of validating mathematical models against experimental results and evaluating system performance against defined engineering requirements.
