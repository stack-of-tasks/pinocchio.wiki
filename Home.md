Welcome to pinocchio Wiki !
===========================

Pinocchio is a fast and efficient C++ library to compute rigid body dynamics developed at LAAS-CNRS, in the Gepetto Team.
The model mathematical formulation relies on the spatial algebra proposed by Featherstone, but uses meta-programming when needed for fast computation. 

The model currently read by Pinocchio are URDF files. But this is used to create intermediate C++ models.

Performances
============
We have a generic humanoid model initialed proposed by Tokyo University to test our algorithms.
See [here] for more details.


Continuous integration
======================
Pinocchio is currently using Travis to test and validate the modifications.
The system is currently validated on 12.04 LTS, 14.04 LTS and Mac OS X 10.8 and later.
