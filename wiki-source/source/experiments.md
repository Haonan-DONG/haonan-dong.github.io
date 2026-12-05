# Experiment Log

| Date | Question | Source commit | Dataset and configuration | Result |
| --- | --- | --- | --- | --- |
| 2026-12-05 | Can I prepare and replay a TUM-VI bag in ROS2 Humble? | Not recorded | TUM-VI room1; converted ROS1 bag to SQLite3 ROS2 storage | Playback confirmed after replacing empty QoS lists with strings in metadata. OpenVINS trajectory evaluation pending. |

See [OpenVINS](projects/openvins.md) for the conversion commands, the Humble metadata fix and the unresolved calibration and image-rate checks.

For each experiment, retain the command, metrics, plots, interpretation and limitations.
