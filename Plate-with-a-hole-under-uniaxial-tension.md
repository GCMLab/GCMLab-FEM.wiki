Outline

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

*Add problem schematic*

## Mesh Generation
The mesh is generated using GMSH software.
Save mesh file as 'Config Files\PlateWithHole.msh'

## Configuration File Setup
A new configuration file is created for this problem.
Make a copy of 'Config Files\MasterConfigFile.m' and save the file as 'Config Files\PlateWithHole.m'.
Modify the function header so that it reads

```matlab
function [Mesh, Material, BC, Control] = PlateWithHole(config_dir, progress_on)
```

### Mesh Properties

```matlab
%% Mesh Properties
    MeshType = 'GMSH';        
    meshFileName = 'PlateWithHole.msh';
    nsd = 2;
    Mesh = BuildMesh_GMSH(meshFileName, nsd, config_dir, progress_on);            
```

### Material Properties

```matlab
%% Material Properties
    Material.E = @(x) 2e11;   
    Material.Dtype = 'PlaneStress'; 
    Material.t = @(x) 1;
    Material.nu = @(x) 0.3;
```

### Boundary Conditions

Symmetry conditions on the left and bottom edges.

Applied traction on the right edge.

```matlab
%% Boundary Conditions
    % Dirichlet boundary conditions (essential)
    % -----------------------------------------------------------------
        % column vector of prescribed displacement dof  
        BC.fix_disp_dof = [Mesh.left_dofx; Mesh.bottom_dofy];

        % prescribed displacement for each dof [u1; u2; ...] [m]
        BC.fix_disp_value = zeros(length(BC.fix_disp_dof),1);  

    %% Neumann BC
    % -----------------------------------------------------------------
        % column vector of prescribed traction nodes 
        BC.traction_force_node = Mesh.right_nodes;  

        % prescribed traction [t1x t1y;t2x t2y;...] [N]
        t = 10e3; % uniform tensile stress applied to right edge
        Fnode = t*max(Mesh.x(:,2))/(length(BC.traction_force_node) - 1);
        BC.traction_force_value = Fnode*[ones(size(BC.traction_force_node)), zeros(size(BC.traction_force_node))];
        
        % find the nodes in the top right and bottom right corners
        toprightnode = find(Mesh.x(BC.traction_force_node,2) == max(Mesh.x(:,2)));
        botrightnode = find(Mesh.x(BC.traction_force_node,2) == min(Mesh.x(:,2)));
        
        BC.traction_force_value(toprightnode,1) = BC.traction_force_value(toprightnode,1)/2;
        BC.traction_force_value(botrightnode,1) = BC.traction_force_value(botrightnode,1)/2;
```

### Computation Controls

```matlab
%% Computation controls
    Control.qo = 2;
    Control.stress_calc = 'L2projection';
    Control.LinearSolver = 'LinearSolver1'; 
```

## Running the Simulation

## Visualizing the Results