The finite element program currently solves for the static deformation of an elastic solid.

## Governing equations

The governing equation is the equilibrium equation:

   ><img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\nabla\cdot\boldsymbol\sigma(\mathbf{u})&plus;\mathbf{b}&space;=&space;\mathbf{0}" title="\nabla\cdot\boldsymbol\sigma(\mathbf{u})+\mathbf{b} = \mathbf{0}" />

in which <img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\boldsymbol\sigma" title="\boldsymbol\sigma" />
is the Cauchy stress tensor,
<img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\mathbf{u}(\mathbf{x})" title="\mathbf{u}(\mathbf{x})"/> 
is the deformation of the solid, 
and <img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\mathbf{b}" title="\mathbf{b}"/> 
is the vector of body forces acting on the domain.

The stress field is related to the elastic strains through the constitutive law, 

><img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\boldsymbol\sigma&space;=&space;\mathbf{D}\boldsymbol\varepsilon" title="\boldsymbol\sigma = \mathbf{D}\boldsymbol\varepsilon" />

in which <img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\mathbf{D}" title="\mathbf{D}"/> is the 4<sup>th</sup> order linear elasticity tensor.

### Constitutive Law
The program currently supports the following simplifications to the elasticity tensor: 
* One-dimensional problems: 
   ><img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\mathbf{D}=E" title="\mathbf{D}=E"/>
   
   in which _E_ is the modulus of elasticity (Young's modulus). 

* Two-dimensional problems: 

   **Plane strain**

   ><img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\mathbf{D}&space;=&space;\dfrac{E}{(1&plus;\nu)(1-2\nu)}\begin{bmatrix}&space;1&space;-&space;\nu&space;&&space;\nu&space;&&space;0\\&space;\nu&space;&&space;1&space;-&space;\nu&space;&&space;0\\&space;0&space;&&space;0&space;&&space;\dfrac{1-2\nu}{2}&space;\end{bmatrix}" title="\mathbf{D} = \dfrac{E}{(1+\nu)(1-2\nu)}\begin{bmatrix} 1 - \nu & \nu & 0\\ \nu & 1 - \nu & 0\\ 0 & 0 & \dfrac{1-2\nu}{2} \end{bmatrix}" />
   
   in which <img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\nu" title="\nu"/> 
 is Poisson's ratio.

   **Plane stress**

   ><img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\mathbf{D}&space;=&space;\dfrac{E}{1&space;-&space;\nu^2}\begin{bmatrix}&space;1&space;&&space;\nu&space;&&space;0\\&space;\nu&space;&&space;1&space;&&space;0\\&space;0&space;&&space;0&space;&&space;\dfrac{1-\nu}{2}&space;\end{bmatrix}" title="\mathbf{D} = \dfrac{E}{1 - \nu^2}\begin{bmatrix} 1 & \nu & 0\\ \nu & 1 & 0\\ 0 & 0 & \dfrac{1-\nu}{2} \end{bmatrix}" />

### Boundary conditions

The following boundary conditions can be applied to the domain: 
* Prescribed displacements on sets of degrees of freedom (DOF)
* Prescribed tractions on sets of degrees of freedom (DOF)
* Prescribed tractions on node sets

## Elements supported

The following element types are currently supported:

**One-dimension**
* L2: Linear element with two nodes

**Two-dimensions**
* Q4: Bilinear quadrilateral element with four nodes
* Q9: Quadratic quadrilateral element with 9 nodes
* T3: Linear triangular element with three nodes

## Pre-processing

The program contains a built-in mesh generator for structured meshes.
The mesh generator currently supports the creation of meshes from L2, Q4, and B8 elements.

The program also supports the import of a mesh from GMSH. The imported mesh may consist of L2, L3, T3, Q4, Q9, B8, or B27 elements.
Only meshes of a single element type are currently supported. 

## Post-processing

Results are exported to VTK file which can be read in Paraview.