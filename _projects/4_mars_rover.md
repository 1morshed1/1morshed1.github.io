---
layout: page
title: Mars rover autonomy in ROS 2
description: A simulated rocker-bogie rover whose body and flight computer run on separate machines over a 100 Mb/s link
img: assets/img/projects/mars_rover.gif
importance: 1
category: robotics
---

A simulated rocker-bogie rover in a Mars yard, split across two machines the way a real rover separates its body from its flight computer. One PC runs Gazebo Harmonic (rover, terrain, GPU sensors) and the ground station. A second computer runs state estimation, SLAM, hazard mapping, Nav2 and missions in a `ros:jazzy` container, and sees the sensors only through a 100 Mb/s link.

{% include figure.liquid loading="eager" path="assets/img/projects/mars_rover.gif" title="Nav2 mission planned and driven on the rover computer" class="img-fluid rounded z-depth-1" %}

**Highlights.**

- **Link budget, measured.** Raw sensor streams saturate the 100 Mb/s link; compressed autonomy inputs need about 7 Mb/s. Cyclone DDS was chosen after measurement.
- **Deterministic world generator.** Terrain, Golombek–Rapp rock distributions, missions and ground-truth hazard maps from a seed.
- **Honest baseline.** Off-the-shelf estimation and Nav2 complete only 1 of 10 development missions, because of odometry drift and slopes the costmap cannot see. That is the baseline for my own C++ components: an EKF fusing wheel odometry and IMU, and a Nav2 slope-hazard costmap layer.

**Code:** [github.com/1morshed1/mars-rover-ros2](https://github.com/1morshed1/mars-rover-ros2)
