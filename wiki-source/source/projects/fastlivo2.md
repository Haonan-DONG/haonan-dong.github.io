# FAST-LIVO2

Replace `/path/to/...` in the examples with the corresponding paths on your machine.

## Goal and current result

My next goal after OpenVINS is to understand tightly coupled camera, LiDAR and IMU estimation through FAST-LIVO2. I am starting from an existing ROS2 port, reproducing a dataset run before making an algorithmic extension.

On 5 December 2026, I built the ROS2 Humble port and ran `Bright_Screen_wall.bag` after converting it to ROS2. Initially, the launch reported no errors but no reconstruction appeared. Correcting the compressed-image input remapping made the run work. This is a qualitative integration milestone; trajectory accuracy, calibration accuracy and runtime have not yet been evaluated.

## Environment and source

| Item | Setup |
| --- | --- |
| Operating system | Ubuntu 22.04.5, x86_64 |
| ROS | ROS2 Humble |
| Python | `/path/to/python3`; keep Conda inactive for ROS builds |
| Workspace | `/path/to/fastlivo2_ws` |
| Estimator | [Community ROS2 port](https://github.com/Robotic-Developer-Road/FAST-LIVO2/tree/humble), branch `humble` |
| Camera utilities | [ROS2 Vikit fork](https://github.com/Robotic-Developer-Road/rpg_vikit) |
| LiDAR dependencies | [Livox-SDK2](https://github.com/Livox-SDK/Livox-SDK2) and [Livox ROS Driver 2](https://github.com/Livox-SDK/livox_ros_driver2) |
| Upstream algorithm | [HKU MARS FAST-LIVO2](https://github.com/hku-mars/FAST-LIVO2) |

The upstream commits were not recorded during setup. Record `git rev-parse HEAD` in each repository before comparing experiments. This work reproduces a community port; it is not a new ROS2 port developed from scratch.

## Workspace and dependencies

Keep the estimator and ROS packages under `src`:

```text
fastlivo2_ws/
  src/
    FAST-LIVO2/
    rpg_vikit/
    livox_ros_driver2/
  build/
  install/
  log/
```

I installed these standard dependencies. An existing working `rosdep` installation can be retained; replacing `python3-rosdep2` was not necessary for this setup.

```bash
sudo apt update
sudo apt install \
  build-essential cmake git python3-colcon-common-extensions \
  libeigen3-dev libopencv-dev libpcl-dev libboost-thread-dev libfmt-dev \
  ros-humble-sophus ros-humble-pcl-ros ros-humble-pcl-conversions \
  ros-humble-cv-bridge ros-humble-image-transport ros-humble-tf2-ros \
  ros-humble-compressed-image-transport ros-humble-demo-nodes-cpp \
  ros-humble-rviz2
```

Build Livox-SDK2 outside the ROS workspace, following its [installation instructions](https://github.com/Livox-SDK/Livox-SDK2#2-installation):

```bash
mkdir -p /path/to/libraries
cd /path/to/libraries
git clone https://github.com/Livox-SDK/Livox-SDK2.git
cd Livox-SDK2
cmake -S . -B build
cmake --build build -j2
sudo cmake --install build
sudo ldconfig
```

## Build fixes

### Declare the Vikit build type

`colcon list` initially identified `vikit_common` as `ros.catkin`, even though this fork's CMake file sets `USE_ROS False`. Adding this entry inside `<export>` in `src/rpg_vikit/vikit_common/package.xml` changed detection to `ros.cmake`:

```xml
<build_type>cmake</build_type>
```

Add the entry only once. The existing `vikit_ros` and `fast_livo` packages use `ament_cmake`.

### Supply the Sophus include path through its target

The compiler could not find `sophus/se3.hpp` even after Sophus was installed. The header existed at `/path/to/ros/humble/include/sophus/se3.hpp`, and CMake found the package at `/path/to/ros/humble/share/sophus/cmake`.

These checks distinguished an include-path problem from a missing installation:

```bash
dpkg -L ros-humble-sophus | grep -E 'se3\.(hpp|h)$'
grep -i sophus /path/to/fastlivo2_ws/build/vikit_common/CMakeCache.txt
```

The fix was to link the imported target `Sophus::Sophus`, which carries its include requirements. I applied it in three places:

| Build file under `src` | Change |
| --- | --- |
| `rpg_vikit/vikit_common/CMakeLists.txt` | Replace `${Sophus_LIBRARIES}` with `Sophus::Sophus` in the library's `TARGET_LINK_LIBRARIES` call. |
| `rpg_vikit/vikit_ros/CMakeLists.txt` | Add `Sophus::Sophus` to the library's existing `target_link_libraries` call. |
| `FAST-LIVO2/CMakeLists.txt` | Add `Sophus::Sophus` to `COMMON_DEPENDENCIES`. |

The final FAST-LIVO2 definition was:

```cmake
set(COMMON_DEPENDENCIES OpenMP::OpenMP_CXX fmt::fmt Sophus::Sophus)
```

### Build packages in order

Prepare the driver's ROS2 manifest and launch directory, then build only that package. This avoids the driver's helper script clearing the workspace build and installation directories.

```bash
source /path/to/ros/humble/setup.bash
cd /path/to/fastlivo2_ws/src/livox_ros_driver2
cp package_ROS2.xml package.xml
cp -r launch_ROS2 launch
cd /path/to/fastlivo2_ws

CMAKE_BUILD_PARALLEL_LEVEL=2 colcon build \
  --packages-select livox_ros_driver2 \
  --cmake-args -DROS_EDITION=ROS2 -DDISTRO_ROS=humble
source install/setup.bash

CMAKE_BUILD_PARALLEL_LEVEL=2 colcon build \
  --packages-up-to vikit_ros --cmake-force-configure
source install/setup.bash

CMAKE_BUILD_PARALLEL_LEVEL=2 colcon build \
  --packages-select fast_livo --cmake-force-configure
source install/setup.bash

ros2 interface show livox_ros_driver2/msg/CustomMsg
ros2 pkg executables fast_livo
```

The executable check returned `fast_livo fastlivo_mapping`.

## Prepare the dataset

I converted `Bright_Screen_wall.bag` with `rosbags-convert` in the separate Python conversion environment used for [OpenVINS](openvins.md):

```bash
source /path/to/bag-convert/bin/activate
rosbags-convert --src Bright_Screen_wall.bag --dst Bright_Screen_wall_ros2
deactivate
```

Use the actual case-sensitive path on disk. The source and destination names above are examples from the session; the bag-info screenshot shows a database named `Bright_Screen_Wall_ros2.db3`.

The converted bag contained approximately 66.68 seconds and 14,850 messages:

| Topic | ROS2 type after compatibility fix | Count |
| --- | --- | --- |
| `/livox/imu` | `sensor_msgs/msg/Imu` | 13,515 |
| `/livox/lidar` | `livox_ros_driver2/msg/CustomMsg` | 667 |
| `/left_camera/image/compressed` | `sensor_msgs/msg/CompressedImage` | 668 |

Two compatibility edits were required with playback stopped:

1. Replace empty `offered_qos_profiles: []` fields in `metadata.yaml` with `offered_qos_profiles: ''`, as in the earlier Humble fix.
2. Rename `livox_ros_driver/msg/CustomMsg` to `livox_ros_driver2/msg/CustomMsg` in both the metadata and the SQLite `topics` table.

Keep the original ROS1 bag and back up the converted metadata before editing. The Livox rename follows the port's compatibility approach for these matching message fields; renaming an arbitrary message type does not convert an incompatible payload.

Inside the converted bag directory:

```bash
cp -n metadata.yaml metadata.yaml.backup
sed -i \
  -e "s/offered_qos_profiles: \[\]/offered_qos_profiles: ''/g" \
  -e 's@livox_ros_driver/msg/CustomMsg@livox_ros_driver2/msg/CustomMsg@g' \
  metadata.yaml

python3 - <<'PY'
import sqlite3
from pathlib import Path

for db in Path('.').glob('*.db3'):
    with sqlite3.connect(db) as con:
        con.execute(
            'UPDATE topics SET type = ? WHERE type = ?',
            ('livox_ros_driver2/msg/CustomMsg',
             'livox_ros_driver/msg/CustomMsg'),
        )
PY

ros2 bag info .
```

Bag inspection succeeded after the edits.

## Diagnose the missing reconstruction

The launch started without errors, but playback initially produced no visible reconstruction. `ros2 node info /laserMapping` showed that the estimator subscribed to the correct IMU and LiDAR topics and expected raw images on `/left_camera/image`.

The topic list also showed `/in/compressed`. The image decompressor had not been remapped to the bag's `/left_camera/image/compressed` topic. A topic can appear in the ROS graph because a node subscribes to it; its presence alone does not prove that messages are flowing.

While leaving the estimator running, this explicitly remapped republisher made the run work:

```bash
ros2 run image_transport republish compressed raw --ros-args \
  -r __node:=camera_decompress \
  -r in/compressed:=/left_camera/image/compressed \
  -r out:=/left_camera/image
```

This establishes the topic remapping as the immediate integration blocker. It does not by itself validate the dataset calibration or the estimated trajectory.

## Keep the camera remapping in the launch file

In `src/FAST-LIVO2/launch/mapping_aviz.launch.py`, change the decompressor's remappings from:

```python
("in", "/left_camera/image"),
("out", "/left_camera/image"),
```

to:

```python
("in/compressed", "/left_camera/image/compressed"),
("out", "/left_camera/image"),
```

Then rebuild `fast_livo`, stop the temporary republisher and restart the launch before replaying the bag. The temporary republisher was confirmed working; a clean restart using only the edited launch file is the next confirmation step.

```bash
cd /path/to/fastlivo2_ws
colcon build --packages-select fast_livo
source install/setup.bash
ros2 launch fast_livo mapping_aviz.launch.py use_rviz:=True
```

In a second sourced terminal, replace the example path with the converted bag directory:

```bash
source /path/to/ros/humble/setup.bash
source /path/to/fastlivo2_ws/install/setup.bash
ros2 bag play /path/to/Bright_Screen_wall_ros2 --rate 0.5
```

## Next experiment

First confirm the permanent launch fix from a clean restart. Then verify that the supplied `avia.yaml` and camera calibration match this sequence. Save a trajectory and compare LiDAR-inertial estimation against camera-LiDAR-inertial estimation on the same bag. Record source commits, configuration, image rate, tracking behavior and processing time before choosing a small extension.

## References

- [FAST-LIVO2 paper](https://arxiv.org/abs/2408.14035)
- [ROS2 port setup and dataset compatibility notes](https://github.com/Robotic-Developer-Road/FAST-LIVO2/tree/humble)
- [Port launch file](https://github.com/Robotic-Developer-Road/FAST-LIVO2/blob/humble/launch/mapping_aviz.launch.py)
- [Vikit build configuration](https://github.com/Robotic-Developer-Road/rpg_vikit/blob/main/vikit_common/CMakeLists.txt)
- [OpenVINS ROS1 to ROS2 conversion guide](https://docs.openvins.com/dev-ros1-to-ros2.html)
