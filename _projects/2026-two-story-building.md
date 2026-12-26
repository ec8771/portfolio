---
layout: project
title: Two-Story Building Earthquake Simulation
description: "ENGRD 3200: Engineering Computations Project"
technologies:
  - MatLab
  - Python
featured: true   # change to true to always show this project on your home page
image: /assets/images/two-story-building.png
imagealt: "Two-story building (TSB) subjected to a ground acceleration"
---

# Project Background

## 1. Two-Story Building Model

The shear two-story building model (TSBM), shown in Figure 1(a), represents the response of a two-story building structure to earthquake forcing.

In this project, we consider a simplified passive TSBM under the following assumptions:

- The structural stiffness of the girders is infinite.
- No active controller is used to improve the efficiency of the internal damping mechanism.
- Vertical motion of the building is neglected.

Figure 1(b) illustrates the distorted shape of the TSBM for infinite girder stiffness, while Figure 1(c) shows the equivalent spring-mass model.

### Governing Equations

The governing equations of the TSBM are:

$$
m_2\ddot{x}_2+F_d+F_{sp}=-m_2\ddot{x}_g
\tag{1}
$$

$$
m_1\ddot{x}_1-F_d-F_{sp}
=-m_1\ddot{x}_g-c_f\dot{x}_1-k_fx_1
\tag{2}
$$

where:

- $x_1$ and $x_2$ are the displacements of the first and second floors, respectively.
- $\dot{x}_1$ and $\dot{x}_2$ are the corresponding velocities.
- $\ddot{x}_g$ is the ground acceleration caused by earthquake forcing.
- $F_{sp}$ is the spring force.
- $F_d$ is the damping force.

The values of the mass, stiffness, and damping coefficients are provided in Table 1.

**Table 1. Suspension Parameters for the Two-Story Building Model**

| Parameter | Description | Value |
|---|---|---:|
| $m_1$ | First-floor mass | 533.5 kg |
| $m_2$ | Second-floor mass | 552.5 kg |
| $k_f$ | Foundation stiffness | 456000 N/m |
| $c_f$ | Foundation damping coefficient | 68.7 N·s/m |

### Nonlinear Spring and Damping Forces

The spring and damping forces are nonlinear functions of the aggregate displacement and aggregate velocity, respectively.

The aggregate displacement is defined as:

$$
\Delta x=x_2-x_1
$$

The aggregate velocity is:

$$
\Delta\dot{x}=\dot{x}_2-\dot{x}_1
$$

The spring force is represented by a third-degree polynomial:

$$
F_{sp}=k_1\Delta x+k_2(\Delta x)^2
+k_3(\Delta x)^3
\tag{3}
$$

The damping force is represented by a nonlinear polynomial:

$$
F_d=c_1\Delta\dot{x}
+c_2(\Delta\dot{x})^2
\tag{4}
$$

The coefficients $k_1$, $k_2$, $k_3$, $c_1$, and $c_2$ will be determined using polynomial least-squares curve fitting.

### Earthquake Forcing

The earthquake forcing is modeled as a sinusoidal ground acceleration:

$$
\ddot{x}_g=A\sin(\omega t),
\qquad 0\leq t\leq T
\tag{5}
$$

where:

- $A$ is the earthquake acceleration amplitude.
- $\omega$ is the angular frequency.
- $T$ is the duration of the earthquake forcing.

The relationship between the forcing period and angular frequency is:

$$
T=\frac{2\pi}{\omega}
\tag{6}
$$

### 1(a). Polynomial Least-Squares Curve Fitting

The files `springforce.csv` and `dampingforce.csv` contain experimental datasets for the spring and damping forces.

A polynomial least-squares fit will be performed on each dataset to determine the coefficients:

$$
k_1,\quad k_2,\quad k_3,\quad c_1,\quad c_2
$$

Two separate plots will be generated:

1. Spring force $F_{sp}$ versus aggregate displacement $\Delta x$, showing the original data and the fitted polynomial.
2. Damping force $F_d$ versus aggregate velocity $\Delta\dot{x}$, showing the original data and the fitted polynomial.

