# Isaac Sim / Nova Carter Research Roadmap

## Goal and current status

Build a reproducible simulation and benchmarking platform connecting 3D vision, multi-sensor fusion and robotics simulation. Isaac Sim with Nova Carter is the selected starting point; **installation, simulator execution, sensor integration and experiments remain pending** as of 6 December 2026.

The [daily research log](../logs/2026-12-06.md) records the initial environment checks reported in the paper_reading discussion. Vulkan GPU enumeration is an environment check, not proof of Isaac Sim compatibility or RTX rendering.

## Three research lines

| Line | Research scope | Planned evaluation |
| --- | --- | --- |
| Learning-based 3D computer vision | Feed-forward reconstruction and trajectory estimation using VGGT, CUT3R and related methods; multi-modal 3D Gaussian Splatting | Ground-truth trajectory and geometry comparisons; ATE, RPE, scale error and compute cost |
| Multi-sensor fusion | Camera-LiDAR-IMU calibration, VIO/LIO, observability and degeneracy, noise and synchronization errors | OpenVINS and FAST-LIO2 baselines under controlled sensor and scene conditions |
| Robotics simulation and AI agents | Physics-based scenes, programmable editing, synthetic datasets and experiment design | Repeatable controlled experiments, failure-case discovery and eventual real-data validation |

Continue the existing [OpenVINS](openvins.md) and [FAST-LIVO2](fastlivo2.md) reproduction work as independent baselines. Their previous integration results do not imply that either has been connected to Isaac Sim.

## Intended platform and data flow

**Isaac Sim → Nova Carter → ROS 2 Bridge → synchronized sensor dataset and ground truth → algorithm benchmarks → evaluation**

The intended sensor suite includes RGB/stereo cameras, a Hesai XT32 LiDAR and an IMU. Exact Nova Carter asset contents, sensor models, ROS 2 support and functionality in the initially selected Isaac Sim 4.5.0 must be checked before implementation. This is a target configuration, not an inventory already verified in a running simulator.

Keep scene geometry, ground-truth poses, calibration, coordinate-frame conventions, sensor timestamps, trajectories and recording settings with each dataset. Plan to record rosbag2 and export trajectories in a common evaluation format.

## Phase 1 — Simulation infrastructure

- [ ] Complete the Isaac Sim package download, integrity check and user-level installation.
- [ ] Validate compatibility with the existing server driver through an actual headless run and RTX rendering test.
- [ ] Establish WebRTC access.
- [ ] Load Nova Carter and verify its available sensors.
- [ ] Configure the ROS 2 Bridge and verify topics, message types, frames and simulation time.
- [ ] Record RGB, LiDAR, IMU and ground truth; inspect synchronization and calibration.
- [ ] Export and replay a first rosbag2 dataset.

**First minimum pipeline:** Isaac Sim → Nova Carter → ROS 2 → sensor dataset → VGGT → ground-truth trajectory evaluation.

## Phase 2 — Algorithm benchmarking

- [ ] Build a common trajectory export and evaluation pipeline.
- [ ] Integrate VGGT and then other feed-forward reconstruction/pose methods.
- [ ] Integrate OpenVINS and FAST-LIO2 as appropriate sensor baselines.
- [ ] Evaluate ATE, RPE, scale error, runtime and memory on matched data.
- [ ] State alignment rules, coordinate transforms, timestamps and metric units explicitly.
- [ ] Compare traditional and learning-based approaches under controlled changes.
- [ ] Test low light, low texture, repetitive geometry, dynamic objects, sensor noise and timing errors.

No trajectory or reconstruction metrics have yet been produced for this simulation project.

## Phase 3 — AI Scene Editing Agent

Use an LLM to plan experiments and call structured tools implemented through OpenUSD and Isaac Sim Python APIs. Start with a deterministic Python operation that changes one light after Nova Carter runs successfully; add language interaction only after the operation is validated.

Planned tool groups:

- Inspect scene structure and sensor configuration.
- Add/remove objects and edit transforms, materials and lights.
- Configure sensors and robot trajectories.
- Validate scenes, record datasets and evaluate trajectories.
- Save configuration versions, change logs and rollback points.

A controlled example is to reduce lighting to 30% while retaining the baseline trajectory, then compare trajectory errors. Scene editing, recording and evaluation interfaces are proposed custom tools, not existing native Isaac Sim JSON APIs.

The longer-term loop is **request → experiment plan → validated scene edits → data generation → benchmark → analysis → next hypothesis**. Agent explanations of failure are hypotheses that require controlled repetitions and real-data validation.

## Phase 4 — Virtual Calibration Factory

Investigate practical calibration problems: low success rates, long calibration cycles, empirical target placement and limited operator feedback.

- [ ] Run Monte Carlo studies over sensor noise, extrinsic perturbations and scene layouts.
- [ ] Optimize calibration target placement.
- [ ] Plan active calibration trajectories.
- [ ] Assess observability and degeneracy during acquisition.
- [ ] Evaluate data quality and design useful operator feedback.
- [ ] Validate promising simulation results on real sensor data.

These are planned research questions; no calibration factory or calibration experiments have been implemented.

## Reproducibility and next actions

Reuse existing implementations and reference platforms. Record software commits and versions, scene/configuration identifiers, random seeds, dataset settings and evaluation conventions. Keep shared-server changes within the user environment; avoid unnecessary driver or system changes. Bound automated experiment time and disk usage.

Immediate priority after the discussion is to improve slides and prepare for two meetings in the week of 7 December 2026. Resume the installation/headless milestone after that preparation.
