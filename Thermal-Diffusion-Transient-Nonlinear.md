This model solves diffusion problems using a Fourier's Law constitutive equation.

><img src="https://latex.codecogs.com/svg.image?\inline&space;C\frac{\partial&space;T}{\partial&space;t}&space;&plus;&space;k&space;\nabla^2&space;T&space;&plus;&space;s=0" /> 

in which  <img src="https://latex.codecogs.com/svg.image?\inline&space;s" /> is the body source term.

where, 

$k = k_{0}+\alpha T^{n}$

### Input Properties
<img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;k_1" />  \
<img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;k_2" />  \
<img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;C" />  - heat capacity for transient case (specific heat * density)

### Options

* Two-dimensional problems: 

    **Isotropic**

    ><img src="https://latex.codecogs.com/svg.image?\inline&space;k&space;=&space;k_1" /> 
   

    **Orthotropic**

    ><img src="https://latex.codecogs.com/svg.image?\inline&space;k&space;=&space;\begin{bmatrix}&space;k_1&space;&&space;0&space;\\0&space;&&space;k_2&space;\\\end{bmatrix}&space;=&space;\begin{bmatrix}k_{xx}&space;&&space;0&space;\\0&space;&&space;k_{yy}&space;&space;\\\end{bmatrix}" /> 