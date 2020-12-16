This test calculates the convergence rates of a Q4 mesh using a manufactured solution in which 

![](https://latex.codecogs.com/svg.latex?u_%7BMS%7D%28x%2Cy%29%20%3D%20x%5E%7B5%7D&plus;xy%5E%7B3%7D-y%5E%7B6%7D)

![img](https://latex.codecogs.com/svg.latex?v_%7BMS%7D%28x%2Cy%29%20%3D%20x%5E%7B5%7D&plus;xy%5E%7B3%7D-y%5E%7B6%7D)

By substituting ![](https://latex.codecogs.com/svg.latex?u_%7BMS%7D%28x%2Cy%29) and ![](https://latex.codecogs.com/svg.latex?v_%7BMS%7D%28x%2Cy%29) into the governing equation and derive the body source terms, we have:

![](https://latex.codecogs.com/svg.latex?%5Cbigtriangledown%5Ccdot%20%5Csigma%20&plus;b%28x%29%3D0)

![](https://latex.codecogs.com/svg.latex?%5Cbigtriangledown%3D%5Cbegin%7Bbmatrix%7D%20%5Cfrac%7B%5Cpartial%20%7D%7B%5Cpartial%20x%7D%20%26%20%5Cfrac%7B%5Cpartial%20%7D%7B%5Cpartial%20y%7D%20%5Cend%7Bbmatrix%7D)

![](https://latex.codecogs.com/svg.latex?%5Csigma%20%3DD%5Cvarepsilon)

![](https://latex.codecogs.com/svg.latex?b_%7Bx%7D%3D%5Cfrac%7B-E%7D%7B1-%5Cnu%20%5E%7B2%7D%7D%2820x%5E%7B3%7D&plus;3%5Cnu%20y%5E%7B2%7D&plus;%5Cfrac%7B%281-%5Cnu%29%7D%7B2%7D%286xy-30y%5E%7B4%7D&plus;3y%5E%7B2%7D%29%29)

![](https://latex.codecogs.com/svg.latex?b_%7By%7D%3D%5Cfrac%7B-E%7D%7B1-%5Cnu%20%5E%7B2%7D%7D%28%5Cfrac%7B%281-%5Cnu%29%7D%7B2%7D%283y%5E%7B2%7D&plus;20x%5E%7B3%7D%29&plus;3%5Cnu%20y%5E%7B2%7D&plus;6xy-30y%5E%7B4%7D%29)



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

![](https://latex.codecogs.com/svg.latex?b_%7Bx%7D%3D%5Cfrac%7B-E%7D%7B1-%5Cnu%20%5E%7B2%7D%7D%2820x%5E%7B3%7D&plus;3%5Cnu%20y%5E%7B2%7D&plus;%5Cfrac%7B%281-%5Cnu%29%7D%7B2%7D%286xy-30y%5E%7B4%7D&plus;3y%5E%7B2%7D%29%29)

![](https://latex.codecogs.com/svg.latex?b_%7By%7D%3D%5Cfrac%7B-E%7D%7B1-%5Cnu%20%5E%7B2%7D%7D%28%5Cfrac%7B%281-%5Cnu%29%7D%7B2%7D%283y%5E%7B2%7D&plus;20x%5E%7B3%7D%29&plus;3%5Cnu%20y%5E%7B2%7D&plus;6xy-30y%5E%7B4%7D%29)

# Boundary conditions

The boundary conditions are ﬁxed at their manufactured solution values on all boundaries (top, bottom, left, and right edges).

# Solution


