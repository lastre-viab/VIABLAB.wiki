# Brief documentation on functions to implement in model files

The following list covers the different functions that can be used
to describe a viability model in VIABLAB. Depending on the properties of the problem to be solved,
only the relevant functions need to be defined.
For functions used in some of the provided examples, the corresponding model files are listed here.

IMPORTANT: the function signatures as declared in `WeakDeclarations.h` and described here must be strictly respected for the code to compile and run correctly.

## Declarations of functions to implement in model files

### General

- `void loadModelData(const ParametersManager *PM);` : this function is called at the start of program execution to load model-specific data. It can be used to initialise parameters, load data from files, or perform any other setup required before computations begin.
- `void postProcess(const ParametersManager *PM);` : this function is called at the end of program execution to perform post-processing operations, such as analysing results, generating plots, or releasing allocated resources.

### Continuous systems

- `void dynamics(const double *x, const double *u, double *image);` : this function defines the system dynamics. To be used for systems of type `CC` (continuous time / continuous state) and `DC` (discrete time, continuous state). It takes the state `x` and control `u` as inputs, and computes the image of the dynamics, i.e. the time derivative of the state.
- `void jacobian(const double *x, const double *u, double **jacob);` : this function computes the Jacobian matrix of the dynamics with respect to the state `x`. It is used to estimate the Lipschitz constant of the dynamics when `"LIPSCHITZ_CONSTANT_COMPUTE_METHOD": "ANALYTICAL_CALC"` is selected.
- `void localDynBounds(const double *x, double *res);` : this function computes local bounds on the dynamics from the state `x`. It is used when `"DYN_BOUND_COMPUTE_METHOD": "ANALYTICAL_CALC"` is selected.
- `double constraintsXU(const double *x, const double *u);` : this function defines the control constraints, i.e. the set U(x). It takes the state `x` and control `u` as inputs, and returns a double if the constraints are satisfied, or the constant `PLUS_INF` otherwise.
- `double constraintsX(const double *x);` : this function defines the state constraints, i.e. the viability set K. It takes the state `x` as input, and returns a double if the constraints are satisfied, or the constant `PLUS_INF` otherwise.
- `double target(const double *x);` : this function defines the target set C. It should only be defined for problems with a target. It takes the state `x` as input, and returns a double if the constraints are satisfied, or the constant `PLUS_INF` otherwise.
- `double l(const double *x, const double *u);` : this function defines the instantaneous cost function for micro-macro models. It takes the state `x` and control `u` as inputs, and returns a double representing the cost associated with the pair (x, u).
- `double m(const double *x, const double *u);` : this function defines the discount function for micro-macro models. It takes the state `x` and control `u` as inputs.

### Tychastic systems (`_tych`)

- `void dynamics_tych(const double *x, const double *u, const double *v, double *image);` : this function defines the system dynamics when uncertainty is represented by a noise variable `v`. It takes the state `x`, control `u`, and tychastic variable `v` as inputs, and computes the image of the dynamics.
- `void jacobian_tych(const double *x, const double *u, const double *v, double **jacob);` : this function computes the Jacobian matrix of the dynamics with respect to the state `x` when uncertainty is represented by `v`. It is used to estimate the Lipschitz constant when `"LIPSCHITZ_CONSTANT_COMPUTE_METHOD": "ANALYTICAL_CALC"` is selected.
- `double l_tych(const double *x, const double *u, const double *v);` : this function defines the instantaneous cost function for micro-macro models with tychastic uncertainty. It takes the state `x`, control `u`, and tychastic variable `v` as inputs, and returns a double representing the cost for the triple (x, u, v).
- `double m_tych(const double *x, const double *u, const double *v);` : this function defines the discount function for micro-macro models with tychastic uncertainty. It takes the state `x`, control `u`, and tychastic variable `v` as inputs.
- `double constraintsXV_tych(const double *x, const double *v);` : this function defines the state and tychastic constraints, i.e. the set K. It takes the state `x` and tychastic variable `v` as inputs, and returns a double if the constraints are satisfied, or the constant `PLUS_INF` otherwise.

NOTE: for dynamics bounds and control constraints, tychastic systems reuse the same functions as continuous systems:
- `void localDynBounds(const double *x, double *res);`
- `double constraintsXU(const double *x, const double *u);`

