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

![](https://latex.codecogs.com/gif.latex?%5Calpha%20%3D%5Cfrac%7B%5Cleft%20%28%20%5Clambda%20_%7B1%7D&plus;%5Cmu%20_%7B1%7D&plus;%5Cmu%20_%7B2%7D%20%5Cright%20%29b%5E%7B2%7D%7D%7B%5Cleft%20%28%5Cmu%20_%7B2%7D&plus;%5Clambda%20_%7B2%7D%20%5Cright%20%29a%5E%7B2%7D&plus;%5Cleft%20%28%5Cmu%20_%7B1%7D&plus;%5Clambda%20_%7B1%7D%20%5Cright%20%29%28b%5E%7B2%7D-a%5E%7B2%7D%29&plus;%5Cmu%20_%7B2%7Db%5E%7B2%7D%7D)

The FEM model is solved by a fine mesh. Then, FEM solution (![](https://latex.codecogs.com/gif.latex?%5Cvarepsilon%20_%7Bxx%7D)) is compared with analytical solution.

As you can see, there is a good agreement between FEM result and analytical one.

| <img src="https://user-images.githubusercontent.com/71441835/215916970-9d14f2f8-16e7-4ef7-a133-16bab500240c.png" width="350" height="350"> | <img src="https://user-images.githubusercontent.com/71441835/216068100-09bf0ccb-3d17-41f4-8d22-15dce82c72f1.png" width="420" height="350"> |
| --- | --- |

Note: In current version of FEM code, we have replaced this fine mesh with the coarse one. In the below figure, the coarse mesh is depicted.

<img src="https://user-images.githubusercontent.com/71441835/216069648-675fda52-9fba-413d-b6f3-117a0e9667bd.png" width="350" height="350">

[1] Sukumar, Natarajan, David L. Chopp, Nicolas Moës, and Ted Belytschko. "Modeling holes and inclusions by level sets in the extended finite-element method." Computer methods in applied mechanics and engineering 190, no. 46-47 (2001): 6183-6200.