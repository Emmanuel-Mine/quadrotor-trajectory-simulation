# Quadrotor Simulator and Controller

A 3D quadrotor simulation and trajectory-tracking project completed through **The Build Fellowship**.

The project explores quadrotor dynamics, feedback control, trajectory generation, numerical simulation, and 3D visualization. Working within the simulation framework provided through the fellowship, I implemented and worked with key components of the quadrotor dynamics and controller to simulate a quadrotor following a predefined trajectory.

---

## Demo

Watch the quadrotor simulation in action:

[![Quadrotor Trajectory Demo](https://img.youtube.com/vi/BUZly83y0G0/0.jpg)](https://youtu.be/BUZly83y0G0)

The demo shows the simulated quadrotor responding to the controller while following its defined trajectory.

---

## Project Overview

The project was completed in two main stages.

### 1. 3D Quadrotor Dynamics

The first stage focused on developing and completing the dynamics required to simulate quadrotor motion in three-dimensional space.

This included working with:

- Rotor thrust calculations
- Force and torque relationships
- Translational dynamics
- Rotational rigid-body dynamics
- Numerical state integration
- Quadrotor state representation
- 3D simulation and visualization

The simulation numerically updates the quadrotor's position, velocity, orientation, and angular velocity over time.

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

Together, the dynamics model, controller, trajectory generator, and visualization framework create a closed-loop simulation of controlled quadrotor flight.

---

## Repository Contents

### `3-3D-Quadrotor.ipynb`

Focuses on the 3D dynamics of the quadrotor, including force and torque calculations, state derivatives, and numerical simulation.

### `4-Controller.ipynb`

Builds on the dynamics model by implementing feedback control, control allocation, trajectory generation, and the final controlled simulation.

---

## Technologies and Engineering Concepts

- Python
- NumPy
- SciPy
- K3D
- Numerical Integration
- Rigid-Body Dynamics
- PID / Feedback Control
- Control Allocation
- Trajectory Tracking
- Position and Attitude Control
- 3D Simulation and Visualization

---

## My Contribution

This project was completed within a provided instructional and simulation framework.

My work focused on implementing and working through key portions of the quadrotor dynamics and controller, including:

- Rotor thrust and force calculations
- 3D translational and rotational dynamics
- Numerical state integration
- Control allocation
- Position and velocity feedback
- Attitude and angular-rate control
- Trajectory definition and tracking
- Controller tuning
- Debugging and simulation testing

The project strengthened my understanding of how mathematical models, control algorithms, numerical simulation, and software interact within a dynamic mechatronic system.

---

## Running the Project

This repository contains the project notebooks from The Build Fellowship.

The notebooks rely on supporting modules and simulation infrastructure provided as part of the fellowship environment, including the quadrotor framework and visualization utilities. These supporting modules are not included in this repository.

Because of this, the repository should primarily be treated as a record of the project implementation rather than a standalone software package that can be cloned and executed without the original project environment.

The completed simulation can be viewed using the demo video above.

---

## Acknowledgments

This project was completed through **The Build Fellowship** as the project **"Develop a Quadrotor Simulator and Controller."**

The project was led and mentored by **Roy Vorster**.

The Build Fellowship and project mentor provided the instructional framework, supporting quadrotor simulation infrastructure, base classes, and project guidance used throughout the work. My contributions were completed within that framework as part of the fellowship project.

I am grateful for the mentorship, technical guidance, and opportunity to gain hands-on experience with quadrotor dynamics, controls, simulation, and trajectory tracking.

---

## Certificate of Completion

I successfully completed **Develop a Quadrotor Simulator and Controller** through **The Build Fellowship**, a project led by **Roy Vorster**.

![Build Fellowship Certificate](build-fellowship-certificate.png)

**Certificate issued:** May 13, 2025

---

## Project Information

**Author:** Emmanuel Agboro  
**Project:** Develop a Quadrotor Simulator and Controller  
**Program:** The Build Fellowship  
**Project Lead:** Roy Vorster  
**Completed:** May 2025
