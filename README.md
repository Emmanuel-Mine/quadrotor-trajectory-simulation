# Quadrotor Simulator and Controller

A 3D quadrotor simulation and trajectory-tracking project developed as part of the Build Fellowship.

The project explores quadrotor dynamics, feedback control, trajectory generation, numerical simulation, and 3D visualization. Working within the simulation framework provided through the fellowship, I implemented and worked with key components of the quadrotor dynamics and controller to simulate a quadrotor following a predefined trajectory.

## Project Overview

The project was completed in two main stages:

### 1. 3D Quadrotor Dynamics

The first stage focused on developing and completing the dynamics required to simulate the motion of a quadrotor in three-dimensional space.

This included working with:

- Rotor thrust calculations
- Force and torque relationships
- Translational dynamics
- Rotational rigid-body dynamics
- Numerical state integration
- Quadrotor state representation
- 3D simulation and visualization

The simulation uses numerical integration to update the quadrotor's position, velocity, orientation, and angular velocity over time.

### 2. Controller and Trajectory Tracking

The second stage focused on implementing the feedback controller used to command the quadrotor along a desired trajectory.

This included working with:

- Position and velocity feedback
- Attitude and angular-rate control
- Thrust and torque commands
- Control allocation to individual rotors
- Rotor-rate constraints
- Trajectory generation
- Controller tuning and debugging
- Simulation testing

The completed simulation demonstrates how the dynamics model, controller, trajectory generator, and visualization framework work together to simulate controlled quadrotor flight.

## Demo

Watch the simulation here:

[![Quadrotor Trajectory Simulation](https://img.youtube.com/vi/BUZly83y0G0/0.jpg)](https://youtu.be/BUZly83y0G0)

The demo shows the simulated quadrotor responding to the controller while following the defined trajectory.

## Repository Contents

### `3-3D-Quadrotor.ipynb`

Focuses on the 3D dynamics of the quadrotor, including force and torque calculations, state derivatives, and numerical simulation.

### `4-Controller.ipynb`

Builds on the dynamics model by implementing the feedback controller, control allocation, trajectory generation, and final controlled simulation.

## Technologies and Concepts

- Python
- NumPy
- SciPy
- K3D
- Numerical integration
- Rigid-body dynamics
- PID / feedback control
- Control allocation
- Trajectory tracking
- 3D simulation and visualization

## Running the Project

This repository contains the project notebooks from the Build Fellowship.

The notebooks rely on supporting modules and simulation infrastructure provided as part of the fellowship environment, including the quadrotor framework and visualization utilities. Those supporting modules are not included in this repository.

Because of this, the repository should primarily be treated as a record of the project implementation rather than a standalone package that can be cloned and executed without the original project environment.

The simulation result can be viewed using the demo video above.

## My Contribution

This project was completed within a provided instructional and simulation framework.

My work included implementing and working through key portions of the quadrotor dynamics and controller, including:

- Rotor thrust and force calculations
- 3D translational and rotational dynamics
- Numerical state integration
- Control allocation
- Position and velocity feedback
- Attitude and angular-rate control
- Trajectory definition and tracking
- Controller tuning
- Debugging and simulation testing

This project strengthened my understanding of how mathematical models, control algorithms, numerical simulation, and software work together in a dynamic mechatronic system.

## Acknowledgments

This project was completed through **The Build Fellowship** as the project **"Develop a Quadrotor Simulator and Controller."**

The project was led and mentored by **Roy Vorster**.

The Build Fellowship and project mentor provided the instructional framework, supporting quadrotor simulation infrastructure, base classes, and project guidance used throughout the work. My contributions were completed within that framework as part of the fellowship project.

I am grateful for the mentorship, technical guidance, and opportunity to gain hands-on experience with quadrotor dynamics, controls, simulation, and trajectory tracking.

## Project Information

**Author:** Emmanuel Agboro  
**Project:** Develop a Quadrotor Simulator and Controller  
**Program:** The Build Fellowship  
**Project Lead:** Roy Vorster  
**Completed:** May 2025

## Certificate

This project was successfully completed through The Build Fellowship in May 2025.
