# CARLA Simulation

Replace `/path/to/...` in the examples with the corresponding paths on your machine.

## Goal and current status

Build an outdoor multi-sensor simulation and benchmarking platform for autonomous vehicles and mobile mapping systems. UAV surveying is a potential extension using controlled aerial sensor trajectories; realistic flight dynamics are not yet established. CARLA complements Isaac Sim rather than replacing it.

**Latest run** · {ref}`Route 3 around the plaza <carla-plaza-run>` documents the 86.5-second CARLA recording and FAST-LIO2 replay, with an RViz2 snapshot and sensor counts.

On 15 December 2026 I completed a second run on the same 30-second CARLA dataset. OpenVINS used one camera and the IMU. FAST-LIO2 used the 32-channel LiDAR and the same IMU. Both runs produced output in RViz2. See the {ref}`FAST-LIO2 recording and configuration <carla-fastlio2-run>` or the {ref}`OpenVINS recording <carla-openvins-run>`. Trajectory accuracy remains unmeasured.

## Platform architecture

The implemented path is: headless CARLA 1.0 on the RTX 4090 server → synchronized portable raw files → transfer to the ROS2 computer → SQLite ROS2 bag → OpenVINS or FAST-LIO2. The exporter needs no ROS installation on the simulation server; conversion uses ROS2 Python messages on the ROS2 host.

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

Each cloud point includes `x`, `y`, `z`, `intensity`, `ring`, `time` and `timestamp`. Rings are inferred from CARLA per-channel point counts. Relative times are quantized to 5 ms packet timestamps, and each assembled scan combines packet-local coordinates from different vehicle poses. These are approximate timings rather than physical laser firing times. Verify deskewing before drawing conclusions about accuracy from either LiDAR estimator, as this bag is not yet a hardware-equivalent LiDAR benchmark.

## Phase 2 — Dataset and GNSS simulation

Use synchronous stepping and record timestamps, sensor extrinsics, coordinate conventions and ground truth. Verify LiDAR ring and per-point timing semantics rather than assuming realistic scan motion. Transform CARLA coordinates to a consistent right-handed robotics frame and establish ENU/ECEF georeferencing. Implement a separate raw GNSS observation simulator using satellite ephemerides, pseudorange and Doppler; carrier phase, clock errors, atmospheric effects, occlusion and multipath are later extensions. Native position-level GNSS is not a substitute for raw observations in tightly coupled algorithms.

## Phase 3 — Algorithm benchmarking

The first algorithm run used OpenVINS because its ROS2 environment was already available. Mono-IMU initialization succeeded after enabling zero-velocity updates at startup. The {ref}`OpenVINS project <carla-openvins-run>` contains the calibration files, launch recipe, initialization diagnosis and recording.

(carla-fastlio2-run)=
## CARLA + FAST-LIO2 on 15 December 2026

### Recording and observed result

I replayed `run01` with LiDAR and IMU only. The 34-second RViz2 recording starts with individual scan rings. Around 17 seconds, the accumulated points outline the road and nearby buildings. By 28 seconds, the overhead view shows the mapped street. RViz2 reports OK in the sampled frames with `camera_init` as the fixed frame. I still need to compare the estimated trajectory with ground truth to measure drift.

```{raw} html
<video controls preload="metadata" playsinline style="width:100%;max-width:1100px" aria-label="FAST-LIO2 mapping CARLA run01 in RViz2, 15 December 2026">
  <source src="/media/videos/fastlio2-carla-2026-12-15.mp4" type="video/mp4">
  <a href="/media/videos/fastlio2-carla-2026-12-15.mp4">Download the FAST-LIO2 CARLA recording</a>
</video>
```

### Configuration and sensor geometry

{download}`Download carla.yaml <../_static/code/fastlio2/carla.yaml>` and save it under `/path/to/fastlio2_ws/src/FAST_LIO_ROS2/config/`. This copy follows the settings prepared for the run.

| Input | Setting | Reason |
| --- | --- | --- |
| LiDAR | `/lidar/points`, 32 channels at 10 Hz | The Velodyne reader accepts the exported `ring` (uint16) and `time` (float32) fields. |
| Point time | `timestamp_unit: 0` | Each point carries its packet time in seconds relative to scan start. Packet spacing is 5 ms. |
| IMU | `/imu/data`, 200 Hz | Both sensors share the simulation clock. The configured offset is zero. |
| LiDAR pose in IMU frame | Identity rotation, translation [0, 0, 1] m | The LiDAR sits 1 m above the IMU. Online extrinsic estimation is disabled. |