### 1(b). Conversion into Four First-Order ODEs

The governing equations will be converted into a system of four first-order ordinary differential equations.

The four unknown variables are:

$$
y_1=x_1,\qquad y_2=x_2
$$

$$
y_3=\dot{x}_1,\qquad y_4=\dot{x}_2
$$

The resulting system will be solved numerically.

### 1(c). Fourth-Order Runge-Kutta Method

The system of four first-order ODEs will be solved using the fourth-order Runge-Kutta (RK4) method.

The provided `rk4sys` code will be adapted to solve the system. Alternatively, a built-in Python or MATLAB function may be used, provided that it implements a fourth-order accurate Runge-Kutta method with a fixed timestep.

---

## 2. Simulation

### 2(a). Simulation Parameters and Timestep Independence

The model will be simulated for two different earthquake forcing amplitudes:

$$
A=4.4\ \text{m/s}^2
$$

$$
A=16\ \text{m/s}^2
$$

The earthquake forcing duration is:

$$
T=2.5\ \text{s}
$$

The total simulation time is:

$$
t_{\text{final}}=10\ \text{s}
$$

The initial conditions for all four unknown variables are zero:

$$
x_1(0)=x_2(0)=0
$$

$$
\dot{x}_1(0)=\dot{x}_2(0)=0
$$

A timestep independence test will be performed using:

$$
h_1=\frac{T}{200}
$$

and

$$
h_2=\frac{T}{400}
$$

The displacement results for $x_1$ and $x_2$ will be compared for both timesteps.

If the results are visually indistinguishable, the simulation using $h=T/200$ will be used for subsequent analysis. Otherwise, the timestep will continue to be reduced by a factor of two until timestep independence is achieved.

### 2(b). Displacement and Velocity Results

For both earthquake forcing amplitudes, the following variables will be plotted as functions of time:

- First-floor displacement, $x_1(t)$.
- Second-floor displacement, $x_2(t)$.
- First-floor velocity, $\dot{x}_1(t)$.
- Second-floor velocity, $\dot{x}_2(t)$.

The results will be displayed using four subplots in a single figure.

The effect of earthquake forcing amplitude on the second-floor displacement and velocity will be analyzed by comparing:

- Maximum response amplitude.
- Oscillation period.
- Time required for the response to decay to very small values.

### 2(c). Forward Euler Method

A forward Euler numerical solver will be developed to solve the same system of four first-order ODEs.

The forward Euler method advances the solution from time $t_i$ to $t_{i+1}$ using:

$$
\mathbf{y}_{i+1}
=
\mathbf{y}_i+h\mathbf{f}(t_i,\mathbf{y}_i)
$$

where:

- $\mathbf{y}_i$ is the solution vector at the current timestep.
- $h$ is the timestep.
- $\mathbf{f}$ represents the system of first-order ODEs.

The simulation will focus on the earthquake forcing amplitude:

$$
A=4.4\ \text{m/s}^2
$$

The Forward Euler results will be compared with the RK4 results using:

$$
h=\frac{T}{6400}
$$

Four subplots will be generated to compare the two numerical methods for:

$$
x_1,\quad x_2,\quad \dot{x}_1,\quad \dot{x}_2
$$

The absolute difference between the two methods will be calculated at:

$$
t=2T
$$

For each unknown variable:

$$
E_{\text{abs}}=
\left|y_{\text{Euler}}-y_{\text{RK4}}\right|
$$

The Forward Euler timestep will then be reduced through trial and error until the absolute difference for all four variables satisfies:

$$
E_{\text{abs}}<10^{-2}
$$

The total number of timesteps required will be recorded.

Finally, the computational cost of the Forward Euler method will be compared with that of RK4 using execution-time measurements.

The comparison will consider the number of right-hand-side (RHS) function evaluations required by each method:

- Forward Euler requires one RHS evaluation per timestep.
- RK4 requires four RHS evaluations per timestep.

The results will be used to explain the computational efficiency of the two numerical methods.

---

## 3. Data Analysis

This section focuses on analyzing the results obtained using the RK4 numerical method.

