# List of JSON parameters used in VIABLAB to control execution of a program


## Root sections

- `GRID_PARAMETERS` : groups parameters related to the state grid
- `SYSTEM_PARAMETERS`: groups parameters related to the dynamical system
- `ALGORITHM_PARAMETERS`: groups parameters related to the computation algorithm
- `CONTROL_PARAMETERS`: groups parameters related to control
- `TRAJECTORY_PARAMETERS` : groups parameters related to trajectories
- `MODEL_PARAMETERS`: groups parameters related to the dynamical model, with dynamic keys (chosen by the user)

## `GRID_PARAMETERS`

- `OUTPUT_FILE_PREFIX` : prefix for output files
- `GRID_METHOD`: method for constructing the state grid, among the following:
  - `BS` : characteristic function
  - `MM` : Micro-Macro (representation of the set by value function)
  - `HBS` : Hybrid BS (representation of the set by characteristic function, with a continuous and a discrete part)
  - `HMM` : Hybrid MM (representation of the set by value function, with a continuous and a discrete part)
- `STATE_DIMENSION` : dimension of the state space
- `STATE_MAX_VALUES` : maximum values for each dimension of the state space
- `STATE_MIN_VALUES` : minimum values for each dimension of the state space
- `STATE_GRID_POINTS` : number of grid points per dimension of the state space
- `STATE_PERIODIC` : list of booleans indicating whether each dimension of the state space is periodic or not
- `GRID_MAIN_DIR` : main direction of the grid, an integer between 0 and n-1. Only for BS and HBS type grids
- `SLICE_DIRECTIONS` : list of integers indicating slice directions for saving a slice: 1: fixed direction, 0: free direction in the slice
- `SLICE_LEVELS` : list of integers indicating slice levels for saving a slice
- `SLICE_LEVELS_DISCRETE` : list of integers indicating slice levels for the discrete part of the grid, only for DD systems
- `LOWER_LIMIT_IS_NOT_CONSTRAINT` : list of booleans indicating whether the lower limits of each dimension of the state space are constraints or not. true means that exceeding the lower limit is allowed
- `UPPER_LIMIT_IS_NOT_CONSTRAINT` : list of booleans indicating whether the upper limits of each dimension of the state space are constraints or not. true means that exceeding the upper limit is allowed
- `HYBRID_CONTINUOUS_SUBGRID` : for hybrid systems only. groups the parameters related to the continuous part of the state grid
- `HYBRID_DISCRETE_SUBGRID` : for hybrid systems only. groups the parameters related to the discrete part of the state grid

### `GRID_PARAMETERS.HYBRID_CONTINUOUS_SUBGRID`

- `STATE_DIMENSION` : dimension of the continuous part of the state space
- `GRID_MAIN_DIR` : main direction of the continuous part of the grid, an integer between 0 and n-1. Only for HBS type grids
- `STATE_MAX_VALUES` : maximum values for each dimension of the continuous part of the state space
- `STATE_MIN_VALUES` : minimum values for each dimension of the continuous part of the state space
- `UPPER_LIMIT_IS_NOT_CONSTRAINT` : list of booleans indicating whether the upper limits of each dimension of the continuous part of the state space are constraints or not. true means that exceeding the upper limit is allowed
- `LOWER_LIMIT_IS_NOT_CONSTRAINT` : list of booleans indicating whether the lower limits of each dimension of the continuous part of the state space are constraints or not. true means that exceeding the lower limit is allowed
- `SLICE_LEVELS` : list of integers indicating slice levels for the continuous part of the grid, only for hybrid systems
- `SLICE_DIRECTIONS` : list of integers indicating slice directions for the continuous part of the grid, only for hybrid systems: 1: fixed direction, 0: free direction in the slice
- `STATE_PERIODIC` : list of booleans indicating whether each dimension of the continuous part of the state space is periodic or not, only for hybrid systems
- `STATE_GRID_POINTS` : number of grid points per dimension of the continuous part of the state space, only for hybrid systems

### `GRID_PARAMETERS.HYBRID_DISCRETE_SUBGRID`

- `STATE_DIMENSION` : dimension of the discrete part of the state space
- `SLICE_LEVELS_DISCRETE` : list of integers indicating slice levels for the discrete part of the grid, only for hybrid systems
- `SLICE_DIRECTIONS` : list of integers indicating slice directions for the discrete part of the grid, only for hybrid systems: 1: fixed direction, 0: free direction in the slice
- `STATE_GRID_POINTS` : number of grid points per dimension of the discrete part of the state space, only for hybrid systems

