# OpenVINS

Replace `/path/to/...` in the examples with the corresponding paths on your machine.

## Research question

How do camera measurements correct IMU propagation, and how can I reproduce a reliable visual-inertial odometry baseline before extending it?

## Current progress

On 5 December 2026, I completed the data preparation and playback stage for a TUM-VI ROS1 bag in ROS2 Humble. The converted SQLite3 bag initially failed to load because of a QoS metadata format mismatch. After correcting the empty QoS fields, the bag played successfully.

On 13 December 2026, I configured a CARLA dataset and successfully initialized OpenVINS in mono-IMU mode. The recording shows feature tracking, sparse points and a moving VIO path. CARLA stereo operation and quantitative trajectory accuracy remain unverified. The earlier TUM-VI playback result is a separate baseline whose trajectory evaluation also remains pending.

(carla-openvins-run)=
## CARLA mono IMU run on 13 December 2026

The [CARLA project](carla-simulation.md) documents the simulation platform, exporter, coordinate conversion and dataset limitations. This section records the estimator-specific setup and debugging.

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

## From setup to dataset playback

| Stage | What I did | Outcome |
| --- | --- | --- |
| Environment | Installed ROS2, configured a Tsinghua package mirror and compiled OpenVINS. Kept Conda interactions in mind. | OpenVINS build completed. |
| First dataset | Tried the TII-RATM ROS2 ellipse flight and changed the camera and IMU topics. | The estimator ran, but its pose drifted. |
| Calibration diagnosis | Checked camera intrinsics, distortion, camera-to-IMU extrinsics and time alignment. Found that the initial extrinsics came from the EuRoC example. | Matching topic names alone did not establish a correctly calibrated setup. |
| Recorded calibration | Read the bag's recorded `/ov_msckf/loop_extrinsic` output. | Recovered calibration information, but the `base_link` to IMU frame relationship still needed confirmation. The TII drift was not resolved. |
| Dataset change | Downloaded a TUM-VI ROS1 bag to use with the existing OpenVINS `tum_vi` configuration. | Selected a supported baseline with documented calibration. |
| Conversion | Converted the ROS1 bag to ROS2 with `rosbags-convert`. | Produced `metadata.yaml` and a `.db3` file. |
| Humble compatibility | Replaced empty QoS lists in the generated metadata with empty strings. | ROS2 bag playback worked. |

## Reproduce the conversion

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

## Fix the Humble metadata parsing error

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

## What I learned

- Data compatibility has several layers: storage format, metadata schema, message types, topics, calibration and timestamps.
- A ROS2 bag can be readable while its calibration is unsuitable for an estimator. EuRoC extrinsics must not be reused for a different camera and IMU rig.
- Reading recorded estimator outputs can help recover calibration, but frame definitions and quaternion conventions still need checking.
- A supported dataset gives me a clearer baseline before testing a less documented sensor setup.
- Bag playback confirms data access. Feature tracking, initialization, trajectory stability and trajectory error need separate checks.

## Earlier TUM VI follow up

Use the official [OpenVINS TUM-VI configuration](https://github.com/rpng/open_vins/tree/master/config/tum_vi), with calibration matching the downloaded image resolution. Check `/imu0`, `/cam0/image_raw` and `/cam1/image_raw` against the bag before launching the estimator. Do not retain the TII-specific parameter edits.

The metadata screenshots list approximately 141.05 seconds, 28,122 IMU messages and only 281 images per camera. Those counts imply about 199 Hz IMU and 2 Hz images over the bag duration. Confirm the downloaded sequence and image timestamp intervals before treating this as the usual TUM-VI baseline; the standard dataset is documented with 20 Hz images. The reason for this lower image count has not yet been established.

TUM-VI can start with motion, so initialization also deserves attention. The [OpenVINS dataset notes](https://docs.openvins.com/gs-datasets.html) discuss static initialization thresholds and the `init_dyn_use` option.

After the first successful estimator run, save the exact bag filename, OpenVINS commit, configuration, launch command and trajectory. Then evaluate against the matching ground truth. These details and metrics are not yet recorded for this run.

## Reading

- [OpenVINS documentation](https://docs.openvins.com/)
- [OpenVINS source repository](https://github.com/rpng/open_vins)
- [ROS1 to ROS2 conversion guide](https://docs.openvins.com/dev-ros1-to-ros2.html)
- [Rosbags conversion documentation](https://ternaris.gitlab.io/rosbags/topics/convert.html)
- [Supported datasets and TUM-VI initialization notes](https://docs.openvins.com/gs-datasets.html)

## Equation and code study

Next, trace the state definition, IMU propagation, feature tracking, measurement residual and MSCKF update in the source. Keep coordinate conventions and the source commit with each code note.
