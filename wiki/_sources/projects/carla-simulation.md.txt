# CARLA Simulation

Replace `/path/to/...` in the examples with the corresponding paths on your machine.

See {ref}`Observability in OpenVINS <math-openvins>` for the mathematical basis of the camera and IMU experiment.

See [From Kalman filtering to FAST-LIO2](../theory/kalman-filtering.rst) for the derivation of the LiDAR and IMU update.

## Goal and current status

Build an outdoor multi-sensor simulation and benchmarking platform for autonomous vehicles and mobile mapping systems. UAV surveying is a potential extension using controlled aerial sensor trajectories; realistic flight dynamics are not yet established. CARLA complements Isaac Sim rather than replacing it.

**Current work** · {ref}`FAST-LIO2 source walkthrough <fastlio-study>` and {ref}`TODO list <carla-todo>`.

**Latest run** · {ref}`Route 3 around the plaza <carla-plaza-run>` documents the 86.5-second CARLA recording and FAST-LIO2 replay, with an RViz2 snapshot and sensor counts.

On 15 December 2026 I completed a second run on the same 30-second CARLA dataset. OpenVINS used one camera and the IMU. FAST-LIO2 used the 32-channel LiDAR and the same IMU. Both runs produced output in RViz2. See the {ref}`FAST-LIO2 recording and configuration <carla-fastlio2-run>` or the {ref}`OpenVINS recording <carla-openvins-run>`. Trajectory accuracy remains unmeasured.

(fastlio-study)=
## FAST-LIO2 source walkthrough · 17 December 2026

