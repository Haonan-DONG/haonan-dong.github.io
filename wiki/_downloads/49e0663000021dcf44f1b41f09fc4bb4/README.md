# CARLA OpenVINS configuration

Three YAML files follow the structure of the official OpenVINS `config/euroc_mav` template:
https://github.com/rpng/open_vins/tree/master/config/euroc_mav

Generated from the supplied CARLA exporter and `raw_to_ros2bag.py`, plus the camera-info output. Updated on 13 December 2026 after successful mono-IMU initialization and a recorded RViz run. The default is now one camera with ZUPT at the beginning. Camera 1 calibration is retained for a later stereo test. Trajectory accuracy and the IMU noise model have not been evaluated.

## Geometry

The exporter uses vehicle-relative CARLA mounts, all with zero rotation:

- IMU: (0, 0, 1.5) m.
- Camera 0: (1.5, -0.12, 2.0) m.
- Camera 1: (1.5, +0.12, 2.0) m.

The converter maps translations to ROS FLU as (x, -y, z) and defines optical-to-link rotation as:

```text
R_LINK_OPTICAL = [[0, 0, 1], [-1, 0, 0], [0, -1, 0]]
```

Thus T_imu_cam = inverse(T_base_imu) * T_base_cam_link * T_cam_link_optical.
Camera centres in the IMU frame are (1.5, +0.12, 0.5) and (1.5, -0.12, 0.5) m. Stereo baseline is 0.24 m. The resulting cam0-to-cam1 transform has identity rotation and translation (-0.24, 0, 0) in optical coordinates.

Both cameras use pinhole/radtan, zero distortion, 640x480, fx=fy=320, cx=320, cy=240. Camera 0 was checked against the pasted CameraInfo; camera 1 follows the shared exporter settings. Verify the actual dataset metadata if the exporter settings changed for run01.

## Timing and initialization

The exporter records sensor simulation timestamps, and the converter preserves them. Initial camera-IMU offset is therefore 0 s. This does not substitute for checking recorded timestamp spacing and matching stereo header stamps. Camera rate is 10 Hz; IMU rate is 200 Hz.

The exporter defaults to 2 s stopped before autopilot. Initialization uses 1 s and init_imu_thresh=0.3 as starting choices, unlike the EuRoC template's 2 s and 1.5. `try_zupt: true` allows initialization while stationary without waiting for an acceleration excitation event, and `zupt_only_at_beginning: true` limits zero-velocity updates to startup. Confirm that a new recording starts stationary before reusing this setting.

Keep camera intrinsic, extrinsic, time-offset and IMU intrinsic calibration disabled until frame and timing consistency are checked. Do not enable online calibration to compensate for an incorrect frame conversion.

The IMU noise values are positive EuRoC-template starting weights, not identified noise statistics. The exporter disables accelerometer and gyro white-noise settings. Check the initial IMU samples: a stationary, level, correctly expressed specific-force measurement should have approximately +9.81 m/s^2 along ROS z, with near-zero angular rate. Confirm the gravity magnitude used by your CARLA world rather than assuming it is exactly 9.81.

The converter treats acceleration as a polar vector and angular velocity as an axial vector. These configurations agree with its declared right-handed imu_link frame; physical correctness of the sensor signals still needs a rotation/acceleration sanity check against simulator motion.

## Use on the ROS2 computer

Replace each `/path/to/...` placeholder with a local path. Set `/path/to/output/` in `estimator_config.yaml` to a writable directory before enabling file logging.

Keep the three YAML files together. Copy this `carla` folder into your local `open_vins/config/` directory, alongside `euroc_mav`, or supply an absolute config path. Do not overwrite `euroc_mav`.

After sourcing ROS2 and your compiled OpenVINS workspace:

```bash
ros2 launch ov_msckf subscribe.launch.py \
  config_path:=/path/to/open_vins/config/carla/estimator_config.yaml \
  max_cameras:=1 use_stereo:=false rviz_enable:=true
```

In another sourced terminal, play only the estimator inputs and the already-recorded clock:

```bash
ros2 bag play /path/to/carla_bags/run01 \
  --rate 0.5 \
  --topics /imu/data /cam0/image_mono /clock
```

Do not also add `--clock`: this bag already has a clock topic. If configuring consumers for simulated time, set use_sim_time on the actual node names shown by `ros2 node list`; available launch arguments vary by OpenVINS version.

No LiDAR or ground-truth topics are needed for this VIO baseline.

For a future stereo test, override `max_cameras:=2 use_stereo:=true` and include `/cam1/image_mono` in playback. Successful stereo operation has not yet been confirmed.

## Ground-truth comparison

The supplied converter writes ground truth for `base_link`, whereas OpenVINS estimates the IMU origin. They differ by a 1.5 m vertical lever arm in the body frame. Before comparing trajectories, transform the reference to the IMU frame:

```text
p_world_imu = p_world_base + R_world_base * [0, 0, 1.5]
R_world_imu = R_world_base
```

Also align the reference and estimator world frames appropriately. Do not directly label differences against the base_link trajectory as VIO error.
