Pinocchio performances
======================
This page collects performances measurements realized on various humanoid robots.
* nq is the number of degree of freedoms (for the simple humanoid robot: 36)
* RNEA is the Recursive Newton Euler Algorithm computing inverse dynamics.
* CRBA is the Composite Recursive Body Algorithm computing direct dynamics.
* Cholesky is referring to the matrix decomposition of the same name.
* Jacobian is referring to the so-called articular Jacobian mapping the variation of the joints to the linear and angular velocity of a body (which is not really a Jacobian).
* COM: Center of Mass
* Jcom: Jacobian of the center mass (Linear momentum)
* Geometry: Position and orientation of all the bodies for a given configuration vector.
* Kinematics: Speed of each body for a given configuration and a given velocity of each actuator.

HRP-2
=====

    nq = 36
    RNEA = 		12.7222 us
    CRBA = 		12.6598 us
    Cholesky = 	5.7213 us
    Jacobian = 	7.30253 us
    COM+Jcom = 	8.28995 us
    Geometry = 	6.53944 us
    Kinematics = 	8.2317 us

