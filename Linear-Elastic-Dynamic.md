The dynamic solver is based on the $\alpha$-Method by Hilber-Huges and Taylor [1]. The discrete form of the balance of linear momentum is expressed as 
><img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\boldsymbol{M}\textbf{a}_{n&plus;1}&plus;(1&plus;\alpha)(\textbf{K}\textbf{d}_{n&plus;1}&plus;\textbf{C}\textbf{v}_{n&plus;1})-\alpha(\textbf{K}\textbf{d}_{n}&plus;\textbf{C}\textbf{v}_{n})=\textbf{F}(t_{n&plus;1}&plus;\alpha\Delta&space;t)" /> 
$$\textbf{M} \textbf{a}_{n+1} + ( 1 + \alpha ) (\textbf{K} \textbf{d} + \textbf{C} \textbf{v})$$

$$\textbf{M} \textbf{a}_{n+1} + (1 + \alpha)(\textbf{K} \textbf{d}_{n+1} + \textbf{C} \textbf{v}_{n+1})$$

$$ **M** **a**_{n+1} + (1 + α)(**K** **d**_{n+1} + **C** **v**_{n+1} $$

$$Y_n = Y_{n-1}+{{(d/n)}sin(θ\pm n*Δ)}.$$  

where $\textbf{a}$ is the acceleration, $\textbf{v}$ is the velocity, and $\textbf{d}$ is the displacement at times $n$ or $n+1$, $\Delta t$ is the time step, $\textbf{F}$ is the vector of external forces, $\textbf{M}$ is the mass matrix, $\textbf{K}$ is the stiffness matrix, and $\textbf{C}$ is the damping matrix. The next equations are used to compute $\textbf{d}_{n+1}$

$$\textbf{M}\textbf{a}_{n+1}+\textbf{M} \textbf{d}$$

><img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\boldsymbol{M}\textbf{a}_{n&plus;1}&plus;\textbf{M}\textbf{d}" /> 


><img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\boldsymbol\sigma&space;=&space;\mathbf{D}\colon\boldsymbol\varepsilon&space;+&space;\mathbf{C}{\dot{\varepsilon}}" /> 

in which <img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\mathbf{D}" />  is the 4<sup>th</sup> order linear elasticity tensor and <img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\mathbf{C}" /> is the damping  coefficient. 

The fully discretized weak form is the following, 
><img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;{C}\left[&space;d^{n+1}-&space;d^{n}\right]&space;=&space;\left[(1-\beta)(f^{n}-Kd^{n})+\beta(f^{n+1}-Kd^{n+1})\right]" /> 
where, <img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space; C" /> is the damping matrix, <img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space; K" /> is the stiffness matrix, <img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space; F" /> is external force vector, <img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\Delta t" /> is the time-step and <img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\beta" /> is the time-step parameter. 

### Input Properties
<img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;E" /> \
<img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;C" />  \
<img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\nu" />  

### Options

* One-dimensional problems: 

    ><img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\mathbf{D}=E" /> 
   
* Two-dimensional problems: 

    **Plane strain**

    ><img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\mathbf{D}&space;=&space;\dfrac{E}{(1&plus;\nu)(1-2\nu)}\begin{bmatrix}&space;1&space;-&space;\nu&space;&&space;\nu&space;&&space;0\\&space;\nu&space;&&space;1&space;-&space;\nu&space;&&space;0\\&space;0&space;&&space;0&space;&&space;\dfrac{1-2\nu}{2}&space;\end{bmatrix}" /> 
   
    in which <img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\nu" /> is Poisson's ratio.

    **Plane stress**

    ><img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\mathbf{D}&space;=&space;\dfrac{E}{1&space;-&space;\nu^2}\begin{bmatrix}&space;1&space;&&space;\nu&space;&&space;0\\&space;\nu&space;&&space;1&space;&&space;0\\&space;0&space;&&space;0&space;&&space;\dfrac{1-\nu}{2}&space;\end{bmatrix}" /> 

## Example: 2D Shear Problem
[[/Verification/images/2D_Shear_Problem.png]] 


T3 elements used over temporal domain of t = [0,10s].

## Simulation Parameters
| Parameter | Symbol | Value |
| --- | --- | --- |
| Young's Modulus | $E$ |1 GPa |
| Poisson's Ratio | $\nu$ | 0.25   |
| Damping Coefficient | $\eta$ | $100\text{ }MN\cdot s/m$ |
| Start Time | $t_{0}$ | 0s |
| End Time | $t_{end}$ | 10s |
| Time-Step | $\Delta t$ | 0.02s |
| Integration Parameter | $\alpha$ | 0.5 |
| Thickness | $t$ | 1m |


## Initial and Boundary Conditions
B.C $\rightarrow u_{x}(x=0,y,t) = 0$, $u_{y}(x=0,y,t) = 0$  
I.C $\rightarrow u_{x}(x,y,t=0) = 0$, $u_{y}(x,y,t=0) = 0$

## Numerical Results
Displacement over the time interval of 0 to 10s. 
![Animated GIF](./Verification/images/warp_dynamic_manufactured.gif)
Displacement over the time interval of 0 to 10s at x = 0.5m, y = 0.9m. 
[[/Verification/images/2D_Shear_Problem_Disp_Time.png]] 

## References
[1] Hughes, Thomas J. R.. (2000). Finite Element Method - Linear Static and Dynamic Finite Element Analysis - 9.3.3.3 α-Method (Hilber-Hughes-Taylor Method). Dover Publications. Retrieved from
https://app.knovel.com/hotlink/pdf/id:kt00B6PNT1/finite-element-method/method-hilber-hughes