I traced [the ROS 2 entry point](https://github.com/Ericsii/FAST_LIO_ROS2/blob/2fffc570a25d0df172720bac034fbdb6a13d2162/src/laserMapping.cpp#L1157-L1198) and [the node constructor](https://github.com/Ericsii/FAST_LIO_ROS2/blob/2fffc570a25d0df172720bac034fbdb6a13d2162/src/laserMapping.cpp#L796-L948) to see how the CARLA settings reach the estimator. Three details shape the next experiments.

- **Timing.** The 100 Hz timer checks for a usable scan and IMU coverage. With a 10 Hz LiDAR and 200 Hz IMU, a typical scan spans 20 IMU samples. Record `/Odometry` for evaluation because `/path` retains only every tenth published pose in this version.
- **Dependencies.** Each filter update depends on the preceding state and a consistent map. Sensor reception and preprocessing can overlap with estimation if the queues preserve timestamp order.
- **Parallel computation.** The [point matching loop](https://github.com/Ericsii/FAST_LIO_ROS2/blob/2fffc570a25d0df172720bac034fbdb6a13d2162/src/laserMapping.cpp#L677-L795) already supports OpenMP. Compare against that baseline before testing CUDA. At this scan size, memory transfers and kernel launches could outweigh the time saved.

(carla-todo)=
## TODO list

| Stage | Next task | How to check it |
| --- | --- | --- |
| 1. Reference run | Record `/Odometry` on Route 3. Transform vehicle ground truth to the IMU origin using the 1.5 m lever arm and match timestamps. | Report coverage, ATE, one-second RPE and endpoint drift after initial pose alignment. |
| 2. C++ implementation | Start with `standard_pcl_cbk()` and `velodyne_handler()`. Trace one scan through synchronization, IMU propagation, deskewing, point-to-plane matching, the iterated filter and map insertion. Reimplement each stage separately. | Compare timestamps, intermediate point counts, residuals and poses against the reference run. |
| 3. CPU pipeline | Profile each stage. Overlap input and preprocessing with ordered state updates. Compare single-thread and OpenMP runs. | Measure median and 95th-percentile latency, throughput and missing scans on the same bag. |
| 4. CUDA experiment | Start with per-point deskewing. If profiling justifies it, test residuals, Jacobian reduction and a GPU voxel hash map. | Include transfers and synchronization in elapsed time. Check trajectory error and map consistency at multiple point densities. |

The C++ reproduction, parallel pipeline and CUDA benchmarks are planned work. The current recordings establish that the upstream estimators ran.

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

(carla-openvins-run)=
## OpenVINS on run01 · 13 December 2026

I used one camera and the IMU to study how visual measurements correct inertial motion estimates. The first challenge was initializing the estimator while the vehicle was stationary.

### Recording and observed result

The supplied 40-second recording shows a `zvupt` startup overlay, followed by `CAM:0`, tracked image features, sparse 3D points and a moving green VIO path. RViz changes from a global warning to OK in the sampled frames. This is qualitative evidence of an initialized mono-IMU run; a checked Path GT display does not establish a valid ground-truth comparison.

```{raw} html
<video controls preload="metadata" playsinline style="width:100%;max-width:1100px" aria-label="OpenVINS mono IMU run on a CARLA dataset, 13 December 2026">
  <source src="/media/videos/openvins-carla-2026-12-13.mp4" type="video/mp4">
  <a href="/media/videos/openvins-carla-2026-12-13.mp4">Download the OpenVINS CARLA recording</a>
</video>
```

### Calibration files and coordinate conventions

I used the official `config/euroc_mav` structure to create a separate `config/carla` directory. The working default is now mono-IMU with startup ZUPT; both camera calibrations are retained for a future stereo test.

- {download}`Configuration ZIP <../_static/code/openvins/openvins_carla_config.zip>`
- {download}`estimator_config.yaml <../_static/code/openvins/carla/estimator_config.yaml>`
- {download}`kalibr_imucam_chain.yaml <../_static/code/openvins/carla/kalibr_imucam_chain.yaml>`
- {download}`kalibr_imu_chain.yaml <../_static/code/openvins/carla/kalibr_imu_chain.yaml>`
- {download}`Configuration README <../_static/code/openvins/carla/README.md>`

The cameras use pinhole/radtan with zero distortion, resolution `[640, 480]` and intrinsics `[320, 320, 320, 240]`. Topics are `/cam0/image_mono`, `/cam1/image_mono` and `/imu/data`.

`T_imu_cam` maps camera optical coordinates into the ROS IMU frame. Camera-to-IMU rotation is the same for both cameras:

```text
R_imu_cam = [[0, 0, 1], [-1, 0, 0], [0, -1, 0]]
t_imu_cam0 = [1.5,  0.12, 0.5] metres
t_imu_cam1 = [1.5, -0.12, 0.5] metres
```

These transforms were derived from the supplied mounts and checked against the converter's explicit optical-axis rotation and ROS coordinate mapping. Initial camera-IMU time offset is zero because simulation timestamps are preserved; timestamp-level validation is still required. Online intrinsic, extrinsic and time-offset calibration are disabled for the first baseline. IMU noise parameters remain positive EuRoC-template starting weights, not calibrated CARLA noise statistics.

### Diagnose the failed initialization

The initial stereo attempt failed; switching to mono alone did not resolve initialization. The log initially reported too few feature matches, then began computing disparity and repeatedly printed:

```text
[init]: failed static init: no accel jerk detected
```

The persistent blocker was the initialization policy rather than the early feature-count warning. With `try_zupt: false`, OpenVINS waits for IMU excitation after a stationary interval. The provided log shows that this condition was not met. A smooth, low-noise simulated startup is a plausible contributor, but the excitation statistics were not measured in this session.

The successful change was:

```yaml
try_zupt: true
zupt_only_at_beginning: true
```

ZUPT means zero-velocity update. Enabling it lets the initializer accept a stationary interval without waiting for a jerk; it does not skip the stationary checks. OpenVINS can estimate gravity direction and initial biases under its zero-velocity assumption. The second setting restricts zero-velocity updates to startup. The exporter defaults to a 2-second stopped period, and the CARLA configuration uses a 1-second initialization window. A new recording must include a suitable stationary interval before these settings are reused.

The relevant behavior is implemented in [VioManagerHelper.cpp](https://github.com/rpng/open_vins/blob/master/ov_msckf/src/core/VioManagerHelper.cpp) and [StaticInitializer.cpp](https://github.com/rpng/open_vins/blob/master/ov_init/src/static/StaticInitializer.cpp). No estimator source change was needed for this fix.

### Rebuild and replay

Copy the downloaded `carla` folder into your local OpenVINS `config` directory. From the ROS2 workspace root, with Conda inactive:

```bash
source /path/to/ros/humble/setup.bash
CMAKE_BUILD_PARALLEL_LEVEL=2 colcon build \
  --symlink-install --packages-up-to ov_msckf
source install/setup.bash

ros2 launch ov_msckf subscribe.launch.py \
  config:=carla max_cameras:=1 use_stereo:=false rviz_enable:=true
```

Alternatively, pass `config_path:=/path/to/config/carla/estimator_config.yaml` to select the edited file directly. This avoids confusion between a source configuration and an older installed copy.

In a second sourced terminal, replay the bag from the beginning. Replace the example bag path with the actual dataset location:

```bash
ros2 bag play /path/to/carla_bags/run01 \
  --rate 0.5 \
  --topics /imu/data /cam0/image_mono /clock
```

The bag already contains `/clock`; do not add another clock publisher via `--clock`. No LiDAR, recorded ground truth or simulator TF is needed as an estimator input in this mono-IMU baseline. Set simulated time on visualization consumers as needed for the installed ROS2/OpenVINS version.

### What this run establishes

- Camera and IMU data reach OpenVINS, and initialization succeeds with startup ZUPT.
- Calibration must be derived for the actual optical and IMU frames, rather than copied from EuRoC or TUM-VI.
- Read beyond transient feature warnings to identify the repeated failure condition.
- Match the initialization policy to the recording's startup motion before changing estimator complexity.

Next, save the estimated trajectory, transform the CARLA vehicle-origin reference to the IMU origin and apply a consistent world-frame alignment before measuring error. The IMU is mounted 1.5 m above the vehicle origin, so the reference translation must include `R_world_base * [0, 0, 1.5]`. Validate IMU specific-force and rotation signs, then test stereo separately. Successful initialization and an RViz path do not establish metric accuracy or long-term stability.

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

I used the [FAST-LIO2 ROS 2 port](https://github.com/Ericsii/FAST_LIO_ROS2) on Ubuntu 22.04 and ROS 2 Humble. Source the workspace that supplies the Livox message dependency. In the first terminal, launch the built package with the downloaded configuration.

```bash
cd /path/to/fastlio2_ws
source /path/to/ros/humble/setup.bash
source /path/to/livox_driver_ws/install/setup.bash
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

## Further sensor checks

Audit sensor header timestamps and stereo pairing, check the exported IMU against known simulator motion, and validate LiDAR timing before testing motion compensation. For trajectory evaluation, convert the vehicle-origin ground truth to the estimator's IMU origin using the mounting lever arm. Simulated raw GNSS observations remain a long-term extension; native position-level GNSS is not a replacement for pseudorange and carrier-phase observations.

See the [installation and initial testing record](../logs/2026-12-12.md) for commands, reported observations and troubleshooting details.

(openvins-playback)=
## OpenVINS background · TII and TUM-VI

Before recording CARLA data, I tested two external datasets. These notes separate playback compatibility from estimator performance.

### From setup to dataset playback

| Stage | What I did | Outcome |
| --- | --- | --- |
| Environment | Installed ROS2, configured a Tsinghua package mirror and compiled OpenVINS. Kept Conda interactions in mind. | OpenVINS build completed. |
| First dataset | Tried the TII-RATM ROS2 ellipse flight and changed the camera and IMU topics. | The estimator ran, but its pose drifted. |
| Calibration diagnosis | Checked camera intrinsics, distortion, camera-to-IMU extrinsics and time alignment. Found that the initial extrinsics came from the EuRoC example. | Matching topic names alone did not establish a correctly calibrated setup. |
| Recorded calibration | Read the bag's recorded `/ov_msckf/loop_extrinsic` output. | Recovered calibration information, but the `base_link` to IMU frame relationship still needed confirmation. The TII drift was not resolved. |
| Dataset change | Downloaded a TUM-VI ROS1 bag to use with the existing OpenVINS `tum_vi` configuration. | Selected a supported baseline with documented calibration. |
| Conversion | Converted the ROS1 bag to ROS2 with `rosbags-convert`. | Produced `metadata.yaml` and a `.db3` file. |
| Humble compatibility | Replaced empty QoS lists in the generated metadata with empty strings. | ROS2 bag playback worked. |

### Reproduce the conversion

These commands use example paths. Replace the source filename with the bag actually downloaded, and choose a destination directory that does not already exist. The conversion tool runs independently of ROS1, as recommended by the [OpenVINS conversion guide](https://docs.openvins.com/dev-ros1-to-ros2.html).

Use a dedicated Python environment for conversion so its dependencies stay separate from the ROS2 environment. If Conda is active, leave it before creating this environment.

```bash
python3 -m venv /path/to/bag-convert
source /path/to/bag-convert/bin/activate
pip install rosbags

rosbags-convert --src /path/to/dataset-room1_512_16.bag \
                --dst /path/to/tumvi_room1_ros2

deactivate
```

The output uses SQLite3 storage:

```text
tumvi_room1_ros2/
  metadata.yaml
  tumvi_room1_ros2.db3
```

The `.db3` extension is a ROS2 storage format, not a conversion failure. Use the bag directory for inspection and playback in a terminal with ROS2 Humble sourced:

```bash
ros2 bag info /path/to/tumvi_room1_ros2
ros2 bag play /path/to/tumvi_room1_ros2
```

### Fix the Humble metadata parsing error

The converted bag initially reported:

```text
Exception on parsing info file: yaml-cpp: bad conversion
```

The generated metadata had `version: 9` and empty QoS profiles stored as YAML lists:

```yaml
offered_qos_profiles: []
```

Humble expects the older string representation for this field. In this bag, changing every empty list to an empty string was sufficient to get playback working. This is a known class of [rosbag2 metadata compatibility issue](https://github.com/ros2/rosbag2/issues/2013).

Run inside the converted bag directory:

```bash
cp -n metadata.yaml metadata.yaml.backup
sed -i "s/offered_qos_profiles: \[\]/offered_qos_profiles: ''/g" metadata.yaml
ros2 bag info .
ros2 bag play .
```

The resulting field is:

```yaml
offered_qos_profiles: ''
```

This workaround changes metadata only. It does not modify the sensor messages or their timestamps. It addresses empty QoS lists in this conversion; nonempty QoS lists need a proper format conversion rather than this substitution. I left `version: 9` unchanged.

### What I learned

- Data compatibility has several layers: storage format, metadata schema, message types, topics, calibration and timestamps.
- A ROS2 bag can be readable while its calibration is unsuitable for an estimator. EuRoC extrinsics must not be reused for a different camera and IMU rig.
- Reading recorded estimator outputs can help recover calibration, but frame definitions and quaternion conventions still need checking.
- A supported dataset gives me a clearer baseline before testing a less documented sensor setup.
- Bag playback confirms data access. Feature tracking, initialization, trajectory stability and trajectory error need separate checks.

### Earlier TUM VI follow up

Use the official [OpenVINS TUM-VI configuration](https://github.com/rpng/open_vins/tree/master/config/tum_vi), with calibration matching the downloaded image resolution. Check `/imu0`, `/cam0/image_raw` and `/cam1/image_raw` against the bag before launching the estimator. Do not retain the TII-specific parameter edits.

The 141.05 s bag contained 28,122 IMU messages and 2,821 images per camera, about 199 Hz and 20 Hz respectively. Check the header intervals before using the sequence for evaluation.

TUM-VI can start with motion, so initialization also deserves attention. The [OpenVINS dataset notes](https://docs.openvins.com/gs-datasets.html) discuss static initialization thresholds and the `init_dyn_use` option.

After the first successful estimator run, save the exact bag filename, OpenVINS commit, configuration, launch command and trajectory. Then evaluate against the matching ground truth. These details and metrics are not yet recorded for this run.

### Reading

- [OpenVINS documentation](https://docs.openvins.com/)
- [OpenVINS source repository](https://github.com/rpng/open_vins)
- [ROS1 to ROS2 conversion guide](https://docs.openvins.com/dev-ros1-to-ros2.html)
- [Rosbags conversion documentation](https://ternaris.gitlab.io/rosbags/topics/convert.html)
- [Supported datasets and TUM-VI initialization notes](https://docs.openvins.com/gs-datasets.html)

### Equation and code study

Next, trace the state definition, IMU propagation, feature tracking, measurement residual and MSCKF update in the source. Keep coordinate conventions and the source commit with each code note.
