# Mobile Robotics Showcase

A visual showcase of CSC477 Mobile Robotics projects at the **University of Toronto Mississauga**. These simulations and numerical experiments explore how a robot reacts to nearby walls, builds a map, estimates uncertain motion, and plans or controls movement.

| Project | Engineering question | Evidence shown |
| :--- | :--- | :--- |
| [Wall Following](#wall-following) | How can a robot follow a wall using local sensor feedback? | Gazebo demonstrations in two wall environments |
| [Occupancy Grid Mapping](#occupancy-grid-mapping) | How does uncertainty in robot pose affect the reconstructed map? | Mapping animation and five odometry-noise conditions |
| [Localization & Kalman Filtering](#localization--kalman-filtering) | How can motion models and noisy observations improve state estimates? | Uncertainty ellipses, ballistic estimates, and landmark-based localization |
| [Path Planning & LQR Control](#path-planning--lqr-control) | How can a system choose a route and control motion over time? | A*, Dijkstra, RRT, and a two-stone LQR simulation |

This repository contains visual results and explanations only; no course or assignment source code is included. Click any plot to inspect the full-size image. Full video links appear below the animated previews.

**Tech Stack:** Python · ROS · Gazebo · RViz · 2D LiDAR · PID · LQR · A* · Dijkstra · RRT · Kalman Filtering

## Wall Following

**Goal:** Follow a wall at a desired distance while navigating changes in wall direction, corners, and wall ends in a Gazebo simulation of a Husky mobile robot.

The controller uses 2D LiDAR ranges to estimate the distance and orientation of the wall on the robot's right. A short look-ahead distance helps estimate the upcoming offset. A PID-based feedback controller converts the distance error into an angular velocity command, with steering limits and separate behavior for nearby frontal obstacles or missing wall observations.

**What to watch:** The robot adjusts its heading as the wall geometry changes. The first clip has one-sided walls; the second places the robot in a two-sided corridor. This is reactive navigation driven by local scan data.

![Looping preview of one-sided and two-sided wall following](assets/wall_following/wall_following_preview.gif)

[▶ Watch the full wall-following video on YouTube](https://youtu.be/NEdtU0rBxX0) · One-sided and two-sided environments, shown at 4× speed.

## Occupancy Grid Mapping

**Goal:** Reconstruct a 2D environment by combining LiDAR scans with supplied robot pose estimates. Each scan contributes evidence about which grid cells are free or occupied.

**How to read the maps:** Light cells represent free space, black cells represent occupied space, and gray cells represent unknown space. The colored scan points and robot marker are visualization overlays.

**Effect of odometry noise:** Errors in estimated heading or position place scan observations at incorrect locations. This distorts wall boundaries and reduces map clarity, as the comparisons below illustrate.

Map 0 is the noise-free odometry baseline. Below, σ denotes the standard deviation of the added noise.

| Map 0 | Map 1 | Map 2 | Map 3 | Map 4 |
| :---: | :---: | :---: | :---: | :---: |
| Heading σ: 0°<br>Position σ: 0 m | Heading σ: 2.5°<br>Position σ: 0 m | Heading σ: 5°<br>Position σ: 0 m | Heading σ: 2.5°<br>Position σ: 0.1 m | Heading σ: 5°<br>Position σ: 0.1 m |
| ![Occupancy map 0](assets/mapping/map_0_mehtab_cheema.png) | ![Occupancy map 1](assets/mapping/map_1_mehtab_cheema.png) | ![Occupancy map 2](assets/mapping/map_2_mehtab_cheema.png) | ![Occupancy map 3](assets/mapping/map_3_mehtab_cheema.png) | ![Occupancy map 4](assets/mapping/map_4_mehtab_cheema.png) |

![Accelerated looping preview of occupancy grid mapping in RViz](assets/mapping/mapping_preview.gif)

[▶ Watch the full mapping video on YouTube](https://youtu.be/64k_xQd-L_8) · Full demo shown at 4× speed; the GIF preview is accelerated further.

## Localization & Kalman Filtering

These experiments examine both an estimated state and the uncertainty around it. The Kalman filter examples combine model predictions with noisy position measurements; the localization example estimates a trajectory from motion constraints and ranges to known landmarks.

### Position–velocity uncertainty: predict and correct

**Goal:** Estimate the position and velocity of a point moving along one dimension. The state is `[position, velocity]`, and the sensor measures position only.

**How to read the ellipses:** The horizontal axis is position and the vertical axis is velocity. These are plots of joint state uncertainty, rather than spatial trajectories. Each blue ellipse is centered on the estimated state; its size and tilt reflect the covariance.

| Initial estimate | After motion prediction | After position measurement |
| :---: | :---: | :---: |
| ![Initial position-velocity uncertainty: a tall blue ellipse](assets/estimation/2d_position_velocity_kf_image1.png) | ![Predicted position-velocity uncertainty: a tilted blue ellipse](assets/estimation/2d_position_velocity_kf_image2.png) | ![Corrected position-velocity uncertainty: a smaller blue ellipse](assets/estimation/2d_position_velocity_kf_image3.png) |

The initial estimate has high velocity uncertainty. Predicting forward couples position and velocity, producing the tilted ellipse. Incorporating a position measurement contracts the uncertainty in both quantities because they are correlated after prediction.

### Ballistic trajectory: estimating position and velocity

**Goal:** Track a simulated projectile with a four-state Kalman filter: horizontal and vertical position, plus horizontal and vertical velocity. The motion model includes gravity, while measurements provide noisy position observations.

| Panel | Axes | What the visual elements mean |
| :--- | :--- | :--- |
| Position trajectory | `px`: horizontal position; `py`: vertical position | Red: true trajectory. Blue: Kalman estimate. Green crosses: noisy position measurements. |
| Vertical velocity | Horizontal: simulation time step; vertical: `vy` | Red: true vertical velocity. Blue: estimated vertical velocity, inferred from position measurements and the motion model. |

The shaded blue bands show the estimate plus or minus three standard deviations of the plotted vertical quantity: `py` in the position panel and `vy` in the velocity panel. They narrow as observations reduce uncertainty. The initial mismatch makes the correction toward the true motion visible.

![Ballistic position trajectory and vertical-velocity estimation](assets/estimation/4d_ballistic_trajectory_images.png)

### Localization from ranges to known landmarks

**Goal:** Estimate a sequence of 2D robot positions using known motion inputs and noisy distance measurements to fixed, identified landmarks. A nonlinear least-squares solver fits the trajectory to the motion and range constraints.

**How to read the plot:** Red points and lines show the simulated true states; blue points and lines show the estimated states. Yellow stars mark known landmarks, with numbers identifying each landmark. Dashed gray connections indicate which landmark ranges were observed at each state. Both axes are spatial coordinates.

The close alignment of the red and blue trajectories illustrates reconstruction of this simulated motion from noisy observations. This panel shows a batch least-squares estimate.

![Range-based least-squares localization: estimated and true trajectories with landmark observations](assets/estimation/localization_image.png)

## Path Planning & LQR Control

### Planning routes through an obstacle map

**Goal:** Connect a start position to a goal through free space in a 2D obstacle map. The gallery shows three planning approaches:

| Planner | Approach | How to read its images |
| :--- | :--- | :--- |
| A* | Grid search combining accumulated path cost with a Euclidean heuristic toward the goal | Blue line: returned path |
| Dijkstra | Grid search ordered by accumulated path cost | Blue line: returned path |
| RRT | A rapidly exploring random tree grows toward sampled positions and checks candidate connections against obstacles | Blue branches: explored tree. Red line: selected route. |

**Start and goal markers:** Each image labels the **START with a green circle** and the **GOAL with a purple diamond**. All examples start near the upper-left corner; the goal marker identifies the other endpoint of the displayed route. The legend above each map repeats these shapes and colors.

Across the planning images, black regions are obstacles and white regions are free space. The row numbers identify the saved examples. **RRT examples 1 and 2 use different goals from the corresponding A* and Dijkstra examples**, so read each image's goal marker individually. Use these qualitative examples to inspect route geometry and the RRT exploration tree; they are not a benchmark of runtime or path length. Basic RRT routes can be jagged and vary between runs because sampling is random.

| Example | A* | Dijkstra | RRT |
| :---: | :---: | :---: | :---: |
| 0 | ![A-star example 0 with start and goal markers](assets/planning_control/astar_result_0_mehtab_cheema.png) | ![Dijkstra example 0 with start and goal markers](assets/planning_control/dijkstra_visited_0_mehtab_cheema.png) | ![RRT example 0 with start and goal markers](assets/planning_control/rrt_result_0_mehtab_cheema.png) |
| 1 | ![A-star example 1 with start and goal markers](assets/planning_control/astar_result_1_mehtab_cheema.png) | ![Dijkstra example 1 with start and goal markers](assets/planning_control/dijkstra_visited_1_mehtab_cheema.png) | ![RRT example 1 with start and goal markers](assets/planning_control/rrt_result_1_mehtab_cheema.png) |
| 2 | ![A-star example 2 with start and goal markers](assets/planning_control/astar_result_2_mehtab_cheema.png) | ![Dijkstra example 2 with start and goal markers](assets/planning_control/dijkstra_visited_2_mehtab_cheema.png) | ![RRT example 2 with start and goal markers](assets/planning_control/rrt_result_2_mehtab_cheema.png) |

### LQR control: bringing two simulated curling stones together

**Goal:** Control two objects with planar position–velocity dynamics and friction so their separation and velocities decrease. A finite-horizon linear quadratic regulator (LQR) computes feedback gains that balance relative-position error, motion, and control effort.

**What is happening:** Two simulated stones start apart and moving in different directions. Feedback control bends their motion so they approach one another and slow down. Their paths converge near `(10, 25)`; this is the resulting meeting location under the relative-position objective.

| Object | Initial position `(x, y)` | Initial velocity `(vx, vy)` | Curve |
| :--- | :--- | :--- | :--- |
| Stone 1 | `(5, 10)` | `(10, -5)` | Blue |
| Stone 2 | `(15, 40)` | `(-10, 5)` | Orange |

**How to read the plot:** Start labels identify each stone's initial location, arrows along the colored curves show motion direction, and the meeting location is marked where the paths converge. The horizontal and vertical axes are spatial coordinates `x` and `y`; each curve traces an object's position over time. The initial velocities explain why the stones first curve outward before turning toward the shared location.

![LQR trajectories with labeled starts, motion arrows, and the meeting location near 10, 25](assets/planning_control/lqr_double_integrator_xy_mehtab_cheema.png)
