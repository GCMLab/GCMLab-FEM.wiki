This patch test applies constant tensile stress to a domain. 

# Geometry and Mesh
[[/Verification/images/PatchTestADomain.jpg]] 

Six Q4 elements used.

# Material properties
| Parameter | Symbol | Value |
| --- | --- | --- |
| Young's Modulus | $E$ |2540 kPa |
| Poisson's Ratio | $t$ | 0.3   |
| Applied Traction | $\nu$ |3.495 kPa |

Plane stress conditions applied

# Applied loads
N/A

# Boundary conditions
Displacement prescribed on all degrees of freedom based on nodal position (x, y).

Horizontal displacement: $(1 - \nu) \frac{t}{E} x$

Vertical displacement: $(1 - \nu) \frac{t}{E} y$

# Solution
The displacements are prescribed so as to establish tensile stress $t$ in both directions of the domain. 
The total horizontal reaction force is 8.0385 N/m.
The total vertical reaction force is 5.06775 N/m. 
The stress components are $ \sigma_{xx} = \sigma_{yy} = 3.495$ kPa and $\sigma_{xy} = 0$.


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