### 3(a). Second-Floor Acceleration

The second-floor acceleration, $\ddot{x}_2$, will be calculated for both earthquake forcing amplitudes.

A second-order accurate centered finite-difference approximation will be used:

$$
\ddot{x}_{2,i}
\approx
\frac{x_{2,i+1}-2x_{2,i}+x_{2,i-1}}{h^2}
$$

The second-floor acceleration will be plotted as a function of time for both forcing amplitudes.

The maximum recorded acceleration will then be determined for each simulation.

**Table 2. Building Response Classification**

| Maximum acceleration (m/s²) | Building response |
|---|---|
| 0–4 | Weak jolt |
| 4–8 | Strong jolt |
| 8–12 | Fracture |
| 12 and above | Collapse |

A comparison table will be constructed to summarize the maximum second-floor acceleration and corresponding building response for each earthquake forcing amplitude.

### 3(b). First Zero-Crossing Time of Second-Floor Displacement

For each earthquake forcing amplitude, the first zero-crossing time of the second-floor displacement $x_2(t)$ will be determined.

The procedure is as follows:

1. Plot the second-floor displacement as a function of time.
2. Identify the first zero-crossing point visually.
3. Select six data points on either side of the identified zero-crossing point, as specified in the project instructions.
4. Construct a fifth-degree Lagrange interpolating polynomial, $P_5(t)$, using the selected data points.
5. Apply a numerical root-finding method to determine the zero-crossing time.

The Lagrange interpolating polynomial is expressed as:

$$
P_5(t)=\sum_{i=0}^{5}x_{2,i}L_i(t)
$$

where the Lagrange basis functions are:

$$
L_i(t)=
\prod_{\substack{j=0\\j\neq i}}^{5}
\frac{t-t_j}{t_i-t_j}
$$

The zero-crossing time is obtained by solving:

$$
P_5(t)=0
$$

A numerical root-finding technique will be selected to achieve an approximate absolute error tolerance of:

$$
10^{-3}
$$

The selected numerical method will be justified based on its accuracy, convergence, and suitability for finding the zero of the interpolating polynomial.

### 3(c). Energy Dissipated by Damping

The energy dissipated by the shock absorber over the earthquake forcing duration is calculated using:

$$
E_d=\int_0^T F_d\Delta\dot{x}\,dt
\tag{7}
$$

where:

$$
F_d=c_1\Delta\dot{x}
+c_2(\Delta\dot{x})^2
$$

and:

$$
\Delta\dot{x}=\dot{x}_2-\dot{x}_1
$$

The energy dissipated will be calculated for both earthquake forcing amplitudes.

Two numerical integration techniques will be used:

1. Composite trapezoidal rule.
2. Composite Simpson's 1/3 rule.

An odd number of data points will be used for Simpson's 1/3 rule.

The relative difference between the two numerical estimates will be calculated using:

$$
\text{Relative Difference}
=
\frac{|E_{d,\text{Trap}}-E_{d,\text{Simpson}}|}
{|E_{d,\text{Simpson}}|}
\times100\%
$$

The results will be compared to determine whether Simpson's 1/3 rule produces significantly different energy estimates from the composite trapezoidal rule.

Finally, the effect of earthquake forcing amplitude on the total energy dissipated by the damping mechanism will be discussed.

---

## 4. Summary of Required Deliverables

| Section | Required deliverables |
|---|---|
| 1(a) | Least-squares coefficients and two curve-fitting plots |
| 1(b) | Four first-order ODEs |
| 1(c) | RK4 numerical solver |
| 2(a) | Timestep independence test |
| 2(b) | Four time-series plots for both forcing amplitudes |
| 2(c) | Forward Euler solver, comparison plots, error calculations, and computational cost analysis |
| 3(a) | Second-floor acceleration plots and building response classification |
| 3(b) | Lagrange interpolation polynomials and first zero-crossing times |
| 3(c) | Energy dissipation calculations using trapezoidal and Simpson's 1/3 rules |

**Note:** Numerical results, fitted coefficients, and plots will be obtained from the provided CSV datasets and numerical simulations.
