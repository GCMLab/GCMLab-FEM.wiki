This patch test applies constant tensile stress to a domain. 

# Geometry and Mesh
[[/Verification/images/PatchTestADomain.jpg]] 

Six Q4 elements used.

# Material properties
| Parameter | Value |
| --- | --- |
| Young's Modulus | 1 kPa |
| Poisson's ratio | 0.3   |

Plane stress conditions applied

# Applied loads
N/A

# Boundary conditions

Nodes 1-8 are restrained with their displacements according to the exact solution:

Horizontal displacement: 0.002x

Vertical displacement: -0.0006y

# Solution

The displacements are prescribed on the degrees of freedom related to the nodes 1-8 so as to establish tensile stress (2 Pa) in the horizontal direction of the domain.

The total horizontal reaction force on the two vertical edges is 2 N on either edge.

There is no vertical reaction force component.

The stress in the horizontal direction is 2 Pa and there is no stress in the vertical direction and no shear stress. Similarly, there is a strain of 0.002 m/m in the horizontal direction, a vertical strain of -0.0006 m/m, and no shear strain.

Displacements are computed at the nodes 9-11, and as expected, the exact displacements shown in the below table are produced at these nodes.

| Node | x (m)  | y (m)  | Computed Displacement in x direction (u) | Computed Displacement in y direction (v) | Exact solution (u) | Exact Solution (v) | Force X (N) | Force Y (N) |
| ---- | ------ | ------ | ---------------------------------------- | ---------------------------------------- | ------------------ | ------------------ | ----------- | ----------- |
| 1    | 0      | 0      | 0                                        | 0                                        | 0                  | 0                  | -0.5        | 0           |
| 2    | 1      | 0      | 0.002                                    | 0                                        | 0.002              | 0                  | 0.5         | 0           |
| 3    | 1      | 1      | 0.002                                    | -0.0006                                  | 0.002              | -0.0006            | 0.5         | 0           |
| 4    | 0      | 1      | 0                                        | -0.0006                                  | 0                  | -0.0006            | -0.5        | 0           |
| 5    | 0.5    | 0      | 0.001                                    | 0                                        | 0.001              | 0                  | 0           | 0           |
| 6    | 1      | 0.5    | 0.002                                    | -0.0003                                  | 0.002              | -0.0003            | 1           | 0           |
| 7    | 0.5    | 1      | 0.001                                    | -0.0006                                  | 0.001              | -0.0006            | 0           | 0           |
| 8    | 0      | 0.5    | 0                                        | -0.0003                                  | 0                  | -0.0003            | -1          | 0           |
| 9    | 0.4433 | 0.4146 | 0.0008866                                | -0.000248762                             | 0.0008866          | -0.000248762       | 0           | 0           |
| 10   | 0.5750 | 0.7599 | 0.0011500                                | -0.000455948                             | 0.0011500          | -0.000455948       | 0           | 0           |
| 11   | 0.3684 | 0.7126 | 0.00073691                               | -0.000427580                             | 0.00073691         | -0.000427580       | 0           | 0           |