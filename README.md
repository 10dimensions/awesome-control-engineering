You're right. The issue was the nested code fences inside the outer Markdown block. Here is the entire README in one single copyable Markdown code block; the inner ASCII/code examples use ~~~ so nothing breaks out.

# Awesome Control Theory [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of resources for **Control Theory, Control Engineering, and Autonomous Systems**.

Control theory is the study of how to make dynamical systems behave in a desired way. This repository collects high-quality resources covering classical control, modern control, optimal control, robust control, nonlinear systems, estimation, robotics, and related topics.

**Contributions are welcome!** Please see the [Contributing](#contributing) section.

---

## Contents

- [Fundamentals](#fundamentals)
- [Mathematical Foundations](#mathematical-foundations)
- [Classical Control](#classical-control)
- [State-Space and Modern Control](#state-space-and-modern-control)
- [Stability Theory](#stability-theory)
- [Optimal Control](#optimal-control)
- [Robust Control](#robust-control)
- [Nonlinear Control](#nonlinear-control)
- [Adaptive Control](#adaptive-control)
- [Model Predictive Control](#model-predictive-control)
- [Estimation and Filtering](#estimation-and-filtering)
- [System Identification](#system-identification)
- [Digital Control](#digital-control)
- [Distributed and Networked Control](#distributed-and-networked-control)
- [Learning-Based Control](#learning-based-control)
- [Robotics and Autonomous Systems](#robotics-and-autonomous-systems)
- [Simulation and Software](#simulation-and-software)
- [Books](#books)
- [Courses and Lectures](#courses-and-lectures)
- [Research and Journals](#research-and-journals)
- [Datasets and Benchmarks](#datasets-and-benchmarks)
- [Projects](#projects)
- [Control Theory Roadmap](#control-theory-roadmap)
- [Contributing](#contributing)
- [License](#license)

---

## Fundamentals

Resources for building an intuition for dynamical systems and feedback control.

- **Feedback Control** — Feedback loops, reference tracking, disturbance rejection, and sensitivity.
- **Open-Loop vs Closed-Loop Control** — Systems with and without feedback.
- **Dynamical Systems** — Modeling physical systems using differential and difference equations.
- **Transfer Functions** — Input-output representation of linear time-invariant systems.
- **Block Diagrams** — Graphical representation of interconnected control systems.
- **Feedback Systems** — Negative feedback, positive feedback, loop gain, and sensitivity.
- **Steady-State Error** — Tracking performance and system type.
- **Transient Response** — Rise time, settling time, overshoot, and damping.
- **Controllability and Observability** — Fundamental state-space properties.

---

## Mathematical Foundations

A strong mathematical foundation makes advanced control theory considerably easier.

### Linear Algebra

- Vectors and matrices
- Eigenvalues and eigenvectors
- Matrix decompositions
- Positive definite matrices
- Quadratic forms
- Singular value decomposition
- Matrix norms

### Differential Equations

- Ordinary differential equations
- Linear systems of differential equations
- State-space representations
- Stability of differential equations
- Numerical integration

### Optimization

- Convex sets and functions
- Linear programming
- Quadratic programming
- Convex optimization
- Constrained optimization
- Lagrange multipliers
- Karush-Kuhn-Tucker conditions

### Probability and Statistics

- Random variables
- Probability distributions
- Conditional probability
- Gaussian processes
- Covariance matrices
- Stochastic processes

---

## Classical Control

The traditional foundation of feedback control.

- Transfer functions
- Poles and zeros
- Block diagram reduction
- Root locus
- Bode plots
- Nyquist plots
- Gain and phase margins
- Frequency response
- PID control
- Lead compensation
- Lag compensation
- Lead-lag compensation
- Sensitivity functions
- Internal model principle

### PID Control

- Proportional control
- Integral control
- Derivative control
- PID tuning
- Anti-windup
- Derivative filtering
- Bumpless transfer
- Gain scheduling
- Feedforward + feedback control

---

## State-Space and Modern Control

State-space methods provide a systematic framework for multi-variable and higher-order systems.

- State-space modeling
- State transition matrix
- Continuous-time systems
- Discrete-time systems
- Linear Time-Invariant (LTI) systems
- Controllability
- Observability
- Stabilizability
- Detectability
- State feedback
- Pole placement
- Servo control
- Reference tracking
- Full-order observers
- Reduced-order observers

### Linear Quadratic Regulator

- LQR
- Algebraic Riccati equation
- Finite-horizon LQR
- Infinite-horizon LQR
- Tracking LQR
- LQG

---

## Stability Theory

Stability is one of the central concepts in control theory.

- Lyapunov stability
- Asymptotic stability
- Exponential stability
- Input-to-state stability
- BIBO stability
- Internal stability
- Stability of nonlinear systems
- Region of attraction
- Lyapunov functions
- LaSalle's invariance principle
- Barbalat's lemma

### Frequency-Domain Stability

- Routh-Hurwitz criterion
- Nyquist stability criterion
- Gain margin
- Phase margin
- Small-gain theorem

---

## Optimal Control

Control design as an optimization problem.

- Calculus of variations
- Pontryagin's Maximum Principle
- Hamiltonian systems
- Dynamic programming
- Bellman's principle
- Hamilton-Jacobi-Bellman equations
- LQR
- LQG
- Differential dynamic programming
- Trajectory optimization

---

## Robust Control

Designing controllers that remain effective in the presence of uncertainty and disturbances.

- Model uncertainty
- Parametric uncertainty
- Unstructured uncertainty
- Structured uncertainty
- Small-gain theorem
- $\mathcal{H}_2$ control
- $\mathcal{H}_\infty$ control
- $\mu$-analysis
- Robust stability
- Robust performance
- Loop shaping
- Youla parameterization

---

## Nonlinear Control

Control of systems that cannot be adequately represented by linear models.

- Nonlinear dynamical systems
- Phase portraits
- Equilibrium points
- Linearization
- Lyapunov methods
- Feedback linearization
- Input-output linearization
- Backstepping
- Sliding-mode control
- Passivity-based control
- Control Lyapunov functions
- Differential geometric control
- Flatness
- Hybrid systems

---

## Adaptive Control

Controllers that modify their behavior based on changing system dynamics.

- Parameter estimation
- Model reference adaptive control
- Self-tuning regulators
- Adaptive observers
- Direct adaptive control
- Indirect adaptive control
- Gain adaptation
- Projection algorithms
- $\sigma$-modification
- Persistent excitation

---

## Model Predictive Control

MPC repeatedly solves an optimization problem over a future prediction horizon.

- Linear MPC
- Nonlinear MPC
- Constrained MPC
- Explicit MPC
- Robust MPC
- Economic MPC
- Distributed MPC
- Tube MPC
- Stochastic MPC
- Learning-based MPC
- Real-time MPC
- Move blocking
- Terminal constraints

Typical applications include:

- Autonomous vehicles
- Process control
- Robotics
- Energy systems
- Aerospace
- Chemical plants
- Building automation

---

## Estimation and Filtering

Estimating the internal state of a system from noisy measurements.

- State estimation
- Observers
- Luenberger observers
- Kalman filter
- Extended Kalman filter (EKF)
- Unscented Kalman filter (UKF)
- Ensemble Kalman filter
- Particle filters
- Bayesian filtering
- Sensor fusion
- Moving horizon estimation
- Simultaneous localization and mapping (SLAM)

---

## System Identification

Learning mathematical models from measured input-output data.

- Parametric identification
- Non-parametric identification
- ARX models
- ARMAX models
- State-space identification
- Prediction error methods
- Subspace identification
- Frequency-domain identification
- Persistent excitation
- Experiment design
- Online identification

---

## Digital Control

Control systems implemented on computers, microcontrollers, DSPs, and embedded hardware.

- Sampling theory
- Zero-order hold
- Discrete-time systems
- z-transform
- Discrete transfer functions
- Discrete PID
- Digital filters
- Discretization
- Pole placement
- Digital state feedback
- Quantization
- Computational delays
- Real-time implementation

---

## Distributed and Networked Control

Control of interconnected systems and multi-agent networks.

- Multi-agent systems
- Consensus
- Distributed optimization
- Networked control systems
- Event-triggered control
- Communication delays
- Formation control
- Cooperative control
- Distributed MPC
- Cyber-physical systems
- Switched and hybrid networks

---

## Learning-Based Control

Combining control theory with machine learning.

- Reinforcement learning
- Model-free control
- Model-based reinforcement learning
- Imitation learning
- Safe reinforcement learning
- Neural network control
- Gaussian-process control
- Learning MPC
- Adaptive dynamic programming
- Data-driven control
- Koopman operator methods
- Neural ODEs
- Differentiable control

> **Tip:** Learning-based control should generally be studied alongside stability, robustness, uncertainty, and safety — not as a replacement for them.

---

## Robotics and Autonomous Systems

Control theory has direct applications in robotics and autonomous machines.

- Robot dynamics
- Kinematics
- Inverse kinematics
- Joint-space control
- Cartesian-space control
- Operational-space control
- Impedance control
- Admittance control
- Force control
- Visual servoing
- Trajectory tracking
- Motion planning
- Quadrotor control
- Autonomous vehicle control
- Manipulator control
- Legged robot control

---

## Simulation and Software

### Python

- [NumPy](https://numpy.org/) — Numerical computing.
- [SciPy](https://scipy.org/) — Scientific computing and numerical algorithms.
- [Matplotlib](https://matplotlib.org/) — Visualization.
- [python-control](https://python-control.readthedocs.io/) — Analysis and design of feedback control systems.
- [JAX](https://docs.jax.dev/) — High-performance numerical computing and automatic differentiation.

### MATLAB / Simulink

- MATLAB Control System Toolbox
- Simulink
- Simscape
- Optimization Toolbox
- Robust Control Toolbox
- Model Predictive Control Toolbox

### C++ / Robotics

- [ROS 2](https://www.ros.org/) — Robotics middleware.
- [Eigen](https://eigen.tuxfamily.org/) — Linear algebra library.
- [CasADi](https://web.casadi.org/) — Optimization and algorithmic differentiation.

### Other Tools

- [Julia](https://julialang.org/)
- [ControlSystems.jl](https://github.com/JuliaControl/ControlSystems.jl)
- [GNU Octave](https://octave.org/)
- [Scilab](https://www.scilab.org/)
- [OpenModelica](https://openmodelica.org/)

---

## Books

### Introductory

- **Feedback Systems** — Karl J. Åström & Richard M. Murray
- **Modern Control Engineering** — Katsuhiko Ogata
- **Control Systems Engineering** — Norman S. Nise
- **Automatic Control Systems** — Benjamin C. Kuo

### Intermediate / Advanced

- **Linear System Theory and Design** — Chi-Tsong Chen
- **Optimal Control Theory** — Donald E. Kirk
- **Nonlinear Systems** — Hassan K. Khalil
- **Robust and Optimal Control** — Kemin Zhou, John C. Doyle & Keith Glover
- **Analysis and Control of Nonlinear Systems** — Alessandro Astolfi

### Robotics

- **Robotics: Modelling, Planning and Control** — Bruno Siciliano et al.
- **Modern Robotics** — Kevin M. Lynch & Frank C. Park

---

## Courses and Lectures

Recommended learning sequence:

1. Linear algebra
2. Differential equations
3. Dynamical systems
4. Classical control
5. State-space control
6. Stability theory
7. Optimal control
8. Estimation
9. Nonlinear control
10. Robust control
11. Model Predictive Control
12. Learning-based control

Useful university course sources:

- MIT OpenCourseWare
- Stanford Online
- ETH Zürich
- University of California, Berkeley
- University of Michigan
- Carnegie Mellon University
- Georgia Tech

---

## Research and Journals

Important venues in control theory include:

- **IEEE Transactions on Automatic Control**
- **Automatica**
- **Systems & Control Letters**
- **IEEE Control Systems Letters**
- **Journal of Process Control**
- **International Journal of Robust and Nonlinear Control**
- **Annual Reviews in Control**
- **IEEE Transactions on Control Systems Technology**
- **IEEE Transactions on Robotics**

### Conferences

- IEEE Conference on Decision and Control (CDC)
- American Control Conference (ACC)
- IFAC World Congress
- IEEE International Conference on Robotics and Automation (ICRA)
- IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)

---

## Datasets and Benchmarks

Useful benchmark problems:

- Cart-pole
- Inverted pendulum
- Double inverted pendulum
- Mass-spring-damper
- Vehicle lateral control
- Quadrotor
- Robotic manipulator
- Autonomous driving
- Process control
- Power-system control
- Multi-agent consensus

For learning-based control, useful evaluation metrics include:

- Tracking error
- Control effort
- Constraint violations
- Robustness
- Stability
- Sample efficiency
- Computational cost
- Generalization

---

## Projects

### Beginner

- PID controller for a DC motor
- Cruise control simulation
- Temperature control
- Mass-spring-damper control
- Inverted pendulum
- Water-level control

### Intermediate

- LQR inverted pendulum
- Kalman-filter-based state estimation
- MPC for vehicle trajectory tracking
- Quadrotor attitude control
- Robot arm trajectory tracking
- System identification from experimental data

### Advanced

- Nonlinear MPC
- Robust MPC
- Adaptive control
- Distributed consensus
- Safe reinforcement learning
- Learning-based MPC
- Data-driven control
- Autonomous vehicle control stack

---

## Control Theory Roadmap

~~~
                    ┌────────────────────────┐
                    │      Mathematics       │
                    │                        │
                    │ Linear Algebra         │
                    │ Differential Equations │
                    │ Probability            │
                    │ Optimization           │
                    └────────────┬───────────┘
                                 │
                                 ▼
                    ┌────────────────────────┐
                    │   Dynamical Systems    │
                    │                        │
                    │ Modeling               │
                    │ ODEs / Difference Eq.  │
                    │ Linear & Nonlinear     │
                    └────────────┬───────────┘
                                 │
                  ┌──────────────┴──────────────┐
                  │                             │
                  ▼                             ▼
        ┌──────────────────┐          ┌──────────────────┐
        │ Classical Control│          │ State-Space      │
        │                  │          │ Control          │
        │ Transfer Function│          │ Controllability  │
        │ Root Locus       │          │ Observability    │
        │ Bode / Nyquist   │          │ State Feedback   │
        │ PID              │          │ Observers        │
        └────────┬─────────┘          └────────┬─────────┘
                 │                             │
                 └──────────────┬──────────────┘
                                │
                                ▼
                    ┌────────────────────────┐
                    │  Stability & Feedback  │
                    │                        │
                    │ Lyapunov Theory        │
                    │ Routh-Hurwitz          │
                    │ Nyquist Criterion      │
                    │ Robust Stability       │
                    └────────────┬───────────┘
                                 │
              ┌──────────────────┼──────────────────┐
              │                  │                  │
              ▼                  ▼                  ▼
      ┌──────────────┐   ┌──────────────┐   ┌──────────────┐
      │ Optimal      │   │ Robust       │   │ Nonlinear    │
      │ Control      │   │ Control      │   │ Control      │
      │              │   │              │   │              │
      │ LQR / LQG    │   │ H₂ / H∞      │   │ Lyapunov     │
      │ PMP          │   │ μ-analysis   │   │ Backstepping │
      │ HJB          │   │ Uncertainty  │   │ SMC          │
      └──────┬───────┘   └──────┬───────┘   └──────┬───────┘
             │                  │                  │
             └──────────────────┼──────────────────┘
                                │
                                ▼
                    ┌────────────────────────┐
                    │ Advanced Control       │
                    │                        │
                    │ MPC                    │
                    │ Estimation             │
                    │ System Identification  │
                    │ Adaptive Control       │
                    └────────────┬───────────┘
                                 │
                                 ▼
              ┌────────────────────────────────────┐
              │ Applications                       │
              │                                    │
              │ Robotics                            │
              │ Autonomous Vehicles                 │
              │ Aerospace                           │
              │ Process Control                     │
              │ Energy Systems                      │
              │ Multi-Agent Systems                 │
              └────────────────┬───────────────────┘
                               │
                               ▼
              ┌────────────────────────────────────┐
              │ Learning-Based & Data-Driven       │
              │ Control                            │
              │                                    │
              │ Reinforcement Learning             │
              │ Neural Control                     │
              │ Safe Learning                      │
              │ Koopman Methods                    │
              │ Data-Driven Control                │
              └────────────────────────────────────┘
~~~

---

## Contributing

Contributions are highly appreciated!

Before submitting a pull request:

1. Make sure the resource is relevant to control theory.
2. Prefer high-quality, freely accessible, or authoritative resources.
3. Avoid duplicate entries.
4. Provide a short description for every resource.
5. Keep links functional.
6. Place the resource in the most appropriate section.
7. Follow the existing Markdown style.

### Adding a Resource

For general resources:

~~~markdown
- [Resource Name](https://example.com/) — Short description.
~~~

For books:

~~~markdown
- **Book Title** — Author(s) — Short description.
~~~

For software:

~~~markdown
- [Project Name](https://example.com/) — Language — Short description.
~~~

Pull requests that improve organization, fix broken links, or add high-quality resources are welcome.

---

## Related Awesome Lists

- [Awesome Robotics](https://github.com/Kiloreux/awesome-robotics)
- [Awesome Machine Learning](https://github.com/josephmisiti/awesome-machine-learning)
- [Awesome Reinforcement Learning](https://github.com/aikorea/awesome-rl)

---

## License

This list is available under the [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/) license.

The individual resources listed here remain under their respective licenses.