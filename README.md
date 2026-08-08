Awesome Control Theory 

A curated list of resources for Control Theory, Control Engineering, and Autonomous Systems.

Control theory is the study of how to make dynamical systems behave in a desired way. This repository collects high-quality resources covering classical control, modern control, optimal control, robust control, nonlinear systems, estimation, robotics, and related topics.

Contributions are welcome! Please see the Contributing section.

Contents
Fundamentals
Mathematical Foundations
Classical Control
State-Space and Modern Control
Stability Theory
Optimal Control
Robust Control
Nonlinear Control
Adaptive Control
Model Predictive Control
Estimation and Filtering
System Identification
Digital Control
Distributed and Networked Control
Learning-Based Control
Robotics and Autonomous Systems
Simulation and Software
Books
Courses and Lectures
Research and Journals
Datasets and Benchmarks
Projects
Contributing
License
Fundamentals

Resources for building an intuition for dynamical systems and feedback control.

Feedback Control — Understanding feedback loops, reference tracking, disturbance rejection, and sensitivity.
Open-Loop vs Closed-Loop Control — Fundamental distinction between systems with and without feedback.
Dynamical Systems — Modeling physical systems using differential and difference equations.
Transfer Functions — Input-output representation of linear time-invariant systems.
Block Diagrams — Graphical representation of interconnected control systems.
Feedback Systems — Negative feedback, positive feedback, loop gain, and sensitivity.
Steady-State Error — Tracking performance and the effect of system type.
Transient Response — Rise time, settling time, overshoot, and damping.
Controllability and Observability — Fundamental state-space properties.
Mathematical Foundations

A strong mathematical foundation makes advanced control theory considerably easier.

Linear Algebra
Vectors and matrices
Eigenvalues and eigenvectors
Matrix decompositions
Positive definite matrices
Quadratic forms
Singular value decomposition
Norms and induced norms
Differential Equations
Ordinary differential equations
Linear systems of differential equations
State-space representations
Stability of differential equations
Numerical integration
Optimization
Convex sets and functions
Linear programming
Quadratic programming
Convex optimization
Constrained optimization
Lagrange multipliers
Karush–Kuhn–Tucker conditions
Probability and Statistics
Random variables
Probability distributions
Conditional probability
Gaussian processes
Covariance matrices
Stochastic processes
Classical Control

The traditional foundation of feedback control.

Transfer functions
Poles and zeros
Block diagram reduction
Root locus
Bode plots
Nyquist plots
Gain and phase margins
Frequency response
PID control
Lead compensation
Lag compensation
Lead-lag compensation
Sensitivity functions
Internal model principle
PID Control

Topics worth exploring:

Proportional control
Integral control
Derivative control
PID tuning
Anti-windup
Derivative filtering
Bumpless transfer
Gain scheduling
Feedforward + feedback control
State-Space and Modern Control

State-space methods provide a systematic framework for multi-variable and higher-order systems.

State-space modeling
State transition matrix
Continuous-time systems
Discrete-time systems
Linear Time-Invariant (LTI) systems
Controllability
Observability
Stabilizability
Detectability
State feedback
Pole placement
Servo control
Reference tracking
Full-order observers
Reduced-order observers
Linear Quadratic Regulator
LQR
Algebraic Riccati equation
Finite-horizon LQR
Infinite-horizon LQR
Tracking LQR
LQG
Stability Theory

Stability is one of the central concepts in control theory.

Lyapunov stability
Asymptotic stability
Exponential stability
Input-to-state stability
BIBO stability
Internal stability
Stability of nonlinear systems
Region of attraction
Lyapunov functions
LaSalle's invariance principle
Barbalat's lemma
Frequency-Domain Stability
Routh-Hurwitz criterion
Nyquist stability criterion
Gain margin
Phase margin
Small-gain theorem
Optimal Control

Control design as an optimization problem.

Calculus of variations
Pontryagin's Maximum Principle
Hamiltonian systems
Dynamic programming
Bellman's principle
Hamilton-Jacobi-Bellman equations
LQR
LQG
Differential dynamic programming
Trajectory optimization
Robust Control

Designing controllers that remain effective in the presence of uncertainty and disturbances.

Model uncertainty
Parametric uncertainty
Unstructured uncertainty
Structured uncertainty
Small-gain theorem
$\mathcal{H}_2$ control
$\mathcal{H}_\infty$ control
$\mu$-analysis
Robust stability
Robust performance
Loop shaping
Youla parameterization
Nonlinear Control

Control of systems that cannot be adequately represented by linear models.

