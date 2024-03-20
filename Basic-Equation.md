The Vlasov-Maxwell system of equations written in Lorentz-Heavisides units is used throughout.  
More explicitly, the relativistic Vlasov equation is given by
```math
\frac{\partial}{\partial t} f_s +
\frac{\boldsymbol{u}}{\gamma} \cdot \frac{\partial}{\partial \boldsymbol{x}} f +
\frac{q_s}{m_s}
\left( \boldsymbol{E} + \frac{\boldsymbol{u}}{\gamma c} \times \boldsymbol{B}\right)
\cdot \frac{\partial}{\partial \boldsymbol{u}} f_s
= 0.
```
The electromagnetic field evolves according to Maxwell's equations
```math
\begin{aligned}
& \frac{\partial}{\partial t}  \boldsymbol{B} = -\nabla \times \boldsymbol{E}
\\
& \frac{\partial}{\partial t}  \boldsymbol{E} = +\nabla \times \boldsymbol{B} - \frac{\boldsymbol{J}}{c}
\\
& \nabla \cdot \boldsymbol{E} = \rho
\\
& \nabla \cdot \boldsymbol{B} = 0
\end{aligned}
```
where the charge and current densities are calculated as follows:
```math
\rho = \sum_{s} q_s \int f_{s} (\boldsymbol{v}) d \boldsymbol{v},
\quad
\boldsymbol{J} = \sum_{s} q_s \int \boldsymbol{v} f_{s} (\boldsymbol{v}) d \boldsymbol{v}
```