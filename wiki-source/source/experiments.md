# Experiment Log

| Date | Question | Source commit | Dataset and configuration | Result |
| --- | --- | --- | --- | --- |
| 2026-12-05 | Can I prepare and replay a TUM-VI bag in ROS2 Humble? | Not recorded | TUM-VI room1; converted ROS1 bag to SQLite3 ROS2 storage | Playback confirmed after replacing empty QoS lists with strings in metadata. OpenVINS trajectory evaluation pending. |
| 2026-12-05 | Can I reproduce camera-LiDAR-IMU estimation with FAST-LIVO2 on ROS2 Humble? | Community port, `humble` branch; commit not recorded | Bright Screen Wall; converted ROS2 bag and supplied Avia launch | Build passed after Vikit build-type and Sophus target fixes. Runtime worked after explicitly remapping the compressed-image input. Accuracy and clean launch restart remain to be checked. |
| 2026-12-09 | Can I establish a GNSS PPP baseline with GREAT-PVT? | Not recorded | PPPFLT_2023305; static dual-frequency float XML; HARB and GODN | Source build passed. Located nested sample files and reviewed the matching configuration. Linux path and separate-output preparation supplied; first PPP run pending. |
| 2026-12-13 | Can I export synchronized CARLA sensors for ROS2 algorithms? | Exporter and converter supplied in the session; commit not recorded | CARLA run01; approximately 30 seconds; stereo/LiDAR 10 Hz and IMU/GT 200 Hz | SQLite bag inspected: 32,101 messages. Frame mapping and mount geometry reviewed. Timing regularity and LiDAR deskewing remain to be validated. |
| 2026-12-13 | Can OpenVINS initialize on the CARLA bag? | Not recorded | CARLA run01; mono-IMU, fixed geometry, startup ZUPT | Initialization succeeded after enabling `try_zupt` and `zupt_only_at_beginning`. Recording shows tracked features, sparse points and a VIO path. Stereo and quantitative accuracy remain pending. |
| 2026-12-15 | Can FAST-LIO2 map the same CARLA route? | ROS 2 port, commit unrecorded | run01, 32-channel LiDAR and IMU | {ref}`RViz2 recording and configuration <carla-fastlio2-run>`. Street geometry is visible. Drift and deskewing remain unverified. |
| 2026-12-16 | Can I drive a complete plaza circuit and replay it with FAST-LIO2? | Commit unrecorded | CARLA `run02_plaza`, Route 3, 865 scans over 86.5 s | {ref}`RViz2 snapshot and capture method <carla-plaza-run>`. The vehicle returned and stopped. FAST-LIO2 replay completed. Accuracy evaluation pending. |

See [CARLA Simulation](projects/carla-simulation.md) for dataset preparation and {ref}`OpenVINS <carla-openvins-run>` for the calibration, initialization fix and recording.

## Isaac Sim deployment and initial checks — 2026-12-06

The [Isaac Sim / Nova Carter research log](logs/2026-12-06.md) records Isaac Sim 4.5.0 headless RTX rendering, WebRTC client 1.0.6 access, Hello World / Nova Carter loading and an initial stationary physics check reported OK. Static observations: 58–59 FPS at 1280 × 720, about 2–3 GB VRAM; ping: 43 packets, 0% loss, 0.128 ms average. Visible sensor nodes do not establish data output. ROS 2 Bridge startup failed and WebRTC disconnects remain unresolved; client SSL error -101 is not a confirmed cause. Camera/LiDAR/IMU output, motion, recording and algorithm evaluation remain pending. Simulator tests were not rerun during this documentation update.

See [OpenVINS](projects/openvins.md) for the conversion commands, the Humble metadata fix and the unresolved calibration and image-rate checks.

See [FAST-LIVO2](projects/fastlivo2.md) for the build fixes, Livox message compatibility changes and camera-topic diagnosis.

For each experiment, retain the command, metrics, plots, interpretation and limitations.

See [GNSS positioning with GREAT PVT](projects/great-pvt.md) for the sample configuration and the next step to resume.

## CARLA installation and initial testing — 2026-12-12

CARLA 1.0 headless startup, matching Python client/server versions and autonomous vehicle motion were reported successful. The initial RGB camera test failed with a Vulkan allocation error; root cause and reduced-load settings remain unverified. See the [daily research log](logs/2026-12-12.md).
