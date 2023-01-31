<img src="https://user-images.githubusercontent.com/71441835/215908072-b5bfdec6-164c-4909-8ad6-2923b9f9c042.jpg" width="500" height="500">


# Material properties
| Parameter | Material 1 | Material 2 |
| --- | --- | --- |
| Young's Modulus | 1 | 10 | 
| Poisson's ratio | 0.25   | 0.3   |

The body is composed of two different materials.

Plane strain condition is applied.

Symmetry conditions are applied so that only one quarter is modeled.

# Applied loads
A uniform traction of 10 kPa is applied to the right edge.

# Boundary conditions
Symmetry conditions are applied to the right and bottom edges.

# Solution
The normal stress along the vertical line of symmetry is given by

![](https://latex.codecogs.com/svg.latex?\fn_cm&space;\sigma_{xx}&space;|_{x=0}&space;=&space;\overline{t}\left(1&plus;&space;\frac{R^2}{2y^2}&plus;\frac{3R^4}{2y^4}&space;\right&space;)&space;\:&space;\text{for}\:&space;|y|&space;\geq&space;R)

Note that the resulting stress distribution is independent of the mechanical properties of the model.