### Discrete systems (`_fd`)

- `void dynamics_fd(const unsigned long long int *x, const unsigned long long int *u, unsigned long long int *image);` : this function defines the system dynamics for discrete systems. It takes the state `x` and control `u` as inputs, and computes the image of the dynamics, i.e. the new state after applying the control.
- `double constraintsX_fd(const unsigned long long int *x);` : this function defines the state constraints for discrete systems, i.e. the viability set K. It takes the state `x` as input, and returns a double if the constraints are satisfied, or the constant `PLUS_INF` otherwise.
- `double constraintsXU_fd(const unsigned long long int *x, const unsigned long long int *u);` : this function defines the control constraints for discrete systems, i.e. the set U(x). It takes the state `x` and control `u` as inputs, and returns a double if the constraints are satisfied, or the constant `PLUS_INF` otherwise.
- `double constraintsXUY_fd(const unsigned long long int *x, const unsigned long long int *u);` : this function defines integral constraints on the control and state. It should only be used for discrete micro-macro systems.
- `double target_fd(const unsigned long long int *x);` : this function defines the target set C for discrete systems. It takes the state `x` as input, and returns a double if the constraints are satisfied, or the constant `PLUS_INF` otherwise.
- `double l_fd(const unsigned long long int *x, const unsigned long long int *u);` : this function defines the instantaneous cost function for micro-macro models with discrete systems. It takes the state `x` and control `u` as inputs, and returns a double representing the cost for the pair (x, u).
- `double l_tych_fd(const unsigned long long int *x, const unsigned long long int *u, const unsigned long long int *v);` : this function defines the instantaneous cost function for micro-macro models with discrete tychastic systems. It takes the state `x`, control `u`, and tychastic variable `v` as inputs, and returns a double representing the cost for the triple (x, u, v).
- `void dynamics_tych_fd(const unsigned long long int *x, const unsigned long long int *u, const unsigned long long int *v, unsigned long long int *image);` : this function defines the system dynamics for discrete systems with uncertainty. It takes the state `x`, control `u`, and tychastic variable `v` as inputs, and computes the new state after applying the control and tychastic perturbation.

### Hybrid systems (`_hybrid`)

- `void dynamics_hybrid_c(const double *x, const unsigned long long int *xd, const double *u, double *image);` : this function defines the continuous part of the system dynamics for hybrid systems. It takes the continuous state `x`, discrete state `xd`, and control `u` as inputs, and computes the image of the continuous dynamics.
- `void dynamics_hybrid_d(const double *x, const unsigned long long int *xd, const unsigned long long int *u, unsigned long long int *image);` : this function defines the discrete part of the system dynamics for hybrid systems. It takes the continuous state `x`, discrete state `xd`, and discrete control `u` as inputs, and computes the image of the discrete dynamics.
- `void resetMap_hybrid(const double * xc, const unsigned long long int* xd, const unsigned long long int* resetControl, double * imagec, unsigned long long int* imaged);` : this function describes the "jumps" or "impulsive transitions" of the hybrid system state. It takes the continuous state `xc`, discrete state `xd`, and reset control `resetControl` as inputs, and computes the resulting continuous and discrete states after the reset.
- `double constraintsXU_hybrid(const double *x, const unsigned long long int *xd, const double *u, const unsigned long long int *ud);` : this function defines the control constraints for hybrid systems, i.e. the set U(x, xd). It takes the continuous state `x`, discrete state `xd`, continuous control `u`, and discrete control `ud` as inputs, and returns a double if the constraints are satisfied, or the constant `PLUS_INF` otherwise.
- `double constraintsX_hybrid(const double *x, const unsigned long long int *xd);` : this function defines the state constraints for hybrid systems, i.e. the viability set K. It takes the continuous state `x` and discrete state `xd` as inputs, and returns a double if the constraints are satisfied, or the constant `PLUS_INF` otherwise.
- `void jacobian_hybrid(const double *x, const unsigned long long int *xd, const double *u, double **jacob);` : this function computes the Jacobian matrix of the continuous part of the dynamics with respect to the continuous state `x` for hybrid systems. It is used to estimate the Lipschitz constant of the continuous dynamics when `"LIPSCHITZ_CONSTANT_COMPUTE_METHOD": "ANALYTICAL_CALC"` is selected.
- `void localDynBounds_hybrid(const double *x, const unsigned long long int *xd, double *res);` : this function computes local bounds on the continuous part of the dynamics from the continuous state `x` and discrete state `xd`. It is used when `"DYN_BOUND_COMPUTE_METHOD": "ANALYTICAL_CALC"` is selected for hybrid systems.

