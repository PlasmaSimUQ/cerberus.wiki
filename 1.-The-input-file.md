"Under construction..."

# AMReX Options 
The standard AMReX options that are available through Cerberus are set in the top level of the inputs file. All of the options and defaults are listed below. 

## 


# Lua input file 
Cerberus uses lua to provide a dynamic input capability to Cerberus. This provides two benefits, at the cost of some lost efficiency. It provides an easier and quicker route for limited code development and a way to provide user defined functions (compared to the C++ "under the hood"). Secondly, it serves as the interface for the Cerberus specific options and AMReX framework. 

Examples are given in the cerberus/Exec/testing/ directory. 

## Non-standard AMReX options
Options and defaults
amr.check_archive = [0,1]  -- archive level data within a checkpoint folder with the aid of the system tar utility

## General settings 
verbosity = 0
linear_solver_verbosity = 0

## Time integration
cfl = 0.3 
time_integration_scheme = 'strang', 
force_dt = 1.0


## Reference conditions 
Cerberus solves the non-dimensional set of multifluid plasma equations. There are generally two ways to set the non-dimensionalisation but ultimately it is the user's responsibility 
to ensure the non-dimensionalisation is consistent for the particular simulation.

The user must set the three following reference parameters which will control the hydrodynamic reference conditions. 
x_ref - reference length
rho_ref - reference density
m_ref - reference mass

This then implies a reference number density, n_ref, and a parameter \hat{n}_0. \hat{n}_0 results due to a degeneracy in the non-dimensionalisation used, and appears as a residual term in the system of equations. It has magnitude

\hat{n}_0 = n_ref * x_ref^3. 

The non-dimensionalisation in Cerberus is formed around the finite speed of light that is resolved in a multifluid plasma system. The speed of light must be resolved, and so there must be an appropriate reference velocity set. In Cerberus, the reference velocity represents the thermal velocity of the reference particle. The user can specify the reference temperature, T_ref, or the non-dimensional speed of light. In addition to this choice, the user can specify the non-dimensional skin-depth and plasma beta, or the non-dimensional Debye length and Larmor radius. With the previously defined reference parameters, this then specifies the 

x_ref 
rho_ref
m_ref 
u_ref
T_ref
c
p_ref
t_ref
B_ref
E_ref

The full options can be found in the function MFP::update_ref() within MFP_config.cpp

## States
The states define which class of conserved properties are evolved. The types of states are hydro states, field states, and particle states. See section



## Actions 
The actions generally concern the interactions between states and any physics the user wants to include in the problem. These include interactions between states e.g. Lorentz forces, collisional effects like the implementation of the Braginskii classical transport model, of the wall emission physics useful for plasma sheath simulations.  


## Embedded boundaries
Embedded boundaries allow Cerberus the extremely useful capability of modelling complex geometries and flow disturbances like walls, electrodes, and others. 








