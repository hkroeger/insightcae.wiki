#**CFD INSIGHT MODULE: FLOODING**

The CFD **Flooding** module, an add-on product to the InsightCAE framework defines and solves the flooding for (ship)compartments and containers for investigating fluid flow, fill up time as well as resulting forces and moments in conjunction with other physical phenomena.

The CFD **Flooding** module provides the easy setup with a minimum of input of parameters and leads through the automated simulation process of

- transient,
- incompressible two phase and
- turbulent flow

The capabilities are implemented through structured flow interfaces to define, solve and analyze time-dependent (transient) flooding problems in 3D. Silentdynamics provides best practice, robust and stable simulation parameters using OpenFOAM in the background. Meshing, solving and post-processing is automated. As result, the user get a PDF report including all (user)defined results.

**Getting Started**

Start the workbench through


    $ workbench

and open a new analysis selecting the flooding module

![test](Flooding_start_Insight_Workbench.png "Select of Analysis module ")

The Input InsightCAE GUI will be displayed:

![Start Workbench GUI](Flooding_start_Insight_Workbench_GUI.png)

The needed simulation parameters are displayed at the right side of GUI. The user need to specify the yellow highlighted entries at least. 
***
####Section: *Fluid*
Present Parameters:

 **Parameter**   |**Description**
  ------------------------|:-----------------------------
nu | Kinematic viscosity
rho| Density
turbulenceModel| Turbulence model

The filling fluid parameters defined in the *fluid* section. As default the parameters of water are set. Note: Initial air is inside the geometry (not to be changed). An appropriate turbulence model must be specified.



***
####Section: *Geometry*
PresentParameters:

 **Parameter**   |**Description**
  ------------------------|:-----------------------------
PIM| Point inside flooding volume. Coordinates in geometry CS.
geomtreyFile|CAD input (STL)
inletName|Name of inlet patch in STL file. patchXX in case of binary STL file.
outletName| Name of inlet patch in STL file. patchXX in case of binary STL file.
outlet_submerged| Whether the outlet is submerged below the water surface (true) or connected to the atmosphere, e.g. by an air-filled pipe (false)

The Point-In-Mesh(PIM) have to be specified inside the domain for meshing parameter. Loading the *geometry* could be done by a singleSTL file or multipleSTL files. 
If *singleSTL* is selected, the STL file must contain regions specifying the inlet and outlet part. The name of inlet *inletName*   and name of the outlet *outletName* must be defined. Entry *outlet_submerged* needs to be set as true or false whether the outlet is submerged below the water surface (true) or connected to the atmosphere, e.g. by an air-filled pipe (false).

For *mulipleSTL* the STL files need to defined separately. Click on *+Add new* button to add the number of present stl files. Each STL file as a single array with the extended parameters:


  **Parameter for multipleSTL**   |**Description**
  ------------------------|:-----------------------------
  extract_features                | Whether to extract the feature edges from this geometry for meshing
  geometryfile                     | STL file with geometry
name | Name of patch in CFD model which will be generated from this file. Must be unique
override_refinement_level | none/refinement 
|  lm - Minimum refinement level on this geometry. This overrides the global settings 
 |  lx - Maximum refinement level on this geometry. This overrides the global settings.
 patch_type | role of this patch in CFD model (inlet/outlet/wall)
| frictionless_wall - Whether to set slip wall treatment for this geometry. Will be ignored, if this is not a wall.
| include_in_forces - Whether to include the patch in force integration
 unit | Unit of coordinates in file

####Section *mesh*
PresentParameters:

 **Parameter**   |**Description**
  ------------------------|:-----------------------------
linkmesh| If not empty, the mesh will not be generated, but a symbolic link to the polyMesh folder of the specified OpenFOAM case will be created.
lm|Minimum refinement level on geometry.
lx| Maximum refinement level on geometry and refinement level at feature curves.
ndiag|number of cells across geometry bounding box diagonal in template mesh
nlayers|Number of prism layers

For the meshing process an intial mesh which is created with the given dimension from the input stl file(s). The parameter *ndiag* defines the number of cells across the diagional line of the overall dimension. Using the parameters *lm* and *lx* the mesh could be locally at the boundaries refined whereas the parameter *ndiag* controls the global mesh size.


####Section *operation*
PresentParameters:

 **Parameter**   |  **Description**
  ------------------------|:-----------------------------
draught | [m] draught for which the simulation will be performed. The geometry is expected to be in a coordinate system with z=0 at the keel. The final grid will be shifted vertically by this value to meet z=0 at the free surface.
init_inlet | initialize water volume fraction in cells next to inlet
init_volume | initialize water volume fraction inside box
|fillbox_max - maximum coordinates corner of fill box. Coordinates in geometry CS
|fillbox_min -  maximum coordinates corner of fill box. Coordinates in geometry CS.


####Section *run*

 **Parameter**   |  **Description**
  ------------------------|:-----------------------------
OFEname| (OFesi1806) Identifier of the OpenFOAM installation, that shall be used
evaluateonly | Whether to skip solver run and do only the evaluation
expected_flooding_time | [s] Expected time for flooding simulation.
machine | Machine or queue, where the external commands are executed on. Defaults to 'localhost', if left empty.
mapFrom | Map solution from specified case, if not empty. potentialinit is skipped if specified.


