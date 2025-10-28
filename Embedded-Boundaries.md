*Under construction*

# Settings 

# Geometry 

# Boundary conditions 


-- refine around cutcells
refine_cutcells = false

To come...
Logical description of he -ve, +ve, and zero (wall value)

1) and/or 

2) inside/outside

3) Boundary condition types 
type vs types ...


4) Simple example and tips 

5) Surface charge density - add not implemented error

6) Conductor - without specifying the optional components it sets the surface charge/surface current density to values required to enforce PERFECT ELECTRIC CONDUCTOR. only applicable when Maxwell field ENABLED and not for POISSON SOLVE FIELD i.e. static=1. 
Notes: see Source/states/Eulerian/field/bc/MFP_field_bc.cpp

7) Scalar phi and Vector A
Note the initial plot does not output the actual phi values. It is only enacted after the first elliptic solve which is after time zero and before time step one. 

