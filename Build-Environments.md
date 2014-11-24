#Build Environments

## OpenStudio (1.4.1 or higher)
Sometimes during the building for the new version of the OpenStudio, there might be difficulties associated with the installation ruby 2.0. Basically, this is important to consider:
* Ruby 1.9 should be the actual default one.
* Ruby 2.0 should be also installed. 

Therefore, when you type `ls -al /usr/bin | grep ruby`, you should see:
