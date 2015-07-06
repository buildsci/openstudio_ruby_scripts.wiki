## Create Linux Virtual Machine

This page illustrates a simple process to install Ubuntu 14.04 through VirtualBox for the installation of OpenStudio Linux version. 

* **Step 1** Download [Oracle Virtual Box](https://www.virtualbox.org/wiki/Downloads) and install a suitable version of it.
* **Step 2** Open the installed Oracle VM VirtualBOX Manager and click on _**New**_ tab.
![addNewMachine](https://github.com/buildsci/openstudio_ruby_scripts/blob/master/virtualBox/Screenshot%202014-12-02%2014.56.15.png)

* **Step 3** The process requires you to select the allocation for your hard drive. 
![harDriveType](https://github.com/buildsci/openstudio_ruby_scripts/blob/master/virtualBox/Screenshot%202014-12-02%2014.57.11.png)

* **Step 4** Select the _**VDI**_ type if you install Ubuntu from ISO image. 
![virtualBoxVdi](https://github.com/buildsci/openstudio_ruby_scripts/blob/master/virtualBox/Screenshot%202014-12-02%2014.57.14.png)
* **Step 5** Select the _Fixed size_ for the physical memory 
![fixedSize](https://github.com/buildsci/openstudio_ruby_scripts/blob/master/virtualBox/Screenshot%202014-12-02%2014.57.18.png)
* **Step 6** Make sure to select enough space for your virtual machine. 
![spaceHardDrive](https://github.com/buildsci/openstudio_ruby_scripts/blob/master/virtualBox/Screenshot%202014-12-02%2014.57.35.png)
* **Step 7** After the new machine is ready for the installation of the Ubuntu, you will see the machine in left hand side menu. 
![machineImage](https://github.com/buildsci/openstudio_ruby_scripts/blob/master/virtualBox/Screenshot%202014-12-02%2015.15.05.png)

* **Step 8** You need to download a suitable Ubuntu ISO from the [Ubuntu download page](http://www.ubuntu.com/download/desktop). After OpenStudio 1.4.0, it is recommended to use Ubuntu 14.04 LTS. 

* **Step 9** After you download the ISO file from the Ubuntu page, user needs to right click on the machine and make couple of changes before turning the Ubuntu machine on. In the _**Settings**_, you need to select _**Storage**_. Then, in the _**Storage**_, select the controller IDE and point out to the ISO file. In addition, you need to make sure in the _**System**_, change the order of the drives. Makes sure, _**Hard Drive**_ is the first one.
![hardDrive](https://github.com/buildsci/openstudio_ruby_scripts/blob/master/virtualBox/Screenshot%202014-12-02%2015.15.19.png)

* **Step 10** After these steps, you can turn on the machine. Follow the Ubuntu installation instructions. After the installation process is over, your machine is ready to use.


## Install Guest Addition
* One of the features that is beneficial is to allow full screen access to the virtual machine. For this application, there is a need to install the _**Guest Additions**_. The following figure shows how to install the _**Guest Addition**_:
![Guest Addition](https://github.com/buildsci/openstudio_ruby_scripts/blob/master/virtualBox/Screenshot%202014-12-02%2016.23.10.png)

* Sometimes after update/upgrade of the packages, the Guest Addition may not work. You need to unmount the _**Guest Addition**_ on the left panel and install it again.


## Turn Screen Off
* Building OpenStudio binddings usually requires couple of hours. Therefore, to make sure that the screen does not get locked when the virtual machine working, it is better to disable the lock option. You just need to navigate to the _**Appearance**_ and select _**Brightness and Lock**_. The following figure shows an example on how to turn off the lock feature:
![systemSettings](https://github.com/buildsci/openstudio_ruby_scripts/blob/master/virtualBox/Screenshot%202014-12-02%2016.29.15.png)

![lockFeature](https://github.com/buildsci/openstudio_ruby_scripts/blob/master/virtualBox/Screenshot%202014-12-02%2016.29.28.png)