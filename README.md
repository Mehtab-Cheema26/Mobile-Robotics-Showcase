# Mobile Robotics Showcase

A visual showcase of CSC477 Mobile Robotics projects at the **University of Toronto Mississauga**, spanning reactive navigation, mapping, state estimation, and motion planning. This repository contains demonstration videos and plots only; no course or assignment source code is included.

**Tech Stack:** Python · ROS · Gazebo · RViz · 2D LiDAR · PID · LQR · A* · Dijkstra · RRT · Kalman Filtering

## Wall Following

LiDAR-based wall following with PID control, demonstrated in one-sided and two-sided wall environments.

![Looping preview of one-sided and two-sided wall following](assets/wall_following/wall_following_preview.gif)

[▶ Watch the full wall-following video on YouTube](https://youtu.be/NEdtU0rBxX0) · One-sided and two-sided environments, shown at 4× speed.

## Occupancy Grid Mapping

**Effect of odometry noise on occupancy grid mapping.** Increasing heading and position uncertainty distorts reconstructed walls and reduces map clarity. The maps show free space, obstacles, and unexplored regions from robot sensor observations.

Map 0 is the noise-free odometry baseline. Below, σ denotes the standard deviation of the added noise.

| Map 0 | Map 1 | Map 2 | Map 3 | Map 4 |
| :---: | :---: | :---: | :---: | :---: |
| Heading σ: 0°<br>Position σ: 0 m | Heading σ: 2.5°<br>Position σ: 0 m | Heading σ: 5°<br>Position σ: 0 m | Heading σ: 2.5°<br>Position σ: 0.1 m | Heading σ: 5°<br>Position σ: 0.1 m |
| ![Occupancy map 0](assets/mapping/map_0_mehtab_cheema.png) | ![Occupancy map 1](assets/mapping/map_1_mehtab_cheema.png) | ![Occupancy map 2](assets/mapping/map_2_mehtab_cheema.png) | ![Occupancy map 3](assets/mapping/map_3_mehtab_cheema.png) | ![Occupancy map 4](assets/mapping/map_4_mehtab_cheema.png) |

![Accelerated looping preview of occupancy grid mapping in RViz](assets/mapping/mapping_preview.gif)

[▶ Watch the full mapping video on YouTube](https://youtu.be/64k_xQd-L_8) · Full demo shown at 4× speed; the GIF preview is accelerated further.

## Localization & Kalman Filtering

Visualizations of position and velocity estimation, ballistic trajectory filtering, and robot localization.

| Position & velocity — view 1 | Position & velocity — view 2 | Position & velocity — view 3 |
| :---: | :---: | :---: |
| ![Position and velocity Kalman filter view 1](assets/estimation/2d_position_velocity_kf_image1.png) | ![Position and velocity Kalman filter view 2](assets/estimation/2d_position_velocity_kf_image2.png) | ![Position and velocity Kalman filter view 3](assets/estimation/2d_position_velocity_kf_image3.png) |

| Ballistic trajectory | Localization |
| :---: | :---: |
| ![Ballistic trajectory Kalman filtering](assets/estimation/4d_ballistic_trajectory_images.png) | ![Robot localization visualization](assets/estimation/localization_image.png) |

## Path Planning & LQR Control

A* paths, Dijkstra search visualizations, and RRT results across three scenarios, followed by LQR control of a double integrator in the xy plane.

| Scenario | A* | Dijkstra | RRT |
| :---: | :---: | :---: | :---: |
| 0 | ![A-star result 0](assets/planning_control/astar_result_0_mehtab_cheema.png) | ![Dijkstra visited nodes 0](assets/planning_control/dijkstra_visited_0_mehtab_cheema.png) | ![RRT result 0](assets/planning_control/rrt_result_0_mehtab_cheema.png) |
| 1 | ![A-star result 1](assets/planning_control/astar_result_1_mehtab_cheema.png) | ![Dijkstra visited nodes 1](assets/planning_control/dijkstra_visited_1_mehtab_cheema.png) | ![RRT result 1](assets/planning_control/rrt_result_1_mehtab_cheema.png) |
| 2 | ![A-star result 2](assets/planning_control/astar_result_2_mehtab_cheema.png) | ![Dijkstra visited nodes 2](assets/planning_control/dijkstra_visited_2_mehtab_cheema.png) | ![RRT result 2](assets/planning_control/rrt_result_2_mehtab_cheema.png) |

![LQR double-integrator xy control](assets/planning_control/lqr_double_integrator_xy_mehtab_cheema.png)
