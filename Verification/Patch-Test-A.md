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
Displacement prescribed on all degrees of freedom based on nodal position (x, y).

Horizontal displacement: 0.002x

Vertical displacement: -0.0006y

# Solution
The displacements are prescribed so as to establish tensile stress (2 Pa) in the horizontal direction of the domain. 
The total horizontal reaction force on the two vertical edges is 2 N on either edge. 
There is no vertical reaction force component.
The stress in the horizontal direction is 2 Pa and there is no stress in the vertical direction and no shear stress.
Similarly, there is a strain of 0.002 m/m in the horizontal direction, a vertical strain of -0.0006 m/m, and no shear strain.

| Node | x (m)  | y (m)  | Force X (N) | Force Y (N) |
| ---- | ------ | ------ | ----------- | ----------- |
| 1    | 0      | 0      | -0.5        | 0           |
| 2    | 1      | 0      | 0.5         | 0           |
| 3    | 1      | 1      | 0.5         | 0           |
| 4    | 0      | 1      | -0.5        | 0           |
| 5    | 0.5    | 0      | 0           | 0           |
| 6    | 1      | 0.5    | 1           | 0           |
| 7    | 0.5    | 1      | 0           | 0           |
| 8    | 0      | 0.5    | -1          | 0           |
| 9    | 0.4433 | 0.4146 | 0           | 0           |
| 10   | 0.5750 | 0.7599 | 0           | 0           |
| 11   | 0.3684 | 0.7126 | 0           | 0           |

