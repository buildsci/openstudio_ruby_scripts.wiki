# HVAC Systems and Components 

This section provides examples on how to create, get, and set HVAC systems and components.


#### Get the Components
There are two methods to get the HVAC components such as fans. 

* **Method 1:**
It is preferable to use this method compared to the second method. In this method, API methods are used to call the fan `OpenStudio::Model::FanConstantVolume`.
```
supply_fan = hvac.supplyComponents(OpenStudio::Model::FanConstantVolume::iddObjectType())[0]            
```

* **Method 2:**
```
supply_fan = hvac.supplyComponents("OS:Fan:ConstantVolume".to_IddObjectType)[0]
```

Then, user needs to get the fan
```
supply_fan = supply_fan.to_FanConstantVolume.get
```