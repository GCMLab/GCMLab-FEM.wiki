The fully discretized weak form for the elastic transient case is the following, 
><img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;{C}\left[&space;d^{n+1}-&space;d^{n}\right]&space;=&space;\left[(1-\beta)(f^{n}-Kd^{n})+\beta(f^{n+1}-Kd^{n+1})\right]" /> 
where, <img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space; C" /> is the damping matrix, <img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space; K" /> is the stiffness matrix, <img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space; F" /> is external force vector, <img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\Delta t" /> is the time-step and <img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\beta" /> is the time-step parameter. 

C is defined as follows, where <img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space; \eta" />  is the damping coefficient of the element.

<img src="https://latex.codecogs.com/svg.latex?\inline&space;{C}=&space;\sum_{ne}^{e}\int_{V}N^{eT}\eta^{e} N^{e}dV" />

### Input Properties
<img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;E" /> \
<img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;C" />  \
<img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\nu" />  \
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