Nonlinear dynamical systems
Phase portraits
Equilibrium points
Linearization
Lyapunov methods
Feedback linearization
Input-output linearization
Backstepping
Sliding-mode control
Passivity-based control
Control Lyapunov functions
Differential geometric control
Flatness
Hybrid systems
Adaptive Control

Controllers that modify their behavior based on changing system dynamics.

Parameter estimation
Model reference adaptive control
Self-tuning regulators
Adaptive observers
Direct adaptive control
Indirect adaptive control
Gain adaptation
Projection algorithms
$\sigma$-modification
Persistent excitation
Model Predictive Control

MPC repeatedly solves an optimization problem over a future prediction horizon.

Linear MPC
Nonlinear MPC
Constrained MPC
Explicit MPC
Robust MPC
Economic MPC
Distributed MPC
Tube MPC
Stochastic MPC
Learning-based MPC
Real-time MPC
Move blocking
Terminal constraints

Typical applications include:

Autonomous vehicles
Process control
Robotics
Energy systems
Aerospace
Chemical plants
Building automation
Estimation and Filtering

Estimating the internal state of a system from noisy measurements.

State estimation
Observers
Luenberger observers
Kalman filter
Extended Kalman filter (EKF)
Unscented Kalman filter (UKF)
Ensemble Kalman filter
Particle filters
Bayesian filtering
Sensor fusion
Moving horizon estimation
Simultaneous localization and mapping (SLAM)
System Identification

Learning mathematical models from measured input-output data.

Parametric identification
Non-parametric identification
ARX models
ARMAX models
State-space identification
Prediction error methods
Subspace identification
Frequency-domain identification
Persistent excitation
Experiment design
Online identification
Digital Control

Control systems implemented on computers, microcontrollers, DSPs, and embedded hardware.

Sampling theory
Zero-order hold
Discrete-time systems
z-transform
Discrete transfer functions
Discrete PID
Digital filters
Discretization
Pole placement
Digital state feedback
Quantization
Computational delays
Real-time implementation
Distributed and Networked Control

Control of interconnected systems and multi-agent networks.

Multi-agent systems
Consensus
Distributed optimization
Networked control systems
Event-triggered control
Communication delays
Formation control
Cooperative control
Distributed MPC
Cyber-physical systems
Switched and hybrid networks
Learning-Based Control

Combining control theory with machine learning.

Reinforcement learning
Model-free control
Model-based reinforcement learning
Imitation learning
Safe reinforcement learning
Neural network control
Gaussian-process control
Learning MPC
Adaptive dynamic programming
Data-driven control
Koopman operator methods
Neural ODEs
Differentiable control

Tip: Learning-based control should generally be studied alongside stability, robustness, uncertainty, and safety—not as a replacement for them.

Robotics and Autonomous Systems

Control theory has direct applications in robotics and autonomous machines.

Robot dynamics
Kinematics
Inverse kinematics
Joint-space control
Cartesian-space control
Operational-space control
Impedance control
Admittance control
Force control
Visual servoing
Trajectory tracking
Motion planning
Quadrotor control
Autonomous vehicle control
Manipulator control
Legged robot control
Simulation and Software
Python
NumPy
 — Numerical computing.
SciPy
 — Scientific computing and numerical algorithms.
Matplotlib
 — Visualization.
python-control
 — Analysis and design of feedback control systems.
JAX
 — High-performance numerical computing and automatic differentiation.
MATLAB / Simulink
MATLAB Control System Toolbox
Simulink
Simscape
Optimization Toolbox
Robust Control Toolbox
Model Predictive Control Toolbox
C++ / Robotics
ROS 2
 — Robotics middleware.
Eigen
 — Linear algebra library.
CasADi
 — Optimization and algorithmic differentiation.
Other Tools
Julia
ControlSystems.jl
GNU Octave
Scilab
OpenModelica
Books
Introductory
Feedback Systems — Karl J. Åström & Richard M. Murray
Modern Control Engineering — Katsuhiko Ogata
Control Systems Engineering — Norman S. Nise
Automatic Control Systems — Benjamin C. Kuo
Intermediate / Advanced
Linear System Theory and Design — Chi-Tsong Chen
Linear System Theory and Design — M. Gopal
Optimal Control and Estimation — Robert F. Stengel
Optimal Control Theory — Donald E. Kirk
Nonlinear Systems — Hassan K. Khalil
Robust and Optimal Control — Kemin Zhou, John C. Doyle & Keith Glover
Analysis and Control of Nonlinear Systems — Alessandro Astolfi
Robotics
Robotics: Modelling, Planning and Control — Bruno Siciliano et al.
Modern Robotics — Kevin M. Lynch & Frank C. Park
Courses and Lectures

