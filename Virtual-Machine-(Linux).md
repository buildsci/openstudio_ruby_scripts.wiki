## Create Linux Virtual Machine

This page illustrates a simple process to install Ubuntu 14.04 through VirtualBox for the installation of OpenStudio Linux version. 

* **Step 1** Download [Oracle Virtual Box](https://www.virtualbox.org/wiki/Downloads) and install a suitable version of it.
* **Step 2** Open the installed Oracle VM VirtualBOX Manager and click on _**New**_ tab.
![addNewMachine]()

* **Step 3** The process requires you to select the allocation for your hard drive. 
* **Step 4** Select the _**VDI**_ type if you install Ubuntu from ISO image. 
* **Step 5** Select the _Fixed size_ for the physical memory 
* **Step 6** Make sure to select enough space for your virtual machine. 
* **Step 7**
* **Step 8** 

## Install Guest Edition 
* One of the features that is beneficial is to allow full screen access to the virtual machine. For this application, there is a need to install the _**Guest Additions**_. The following figure shows how to install the _**Guest Addition**_:
![Guest Addition](https://github.com/buildsci/openstudio_ruby_scripts/blob/master/virtualBox/Screenshot%202014-12-02%2016.23.10.png)

* Sometimes after update/upgrade of the packages, the Guest Addition may not work. You need to unmount the _**Guest Addition**_ on the left panel and install it again.


## Turn Screen Off