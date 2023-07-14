The stress field is related to the strains and the strain rate through the constitutive law, 
><img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\boldsymbol\sigma&space;=&space;\mathbf{\sigma_{Elastic}}&space;+&space;\mathbf{\sigma_{Viscous}}\\" /> 

><img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\boldsymbol\sigma&space;=&space;\mathbf{D}\colon\boldsymbol\varepsilon&space;+&space;\mathbf{C}{\dot{\varepsilon}}" /> 

in which <img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\mathbf{D}" />  is the 4<sup>th</sup> order linear elasticity tensor and <img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\mathbf{C}" /> is the damping tensor. 

The fully discretized weak form is the following, 
><img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;{C}\left[&space;d^{n+1}-&space;d^{n}\right]&space;=&space;\left[(1-\beta)(f^{n}-Kd^{n})+\beta(f^{n+1}-Kd^{n+1})\right]" /> 
where, <img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space; C" /> is the damping matrix, <img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space; K" /> is the stiffness matrix, <img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space; F" /> is external force vector, <img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\Delta t" /> is the time-step and <img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\beta" /> is the time-step parameter. 

C is defined as follows, where <img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space; \eta" />  is the damping coefficient of the element.

<img src="https://latex.codecogs.com/svg.latex?\inline&space;{C}=&space;\sum_{ne}^{e}\int_{V}B^{eT}\eta^{e} B^{e}dV" />

### Input Properties
<img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;E" /> \
<img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\nu" />  \
<img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\eta" />  \
<img src="https://latex.codecogs.com/svg.image?\beta=\begin{cases}0.5\rightarrow\text{Crank-Nicolson}\\1.0\rightarrow\text{Backward-Euler}\\\end{cases}" />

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
![Animated GIF](./Verification/images/Shear_Problem.gif)
Displacement over the time interval of 0 to 10s at x = 0.5m, y = 0.9m. 
[[/Verification/images/2D_Shear_Problem_Disp_Time.png]] 