## `SYSTEM_PARAMETERS`

- `LIPSCHITZ_CONSTANT_COMPUTE_METHOD` : method for computing the Lipschitz constant of the dynamical system, among the following:
  - `ANALYTIC` : analytical computation of the Lipschitz constant, from a value provided by the user with the key `LIPSCHITZ_CONSTANT`
  - `ANALYTIC_CALC` : semi-analytical computation of the Lipschitz constant, from the Jacobian function providing the Jacobian of the dynamics. This function must be defined in the model .cpp by the user
  - `NUMERIC` : numerical computation of the Lipschitz constant, from a numerical approximation of the Jacobian of the dynamical system
- `DYN_BOUND_COMPUTE_METHOD` : method for computing the bound on the dynamics, among the following:
  - `ANALYTIC` : analytical computation of the bound on the dynamics, from a value provided by the user with the key `DYN_BOUND`
  - `ANALYTIC_CALC` : semi-analytical computation of the bound on the dynamics, from the localDynBounds function providing the Jacobian of the dynamics. This function must be defined in the model .cpp by the user
  - `NUMERIC` : numerical computation of the bound on the dynamics, from a numerical approximation of the Jacobian of the dynamical system
- `LIPSCHITZ_CONSTANT` : value of the Lipschitz constant of the dynamical system, only if `LIPSCHITZ_CONSTANT_COMPUTE_METHOD` is `ANALYTIC`
- `DYN_BOUND` : value of the bound on the dynamics, only if `DYN_BOUND_COMPUTE_METHOD` is `ANALYTIC`
- `DYNAMICS_TYPE` : type of dynamics, among the following:
  - `CC` : continuous time and state space dynamics
  - `DC` : discrete time and continuous state space dynamics
  - `DD` : discrete time and state space dynamics
  - `CH` : hybrid continuous time dynamics, with a continuous and a discrete part of the state space
  - `DH` : hybrid discrete time dynamics, with a continuous and a discrete part of the state space
- `IS_TIMESTEP_GLOBAL` : boolean indicating whether the time step is global or not. If true, the time step is the same for all grid points. If false, the time step may vary from one grid point to another, depending on the system dynamics
- `TIME_DISCRETIZATION_SCHEME` : time discretization scheme for continuous-time systems, among the following:
  - `EL` : explicit Euler
  - `RK2` : Runge-Kutta order 2
  - `RK4` : Runge-Kutta order 4
- `TIME_STEP_FACTOR` : multiplication factor for the time step, only for continuous-time systems
- `COST_LIPSCHITZ_CONSTANT` : Lipschitz constant of the cost function, only for continuous-time systems. This constant is used for computing the cost bound, only for continuous-time micro-macro systems
- `TIME_HORIZON` : time horizon for finite-horizon problems
- `COST_BOUND_CONSTANT` : constant for computing the cost bound, only for continuous-time micro-macro systems

## `ALGORITHM_PARAMETERS`

- `COMPUTE_MIN_TIME` : boolean indicating whether the minimum time function should be computed. Only for problems with a target
- `GRID_REFINMENTS_NUMBER` : only for BS type grids. Allows using the option of progressive grid refinement. This is an algorithmic optimization for better performance in some cases
- `COMPUTE_VIABLE_SET` : boolean indicating whether the viable set should be computed or not. If false, the set will be reloaded from the save of the last computation. Allows working with the set without recomputing it (generating trajectories, making saves)
- `SET_TYPE` : type of set to compute, among the following:
  - `VIAB` : viability kernel
  - `CAPT` : capture basin
  - `VIABG` : guaranteed viability kernel
- `ITERATION_STOP_LEVEL` : gives the possibility to stop iterations below a threshold of the number of points removed
- `SAVE_SUBLEVEL` : boolean indicating whether the sublevels of the viable set should be saved or not. A sublevel corresponds to the set of points that were removed at a given iteration of the algorithm. Only for MM grids
- `LEVEL` : level of the viable set to save, only for MM type grids
- `SAVE_VIABSET_LIGHT` : boolean indicating whether a "light" version of the viable set should be saved or not. This "light" version contains only the grid points that are in the viability kernel
- `INTERMEDIATE_SAVINGS` : only for BS type grids and when progressive grid refinements are enabled. Allows saving the kernel for each refinement
- `SAVE_BOUNDARY` : boolean indicating whether the boundary of the viable set should be saved or not
- `SAVE_PROJECTION` : boolean indicating whether the projection of the viable set should be saved or not
- `SAVE_SLICE`: boolean indicating whether a slice of the viable set should be saved or not
- `SAVE_SLICE_BOUND` : boolean indicating whether the boundary of the viable set slice should be saved or not
- `PROJECTION_AXIS` : list of integers indicating the projection axes for saving the projection of the viable set 


