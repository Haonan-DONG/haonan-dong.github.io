# CARLA Simulation

## Goal and current status

Build an outdoor multi-sensor simulation and benchmarking platform for autonomous vehicles and mobile mapping systems. UAV surveying is a potential extension using controlled aerial sensor trajectories; realistic flight dynamics are not yet established. CARLA complements Isaac Sim rather than replacing it. As of 12 December 2026, CARLA 1.0 headless startup, Python connectivity, map discovery and autonomous vehicle motion were reported successful. RGB camera acquisition remains blocked by a Vulkan memory allocation failure.

## Platform architecture

CARLA → vehicle motion and scene → camera, LiDAR, IMU, radar, GNSS and ground truth → synchronized dataset and adapters → SLAM algorithms → evaluation. Keep sensor interfaces, coordinate transforms, raw GNSS simulation and evaluation independent of the simulator so other platforms and real datasets can reuse them.

## Phase 1 — Basic simulation

- [x] Install CARLA 1.0 on Ubuntu 22.04 and start the headless server.
- [x] Install the matching Python 3.10 API and connect to the server.
- [x] Load Town10HD_Opt and enable vehicle autopilot.
- [ ] Resolve Vulkan out-of-memory failure during the RGB camera test.
- [ ] Verify image output, then explore LiDAR, IMU, radar and native GNSS sensors.
- [ ] Export vehicle ground truth and inspect actual sensor rates.

## Phase 2 — Dataset and GNSS simulation

Use synchronous stepping and record timestamps, sensor extrinsics, coordinate conventions and ground truth. Verify LiDAR ring and per-point timing semantics rather than assuming realistic scan motion. Transform CARLA coordinates to a consistent right-handed robotics frame and establish ENU/ECEF georeferencing. Implement a separate raw GNSS observation simulator using satellite ephemerides, pseudorange and Doppler; carrier phase, clock errors, atmospheric effects, occlusion and multipath are later extensions. Native position-level GNSS is not a substitute for raw observations in tightly coupled algorithms.

## Phase 3 — Algorithm benchmarking

Start with LiDAR–IMU data and FAST-LIO2, followed by FAST-LIVO2 and camera–IMU or GNSS–visual–inertial baselines such as OpenVINS and GVINS. Integrate GLIO after verifying its exact observation interface. Evaluate relative trajectory drift, absolute georeferencing, mapping accuracy, robustness and computational cost. Use consistent alignment rules and distinguish local accuracy from global positioning. No CARLA-generated dataset or SLAM benchmark has yet been validated.

## Next experiment

Inspect GPU memory before and during the camera test, restart CARLA with a reduced workload and verify actual image acquisition. The exact cause of the 128 MiB Vulkan allocation failure remains unresolved. Then add LiDAR and IMU and produce a first short reproducible dataset.

See the [installation and initial testing record](../logs/2026-12-12.md) for commands, reported observations and troubleshooting details.
