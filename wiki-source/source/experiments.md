# Experiment Log

| Date | Question | Source commit | Dataset and configuration | Result |
| --- | --- | --- | --- | --- |
| 2026-12-05 | Can I prepare and replay a TUM-VI bag in ROS2 Humble? | Not recorded | TUM-VI room1; converted ROS1 bag to SQLite3 ROS2 storage | Playback confirmed after replacing empty QoS lists with strings in metadata. OpenVINS trajectory evaluation pending. |
| 2026-12-05 | Can I reproduce camera-LiDAR-IMU estimation with FAST-LIVO2 on ROS2 Humble? | Community port, `humble` branch; commit not recorded | Bright Screen Wall; converted ROS2 bag and supplied Avia launch | Build passed after Vikit build-type and Sophus target fixes. Runtime worked after explicitly remapping the compressed-image input. Accuracy and clean launch restart remain to be checked. |
| 2026-12-09 | Can I establish a GNSS PPP baseline with GREAT-PVT? | Not recorded | PPPFLT_2023305; static dual-frequency float XML; HARB and GODN | Source build passed. Located nested sample files and reviewed the matching configuration. Linux path and separate-output preparation supplied; first PPP run pending. |

See [OpenVINS](projects/openvins.md) for the conversion commands, the Humble metadata fix and the unresolved calibration and image-rate checks.

See [FAST-LIVO2](projects/fastlivo2.md) for the build fixes, Livox message compatibility changes and camera-topic diagnosis.

For each experiment, retain the command, metrics, plots, interpretation and limitations.

See [GNSS positioning with GREAT PVT](projects/great-pvt.md) for the sample configuration and the next step to resume.
