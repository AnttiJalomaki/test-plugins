# OMPL, CHOMP, and Trajectory Processing

## CHOMP initialization and optimization

### CHOMP trajectory initialization

In the robot's `config/chomp_planning.yaml`, `trajectory_initialization_method` accepts `quintic-spline`, `linear`, or `cubic` to interpolate between the start and goal. Use `fillTrajectory` to seed CHOMP with a path from another planner such as OMPL.

```yaml
trajectory_initialization_method: fillTrajectory
```

### CHOMP optimization stopping limits

`max_iterations_after_collision_free` caps the number of optimization iterations after CHOMP finds a collision-free path. `planning_time_limit` and `max_iterations` cap the overall optimization time and iteration count.

### CHOMP cost weights

Set the overall smoothness and obstacle contributions with `smoothness_cost_weight` and `obstacle_cost_weight`, and weight the individual smoothness terms with `smoothness_cost_velocity`, `smoothness_cost_acceleration`, and `smoothness_cost_jerk`. An `obstacle_cost_weight` of `0.0` removes the obstacle term from the objective.

### CHOMP obstacle clearance and cost

`collision_clearance` sets the minimum obstacle clearance used by the optimizer, and `collision_threshold` sets its collision cost threshold. The tutorial gives `ridge_factor: 0.001` as an example for obstacle avoidance at the cost of some trajectory smoothness.

### CHOMP optimizer updates

Set `use_pseudo_inverse: true` to enable pseudoinverse calculations and tune `pseudo_inverse_ridge_factor` in that mode. `joint_update_limit` bounds joint changes during optimization, and `use_stochastic_descent: true` makes the optimizer use a randomly selected trajectory point for each update.

### CHOMP failure recovery

Set `enable_failure_recovery: true` to retry with varied optimizer parameters when the initial attempt fails. `max_recovery_attempts` caps the retries after that initial attempt.

```yaml
enable_failure_recovery: true
max_recovery_attempts: 2
```

### Unused or commented CHOMP settings

The tutorial lists `hmc_stochasticity`, `hmc_annealing_factor`, `hmc_discretization`, `use_hamiltonian_montecarlo`, `animate_endeffector`, `animate_endeffector_segment`, `animate_path`, `random_jump_amount`, and `add_randomness` as unused or commented out.

## MoveIt 1 Melodic planning adapters

### MoveIt 1 CHOMP optimizer adapter

The MoveIt 1 Melodic tutorial puts `chomp/OptimizerAdapter` in the base planner's ordered `planning_adapters` launch argument, where the adapter calls OMPL or STOMP before optimizing its result. Load the base planner's YAML and `chomp_planning.yaml` in that pipeline and set CHOMP's `trajectory_initialization_method` to `fillTrajectory`.

### MoveIt 1 STOMP smoothing adapter

The Melodic tutorial marks `stomp_moveit/StompSmoothingAdapter` as work in progress and shows it smoothing a path from OMPL or CHOMP. Load both planners' YAML files in the pipeline and set `initialization_method` to `4` in `stomp_planning.yaml` to seed STOMP with the base planner's path.

```yaml
initialization_method: 4
```

## OMPL configuration from the MoveIt 1 guide

### OMPL optimization objectives

The MoveIt 1 OMPL guide sets `optimization_objective` on a planner configuration in `ompl_planning.yaml`. The available values are `PathLengthOptimizationObjective` (the default), `MechanicalWorkOptimizationObjective`, `MaximizeMinClearanceObjective`, `StateCostIntegralObjective`, and `MinimaxObjective`.

```yaml
planner_configs:
  RRTstarkConfigDefault:
    type: geometric::RRTstar
    optimization_objective: MaximizeMinClearanceObjective
    termination_condition: "CostConvergence[10,0.1]"
```

### OMPL termination conditions

In the same planner configuration, set `termination_condition` to `Iteration[num]` with a positive integer, `ExactSolution` to stop at the first exact solution, or `CostConvergence[solutionsWindow,epsilon]` to stop once the moving average of solution costs has converged within the relative threshold. The convergence option requires OMPL 1.5.0 or newer, and `MotionPlanRequest.allowed_planning_time` caps all three modes.

### OMPL projection and sampling

`projection_evaluator` accepts joints or links for coverage estimation in planners such as KPIECE, BKPIECE, LBKPIECE, and PDST. For orientation path constraints, the default sampling uses Cartesian poses and IK, while setting the planning group's `enforce_joint_model_state_space: true` switches to joint-space rejection sampling.

### OMPL geometric post-processing

Geometric smoothing uses the time left in `allowed_planning_time` after planning. Increasing `num_planning_attempts` gives path hybridization more candidate paths to combine.

### OMPL roadmap reuse

Enable `multi_query_planning_enabled` for PRM, PRM*, LazyPRM, or LazyPRM* to keep the roadmap between requests. The lazy variants revalidate nodes and edges as needed for a scene with small changes, the non-lazy variants assume a static scene, and large scene changes call for a fresh roadmap.

```yaml
planner_configs:
  SaveLazyRoadmap:
    type: geometric::LazyPRMstar
    multi_query_planning_enabled: 1
    store_planner_data: 1
    load_planner_data: 0
    planner_data_path: /tmp/roadmap.graph
```

The planner writes the roadmap when its instance is destroyed. To read it in another run, set `load_planner_data: 1` and `store_planner_data: 0` at the same path, or set both flags to `0` for reuse within the node's lifetime only. Disk I/O requires OMPL 1.5.0 or newer.
