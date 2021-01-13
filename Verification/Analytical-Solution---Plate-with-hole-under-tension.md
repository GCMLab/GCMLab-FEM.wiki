This test case is taken from the OpenFOAM stress analysis tutorial:
https://www.openfoam.com/documentation/tutorial-guide/tutorialse9.php
# Geometry
[[/Verification/images/PlateWithHole.png]] 

# Material properties
| Parameter | Value |
| --- | --- |
| Young's Modulus | 200 GPa | 
| Poisson's ratio | 0.3   |

Plane stress conditions applied

Symmetry conditions are applied so that only the top right quadrant is modeled.

# Applied loads
A uniform traction of 10 kPa is applied to the right edge.

# Boundary conditions
Symmetry conditions are applied to the right and bottom edges.

# Solution
The normal stress along the vertical line of symmetry is given by

![](https://latex.codecogs.com/svg.latex?\fn_cm&space;\sigma_{xx}&space;|_{x=0}&space;=&space;\overline{t}\left(1&plus;&space;\frac{R^2}{2y^2}&plus;\frac{3R^4}{2y^4}&space;\right&space;)&space;\:&space;\text{for}\:&space;|y|&space;\geq&space;R)

Note that the resulting stress distribution is independent of the mechanical properties of the model.
