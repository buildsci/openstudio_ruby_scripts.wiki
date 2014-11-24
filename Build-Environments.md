#Build Environments

## OpenStudio (1.4.1 or higher)
Sometimes during the building for the new version of the OpenStudio, there might be difficulties associated with the installation ruby 2.0. Basically, this is important to consider:
* Ruby 1.9 should be the actual default one.
* Ruby 2.0 should be also installed. 

Therefore, when you type `ls -al /usr/bin | grep ruby` to see the existing version of ruby installed on your machine. Also, `ruby --version`, should tell you that ruby 1.9 is the default ruby. Here is what you should see:


If you do not see that ruby 1.9 as the default ruby, try to uninstall and install ruby 2.0 package.

```
sudo apt-get remove ruby2.0
sudo apt-get install ruby2.0

```

Also, if still the problem exists, ruby to find where ruby is installed on the system with:

```
which ruby
```

You should see:
```
/usr/bin/ruby
```