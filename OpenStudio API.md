## Basic Methods

# Get Unique Objects
The following objects are unique:
* Building
* Site
* Facility
* Simulation Control
* Run Period
* Time Step
* Surface Convection
* Zone Air Heat Balance Algorithm
* Convergence Limits
* Sizing Parameters
* Sizing Period
* Shadow Calculation

Therefore, to get these unique model objects, the following "get" methods need to be used:

* getBuilding
* getSite
* getFacility
* getSimulationControl
* getRunPeriod
* getTimestep (Note: it is not getTimeStep)
* Surface Convection
  * model.getInsideSurfaceConvectionAlgorithm.setAlgorithm("TARP") 
  * model.getOutsideSurfaceConvectionAlgorithm.setAlgorithm("DOE-2")
  * model.getHeatBalanceAlgorithm
* model.getZoneAirHeatBalanceAlgorithm.setAlgorithm("AnalyticalSolution")
* model.getConvergenceLimits
* model.getSizingParameters
* model.getShadowCalculation

