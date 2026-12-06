# Isaac Sim / Nova Carter Research Roadmap

## Goal and current status

Build a reproducible simulation and benchmarking platform connecting 3D vision, multi-sensor fusion and robotics simulation. As of 6 December 2026, **Isaac Sim 4.5.0 headless RTX rendering, initial WebRTC access, Hello World and Nova Carter loading, visible sensor nodes and an initial stationary physics check are confirmed in the discussion**. Sensor data, motion control, ROS 2 integration and dataset/algorithm experiments remain pending; WebRTC continuity is unreliable.

The [daily research log](../logs/2026-12-06.md) records the environment, observed performance, evidence limits and next checks from paper_reading. These are reported session results, not tests rerun during documentation. Internal host identifiers and IP addresses are omitted from this public wiki.

## Three research lines

| Line | Research scope | Planned evaluation |
| --- | --- | --- |
| Learning-based 3D computer vision | Feed-forward reconstruction and trajectory estimation using VGGT, CUT3R and related methods; multi-modal 3D Gaussian Splatting | Ground-truth trajectory and geometry comparisons; ATE, RPE, scale error and compute cost |
| Multi-sensor fusion | Camera-LiDAR-IMU calibration, VIO/LIO, observability and degeneracy, noise and synchronization errors | OpenVINS and FAST-LIO2 baselines under controlled sensor and scene conditions |
| Robotics simulation and AI agents | Physics-based scenes, programmable editing, synthetic datasets and experiment design | Repeatable controlled experiments, failure-case discovery and eventual real-data validation |

Continue the existing [OpenVINS](openvins.md) and [FAST-LIVO2](fastlivo2.md) reproduction work as independent baselines. Their previous integration results do not imply that either has been connected to Isaac Sim.

## Intended platform and data flow

**Isaac Sim → Nova Carter → ROS 2 Bridge → synchronized sensor dataset and ground truth → algorithm benchmarks → evaluation**

The loaded `Nova_Carter_ROS.usd` asset has visible nodes for 4 Hawk assemblies, 4 Owl assemblies, 2 RPLidar components, `PandarXT_32_10hz` and `chassis_imu`. Node presence is confirmed; camera images, point clouds, IMU samples, actual rates and calibration remain unverified. ROS 2 Bridge startup failed and requires diagnosis.

Keep scene geometry, ground-truth poses, calibration, coordinate-frame conventions, sensor timestamps, trajectories and recording settings with each dataset. Plan to record rosbag2 and export trajectories in a common evaluation format.

## Phase 1 — Simulation infrastructure

- [x] Complete user-level Isaac Sim 4.5.0 installation and launch.
- [x] Demonstrate headless RTX rendering on RTX 4090 / driver 570.144 / Ubuntu 22.04.4.
- [x] Establish initial WebRTC access with client 1.0.6.
- [x] Load Hello World and Nova Carter; inspect visible sensor nodes.
- [x] Pass an initial stationary physics sanity check, as reported by the user.
- [ ] Record package integrity checksum and reproducible launch/configuration details.
- [ ] Diagnose intermittent streaming disconnects with correlated client/server logs; SSL error -101 is not a confirmed cause.
- [ ] Verify Hawk camera images, LiDAR point clouds, IMU samples and sensor parameters.
- [ ] Verify controlled robot motion and sustained physics behavior.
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

On 7 December 2026, resume at step 29: verify Hawk camera images, then LiDAR, IMU and controlled motion; diagnose ROS 2 Bridge and streaming. Continue slide and meeting preparation in parallel. Static observations of 58–59 FPS at 1280 × 720 and about 2–3 GB VRAM do not establish active sensor performance or streaming stability.
