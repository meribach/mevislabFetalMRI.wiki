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

Once this new user package set, you have to make a symbolic link/junction with the folders of the git repository.

In the folder ${YourPackagePath}/CHUV/FetalMRI
create a symbolic link to ${YourRepositoryPath}/Modules
create a symbolic link to ${YourRepositoryPath}/lib
create a symbolic link to ${YourRepositoryPath}/Configuration
create a symbolic link to ${YourRepositoryPath}/Sources
you may have to delete first the existing folders in the package.

### Linux:
In a terminal:
`cd ${YourPackagePath}/CHUV/FetalMRI` and
`ln -s ${YourRepositoryPath}/Modules Modules`

same for folder Configuration, lib, and Sources

### Windows:
In a command prompt:
`cd ${YourRepositoryPath}/CHUV/FetalMRI` and
`mklink /J ${YourPackagePath}/Modules Modules`

same for folder Configuration, lib, and Sources

### back to all OS:
Replace ${YourPackagePath} and ${YourRepositoryPath} by your corresponding path.
If it worked, if you then type `ll` in the terminal you should see something like:
> Modules -> ../../../${YourRepositoryPath}/Modules//

Be careful, sometimes it seems that you have to remove first the Modules folder already existing when creating the package, before adding the symbolic link. otherwise you may end with a configuration like:
> CHUV/FetalMRI/Modules/Modules/ and in this folder like Graphics, Inventor, Macros, ML etc ...

it must be like: 

> CHUV/FetalMRI/Modules/ and in this folder like Graphics, Inventor, Macros, ML etc ...

If you want to create your own mevislab modules, do it in another package (your own).
if for any reasons you have to do it in the CHUV/FetalMRI packages, please add the corresponding files to [git ignore](https://git-scm.com/docs/gitignore) or ask to push it to the git repository if you want to contribute.

In Mevislab, you may have to reload packages. either you restart mevislab, either you click on
Mevislab -> Extras -> Reload Module Database (Clear Cache)

now in the search module box of mevislab, you should be able to find the modules of this repository.
Such as ImageOrientationInterface
![findmodules](https://github.com/pdeman/mevislabFetalMRI/raw/master/doc/Image/findModules.png)

# How to use

The fetal mri tools can be using pure mevislab or through [frontier environment](https://www.healthcare.siemens.com/medical-imaging-it/advanced-visualization-solutions/syngo-via-frontier). The code to use it through frontier is not on the github. please contact use if you are interested.

First all images have to be oriented, the voxel to world matrix will be modified to orient the brain as in the MNI space (x = axe left/right, y = axe antero/posterior and z = axe bottom/top). moreover the image will be encode with the slice thickness as the "last direction". the 0 will be the Posterior commissure. 

then a mask including the brain has to be done, using a semi-automatic process.
it has to include the whole brain. it doesn't have to be really precise but has to include the whole brain.