The stress field is related to the elastic strains through the constitutive law, 

><img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\boldsymbol\sigma&space;=&space;\mathbf{D}\colon\boldsymbol\varepsilon" /> 

in which <img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\mathbf{D}" />  is the 4<sup>th</sup> order linear elasticity tensor. 

The modulus of elasticity is a non-linear softening law according to the first invariant of the strain tensor such that

> <img src="https://latex.codecogs.com/svg.image?\inline&space;&space;E&space;=&space;E_0&space;-&space;E_1&space;I_1^2"/>

### Usage Warning
As of June 2023, the softening model fails to converge beyond the ultimate strength of the component under analysis. It cannot consistently capture post-peak softening behaviour. For instance, in the analysis of tension problem, the softening behaviour can be captured by utilizing a finite element mesh with just one element, as strain localization does not occur within a single element. However, when the number of elements is increased, the softening model fails to converge beyond the ultimate strength.

[[/User Guide/images/Softening.jpg]] 

### Input Properties
<img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;E" /> \
<img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;E_1" />  \
<img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\nu" />  

### Options

* One-dimensional problems: 

    ><img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\mathbf{D}=E" /> 
   
    in which _E_ is the modulus of elasticity (Young's modulus) and
    ><img src="https://latex.codecogs.com/svg.image?\inline&space;I_1&space;=&space;\varepsilon_{xx}^2" /> 

* Two-dimensional problems: 
    ><img src="https://latex.codecogs.com/svg.image?\inline&space;I_1&space;=&space;\varepsilon_{xx}^2&space;&plus;&space;\varepsilon_{yy}^2" /> 

    **Plane strain**

    ><img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\mathbf{D}&space;=&space;\dfrac{E}{(1&plus;\nu)(1-2\nu)}\begin{bmatrix}&space;1&space;-&space;\nu&space;&&space;\nu&space;&&space;0\\&space;\nu&space;&&space;1&space;-&space;\nu&space;&&space;0\\&space;0&space;&&space;0&space;&&space;\dfrac{1-2\nu}{2}&space;\end{bmatrix}" /> 
   
    in which <img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\nu" /> is Poisson's ratio.

    **Plane stress**

    ><img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\mathbf{D}&space;=&space;\dfrac{E}{1&space;-&space;\nu^2}\begin{bmatrix}&space;1&space;&&space;\nu&space;&&space;0\\&space;\nu&space;&&space;1&space;&&space;0\\&space;0&space;&&space;0&space;&&space;\dfrac{1-\nu}{2}&space;\end{bmatrix}" /> 