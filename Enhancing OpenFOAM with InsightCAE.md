Enhancing OpenFOAM with InsightCAE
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
