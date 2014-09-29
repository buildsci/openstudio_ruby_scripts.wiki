This page provides information on how to get started with using irb in the OpenStudio API. 

#### Getting Started with IRB
```
irb
require 'openstudio'
model=OpenStudio::Model::Model.new
model.getRunPeriod
```

![Image of IRB](https://github.com/buildsci/openstudio_ruby_scripts/blob/master/gettingStartedWithIRB/irb%20example.PNG)


#### Using IRB Completion to Facilitate Using the API
![Image of IRB Completion](https://github.com/buildsci/openstudio_ruby_scripts/blob/master/gettingStartedWithIRB/irb_completion_example.PNG)

#### Call a Specific Version of the IRB
If you have a specific OpenStudio building that need to call, you need to use `irb -I build-make/OpenStudioCode-prefix/src/OpenStudioCore-build/ruby` to call this specific version.