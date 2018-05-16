# How To Install:

## Create Mevislab Package CHUV/FetalMRI

in mevislab:
-> File -> Run Project Wizard -> New Package
![createpackage](https://github.com/pdeman/mevislabFetalMRI/raw/master/doc/Image/howtoinstall.png)

Package Group must be CHUV
Package Name must be FetalMRI
![createpackage2](https://github.com/pdeman/mevislabFetalMRI/raw/master/doc/Image/howtoinstall2.png)

Click on Create and then Close

In Mevislab -> Edit -> Preferences -> Packages
you should see the new user package as below
![checkpackage](https://github.com/pdeman/mevislabFetalMRI/raw/master/doc/Image/howtoinstall3.png) 

if not, "play" with Create New Package and Add Existing User Packages.

Once this new user package set, you have to make a symbolic link/junction with the Modules folder of the git repository.



In the folder ${YourPackagePath}/CHUV/FetalMRI
create a symbolic link to ${YourRepositoryPath}/Modules

### Linux:
In a terminal:
`cd ${YourPackagePath}/CHUV/FetalMRI` and
`ln -s ${YourRepositoryPath}/Modules Modules`

### Windows:
In a command prompt:
`cd ${YourPackagePath}/CHUV/FetalMRI` and
`mklink /J Modules ${YourRepositoryPath}/Modules`

### back to all OS:
Replace ${YourPackagePath} and ${YourRepositoryPath} by your corresponding path.
If it worked, if you then type `ll` in the terminal you should see something like:
> Modules -> ../../../${YourRepositoryPath}/Modules//

Be careful, sometimes it seems that you have to remove first the Modules folder already existing when creating the package, before adding the symbolic link. otherwise you may end with a configuration like:
> CHUV/FetalMRI/Modules/Modules/ and in this folder like Graphics, Inventor, Macros, ML etc ...

it must be like: 

> CHUV/FetalMRI/Modules/ and in this folder like Graphics, Inventor, Macros, ML etc ...

In Mevislab, you may have to reload packages. either you restart mevislab, either you click on
Mevislab -> Extras -> Reload Module Database (Clear Cache)

now in the search module box of mevislab, you should be able to find the modules of this repository.
Such as ImageOrientationInterface
![findmodules](https://github.com/pdeman/mevislabFetalMRI/raw/master/doc/Image/findModules.png)

# How to use