## Functions with at least one example implementation in `data/*.cpp`

### General

- `loadModelData`
  - `data_circle.cpp`
  - `data_hybridExample.cpp`
  - `data_Lac.cpp`
  - `data_LakeCollective.cpp`
  - `data_mnTimeTrajExample.cpp`
  - `Exemple_multiDim_data.cpp`

### Continuous systems

- `dynamics`
  - `data_circle.cpp`
  - `data_Coeur.cpp`
  - `data_Julia2D.cpp`
  - `data_labyrinthe.cpp`
  - `data_Lac.cpp`
  - `data_LotkaVolterra.cpp`
  - `data_mnTimeTrajExample.cpp`
  - `data_SimplePopGrowth.cpp`
  - `equilibres4D_data.cpp`
  - `Exemple_multiDim_data.cpp`
  - `ExempleViabi2D_data.cpp`
  - `testPendule_data.cpp`
  - `zermelo_Lmin.cpp`
  - `zermelo_Pareto.cpp`
  - `zermelo_tmin.cpp`

- `jacobian`
  - `data_circle.cpp`
  - `data_Coeur.cpp`
  - `data_Lac.cpp`
  - `data_LotkaVolterra.cpp`
  - `data_mnTimeTrajExample.cpp`
  - `data_SimplePopGrowth.cpp`
  - `equilibres4D_data.cpp`
  - `Exemple_multiDim_data.cpp`
  - `ExempleViabi2D_data.cpp`
  - `testPendule_data.cpp`
  - `zermelo_Lmin.cpp`
  - `zermelo_Pareto.cpp`
  - `zermelo_tmin.cpp`

- `localDynBounds`
  - `data_circle.cpp`
  - `data_Coeur.cpp`
  - `data_Lac.cpp`
  - `data_LakeCollective.cpp`
  - `data_LotkaVolterra.cpp`
  - `data_mnTimeTrajExample.cpp`
  - `data_SimplePopGrowth.cpp`
  - `equilibres4D_data.cpp`
  - `Exemple_multiDim_data.cpp`
  - `ExempleViabi2D_data.cpp`
  - `testPendule_data.cpp`
  - `zermelo_Lmin.cpp`
  - `zermelo_Pareto.cpp`
  - `zermelo_tmin.cpp`

- `constraintsX`
  - `data_circle.cpp`
  - `data_hybridExample.cpp`
  - `data_Julia2D.cpp`
  - `data_labyrinthe.cpp`
  - `data_LotkaVolterra.cpp`
  - `data_mnTimeTrajExample.cpp`
  - `ExempleViabi2D_data.cpp`
  - `zermelo_Lmin.cpp`
  - `zermelo_Pareto.cpp`
  - `zermelo_tmin.cpp`

- `target`
  - `data_labyrinthe.cpp`
  - `data_mnTimeTrajExample.cpp`
  - `testPendule_data.cpp`
  - `zermelo_Lmin.cpp`
  - `zermelo_Pareto.cpp`
  - `zermelo_tmin.cpp`

- `l`
  - `zermelo_Lmin.cpp`


### Tychastic systems (`_tych`)

- `dynamics_tych`
  - `data_LakeCollective.cpp`

- `jacobian_tych`
  - `data_LakeCollective.cpp`

### Hybrid systems (`_hybrid`)

- `dynamics_hybrid_c`
  - `data_hybridExample.cpp`

- `dynamics_hybrid_d`
  - `data_hybridExample.cpp`

- `resetMap_hybrid`
  - `data_hybridExample.cpp`

- `jacobian_hybrid`
  - `data_hybridExample.cpp`

- `localDynBounds_hybrid`
  - `data_hybridExample.cpp`

