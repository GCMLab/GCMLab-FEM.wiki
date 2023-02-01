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



![](https://latex.codecogs.com/gif.latex?%5Cvarepsilon%20_%7Brr%7D%5Cleft%20%28%20r%20%5Cright%20%29%3D%5Cleft%5C%7B%5Cbegin%7Bmatrix%7D%20%5Cleft%20%28%201-%5Cfrac%7Bb%5E%7B2%7D%7D%7Ba%5E%7B2%7D%7D%20%5Cright%20%29%5Calpha%20&plus;%5Cfrac%7Bb%5E%7B2%7D%7D%7Ba%5E%7B2%7D%7D%20%26%200%5Cleq%20r%5Cleq%20a%5C%5C%20%5Cleft%20%28%201&plus;%5Cfrac%7Bb%5E%7B2%7D%7D%7Br%5E%7B2%7D%7D%20%5Cright%20%29%5Calpha%20-%5Cfrac%7Bb%5E%7B2%7D%7D%7Br%5E%7B2%7D%7D%26%20a%5Cleq%20r%5Cleq%20b%20%5Cend%7Bmatrix%7D%5Cright.)

![](https://latex.codecogs.com/gif.latex?%5Cvarepsilon%20_%7B%5Ctheta%20%5Ctheta%7D%5Cleft%20%28%20r%20%5Cright%20%29%3D%5Cleft%5C%7B%5Cbegin%7Bmatrix%7D%20%5Cleft%20%28%201-%5Cfrac%7Bb%5E%7B2%7D%7D%7Ba%5E%7B2%7D%7D%20%5Cright%20%29%5Calpha%20&plus;%5Cfrac%7Bb%5E%7B2%7D%7D%7Ba%5E%7B2%7D%7D%20%26%200%5Cleq%20r%5Cleq%20a%5C%5C%20%5Cleft%20%28%201-%5Cfrac%7Bb%5E%7B2%7D%7D%7Br%5E%7B2%7D%7D%20%5Cright%20%29%5Calpha%20&plus;%5Cfrac%7Bb%5E%7B2%7D%7D%7Br%5E%7B2%7D%7D%26%20a%5Cleq%20r%5Cleq%20b%20%5Cend%7Bmatrix%7D%5Cright.)

where



[1] Sukumar, Natarajan, David L. Chopp, Nicolas Moës, and Ted Belytschko. "Modeling holes and inclusions by level sets in the extended finite-element method." Computer methods in applied mechanics and engineering 190, no. 46-47 (2001): 6183-6200.