Recommended topics for a structured learning path:

Linear algebra
Differential equations
Dynamical systems
Classical control
State-space control
Stability theory
Optimal control
Estimation
Nonlinear control
Robust control
MPC
Learning-based control

Useful university course sources include:

MIT OpenCourseWare
Stanford Online
ETH Zürich
University of California, Berkeley
University of Michigan
Carnegie Mellon University
Georgia Tech
Research and Journals

Important venues in control theory include:

IEEE Transactions on Automatic Control
Automatica
Systems & Control Letters
IEEE Control Systems Letters
Journal of Process Control
International Journal of Robust and Nonlinear Control
Annual Reviews in Control
IEEE Transactions on Control Systems Technology
IEEE Transactions on Robotics
Conferences
IEEE Conference on Decision and Control (CDC)
American Control Conference (ACC)
IFAC World Congress
IEEE International Conference on Robotics and Automation (ICRA)
IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)
Datasets and Benchmarks

Useful environments and benchmark problems:

Cart-pole
Inverted pendulum
Double inverted pendulum
Mass-spring-damper
Vehicle lateral control
Quadrotor
Robotic manipulator
Autonomous driving
Process control
Power-system control
Multi-agent consensus

For learning-based control, compare algorithms using:

Tracking error
Control effort
Constraint violations
Robustness
Stability
Sample efficiency
Computational cost
Generalization
Projects
Beginner
PID controller for a DC motor
Cruise control simulation
Temperature control
Mass-spring-damper control
Inverted pendulum
Water-level control
Intermediate
LQR inverted pendulum
Kalman-filter-based state estimation
MPC for vehicle trajectory tracking
Quadrotor attitude control
Robot arm trajectory tracking
System identification from experimental data
Advanced
Nonlinear MPC
Robust MPC
Adaptive control
Distributed consensus
Safe reinforcement learning
Learning-based MPC
Data-driven control
Autonomous vehicle control stack
Control Theory Roadmap
                    ┌──────────────────┐
                    │ Mathematics      │
                    │ Linear Algebra   │
                    │ ODEs / Probability│
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │ Dynamical        │
                    │ Systems          │
                    └────────┬─────────┘
                             │
                ┌────────────┴────────────┐
                ▼                         ▼
       ┌────────────────┐        ┌────────────────┐
       │ Classical      │        │ State-Space    │
       │ Control        │        │ Control        │
       └───────┬────────┘        └───────┬────────┘
               │                         │
               └────────────┬────────────┘
                            ▼
                   ┌─────────────────┐
                   │ Stability       │
                   │ & Feedback      │
                   └────────┬────────┘
                            │
          ┌─────────────────┼──────────────────┐
          ▼                 ▼                  ▼
   ┌─────────────┐   ┌─────────────┐   ┌─────────────┐
   │ Optimal     │   │ Robust      │   │ Nonlinear   │
   │ Control     │   │ Control     │   │ Control     │
   └──────┬──────┘   └──────┬──────┘   └──────┬──────┘
          │                 │                  │
          └─────────────────┼──────────────────┘
                            ▼
                   ┌─────────────────┐
                   │ MPC / Estimation│
                   │ / Identification│
                   └────────┬────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │ Robotics / Autonomy  │
                 │ Learning-Based Ctrl. │
                 └──────────────────────┘

Contributing

Contributions are highly appreciated!

Before submitting a pull request:

Make sure the resource is relevant to control theory.
Prefer high-quality, freely accessible, or authoritative resources.
Avoid duplicate entries.
Provide a short description for every resource.
Keep links functional.
Place the resource in the most appropriate section.
Follow the existing Markdown style.
Adding a Resource

Please use the following format:

- [Resource Name](https://example.com/) — Short description of the resource.


For books:

- **Book Title** — Author(s) — Short description.


For software:

- [Project Name](https://example.com/) — Language — Short description.


Pull requests that improve organization, fix broken links, or add high-quality resources are welcome.

Related Awesome Lists
Awesome Robotics
Awesome Machine Learning
Awesome Reinforcement Learning
License

This list is available under the CC0 1.0 Universal
 license.

The individual resources listed here remain under their respective licenses.

This structure is intentionally broad enough to grow into a canonical control-theory resource hub. A good next step would be to add actual curated links under every section, with tags such as Beginner, Intermediate, Advanced, Free, Book, Course, Paper, and Software.