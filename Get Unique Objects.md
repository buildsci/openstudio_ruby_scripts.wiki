# Get Unique Objects
## Basic Methods
The following objects are unique:
* Building
* Site
* Facility
* Simulation Control
* Run Period
* Time Step
* Inside Surface Convection Algorithm
* Outside Surface Convection Algorithm
* Heat Balance Algorithm
* Zone Air Heat Balance Algorithm
* Convergence Limits
* Sizing Parameters
* Shadow Calculation

Therefore, to get these unique model objects, the following "get" methods need to be used:
* getBuilding
* getSite
* getFacility
* getSimulationControl
* getRunPeriod
* getTimestep (Note: it is not getTimeStep)
* getInsideSurfaceConvectionAlgorithm.setAlgorithm("TARP") 
* getOutsideSurfaceConvectionAlgorithm.setAlgorithm("DOE-2")
* getHeatBalanceAlgorithm
* getZoneAirHeatBalanceAlgorithm.setAlgorithm("AnalyticalSolution")
* getConvergenceLimits
* getSizingParameters
* getShadowCalculation

Then, when the user gets the unique model objects, the values for each field can be set. The following example shows how different fields in the OS:Building objects can be set.
```
# get the building
building=self.getBuilding
# set the model name
building.setName("OpenStudioModel")
# set the north axis of the building
building.setNorthAxis(180.0)
```

It is important to note that some of the fields for the unique objects are under different objects in E+ and OpenStudio. An example is "Terrain" field. In E+, this field is under the "Building"; however, in the OpenStudio, this field is under "Site" object. Therefore, to set the value, this code needs to be used: `model.getSite.setTerrain("City")`.

Also, it is important to note that when user gets some of the unique objects, the API automatically provides the minimum number of fields that the object needs. However, for some of the objects this does not happen. The following example illustrates this difference.

* Example of getBuilding (This method creates all of the necessary fields when the method is used)
![Image of gitBuilding](https://github.com/buildsci/openstudio_example_scripts/blob/master/getBuildingExample.PNG)

* Example of getConvergenceLimits (This method does not create all of the necessary fields when the method is used)
![Image of gitConvergenceLimits](https://github.com/buildsci/openstudio_example_scripts/blob/master/getConvergenceLimits.PNG)