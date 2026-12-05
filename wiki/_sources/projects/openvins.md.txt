# OpenVINS

## Research question

How do camera measurements correct IMU propagation, and how can I reproduce a reliable visual-inertial odometry baseline before extending it?

## Current progress

On 5 December 2026, I completed the data preparation and playback stage for a TUM-VI ROS1 bag in ROS2 Humble. The converted SQLite3 bag initially failed to load because of a QoS metadata format mismatch. After correcting the empty QoS fields, the bag played successfully.

OpenVINS was compiled earlier. Successful playback is the current milestone; a stable TUM-VI trajectory and quantitative accuracy evaluation remain to be verified.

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
python3 -m venv ~/venvs/bag-convert
source ~/venvs/bag-convert/bin/activate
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

## Next check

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
