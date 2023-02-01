<img src="https://user-images.githubusercontent.com/71441835/215908072-b5bfdec6-164c-4909-8ad6-2923b9f9c042.jpg" width="500" height="500">


# Material properties
| Parameter | Material 1 | Material 2 |
| --- | --- | --- |
| Young's Modulus | 1 | 10 | 
| Poisson's ratio | 0.25   | 0.3   |

The body is composed of two different materials.

Plane strain condition is applied.


# Applied loads
A radial uniform displacement of 15 is applied to the outer boundary of the circular plate.

# Boundary conditions
Symmetry conditions are applied so that only one quarter is modeled.

# Solution
The problem can be solved analytically uder plane strain conditions leading the radial and hoop strains in polar coordinates [1]:


![](https://latex.codecogs.com/svg.latex?\fn_cm&space;\sigma_{xx}&space;|_{x=0}&space;=&space;\overline{t}\left(1&plus;&space;\frac{R^2}{2y^2}&plus;\frac{3R^4}{2y^4}&space;\right&space;)&space;\:&space;\text{for}\:&space;|y|&space;\geq&space;R)

[1] Sukumar, Natarajan, David L. Chopp, Nicolas Moës, and Ted Belytschko. "Modeling holes and inclusions by level sets in the extended finite-element method." Computer methods in applied mechanics and engineering 190, no. 46-47 (2001): 6183-6200.