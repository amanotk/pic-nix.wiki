The Vlasov-Maxwell system of equations written in [Lorentz-Heavisides units](https://en.wikipedia.org/wiki/Heaviside%E2%80%93Lorentz_units) is used throughout. This essentially means that the units are chosen such that $\epsilon_0 = \mu_0 = 1$ in SI units, or alternatively, the factor $4 \pi$ is absorbed in the definition of the electromagnetic field and the charge in CGS units.  
Otherwise, the code does not assume any specific normalizations.

Specifically, the relativistic Vlasov equation for the distribution function $f_s(\symbfit{x}, \symbfit{u})$ for a particle species $s$ is given by
```math
\frac{\partial}{\partial t} f_s +
\frac{\symbfit{u}}{\gamma} \cdot \frac{\partial}{\partial \symbfit{x}} f_s +
\frac{q_s}{m_s}
\left( \symbfit{E} + \frac{\symbfit{u}}{\gamma c} \times \symbfit{B}\right)
\cdot \frac{\partial}{\partial \symbfit{u}} f_s
= 0,
```
where $\symbfit{u}$ is the four velocity and $\gamma = (1 + \symbfit{u}^2/c^2)^{1/2}$ is the Lorentz factor.

The electromagnetic field evolves according to Maxwell's equations
```math
\begin{aligned}
& \frac{\partial}{\partial t}  \symbfit{B} = -\nabla \times \symbfit{E}
\\
& \frac{\partial}{\partial t}  \symbfit{E} = +\nabla \times \symbfit{B} - \frac{\symbfit{J}}{c}
\\
& \nabla \cdot \symbfit{E} = \rho
\\
& \nabla \cdot \symbfit{B} = 0.
\end{aligned}
```

The charge and current densities are calculated from the distribution function as follows:
```math
\begin{aligned}
& \rho = \sum_{s} q_s \int \frac{1}{\gamma} f_{s} (\symbfit{u}) d \symbfit{u},
\\
& \boldsymbol{J} = \sum_{s} q_s \int \frac{\symbfit{u}}{\gamma} f_{s} (\symbfit{u}) d \symbfit{u}.
\end{aligned}
```

With these definitions, the plasma and cyclotron frequencies are given respectively by
```math
\begin{aligned}
& \omega_{ps} = \left( \frac{n_s q_s^2}{m_s} \right)^{1/2}
\\
& \Omega_{cs} = \frac{q_s B}{m_s c},
\end{aligned}
```
where $n_s$ is the number density.
Note that these are for non-relativistic parameters.
You may take into account the relativistic corrections if needed.