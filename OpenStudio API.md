## Basic Methods

# Get Unique Objects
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