CFD simulations are said to be expensive and complicated. We are working to change that using our Software InsightCAE. The developed software specifically supports the automation of simulations with open source software to save licence costs and to enable specified workflows. InsightCAE also includes other tools that are useful in the development of automatic workflows (e.g. OpenFOAM Case Builder) or for parametric geometry creation and editing (the script-based CAD program ISCAD).
In this example, the same simple external aerodynamics problem for a Volkswagen Touran as in [the previous example](Enhancing-OpenFOAM-with-InsightCAE) is solved: the result will be the drag forces on some object exposed to a wind speed. This tutorial can be found as an online [video](https://www.youtube.com/watch?v=l9ZMej291UQ)
The object could be any geometry for external flows like a vehicle or a building or something else. We have chosen the object below (downloaded from here: [https://www.silentdynamics.de/touran.stl](https://www.silentdynamics.de/touran.stl). The object can either be a triangulated mesh (STL) or a STEP file. These formats can be exported from almost every CAD software.
The preview in paraview looks like:
![Touran Geometry Bounding Box](touran_bb.png)

First, start the workbench and create a new analysis of type **"Numerical Wind Tunnel"**. 
This analysis conducts a simulation of the flow around an object positioned on the ground. The flow is incompressible and isothermal. The object is automatically centered and can optionally be reoriented.

The workbench parameter form is shown below:

![InsightCAE Workbench Numerical Wind Tunnel](Workbench-NumericalWindTunnel_touran_load.png)

The available parameters are listed in the tree widget on the left. Once a parameter is selected, its description and the edit controls are shown in the area right of the parameter tree. On the right side, there is 3D window with a graphical preview of the analysis features. On the very right, all graphical elements are listed and can be hidden or shown by clicking in the associated checkbox.

The parameters highlighted by yellow background need to be revised for each case. The parameters in gray can usually be left at their default values. The others are preset such that:

 * the medium is air,
 * a reasonably universal turbulence model is selected,
 * the most up-to-date OpenFOAM version is selected,
 * the domain size is reasonable,
 * the mesh is rather coarse.
 
 For the current analysis, we need to set the following parameters:
 
 * *geometry/objectfile*: select the proper geometry file ("elephant_with_Howdah.stl")
 * *geometry/upwarddir*: enter a vector, which is pointing upward in the coordinate system of the object
 * *geometry/forwarddir*: enter a vector, which is pointing forward in the coordinate system of the object
 * *operation/v*: set the inflow speed
 
It is most  important to find parameters for a decent mesh in the following. Commonly, this requires some iterations: the usual practice is to start with the analysis and to review the mesh as soon as it is created. To start the ParaView viewer in the analysis directory, click on the "ParaView" button on the right. If the mesh is too coarse or too large or the geometric details not sufficiently resolved, then the process is cancelled ("Kill" button), the created files are removed ("Clean" button), the parameters adapted and the next iteration may start.

The most important parameters for mesh quality are

* *mesh/nax*: the number of cells in the template mesh along the diagonal of the objects boundary box
* *mesh/lmsurf*: the minimum refinement level on the object's surface
* *mesh/lxsurf*: the maximum refinement level on the object's surface

If more elaborate control of the mesh resolution is required, local refinement zones may be added to the array *mesh/refinementZones*. Also, for objects with longitudinal symmetry, only half of the model can be analyzed with a symmetry BC at the center plane. Set the switch *mesh/longitudinalSymmetry* for this.

If all parameters are set. I start the simulation by clicking on the "Run" button in the upper right corner.
The GUI switches to the tab "Run" and the progress is displayed in the log window and, as soon as the solver has started, the residuals, forces and so on are also displayed graphically:

![InsightCAE Workbench Numerical Wind Tunnel: Run](Workbench-NumericalWindTunnel_touran_run.png)

Then the flow solver starts. While the flow solver is running, the most important parameters that CFD specialists are usually interested in are displayed online in various diagrams. These include residuals and continuity errors, both of which should be as small as possible, and the forces and moments that will eventually become stationary and should no longer change.
The simulation runs for 1000 iterations. If one determines beforehand that forces and moments have become stationary, one can force by clicking on the button "Write+Stop" that output is written immediately and the solver stops afterwards and starts the evaluation.
By clicking on the button "Write now", a signal file is created in the case directory, which is recognized by the OpenFOAM solver and leads to immediate output of the current time step. This is useful, if Paraview is running with the current case loaded and an update is demanded.

Analogously, by hitting the button "Write+Stop", immediate output is triggered but the solver is gracefully stopped immediately. This is useful, if you recognize that the solver has converged and you do not want to wait any longer.

Once the solver has finished, the evaluation is run. A number of figures and renderings are created and displayed in the "Output" tab:

![InsightCAE Workbench Numerical Wind Tunnel: Output](Workbench-NumericalWindTunnel_touran_output_workbench.png)

The displayed so-called result elements, can be compiled into a PDF-Report by selecting "Results > Create report..." in the menu. You can either create a TEX file or a PDF file. In the same directory as the report, a directory "report_data_[input filename]" is created. In this directory, all figures from the report (except the rendering images) are contained in script-readable ASCII format.

![InsightCAE Workbench Numerical Wind Tunnel: Output](Workbench-NumericalWindTunnel_touran_output.png)

If the generated renderings do not suffice, you can also perform further evaluations with Paraview afterwards. The generated OpenFOAM case with all results is left in the working directory of the simulation. A click on "Paraview" on the right side starts Paraview.