The dynamic solver is based on the $\alpha$-Method by Hilber-Huges and Taylor [1]. The discrete form of the balance of linear momentum is expressed as 

$$\textbf{M} \textbf{a}\_{n+1} + ( 1 + \alpha ) (\textbf{K} \textbf{d}\_{n+1} + \textbf{C} \textbf{v}\_{n+1}) - \alpha (\textbf{K} \textbf{d}\_{n} + \textbf{C} \textbf{v}\_{n}) = \textbf{F}(t\_{n+1}+\alpha \Delta t),$$

where $\textbf{a}$ is the acceleration, $\textbf{v}$ is the velocity, and $\textbf{d}$ is the displacement at times $n$ or $n+1$, $\Delta t$ is the time step, $\textbf{F}$ is the vector of external forces, $\textbf{M}$ is the mass matrix, $\textbf{K}$ is the stiffness matrix, and $\textbf{C}$ is the damping matrix. The next equations are used to compute $\textbf{d}\_{n+1}$ and $\textbf{v}\_{n+1}$

$$ \textbf{d}\_{n+1} = d_n + \Delta t \textbf{v}\_n + {{\Delta t^2}\over{2}}\left[ (1-2\beta )\textbf{a}\_n + 2\beta \textbf{a}\_{n+1}\right],$$
$$ \textbf{v}\_{n+1} = \textbf{v}_n + \Delta t \left[ (1-\gamma )\textbf{a}\_n + \gamma \textbf{a}\_{n+1}\right],$$

in which 
$$\gamma = \frac{1}{2} - \alpha,$$
$$\beta = \dfrac{\left(1- \alpha  \right)^2}{4},$$
$$\beta = {{\left(1- \alpha  \right)^2} \over {4}},$$

with $\gamma \in \left[-\frac{1}{3}, 0 \right]$ to ensure the method is unconditionally stable and second-order accurate. 

## Numerical Results
Displacement over the time interval of 0 to 10s. 
![Animated GIF](./Verification/images/warp_dynamic_manufactured.gif)
Displacement over the time interval of 0 to 10s at x = 0.5m, y = 0.9m. 
[[/Verification/images/2D_Shear_Problem_Disp_Time.png]] 

## References
[1] Hughes, Thomas J. R.. (2000). Finite Element Method - Linear Static and Dynamic Finite Element Analysis - 9.3.3.3 α-Method (Hilber-Hughes-Taylor Method). Dover Publications. Retrieved from
https://app.knovel.com/hotlink/pdf/id:kt00B6PNT1/finite-element-method/method-hilber-hughes