## Outline

This tutorial describes how to pre-process, run, and post-process the simulation of a square plate with a circular hole under uniaxial stress. 

* [Pre-requisites](#Pre-requisites)
* [Problem Statement](#Problem-Statement)
* [Mesh Generation](#Mesh-Generation)
    - [Open GMSH](#Open-GMSH)
    - [Create Geometry](#Create-geometry)
    - [Create Mesh](#Create-mesh)
* [Configuration File Setup](#Configuration-File-Setup)
   * [Mesh Properties](#Mesh-Properties)
   * [Material Properties](#Material-Properties)
   * [Boundary Conditions](#Boundary-Conditions)
   * [Computation Control](#Computation-Control)
* [Running the Simulation](#Running-the-Simulation)
* [Visualizing the Results](#Visualizing-the-Results)
    - [Loading the Results](#Loading-the-Results)
    - [Contours](#Contours)
    - [Deformed Configuration](#Deformed-Configuration)
    - [Verification](#Verification)

## Pre-requisites
* Installed Matlab with an active license
* Installed GMSH (Download [here](https://gmsh.info/#Download))
* Installed Paraview (Download [here](https://www.paraview.org/download/))
* Downloaded GCMLab-FEM on the local machine

[^ Back To Top](#Outline)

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
The following steps are outlined below: 

* [Open GMSH](#Open-GMSH)
* [Create Geometry](#Create-geometry)
* [Create Mesh](#Create-mesh)

### Open GMSH

* Under the top navigation, go to **File > New**
* Save the new geometry file as 'Config Files/PlateWithHole.geo'
* Select the OpenCascade geometry kernel

Tips: 

* _Hold the left mouse button and drag to change the orientation of the axes_
* _Hold the right mouse button and drag to pan_

[^ Back To Top](#Mesh-Generation)

### Create geometry

The navigation menu on the left contains commands for editing the geometry, mesh, and solver. We will first work with the geometry commands to generate the model geometry. 

__Define the geometry points__

* Open up the menu items under **Geometry > Elementary entities > Add**
* Select **Point** 
* Using the popup menu, set the X, Y, and Z axes as 0, 0, and 0, respectively. Set the prescribed mesh size at point to 0.5. Click **Add** to add the first point.
* Repeat the process for the following list of points:

    | X | Y | Z |
    |---|---|---|
    | 0.5 | 0 | 0 |
    | 2 | 0 | 0 |
    | 2 | 2 | 0 |
    | 0 | 2 | 0 |
    | 0 | 0.5 | 0 |

*  Click **q** on your keypad to finish adding points.

    [[/User Guide/images/GMSH-points.png]]

Tip: 
_You can manually edit the point coordinates by selecting **Geometry > Edit script** and modifying the text file that contains the geometry information. Once the edits have been made, save the text file, close it, and select **Geometry > Reload** script_

__Define the geometry boundary__ 

* Select **Geometry > Elementary entities > Add > Circle arc** to create the boundary around the center of the domain
* Select the start point as Point 2 (0.5, 0, 0) with your mouse
* Select the center point as Point 1 (0, 0, 0) with your mouse
* Select the end point as Point 6 (0, 0.5, 0) with your mouse
* Click **q** on your keyboard to finish

    Tip: 
    _The ESC key turns the mouse selection ON and OFF. Ensure it is ON to be able to select the points with your mouse._

* Select **Geometry > Elementary entities > Add > Line** to create the remaining boundaries around the domain
* Select the start point as Point 2 (0.5, 0, 0) with your mouse
* Select the end point as Point 3 (2, 0, 0) with your mouse
* Repeat the two steps above with the following start and end points:

    | Start | End | 
    | --- | --- |
    | Point 3 (2, 0, 0) | Point 4 (2, 2, 0) |
    |Point 4 (2, 2, 0) | Point 5 (0, 2, 0)|
    |Point 5 (0, 2, 0) | Point 6 (0, 0.5, 0)|

* Click **q** to finish adding lines

__Delete construction point__

* Select **Geometry > Elementary entities > Delete**
* Select Point 1 (0, 0, 0)
* Click **e** to end selection and click **q** to finish adding curves

    [[/User Guide/images/GMSH-boundary.png]]

__Define the domain surface__

* Select **Geometry > Elementary entities > Add > Plane surface**
* Select the boundary of the domain
* Click **e** to end selection and click **q** to finish adding curves

[^ Back To Top](#Mesh-Generation)

### Generate mesh

__Define the number of elements along the boundary of the domain__

* Select **Mesh > Define > Transfinite > Curve**
* Set the Number of Points to 20, and leave the default Type and Parameter
* Select all boundary edges of the domain with your mouse
* Click **e** to end selection and click **q** to finish adding curves

__Generate mesh__

* Select **Mesh > 2D** to create the mesh

    _Note that the element type is triangular by default_

    [[/User Guide/images/GMSH-mesh.png]]

__Export mesh file__

* In the top navigation, select **File > Export**
* Save the file as 'Config Files\PlateWithHole.msh'
* Select the type 'Mesh - Gmsh MSH (*.msh)'
* Click **Save**
* Select the 'Version 2 ASCII' format
* Leave all check boxes unticked
* Click **Ok** to export mesh

[^ Back To Top](#Outline)

## Configuration File Setup

A new configuration file is created to define this problem.

* Make a copy of 'Config Files\MasterConfigFile.m' and save the file as 'Config Files\PlateWithHole.m'.
* Modify the function header so that it reads

```matlab
function [Mesh, Material, BC, Control] = PlateWithHole(config_dir, progress_on)
```

The remainder of the Configuration file consists of: 

* [Mesh Properties](#Mesh-Properties)
* [Material Properties](#Material-Properties)
* [Boundary Conditions](#Boundary-Conditions)
* [Computation Controls](#Computation-Controls)

[^ Back To Top](#Outline)

### Mesh Properties

The mesh is contained in the `Mesh` structure in the program. 
Define the mesh properties as specified below: 

```matlab
%% Mesh Properties
    MeshType = 'GMSH';        
    meshFileName = 'PlateWithHole.msh';
    nsd = 2;
    Mesh = BuildMesh_GMSH(meshFileName, nsd, config_dir, progress_on);            
```

This tells the program that the mesh is imported from the GMSH mesh file PlateWithHole.msh and that the simulation has two dimensions. 
The program thenruns the mesh generation algorithm *BuildMesh_GMSH* which stores the generated mesh in the `Mesh` structure.

[^ Back To Top](#Configuration-File-Setup)

### Material Properties

The physical properties are stored in the `Material` structure.
For this problem, we set the mechanical properties of steel given in the table below: 

| Property | Units | Keyword | Value | 
| --- | --- | --- | --- | 
| Young's modulus | Pa | E | 2 x 10<sup>11</sup> | 
| Poisson's ratio | - | nu | 0.3 | 

The plate is assumed to follow plane stress conditions and the plate has a unit thickness. 
The code used to define the material properties in the config file is: 

```matlab
%% Material Properties
    Material.E = @(x) 2e11;   
    Material.nu = @(x) 0.3;
    Material.Dtype = 'PlaneStress'; 
    Material.t = @(x) 1;
```

[^ Back To Top](#Configuration-File-Setup)

### Boundary Conditions

Boundary conditions are stored in the `BC` structure.

First, symmetry conditions are applied to the left and bottom edges by setting the horizontal displacements on the left edge and the vertical displacements on the bottom edge to zero. 
The *BuildMesh_GMSH* function has already defined some DOF sets that we can use to set up the boundary conditions. `Mesh.left_dofx` is a vector containing the horizontal degrees of freedom on the left edge of the domain. Similarly, `Mesh.bottom_dofy` is a vector containing the vertical degrees of freedom on the bottom edge of the domain. 
The code to specify the Dirichlet boundary conditions is: 

```matlab
%% Boundary Conditions
    % Dirichlet boundary conditions (essential)
        BC.fix_disp_dof = [Mesh.left_dofx; Mesh.bottom_dofy];
        BC.fix_disp_value = zeros(length(BC.fix_disp_dof),1);  
```

Next, tractions are applied to the right edge of the domain to represent the uniaxial tensile load of 10 kPa on the plate. 
Again, we take advantage of the pre-defined set `Mesh.right_nodes` to specify the nodes on the right edge along which the traction load is applied.
The code for defining the forces on the right edge is given below:

```matlab
    % Neumann BC
        % uniform tensile stress applied to right edge
        t = 10e3;                               
        % length of right edge
        H = max(Mesh.x(:,2));                   
        % number of tributary lengths along the edge
        num_h = length(Mesh.right_nodes) - 1;   
        % load applied to each node 
        Fnode = t*H/num_h;
        
        % find the nodes in the top right and bottom right corners
        toprightnode = find(Mesh.x(Mesh.right_nodes,2) == max(Mesh.x(:,2)));
        botrightnode = find(Mesh.x(Mesh.right_nodes,2) == min(Mesh.x(:,2)));
        cornernodes = [toprightnode, botrightnode];

        BC.traction_force_node = Mesh.right_nodes;
        BC.traction_force_value = [Fnode*ones(size(Mesh.right_nodes)),... 
                                    zeros(size(Mesh.right_nodes))];
        BC.traction_force_value(cornernodes,1) = Fnode/2;
```

[^ Back To Top](#Configuration-File-Setup)

### Computation Controls

Other controls used for the simulation are set in the `Control` structure.
The controls defined include the number of quadratures used in the integration, the stress recovery method used, and the linear solver type used. The code for the controls is given below:

```matlab
%% Computation controls
    Control.qo = 2;                         % number of quadrature points
    Control.stress_calc = 'L2projection';   % stress recovery method
    Control.LinearSolver = 'LinearSolver1'; 
```

[^ Back To Top](#Outline)

## Running the Simulation

To run the simulation, first modify RunSim.m. 
The `DirFolder` variable should be set to the directory in which the configuration file is stored. 
The `FileList` variable should be set to the name of the configuration file.
Define the directory where the output will be stored in the `VTKFolder` variable and turn on output of VTK files and progress indicators by setting `plot2vtk` and `progress_on` variables to 1.

```matlab
%% Input
    DirFolder = 'Config Files';
    FileList = 'PlateWithHole';
    VTKFolder ='C:\Users\USERNAME\Documents\Matlab Results\';    
    plot2vtk = 1;
    progress_on = 1;
```

Run the function RunSim.m to run the simulation. 

[^ Back To Top](#Outline)

## Visualizing the Results

Once the simulation is complete, a VTK file containing the results will be exported to the directory defined in the variable `VTKFolder` in RunSim.m.
The tutorial will guide you through the following steps: 

* [Loading the Results](#Loading-the-Results)
* [Contours](#Contours)
* [Deformed Configuration](#Deformed-Configuration)
* [Verification](#Verification)

[^ Back To Top](#Outline)

### Loading the Results
* Open Paraview
* In the top navigation, select **File > Open**
* Select the VTK file from the directory: C:\Users\USERNAME\Documents\Matlab Results\Config Files\PlateWithHole\PlateWithHole.vtk
* Select **Ok** to load the file

Paraview has various toolbars. The Pipeline Browser, Properties, and Information toolbars are displayed by default on the left-hand side of the application screen.
The Pipeline Browser shows the VTK file that has been opened. 
In the Properties toolbar, select **Apply** to load the data into Paraview.

[[/User Guide/images/Paraview-apply.png]]

[^ Back To Top](#Visualizing-the-Results)

### Contours

The different data fields can be selected from the Active Variables toolbar located near the top of the application. Change the variable to **Sxx** to view the horizontal stress contours on the domain. 

[[/User Guide/images/Paraview-variables.png]]

[[/User Guide/images/Paraview-sxx.png]]

The mesh can be viewed by changing the domain representation to _Surface with Edges_ in the Representation toolbar. This toolbar is located next to the Active Variables toolbar by default.
The results show the mesh on the initial undeformed configuration.

[[/User Guide/images/Paraview-representation.png]]

[[/User Guide/images/Paraview-mesh.png]]

Explore different contour variables and representation views to get acquainted with these settings.
Note that vector fields can display the different components or the magnitude separately.

[^ Back To Top](#Visualizing-the-Results)

### Deformed configuration

* In the representation toolbar, set the view to _Wireframe_
* In the Active Variables toolbar, set the contour variable to _Solid Color_ to remove the contour

[[/User Guide/images/Paraview-wireframe-toolbar.png]]
[[/User Guide/images/Paraview-wireframe.png]]

* In the top navigation, select **Filters > Common > Warp By Vector**. This tool can also be found in the Common toolbar with the icon:
[[/User Guide/images/Paraview-warpbyvector.png]].
This tool will create a new object, or Pipeline, that is visible in the Pipeline browser. The new object is by default called WarpByVector1
* In the Properties toolbox, under the _Properties_ header, select the Vector **U** and a Scale Factor of 1e6.
* Select **Apply** to load the object
* Change the contour variable to **U** in the Active Variables toolbar to view the displacement contours
* In the Pipeline Browser, you will notice that the WarpByVector1 object is visible (open eye) and the initial object PlateWithHole.vtk is not visible (closed eye). Click on the eye next to the PlateWithHole.vtk object to make it visible. Now both objects should be rendered, showing the deformed and underformed states like the image below:

[[/User Guide/images/Paraview-U.png]]

[^ Back To Top](#Visualizing-the-Results)

### Verification

**Calculate the analytical stress at each mesh point**

* In the top navigation, select **Filters > Common > Calculator**. This tool can also be found in the Common toolbar with the icon: [[/User Guide/images/Paraview-calculator.png]]. This tool will create a new object, called Calculator1, visible in the Pipeline Browser.
* In the Properties toolbox, under the _Properties_ header, change the Results Array Name to **Sxx_analytical**
* Add the following calculation in the calculation box: 
    `10e3*(1+0.5^2/2/coordsY^2 + 3*0.5^3/2/coordsY^4)`
    [[/User Guide/images/Paraview-sxxcalc.png]]    
* Select **Apply**. The Calculator1 object will now have the same fields as the PlateWithHole.vtk object in addition to the field **Sxx_analytical**
* With the Calculator1 object highlighted, select the Calculator tool again to add another object (Calculator2). The Result Array Name for the new field is **Syy_analytical** and the calculation is: 
    `10e3*(3*0.5^2/2/coordsY^2 + 3*0.5^3/2/coordsY^4)`
* Select **Apply** 

**Plot the analytical and numerical solutions**

* With the Calculator2 object highlighted in the Pipeline Browser, select **Filters > Data Analysis > Plot Over Line** from the top navigation. This will create a new object called PlotOverLine1 in the Pipeline Browser
* In the Properties toolbar, under the _Properties_ header, select the following points for the line: 
    | Point | X | Y | Z |
    | --- | --- | --- | --- |
    | Point1 | 0 | 0.5 | 0 | 
    | Point2 | 0 | 2 | 0 | 
* Select **Apply** in the Properties toolbar to load the new object. Since the object is a line plot, it will automatically create a new View tab
* In the Properties toolbar, under the _Display_ header, toggle the checkbox for _Use Index For XAxis_ so that it is unchecked. Then select Points_Y from the drop-down menu for _X Array Name_. 
* The _Series Parameters_ header contains a table of all possible fields to display in the vertical axis of the plot. Deselect all variables to reset the plot and select only the following variables: Sxx and Sxx_analytical.
* Explore the options under the _View_ header in the Properties toolbar to modify the plot labels
    Tip: _Selecting the gear icon in the Properties toolbar toggles the advanced settings_
    [[/User Guide/images/Paraview-advanced.png]]
* To export the plot, select **File > Export Scene...** from the top navigation. This tool will allow you to export the plot in a variety of formats, including PDF, EPF, and SVG. A sample plot is shown below:

    [[/User Guide/images/Paraview-plot.png]]

* Repeat the same steps to plot Syy and Syy_analytical

[^ Back To Top](#Outline)

## Exercises

1. Increase the mesh resolution
2. Introduce mesh grading
3. Change the plate size

## References

https://www.openfoam.com/documentation/tutorial-guide/tutorialse9.php