The IMU noise settings come from the Velodyne example. I have yet to estimate them for CARLA. The configuration disables automatic PCD export.

### Reproduce the run

I used the [FAST-LIO2 ROS 2 port](https://github.com/Ericsii/FAST_LIO_ROS2) on Ubuntu 22.04 and ROS 2 Humble. The existing FAST-LIVO2 workspace supplies the Livox message dependency. In the first terminal, launch the built package with the downloaded configuration.

```bash
cd /path/to/fastlio2_ws
source /path/to/ros/humble/setup.bash
source /path/to/fastlivo2_ws/install/setup.bash
source install/setup.bash
ros2 launch fast_lio mapping.launch.py \
  config_path:="/path/to/fastlio2_ws/src/FAST_LIO_ROS2/config" \
  config_file:=carla.yaml use_sim_time:=true rviz:=true
```

In a second terminal, set the path to the bag directory and replay the recorded clock along with the two sensor streams. The bag already contains `/clock`.

```bash
source /path/to/ros/humble/setup.bash
BAG=/path/to/carla_bags/run01
ros2 bag play "$BAG" --rate 0.5 --topics /lidar/points /imu/data /clock
```

(carla-plaza-run)=
## Route 3 around the plaza · 16 December 2026

I recorded a full circuit of the plaza in CARLA, converted the synchronized data to a ROS 2 bag and completed a FAST-LIO2 replay. The planned route was **782.86 m** long. The simulated vehicle stopped near its starting pose after **86.5 s** of simulation time.

```{figure} ../images/run02-plaza-rviz.png
:alt: RViz2 in the camera_init frame showing a green path through two bends and colored LiDAR returns around the upper bend.
:width: 100%

FAST-LIO2 on `run02_plaza`. The green line shows the estimated path in the current RViz2 view. Colored points show LiDAR returns around the bend. The screenshot captures part of the drive.
```

### How I recorded the circuit

1. **Choose the route.** I ran CARLA offscreen in synchronous mode and previewed candidate circuits along connected driving lanes. I selected Route 3 from the 300–1,000 m search range with seed 42. The route number depends on the loaded map and planning settings.
2. **Drive and stop.** I held the vehicle still for 3 s, then followed the lane waypoints. The controller targeted 40 km/h on straights, slowed for bends and braked near the starting pose. I kept the original LiDAR returns throughout the drive.
3. **Record and convert.** I used a 5 ms simulation step and grouped 20 LiDAR packets into each scan. I converted the full recording, including both cameras and ground truth, to a ROS 2 SQLite bag.
4. **Replay for mapping.** I used the {ref}`FAST-LIO2 configuration from run01 <carla-fastlio2-run>` and replayed `/lidar/points`, `/imu/data` and the recorded `/clock`. Camera images and ground truth remained available for separate experiments.

### Capture summary

| Stream | Samples | Rate |
| --- | ---: | ---: |
| IMU | 17,300 | 200 Hz |
| Vehicle ground truth | 17,300 | 200 Hz |
| LiDAR packets | 17,300 | 200 Hz |
| Assembled LiDAR scans | 865 | 10 Hz |
| Left and right cameras | 865 per camera | 10 Hz each |

The minimum, median and maximum IMU intervals all rounded to 5.000 ms. Recording took 161.41 s of wall time.

**Where did the vehicle stop?** The simulator reported a start-to-finish separation of **0.290 m** and a heading change of **0.189°**. Both values describe the vehicle's actual return in CARLA. FAST-LIO2 drift and loop closure have yet to be assessed.

## Next experiment

Audit sensor header timestamps and stereo pairing, check the exported IMU against known simulator motion, and validate LiDAR timing before testing motion compensation. For trajectory evaluation, convert the vehicle-origin ground truth to the estimator's IMU origin using the mounting lever arm. Simulated raw GNSS observations remain a long-term extension; native position-level GNSS is not a replacement for pseudorange and carrier-phase observations.

See the [installation and initial testing record](../logs/2026-12-12.md) for commands, reported observations and troubleshooting details.
