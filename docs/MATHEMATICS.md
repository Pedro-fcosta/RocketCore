# Mathematical foundations

This document describes a generic constant-inertia rigid-body mechanics model for the first educational release. It is not a complete rocket or flight model.

## Reference frames and assumptions

Use a right-handed inertial frame **N** and a right-handed body frame **B** fixed at the center of mass. The unit quaternion q maps body-frame vectors into N. Angular velocity omega and inertia tensor I are expressed in B. Use SI units and radians throughout.

Assume a rigid body with constant mass properties and smooth prescribed external moments (or no moment). Exclude mass loss, elastic deformation, atmospheric forces, propulsion and feedback control from v1.0. The model describes only attitude and angular motion, not position or translational velocity.

## Rotational dynamics

Angular momentum expressed in B is:

$$\mathbf{H}_B = \mathbf{I}_B\boldsymbol{\omega}_B$$

The transport theorem gives Euler's rigid-body equation:

$$\boldsymbol{\tau}_B = \mathbf{I}_B\dot{\boldsymbol{\omega}}_B + \boldsymbol{\omega}_B\times(\mathbf{I}_B\boldsymbol{\omega}_B)$$

For a constant, nonsingular inertia tensor, the angular acceleration follows from solving this linear system. Require a symmetric positive-definite tensor and use a linear solver rather than explicitly forming an inverse.

## Attitude kinematics

With Hamilton quaternions, scalar-first notation and the stated body-to-inertial convention:

$$\dot{q}=\frac{1}{2}q\otimes(0,\boldsymbol{\omega}_B)$$

A unit quaternion satisfies $\lVert q\rVert=1$. The representations q and -q describe the same physical attitude. Rotation comparisons must account for this sign equivalence. Quaternions avoid the Euler-angle coordinate singularity; they still require numerical norm management.

## Physical diagnostics

Rotational kinetic energy:

$$T=\frac{1}{2}\boldsymbol{\omega}_B^T\mathbf{I}_B\boldsymbol{\omega}_B$$

Inertial angular momentum:

$$\mathbf{H}_N=\mathbf{R}(q)\mathbf{H}_B$$

For torque-free motion both T and the vector H_N are constant in the exact model. The individual components of H_B need not remain constant. For a prescribed external moment, instantaneous mechanical power is $\boldsymbol{\tau}_B\cdot\boldsymbol{\omega}_B$; the torque-free conservation check must not be applied to a forced case.

## Numerical integration

Treat the state as a coupled ordinary differential equation. Compare forward Euler as an educational baseline and classical RK4 as the default candidate. RK4 should be tested on smooth problems over a fixed interval before assuming its nominal fourth-order convergence. Normalize the accepted quaternion after each step, track the pre-projection norm defect, and evaluate the impact of the projection in the convergence study. Quaternion normalization does not guarantee energy or angular momentum conservation.

For each method study the global error at a fixed final time as the step decreases. Avoid attributing numerical drift to a physical effect before performing a refinement study.

## Limits of applicability

The three rotational degrees of freedom are not the complete six-degree-of-freedom flight model. The latter also includes three translational degrees of freedom and additional physical assumptions. No aerodynamic, propulsion or active-control model is specified here. Any later extension needs a separate formulation and verification plan.
