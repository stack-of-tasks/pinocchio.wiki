Welcome to pinocchio Wiki !
===========================

Pinocchio is a fast and efficient C++ library to compute Rigid Body dynamics developed at LAAS-CNRS, in the Gepetto Team (http://projects.laas.fr/gepetto).
The model mathematical formulations rely on the spatial algebra proposed by Featherstone, but use meta-programming when needed for fast and efficient computations. 

The model can be defined throw URDF, Lua files or directly in C++.

Pinocchio comes along with a Python binding allowing an efficient way to prototype algorithm.

Performances
============
We have a generic humanoid model initialed proposed by Tokyo University to test our algorithms.
See https://github.com/stack-of-tasks/pinocchio/wiki/Performances for more details.


Continuous integration
======================
Pinocchio uses Travis to test and validate the modifications.
The system is currently validated on 12.04 LTS, 14.04 LTS and Mac OS X 10.8 and later.