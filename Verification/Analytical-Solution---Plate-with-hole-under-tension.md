This test case is taken from the OpenFOAM stress analysis tutorial:
https://www.openfoam.com/documentation/tutorial-guide/tutorialse9.php


# Problem Statement
An infinitely large thin plate with a circular hole is subject to uniform tension on both sides. 

# Geometry
[[/Verification/images/PlateWithHole.png]] 
# Solution
The normal stress along the vertical line of symmetry is given by

![](https://latex.codecogs.com/svg.latex?\fn_cm&space;\sigma_{xx}&space;|_{x=0}&space;=&space;\overline{t}\left(1&plus;&space;\frac{R^2}{2y^2}&plus;\frac{3R^4}{2y^4}&space;\right&space;)&space;\:&space;\text{for}\:&space;|y|&space;\geq&space;R)

Note that the resulting stress distribution is independent of the mechanical properties of the model.