# Installation procedure

You can choose either to install a pre-compiled release of Pinocchio or just build it directly from source. 

## Linux

For Linux system, Pinocchio uses the _robotpkg_ framework (http://robotpkg.openrobots.org) to install the release version and solve the dependencies. 

### What is _robotpkg_ ?

_robotpkg_ is a package manager tailored for robotics softwares. It greatly simplifies the release of new versions along with the management of their dependencies.

### Ubuntu 12.04 and 14.04

The software binaries of the packages managed by _robotpkg_ are directly available throw the Personal Package Archive (PPA) of _robotpkg_ for the Ubuntu LTS 12.04 and 14.04. You just need to add the _robotpkg_ PPA to your **sources.list** and typically use `sudo apt-get install robotpkg-` + _packagename_ to install a missing software and its dependencies. Below, we recall the steps to first add the _robotpkg_ PPA and then install Pinocchio.

If you have never added _robotpkg_ as a softwares repository, please follow first the instruction from 1 to 4. Otherwise, go directly to instruction 5.

1.Check your distribution codename in a terminal with the following command:

    % lsb_release -c <br/>
    Codename:       precise

2.Add _robotpkg_ as source repository to _apt_:

    % sudo tee /etc/apt/sources.list.d/robotpkg.list <<EOF
    deb http://robotpkg.openrobots.org/packages/debian precise robotpkg
    EOF

You may need to change **precise** according to your current distribution codename.

3.Register the authentication certificate of _robotpkg_:

    % curl http://robotpkg.openrobots.org/packages/debian/robotpkg.key |
    sudo apt-key add -

4.You need to run at least once `apt-get update` to fetch the package descriptions:

    apt-get update

### Other distributions

Please follow the installation procedure of robotpkg http://robotpkg.openrobots.org/install.html and its related work in progress (wip) repository http://robotpkg.openrobots.org/robotpkg-wip.html. The Pinocchio library is located in wip/pinocchio.




***
## Mac OS X

Currently, we do not yet support an automatic installation from a package manager. This feature will be available soon from _brew_ (http://brew.sh). To install Pinocchio, please refer to the install [from source](#from-source) section.

***
## From source

This solution enables one to install the current development version of Pinocchio. It is also the easy way to contribute to Pinocchio with your fixes and improvements.