The governing equation solved by the program is the equilibrium equation:

><img src="https://latex.codecogs.com/svg.latex?\fn_cm&space;\nabla\cdot\boldsymbol\sigma(\mathbf{u})&plus;\mathbf{b}&space;=&space;\mathbf{0}"/> 

in which <img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\boldsymbol\sigma" /> 
is the Cauchy stress tensor,
<img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\mathbf{u}(\mathbf{x})" /> 
is the deformation of the solid, 
and <img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\mathbf{b}" /> 
is the vector of body forces acting on the domain.

The stress field is related to the elastic strains through the constitutive law, 

><img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\boldsymbol\sigma&space;=&space;\mathbf{D}\colon\boldsymbol\varepsilon" /> 

in which <img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\mathbf{D}" />  is the 4<sup>th</sup> order linear elasticity tensor.

### Constitutive Laws
The program currently supports the following simplifications to the elasticity tensor: 

* One-dimensional problems: 

    ><img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\mathbf{D}=E" /> 
   
    in which _E_ is the modulus of elasticity (Young's modulus). 

* Two-dimensional problems: 

    **Plane strain**

    ><img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\mathbf{D}&space;=&space;\dfrac{E}{(1&plus;\nu)(1-2\nu)}\begin{bmatrix}&space;1&space;-&space;\nu&space;&&space;\nu&space;&&space;0\\&space;\nu&space;&&space;1&space;-&space;\nu&space;&&space;0\\&space;0&space;&&space;0&space;&&space;\dfrac{1-2\nu}{2}&space;\end{bmatrix}" /> 
   
    in which <img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\nu" /> is Poisson's ratio.

    **Plane stress**

    ><img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\mathbf{D}&space;=&space;\dfrac{E}{1&space;-&space;\nu^2}\begin{bmatrix}&space;1&space;&&space;\nu&space;&&space;0\\&space;\nu&space;&&space;1&space;&&space;0\\&space;0&space;&&space;0&space;&&space;\dfrac{1-\nu}{2}&space;\end{bmatrix}" /> 