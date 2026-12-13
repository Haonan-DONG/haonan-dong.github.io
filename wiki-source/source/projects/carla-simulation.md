# CARLA Simulation

## Goal and current status

Build an outdoor multi-sensor simulation and benchmarking platform for autonomous vehicles and mobile mapping systems. UAV surveying is a potential extension using controlled aerial sensor trajectories; realistic flight dynamics are not yet established. CARLA complements Isaac Sim rather than replacing it.

As of 13 December 2026, camera, LiDAR, IMU and ground-truth export are working, and the first 30-second dataset has been converted to a ROS2 SQLite bag and inspected. OpenVINS mono-IMU initialization and a qualitative RViz run succeeded. Acquisition is now working after the earlier RGB camera failure, although the cause of the earlier Vulkan allocation error was not established. Trajectory accuracy and CARLA LiDAR-based SLAM remain to be evaluated.

## Platform architecture

The implemented path is: headless CARLA 1.0 on the RTX 4090 server → synchronized portable raw files → transfer to the ROS2 computer → SQLite ROS2 bag → OpenVINS. The exporter needs no ROS installation on the simulation server; conversion uses ROS2 Python messages on the ROS2 host.

Keep sensor interfaces, coordinate transforms, raw GNSS simulation and evaluation independent of the simulator so other platforms and real datasets can reuse them. Radar and GNSS are future additions to this captured camera-LiDAR-IMU dataset.

## Phase 1 — Basic simulation

- [x] Install CARLA 1.0 on Ubuntu 22.04 and start the headless server.
- [x] Install the matching Python 3.10 API and connect to the server.
- [x] Load Town10HD_Opt and enable vehicle autopilot.
- [x] Acquire stereo RGB images, LiDAR with simulated intensity and IMU measurements.
- [x] Export vehicle ground truth and inspect recorded counts and average rates.
- [ ] Establish the cause of the earlier Vulkan allocation failure.
- [ ] Explore radar and native GNSS sensors.

## First synchronized dataset

The exporter uses one 200 Hz world ticker with a 5 ms fixed step. IMU and partial LiDAR packets are captured each tick; 20 LiDAR packets are assembled into each 10 Hz scan. Stereo images use a 0.1 s sensor tick. The exporter defaults to 2 seconds stopped before enabling vehicle autopilot.

The converted `run01` bag is 980 MiB, lasts approximately 30 seconds and contains 32,101 messages. Counts imply the following average rates; uniform spacing and synchronization still require timestamp-level checks.

| Stream | Count | Average rate |
| --- | --- | --- |
| IMU | 6,000 | 200 Hz |
| LiDAR scans | 300 | 10 Hz |
| Each stereo camera | 300 | 10 Hz |
| Ground-truth poses | 6,000 | 200 Hz |

The main topics are `/imu/data`, `/lidar/points`, `/cam0/image_mono`, `/cam1/image_mono` and `/ground_truth/pose`. The bag also includes RGB images, CameraInfo, vehicle velocity, dynamic TF, sensor static TF and a recorded 200 Hz `/clock`. Simulation timestamps are approximately 3104–3134 seconds; the displayed 1970 date is their interpretation as Unix time, not evidence that real-world dates were recorded.

```bash
ros2 bag info /path/to/carla_bags/run01
```

The raw dataset records native CARLA coordinates. The converter maps positions and acceleration into ROS FLU as `(x, -y, z)`, treats angular velocity as an axial vector, and uses optical camera axes right/down/forward. It writes `/tf_static` once at the beginning; a late subscriber may miss that record depending on playback QoS. Absence of a live TF response alone does not establish that the bag lacks sensor transforms.

## Sensor mounting and camera model

All four mounts have zero roll, pitch and yaw relative to the vehicle in the exporter:

| Sensor | CARLA vehicle-frame position in metres |
| --- | --- |
| IMU | `(0, 0, 1.5)` |
| LiDAR | `(0, 0, 2.5)` |
| Camera 0 | `(1.5, -0.12, 2.0)` |
| Camera 1 | `(1.5, +0.12, 2.0)` |

Both cameras use 640 × 480 pixels, a 90-degree horizontal field of view, pinhole intrinsics `[320, 320, 320, 240]` and zero distortion. The stereo baseline is 0.24 m. The exporter disables IMU white noise and LiDAR measurement noise for this starting experiment; these settings do not establish a hardware-equivalent noise model.

## LiDAR timing limitations

Each cloud point includes `x`, `y`, `z`, `intensity`, `ring`, `time` and `timestamp`. Rings are inferred from CARLA per-channel point counts. Relative times are quantized to 5 ms packet timestamps, and each assembled scan combines packet-local coordinates from different vehicle poses. These are approximate timings rather than physical laser firing times. Inspect the stored fields and validate deskewing before running FAST-LIO2 or FAST-LIVO2; this bag is not yet a hardware-equivalent LiDAR benchmark.

## Phase 2 — Dataset and GNSS simulation

Use synchronous stepping and record timestamps, sensor extrinsics, coordinate conventions and ground truth. Verify LiDAR ring and per-point timing semantics rather than assuming realistic scan motion. Transform CARLA coordinates to a consistent right-handed robotics frame and establish ENU/ECEF georeferencing. Implement a separate raw GNSS observation simulator using satellite ephemerides, pseudorange and Doppler; carrier phase, clock errors, atmospheric effects, occlusion and multipath are later extensions. Native position-level GNSS is not a substitute for raw observations in tightly coupled algorithms.

## Phase 3 — Algorithm benchmarking

The first algorithm run used OpenVINS because its ROS2 environment was already available. Mono-IMU initialization succeeded after enabling zero-velocity updates at startup. The {ref}`OpenVINS project <carla-openvins-run>` contains the calibration files, launch recipe, initialization diagnosis and recording.

Next validate stereo operation and LiDAR timing before adding FAST-LIO2 and FAST-LIVO2. GNSS-visual-inertial approaches such as GVINS and later GLIO integration need their exact observation interfaces checked. Evaluate relative drift, absolute georeferencing, mapping accuracy, robustness and computational cost using consistent alignment rules. The recorded OpenVINS run establishes integration, not quantitative SLAM accuracy.

## Next experiment

Audit sensor header timestamps and stereo pairing, check the exported IMU against known simulator motion, and validate LiDAR timing before testing motion compensation. For trajectory evaluation, convert the vehicle-origin ground truth to the estimator's IMU origin using the mounting lever arm. Simulated raw GNSS observations remain a long-term extension; native position-level GNSS is not a replacement for pseudorange and carrier-phase observations.

See the [installation and initial testing record](../logs/2026-12-12.md) for commands, reported observations and troubleshooting details.
