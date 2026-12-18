<h1 align="center">CCM-Nav</h1>

<p align="center"><strong>Cell-Inspired Cognitive Mapping for Goal-Directed Navigation in Unknown Environments</strong></p>

<p align="center">Turning partial observations and spatial experience into knowledge for action.</p>

<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#navigation-demos">Navigation Demos</a> ·
  <a href="#real-world-demos">Real-World Demos</a> ·
  <a href="#results">Results</a> ·
  <a href="#gazebo-demo">Gazebo</a> ·
  <a href="#real-world-demo-interacting-with-moving-pedestrians">Pedestrian Interaction</a> ·
  <a href="#real-world-demo-multi-goal-long-range-navigation">Multi-Goal Navigation</a>
</p>

<p align="center">
  <img src="github/framework.png" alt="CCM-Nav: cognitive map maintenance, differentiable cell interaction and memory readout, and waypoint selection" width="100%">
</p>

## 📢 Updates

- [x] [18 December 2026] Our new [long-range navigation demo](#real-world-demo-multi-goal-long-range-navigation) shows how CCM-Nav updates its waypoints as an operator changes the Go2’s destination during a long outdoor run.
- [x] [14 December 2026] We added a [real-world demo](#real-world-demo-interacting-with-moving-pedestrians) showing how CCM-Nav performs as the waypoint planner in a dynamic navigation system. A Unitree Go2 adjusts its course as a pedestrian repeatedly crosses its path, then passes when the way is clear.
- [x] [8 December 2026] We added some simulation demos for CCM-Nav. The Gazebo environment is based on OpenStreetMap (OSM) data from a real campus. It features a Unitree Go2 robot with an RL locomotion controller, along with interactive vehicle models and moving cylinders that represent pedestrians.
- [ ] Release the code for all versions of CCM-Nav.

## Overview

**CCM-Nav is a cell-inspired cognitive map modeling method for goal-directed navigation and autonomous exploration in unknown environments.** It combines local spatial encoding with persistent place and route memory, and learns how spatial cues interact and how stored knowledge is retrieved for action evaluation.

The cognitive map evolves as the robot observes and moves. A fixed navigation policy uses this maintained spatial knowledge to select successive waypoints; downstream planning and control execute the selected targets.

- **Construct spatial knowledge online.** A local graph organizes observed traversable space, while persistent memory retains places and routes beyond the current local window.
- **Learn how spatial cues work together.** Boundary and motion information modulate local spatial representations through independent cell-interaction pathways.
- **Retrieve knowledge relevant to actions.** Route-aware memory attention relates candidate directions to stored route entry, length, and availability.
- **Support navigation and exploration.** Point-goal navigation and goal-free exploration share the cognitive-map design, with task-specific observations, objectives, and checkpoints.

### Cognitive Map Maintenance

<p align="center">
  <img src="github/cognitive_map.png" alt="Successive local graph windows with places and routes retained in persistent memory" width="100%">
</p>

As the local window advances, earlier places and traversed connections remain available in memory. Local observations and retained experience jointly inform later decisions.

<details>
<summary><strong>Cell interaction and route-aware memory readout</strong></summary>

<p align="center">
  <img src="github/interaction_readout.png" alt="Independent boundary and head-direction gates, graph encoding, route-aware attention, and residual memory fusion" width="100%">
</p>

Grid-cell geometry, boundary information, movement direction, and place history are encoded into local graph features. These features query selected memory records through route-aware attention. The fused representation supports waypoint scoring and relative travel-cost prediction.

</details>

## Navigation Demos

<p align="center">
  <img src="github/navigation_process.png" alt="Three illustrative navigation sequences from initial observation through intermediate navigation to goal arrival" width="100%">
</p>

**Observed space expands, the local graph follows the robot, and the executed trajectory connects start to goal.** These illustrative sequences come from training rollouts; benchmark results are reported separately below.

<details>
<summary><strong>Animated training rollouts with cell and memory diagnostics</strong></summary>

<table>
  <tr>
    <td align="center"><a href="github/navigation_01.gif"><img src="github/navigation_01.gif" alt="m6.3 navigation training rollout at episode 3000" width="320"></a></td>
    <td align="center"><a href="github/navigation_02.gif"><img src="github/navigation_02.gif" alt="m6.3 navigation training rollout at episode 5000" width="320"></a></td>
    <td align="center"><a href="github/navigation_03.gif"><img src="github/navigation_03.gif" alt="m6.3 navigation training rollout at episode 7000" width="320"></a></td>
  </tr>
  <tr>
    <td align="center">Episode 3000</td>
    <td align="center">Episode 5000</td>
    <td align="center">Episode 7000</td>
  </tr>
</table>

The animations show the latest training trajectories and their spatial diagnostics. Click an animation to inspect it at full resolution. 

</details>

## Real-World Demos

The same simulation-trained CCM-Nav navigation policy is deployed in previously unseen indoor and outdoor environments **without additional training or fine-tuning**. CCM-Nav maintains its cognitive map and selects successive waypoints online, while CMU-Exploration handles local planning and tracking.

<table>
  <tr>
    <th align="center">Indoor Navigation</th>
    <th align="center">Outdoor Navigation</th>
  </tr>
  <tr>
    <td align="center"><a href="github/real_world_indoor.gif"><img src="github/real_world_indoor.gif" alt="Real-world indoor RViz recording showing observed-map updates and the executed navigation trajectory" width="480"></a></td>
    <td align="center"><a href="github/real_world_outdoor.gif"><img src="github/real_world_outdoor.gif" alt="Real-world outdoor RViz recording showing observed-map updates and the executed navigation trajectory" width="480"></a></td>
  </tr>
  <tr>
    <td align="center">Corridor junctions and a narrow passage</td>
    <td align="center">Building-side roadway</td>
  </tr>
</table>

Two more outdoor tests show how the Go2 responds to [a pedestrian crossing its path](#real-world-demo-interacting-with-moving-pedestrians) and [repeated changes of destination](#real-world-demo-multi-goal-long-range-navigation).

## Results

### Goal-Directed Navigation

Reported travel-distance comparison on the same **100 unseen test maps** and start–goal pairs:

| Method | Mean travel distance ± standard deviation (pixels) ↓ |
| --- | ---: |
| BIT\* | 275.2 ± 130.4 |
| D\* Lite | 224.6 ± 85.9 |
| CA | 253.9 ± 112.4 |
| Inpaint+A\* | 231.1 ± 125.8 |
| CogniPlan | 222.1 ± 64.7 |
| **CCM-Nav** | **207.7 ± 63.9** |

CCM-Nav achieves a **100% navigation success rate**, with **6.7% shorter mean travel distance** than CogniPlan. The reported overall inference comparison gives a **2.4× speedup**.

Baseline travel-distance statistics follow the published [CogniPlan comparison](https://proceedings.mlr.press/v305/wang25d.html). 

## Gazebo Demo

The default campus mission sends the Unitree Go2 from the West Gate toward the South Gate along a planned route of about 663 m. The replay shows the robot leaving the West Gate and navigating among pedestrians along the campus route.

<p align="center">
  <a href="github/sim_demo3.gif"><img src="github/sim_demo3.gif" alt="Go2 navigating among pedestrians on campus, with the Gazebo scene on the left and RViz perception and planning on the right" width="832"></a>
</p>

CCM-Nav selects the next waypoint as a subgoal each time the robot reaches its current one. Safe-Nav tracks moving objects, uses [MHTraj](https://github.com/iRobotVision/socialea-human) to forecast their trajectories, and adjusts the local path. The simulated pedestrians respond to the robot's position and motion by waiting, resuming a crossing, or detouring when space permits. In RViz, the orange marker indicates the active waypoint. 

We also evaluated dynamic navigation in simulation under a strict Dijkstra route constraint. In this setting, CCM-Nav selects waypoints only near the global path computed by Dijkstra to support safe navigation in human-centered environments.

<p align="center">
  <a href="github/gazebo-demo-2.gif"><img src="github/gazebo-demo-2.gif" alt="Go2 reaching its first two campus waypoints under a Dijkstra route constraint" width="832"></a>
</p>

## Real-World Demo: Interacting with Moving Pedestrians

On an outdoor access road, a pedestrian walks back and forth across the path of a Unitree Go2. In the first clip, the Go2 changes direction as the pedestrian doubles back. In the second, the robot passes the pedestrian and steps over the speed bump.

<p align="center">
  <a href="github/real_world_pedestrian_avoidance.gif"><img src="github/real_world_pedestrian_avoidance.gif" alt="A pedestrian crosses in front of the Go2 on the left. The synchronized RViz view on the right shows the tracked pedestrian, predicted motion, and the robot’s next waypoint." width="900"></a>
</p>

The **outdoor footage on the left** and the **RViz view on the right** are synchronized and play at 2× speed. The pedestrian’s face is obscured for privacy.

FAST-LIO estimates the robot’s pose from LiDAR and IMU data. **CCM-Nav selects the next waypoint** (orange sphere). The local planner uses the pedestrian’s tracked position (green box) and predicted trajectories (cyan lines) to update the robot’s path.

## Real-World Demo: Multi-Goal Long-Range Navigation

We tested whether the Unitree Go2 could adapt to repeated changes of destination during a single outdoor run. Using **2D Nav Goal** in RViz, the operator switched from **Goal 02 to Goal 03** while the Go2 was still moving.

<p align="center">
  <a href="github/real_world_multi_goal_navigation.gif"><img src="github/real_world_multi_goal_navigation.gif" alt="The Go2 changes course outdoors as the operator sets new goals. RViz shows the goal and the next CCM-Nav waypoint on the right." width="720"></a>
  <br>
  <a href="github/real_world_multi_goal_navigation.gif">Open GIF</a> · 8.66 MB · 47.2 seconds · 6× playback
</p>

The **outdoor footage on the left** shows the Go2’s motion. In the **RViz view on the right**, the pink ring marks the operator’s destination and the orange sphere marks the next waypoint selected by CCM-Nav. During gaps in the outdoor footage, the GIF shows RViz alone.

The status bar shows the Go2 reaching Goal 05. Goal 09 is still active when the clip ends.
