_IN PROGRESS_

## Outline

This tutorial describes how to pre-process, run, and post-process the simulation of a square plate with a circular hole under uniaxial stress. 

* [Pre-requisites](#Pre-requisites)
* [Problem Statement](#Problem-Statement)
* [Mesh Generation](#Mesh-Generation)
* [Configuration File Setup](#Configuration-File-Setup)
   * [Mesh Properties](#Mesh-Properties)
   * [Material Properties](#Material-Properties)
   * [Boundary Conditions](#Boundary-Conditions)
   * [Computation Control](#Computation-Control)
* [Running the Simulation](#Running-the-Simulation)
* [Visualizing the Results](#Visualizing-the-Results)

## Pre-requisites
* Installed Matlab with an active license
* Installed GMSH
* Installed Paraview
* Downloaded GCMLab-FEM on the local machine

## Problem Statement

The solid deformation of a square plate is simulated in this tutorial. 
The plate has side lengths of 4 m, and contains a circular hole in its center of radius _R_ = 0.5 m. This problem has two symmetry planes along the horizontal and vertical axis. As such, only a quarter of the domain is used in the simulation, shown by the shaded area in the figure below.

[[/User Guide/images/plate-w-hole-schematic.svg]]

A two-dimensional approximation is used for this problem, which is valid since the load is applied along the plane of the plate. 
Plane stress conditions are assumed since the thickness of the plate is assumed to be much smaller than the other plate dimensions.

Kirsch's solution for stresses around a hole for an infinite plate under uniaxial tension can be used to verify the solution. The full set of equations can be found [here](https://www.fracturemechanics.org/hole.html).
Along the vertical axis of symmetry, the analytical solution for the horizontal stress is given as

><img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\sigma_{xx}\Big\rvert_{x=0}&space;=&space;\bar{t}&space;\left(1&space;&plus;&space;\dfrac{R^2}{2y^2}&space;&plus;&space;\dfrac{3R^4}{2y^4}&space;\right&space;),&space;\:&space;|y|&space;\geq&space;R"/>

The analytical solution for the vertical stress along the vertical axis of symmetry is

><img src="https://latex.codecogs.com/svg.latex?\inline&space;\fn_cm&space;\sigma_{yy}\Big\rvert_{x=0}&space;=&space;\bar{t}&space;\left(\dfrac{3R^2}{2y^2}&space;&plus;&space;\dfrac{3R^4}{2y^4}&space;\right&space;),&space;\:&space;|y|&space;\geq&space;R"/>

The simulation results will be compared with this analytical solution. 

[^ Back To Top](#Outline)

## Mesh Generation

The mesh is generated using the GMSH software. 

Open GMSH. 

Create geometry. 

Modify the geometry file. 

Generate mesh. 

Export mesh file as 'Config Files\PlateWithHole.msh'.

[^ Back To Top](#Outline)

## Configuration File Setup

A new configuration file is created for this problem.
Make a copy of 'Config Files\MasterConfigFile.m' and save the file as 'Config Files\PlateWithHole.m'.
Modify the function header so that it reads

```matlab
function [Mesh, Material, BC, Control] = PlateWithHole(config_dir, progress_on)
```

[^ Back To Top](#Outline)

### Mesh Properties

```matlab
%% Mesh Properties
    MeshType = 'GMSH';        
    meshFileName = 'PlateWithHole.msh';
    nsd = 2;
    Mesh = BuildMesh_GMSH(meshFileName, nsd, config_dir, progress_on);            
```

[^ Back To Top](#Outline)

### Material Properties

```matlab
%% Material Properties
    Material.E = @(x) 2e11;   
    Material.Dtype = 'PlaneStress'; 
    Material.t = @(x) 1;
    Material.nu = @(x) 0.3;
```

[^ Back To Top](#Outline)

### Boundary Conditions

Symmetry conditions on the left and bottom edges.

```matlab
%% Boundary Conditions
    % Dirichlet boundary conditions (essential)
        BC.fix_disp_dof = [Mesh.left_dofx; Mesh.bottom_dofy];
        BC.fix_disp_value = zeros(length(BC.fix_disp_dof),1);  
```

Applied traction on the right edge.

```matlab
    % Neumann BC
        BC.traction_force_node = Mesh.right_nodes;  
        t = 10e3; % uniform tensile stress applied to right edge
        Fnode = t*max(Mesh.x(:,2))/(length(BC.traction_force_node) - 1);
        BC.traction_force_value = Fnode*[ones(size(BC.traction_force_node)), zeros(size(BC.traction_force_node))];
        
        % find the nodes in the top right and bottom right corners
        toprightnode = find(Mesh.x(BC.traction_force_node,2) == max(Mesh.x(:,2)));
        botrightnode = find(Mesh.x(BC.traction_force_node,2) == min(Mesh.x(:,2)));
        
        BC.traction_force_value(toprightnode,1) = BC.traction_force_value(toprightnode,1)/2;
        BC.traction_force_value(botrightnode,1) = BC.traction_force_value(botrightnode,1)/2;
```

[^ Back To Top](#Outline)

### Computation Controls

```matlab
%% Computation controls
    Control.qo = 2;
    Control.stress_calc = 'L2projection';
    Control.LinearSolver = 'LinearSolver1'; 
```

[^ Back To Top](#Outline)

## Running the Simulation

Modify RunSim.m

```matlab
%% Input
    DirFolder = 'Config Files';
    FileList = 'PlateWithHole';
    VTKFolder ='C:\Users\USERNAME\Documents\Matlab Results\';    
    plot2vtk = 1;
    progress_on = 1;
```

[^ Back To Top](#Outline)

## Visualizing the Results

Open Paraview. 

Open File. 

Show mesh.

Check residuals in the domain. 

Check the stresses in the domain (zone of high tensile stress).

Show deformed mesh by warping mesh by the displacement vector.

[^ Back To Top](#Outline)

## References

https://www.openfoam.com/documentation/tutorial-guide/tutorialse9.php