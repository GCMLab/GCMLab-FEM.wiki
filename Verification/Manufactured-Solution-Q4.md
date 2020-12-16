This test calculates the convergence rates of a Q4 mesh using a manufactured solution in which 

>![](https://latex.codecogs.com/svg.latex?\inline&space;\dpi{100}&space;\fn_cm&space;u_{MS}(x,y)=x^5&space;&plus;xy^3-y^6)

>![img](https://latex.codecogs.com/svg.latex?\inline&space;\dpi{100}&space;\fn_cm&space;v_{MS}(x,y)=x^5&space;&plus;xy^3-y^6)

By substituting ![](https://latex.codecogs.com/svg.latex?\inline&space;\dpi{100}&space;\bg_white&space;\fn_cm&space;u_{MS}) and ![](https://latex.codecogs.com/svg.latex?\inline&space;\dpi{100}&space;\bg_white&space;\fn_cm&space;v_{MS}) into the governing equation and derive the body source terms, we have:

>![](https://latex.codecogs.com/svg.latex?\inline&space;\dpi{100}&space;\bg_white&space;\fn_cm&space;\nabla\cdot\boldsymbol\sigma(\mathbf{u})&plus;\mathbf{b}=\mathbf{0})

>![](https://latex.codecogs.com/svg.latex?\inline&space;\dpi{100}&space;\bg_white&space;\fn_cm&space;\nabla&space;=&space;\begin{bmatrix}\dfrac{\partial}{\partial&space;x}&space;&&space;\dfrac{\partial}{\partial&space;y}\end{bmatrix})

>![](https://latex.codecogs.com/svg.latex?\inline&space;\dpi{100}&space;\bg_white&space;\fn_cm&space;\boldsymbol\sigma&space;=&space;\mathbf{D}\boldsymbol\varepsilon)

>![](https://latex.codecogs.com/svg.latex?\inline&space;\dpi{100}&space;\bg_white&space;\fn_cm&space;b_x&space;=&space;\dfrac{-E}{1-\nu^2}\left(20x^3&space;&plus;&space;3\nu&space;y^2&space;&plus;&space;\dfrac{1-\nu}{2}\left(6xy-30y^4&plus;3y^2&space;\right&space;)&space;\right&space;))

>![](https://latex.codecogs.com/svg.latex?\inline&space;\dpi{100}&space;\bg_white&space;\fn_cm&space;b_y&space;=&space;\dfrac{-E}{1-\nu^2}\left(\dfrac{1-\nu}{2}\left(3y^2&plus;20x^3&space;\right&space;)&space;&plus;&space;3\nu&space;y^2&space;&plus;&space;6xy&space;-&space;30y^4\right&space;))

# Geometry and Mesh

[[/Verification/images/ManufacturedSolutionDomain.jpg]] 

Three uniform meshes are considered:

Coarse mesh: 81 nodes and 64 elements (mesh size = 0.1250)

Fine mesh: 289 nodes and 256 elements (mesh size = 0.0625)

Finer mesh: 1089 nodes and 1024 elements (mesh size = 0.0313)

The element type is Q4.

# Material properties

| Parameter | Value |
| --- | --- |
| Young's Modulus | 2.23 kPa |
| Poisson's ratio | 0.3   |

Plane stress conditions applied.

# Applied loads

The body forces bx and by are considered as applied loads in this test.

>![](https://latex.codecogs.com/svg.latex?\inline&space;\dpi{100}&space;\bg_white&space;\fn_cm&space;b_x&space;=&space;\dfrac{-E}{1-\nu^2}\left(20x^3&space;&plus;&space;3\nu&space;y^2&space;&plus;&space;\dfrac{1-\nu}{2}\left(6xy-30y^4&plus;3y^2&space;\right&space;)&space;\right&space;))

>![](https://latex.codecogs.com/svg.latex?\inline&space;\dpi{100}&space;\bg_white&space;\fn_cm&space;b_y&space;=&space;\dfrac{-E}{1-\nu^2}\left(\dfrac{1-\nu}{2}\left(3y^2&plus;20x^3&space;\right&space;)&space;&plus;&space;3\nu&space;y^2&space;&plus;&space;6xy&space;-&space;30y^4\right&space;))

# Boundary conditions

The boundary conditions are ﬁxed at their manufactured solution values on all boundaries (top, bottom, left, and right edges).

# Solution