## `CONTROL_PARAMETERS`

- `CONTROL_DIMENSION` : dimension of the control space
- `CONTROL_MAX_VALUES` : maximum values for each dimension of the control space
- `CONTROL_MIN_VALUES` : minimum values for each dimension of the control space
- `CONTROL_GRID_POINTS` : number of grid points per dimension of the control space
- `CONTROL_TYCHASTIC_DIMENSION` : dimension of the stochastic part of the control space
- `CONTROL_TY_MAX_VALUES`: maximum values for each dimension of the stochastic part of the control space
- `CONTROL_TY_MIN_VALUES`: minimum values for each dimension of the stochastic part of the control space
- `CONTROL_TY_GRID_POINTS` : number of grid points per dimension of the stochastic part of the control space
- `CONTROL_HYBRID_TRANSITION_DIMENSION` : dimension of the hybrid transition part of the control space, only for hybrid systems
- `CONTROL_HT_MAX_VALUES`: maximum values for each dimension of the hybrid transition part of the control space, only for hybrid systems
- `CONTROL_HT_MIN_VALUES`: minimum values for each dimension of the hybrid transition part of the control space, only for hybrid systems
- `CONTROL_HT_GRID_POINTS`: number of grid points per dimension of the hybrid transition part of the control space, only for hybrid systems

## `TRAJECTORY_PARAMETERS`

- `DEFAULT_VALUES` : groups default parameters for trajectories, which can be used for all trajectories or for a specific trajectory
- `TRAJECTORY_SPECIFIC_VALUES`

### `TRAJECTORY_PARAMETERS` (per trajectory)

- `TRAJECTORY_TIME_HORIZON` : time horizon for trajectory computation
- `TRAJECTORY_TYPE`: type of trajectory, among the following:
  - `VD` : viable with default control (first viable control encountered)
  - `VL` : "Heavy" viable: piecewise constant control (constant as long as it is viable). Requires control initialization
- `INITIAL_POINT` : initial point of the trajectory, in the continuous state space
- `INITIAL_POINT_DISCRETE` : initial point of the trajectory, in the discrete state space. Only for DD systems
- `INITIAL_VALUE` : initial value of the trajectory, in the continuous state space. Allows initializing the trajectory to a given value instead of a grid point. Only for MM systems
- `INITIAL_VALUE_DISCRETE` : initial value of the trajectory, in the discrete state space. Allows initializing the trajectory to a given value instead of a grid point. Only for MM DD systems
- `INITIAL_CONTROL` : initial control of the trajectory, in the continuous control space. Allows initializing the trajectory to a given control instead of the default viable control. Only for "VL" type trajectories
- `REAL_TIME_STEPS_PER_DISCRETE_STEP` : number of real time steps per discrete time step, only for discrete-time systems
- `MAX_ANGLE_RADIANS` : maximum angle in radians for "VL" type trajectories, only for systems with a 2-dimensional control space. Allows limiting the angle between two successive controls to avoid "too turning" trajectories
- `MAX_ANGLE_DEGREES` : maximum angle in degrees for "VL" type trajectories, only for systems with a 2-dimensional control space. Allows limiting the angle between two successive controls to avoid "too turning" trajectories
- `SAVE_PICKING_STRATEGY`
- `ARE_STRATEGIES_GUARANTEED`
- `SEED`
- `TYCHE_PARAMETERS`
- `BUBBLE_RADIUS`
- `BUBBLE_INTERPRETATION`

### `TRAJECTORY_PARAMETERS[*].TYCHE_PARAMETERS`

- `DEFAULT_VALUES`
- `TYCHE_SPECIFIC_VALUES`

### `TRAJECTORY_PARAMETERS[*].TYCHE_PARAMETERS` (per entry)

- `TYCHE_DISTRIBUTION`
- `CONSTANT_TYCHE_VALUE`
- `MAX_NB_REROLLS`

## `MODEL_PARAMETERS`

- Free keys (not fixed in `ParametersManager`):
  - Parameter names are dynamic
  - Values can be scalars or lists

