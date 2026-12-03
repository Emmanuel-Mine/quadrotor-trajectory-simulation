# Quadrotor Simulator and Controller

I implemented a 3D quadrotor dynamics model and a feedback controller in Python through **The Build Fellowship**. The project starts with a physical question: given four rotor speeds, how will the quadrotor move? It then reverses that question: given a desired motion, what should the rotors do?

**[Run the interactive simulator](https://emmanuel-agboro-quadrotor-simulator.familiarcookie32.chatgpt.site)**

![Animated quadrotor traveling along the trajectory computed from the notebook’s constant-input example](media/quadrotor-flight.gif)

*Five seconds of simulated motion from the 3D dynamics notebook. I recreated this visualization from the notebook’s constant rotor inputs and initial conditions, with the drone marker enlarged for visibility.*

## What I built

| Stage | Implementation |
| --- | --- |
| [3D dynamics](3-3D-Quadrotor.ipynb) | Converted rotor speeds to thrust, used a mixing matrix to compute total thrust and body torques, and modeled translational and rotational motion. |
| [Feedback controller](4-Controller.ipynb) | Used position, velocity, attitude, and angular-rate errors to compute thrust and torque commands. Mapped those commands back to individual rotor speeds and applied rotor-speed limits. |

I used **NumPy** for the state and force calculations and **SciPy’s `solve_ivp`** to integrate position, velocity, quaternion orientation, and angular velocity. The notebook uses **K3D** to display the simulated motion.

## What the simulation shows

- **Open-loop flight.** The animation uses the dynamics notebook’s example with all four rotor speeds held at 300 rad/s and an initial velocity of `[2, 5, 3] m/s`. The initial tilt directs some thrust sideways. The model predicts lateral drift and descent after an initial rise.
- **Feedback test case.** The controller notebook defines a target altitude that steps from 0 to 1 m at 1 second. This exercises the path from state error to thrust and motor commands. The GIF shows the open-loop test, and the repository does not report a tracking-error metric.

## Reproducing the notebooks

The notebooks use quadrotor simulation classes, a K3D renderer, and rotation utilities supplied in the original fellowship environment. Those support modules are required to rerun the notebooks and aren’t distributed here.

**Emmanuel Agboro** · The Build Fellowship · Mentored by Roy Vorster · May 2025

[View the fellowship certificate](build-fellowship-certificate.png)

[Check out my other projects](https://emmanuel-agboro-homepage-draft.familiarcookie32.chatgpt.site/engineering) on my personal website.
