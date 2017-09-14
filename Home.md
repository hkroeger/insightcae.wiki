Welcome to InsightCAE!
======================

Introduction
------------

### About InsightCAE

InsightCAE is a workbench for Computer-Aided Engineering. Individual open source projects often meet only subtasks in analysis process. To automate repetitive computational tasks, a combination of several open source engineering software tools is often required. In order to use open source software productive and efficient for everyday tasks, the analysis automation framework InsightCAE was created.

InsightCAE serves as a framework for the implementation of analysis procedures. The objective is to provide interfaces to the tools and simulation programs that are needed for a specific computing task.

### License and Copyright

This program is free software; you can redistribute it and/or modify it under the terms of [version 2 of the GNU General Public License](http://www.gnu.org/licenses/old-licenses/gpl-2.0.html) as published by the Free Software Foundation. You accept the terms of this license by distributing or using this software.

This manual is Copyright (c) 2017 silentdynamics GmbH.

Permission is granted to copy, distribute and/or modify this document under the terms of the GNU Free Documentation License, Version 1.3 or any later version published by the Free Software Foundation; with no Invariant Sections, no Front-Cover Texts, and no Back-Cover Texts. A copy of the license is included in the section entitled "GNU Free Documentation License".

### Features and Highlights

InsightCAE's objective is to create automated analysis workflows.
The high level API resides in the core "toolkit" library.
Automated workflows usually involve different external programs and utilities.
For the realization of automated workflows, it is sometimes required, to create add-ons to these external programs.
Thus InsightCAE is also a container for add-ons to other programs.

- InsightCAD script-based, fully parametric CAD

    - OpenCASCADE geometry kernel
    - assemblies, constraint-based sketches, part library, drawing export

- OpenFOAM add-ons (schemes, boundary conditions, models, ...)
- Pre- & Postprocessing tool (OpenFOAM Case Builder)
- analysis workflow automation tools (GUI)

### Web Resources

- [Source Code Repository](https://github.com/hkroeger/insightcae)
- [Issue Tracker](https://github.com/hkroeger/insightcae/issues)
- [Web Forum](https://groups.google.com/forum/#!forum/insightcae)

### Reporting Bugs and Feature Requests

Please use the [issue tracker](https://github.com/hkroeger/insightcae/issues) to report any bugs.
We also monitor the [web forum](https://groups.google.com/forum/#!forum/insightcae) for questions or feature requests.

### Getting Professional Help and Support

Beyond the web resources above, silentdynamics GmbH offers [commercial support](http://silentdynamics.de/en/oss-cae/) for professional users of InsightCAE. Automated analyses according to customer needs and specifications are implemented  by creating new specialized modules for Insight CAE.
Typical support contracts include also user training and continuous customization and updating of InsightCAE and its add-ons.


Installation
------------

(see INSTALL.rst in the code repository)

### Requirements

### Installation using Binary Packages

### Building from Sources

Getting Started
---------------

InsightCAD
----------

Using OpenFOAM with InsightCAE
------------------------------

### Building OpenFOAM Cases

### Using the Python Interface

#### Postprocessing

In the following, some short examples for various postprocessing tasks are collected.

##### Reading Forces

The example reads the output from a forces function object with name "hullForces" and returns it in a numpy array:

    from Insight.toolkit import *
    tab  = forces.readForces(OpenFOAMCase(OFEs.get("OFplus")), ".", "hullForces")
    
##### Homogeneous Averages

This example extracts a number of circumferentially averaged, radial profiles at different axial locations:

    from Insight.toolkit import *
    import numpy as np
    
    xs=[0, 0.1, 0.6, 1.1, 2.1, 3.1, 5.1, 7.1]
    sets=[]
    
    for xd in xds:
     ps=circumferentialAveragedUniformLine_defaultParameters()
     ps.setString("name", "radial-x%01.1f"%xd)
     ps.setVector("start", [xd,0,0])   # start point of base profile
	 ps.setVector("end",   [xd,0.5,0]) # end point of base profile
	 ps.setVector("axis",  [1,0,0])    # axis of symmetry
	 ps.setInt("np", 100)              # number of points on profile
	 ps.setInt("nc", 10)          # number of profiles for circumferential averaging
	 sets.append( circumferentialAveragedUniformLine(ps) )
	
	ofc=OpenFOAMCase(OFEs.get("OFplus"))
	
    sample(
     ofc, ".", # OpenFOAM-plus case in the current directory
     ["p", "U", "UMean", "UPrime2Mean", "F", "FMean", "FPrime2Mean"], # fields to sample
     sets
    )
    
    cd=ColumnDescription()
    profiles=[np.array(st.readSamples(ofc, ".", cd)) for st in sets]
