This page provides information on how to get started with using irb in the OpenStudio API. 

#### Getting Started with IRB
```
irb
require 'openstudio'
model=OpenStudio::Model::Model.new
model.getRunPeriod
```

#### Using IRB Completion to Facilitate Using the API


#### Call a Specific Version of the IRB
If you have a specific OpenStudio building that need to call, you need to use `irb -I build-make/OpenStudioCode-prefix/src/OpenStudioCore-build/ruby` to call this specific version.