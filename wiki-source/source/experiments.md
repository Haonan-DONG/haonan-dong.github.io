# Experiment Log

| Date | Question | Source commit | Dataset and configuration | Result |
| --- | --- | --- | --- | --- |
| 2026-12-05 | Can I prepare and replay a TUM-VI bag in ROS2 Humble? | Not recorded | TUM-VI room1; converted ROS1 bag to SQLite3 ROS2 storage | Playback confirmed after replacing empty QoS lists with strings in metadata. OpenVINS trajectory evaluation pending. |
| 2026-12-05 | Can I reproduce camera-LiDAR-IMU estimation with FAST-LIVO2 on ROS2 Humble? | Community port, `humble` branch; commit not recorded | Bright Screen Wall; converted ROS2 bag and supplied Avia launch | Build passed after Vikit build-type and Sophus target fixes. Runtime worked after explicitly remapping the compressed-image input. Accuracy and clean launch restart remain to be checked. |

## Planning and environment checks — 2026-12-06

The [Isaac Sim / Nova Carter research log](logs/2026-12-06.md) records initial server checks and the planned simulation platform. Headless Vulkan device enumeration and package URL accessibility were reported; Isaac Sim installation, RTX rendering, sensor recording and algorithm experiments remain pending. This is a planning record, not a completed simulation experiment.

See [OpenVINS](projects/openvins.md) for the conversion commands, the Humble metadata fix and the unresolved calibration and image-rate checks.

See [FAST-LIVO2](projects/fastlivo2.md) for the build fixes, Livox message compatibility changes and camera-topic diagnosis.

For each experiment, retain the command, metrics, plots, interpretation and limitations.
