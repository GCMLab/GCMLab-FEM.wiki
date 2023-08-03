This model solves diffusion problems using a Fourier's Law constitutive equation.

><img src="https://latex.codecogs.com/svg.image?\inline&space;C\frac{\partial&space;T}{\partial&space;t}&space;&plus;&space;k&space;\nabla^2&space;T&space;&plus;&space;s=0" /> 

in which  <img src="https://latex.codecogs.com/svg.image?\inline&space;s" /> is the body source term.

The model uses a nonlinear second-order orthotropic diffusivity tensor in the following form:

$k = k_{0}+\alpha T^{n}$

where, $k_{0}$ is the diffusivity at a reference temperature $[T/L^{2}]$, $\alpha$ and $n$ are diffusivity constants.

### Input Properties
<img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;k_{0,1}" />  \
<img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;k_{0,2}" />  \
<img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\alpha_{1}" />  \
<img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\alpha_{2}" />  \
<img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;n" />  \
<img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;C" />  - heat capacity for transient case (specific heat * density)

### Options
* One-dimensional problem:

    ><img src="https://latex.codecogs.com/svg.image?\inline&space;k&space;=&space;k_{1}" /> 
   
* Two-dimensional problems: 

  **Isotropic**

  $$k = \begin{bmatrix} 
       \displaystyle 1 & 0\\ 
       \displaystyle 0 & 1 
  \end{bmatrix} $$

  **Orthotropic**

    ><img src="https://latex.codecogs.com/svg.image?\inline&space;k&space;=&space;\begin{bmatrix}&space;k_1&space;&&space;0&space;\\0&space;&&space;k_2&space;\\\end{bmatrix}&space;=&space;\begin{bmatrix}k_{xx}&space;&&space;0&space;\\0&space;&&space;k_{yy}&space;&space;\\\end{bmatrix}" /> 


