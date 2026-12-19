# TUM CAMP 集群配置与 Vulkan 离屏渲染验证

2026-12-19 · 多传感器仿真实验记录

## 结论

在 Slurm 分配的 RTX 4090 上，Ubuntu 22.04 Enroot 容器通过 Vulkan 绘制了一个离屏三角形，并成功读回像素。关键改动是补齐容器内 NVIDIA EGL 厂商配置。保留了原有的 GLX Vulkan 入口，未重装宿主机驱动，测试期间没有连接显示器或启动 VNC。

ROS 2 Humble 和 FAST-LIO2 已单独测试。此次验证止于 Vulkan 图形管线，CARLA 相机出图、ROS 2 数据传输和 FAST-LIO2 联调仍待验证。

## 实验环境

| 层级 | 本次配置 |
| --- | --- |
| 计算节点 | Rocky Linux 9.6，RTX 4090 24 GB，另有 Intel UHD 770 |
| 驱动 | NVIDIA 580.126.20，宿主机 Vulkan Loader 1.4.313 |
| 容器 | Enroot 4.0.0，Ubuntu 22.04.5，ROS 2 Humble |
| Vulkan | 容器 Loader 1.3.204，NVIDIA 设备报告 Vulkan 1.4.312 |
| 测试 | g++、Vulkan 头文件、libvulkan、vulkan-tools |

## 如何定位故障

1. 容器中 `nvidia-smi` 能识别 RTX 4090，但最初 Vulkan 仅列出 Intel 和 llvmpipe。CUDA 和显卡管理工具正常，仍需独立验证图形渲染。
2. 宿主机未安装 `vulkaninfo`。用 Python ctypes 调用宿主机的 `libvulkan.so.1` 并限定 NVIDIA ICD，创建实例和枚举设备均返回 0，唯一设备为 RTX 4090。由此将排查范围缩小到容器。
3. Enroot 启动日志确认已挂载 NVIDIA 图形库。宿主机使用 `/usr/lib64/`，容器使用 `/usr/lib/x86_64-linux-gnu/`。修正 Vulkan ICD 路径后，仍出现 `Could not get 'vkCreateInstance' via 'vk_icdGetInstanceProcAddr'` 和 `ERROR_INCOMPATIBLE_DRIVER`。
4. 容器中有 `libEGL_nvidia.so.0`，但 EGL 厂商目录只有 `50_mesa.json`。保持 Vulkan ICD 不变，临时指定 NVIDIA EGL 厂商文件后，首次成功枚举 RTX 4090。把该文件安装到标准目录后，无需临时变量也能识别 NVIDIA。

## 复现步骤

### 1. 申请资源并启动容器

在登录节点申请单卡作业。以下为实验时使用的分区和节点，实际使用前可通过 `sinfo` 确认。CPU 和内存由集群按 GPU 分配。

```bash
srun --partition=24g --nodelist=stuttgart --gres=gpu:1 --propagate=NONE --pty bash -l
```

以下在已分配的计算节点执行。先用 `enroot list` 检查实例，若已存在就复用，避免覆盖未导出的改动。

```bash
nvidia-smi -L
enroot list
# 仅在 ros2-gui 不存在时执行下一行
# enroot create --name ros2-gui "$HOME/ros2-gui/ros2-humble.sqsh"

export NVIDIA_DRIVER_CAPABILITIES=compute,utility,graphics,display
enroot start --root --rw \
  --env NVIDIA_DRIVER_CAPABILITIES="$NVIDIA_DRIVER_CAPABILITIES" \
  --mount /mnt:/mnt --mount "$HOME:/root" ros2-gui bash
```

### 2. 在 Ubuntu 容器内检查并补齐配置

```bash
ls -l /usr/lib/x86_64-linux-gnu/lib{GLX,EGL}_nvidia.so.0
ls -l /usr/share/glvnd/egl_vendor.d/ /usr/share/vulkan/icd.d/
command -v vulkaninfo || (apt-get update && apt-get install -y vulkan-tools)
```

若 NVIDIA 库缺失，先检查 Enroot 启动参数和挂载日志。下列操作针对本次缺少 NVIDIA 配置的环境。已有相应文件时先核对内容，保留 Mesa 配置。

```bash
icd=/usr/share/vulkan/icd.d/nvidia_icd.x86_64.json
testdir=$(mktemp -d)
cat > "$testdir/nvidia_icd.json" <<'EOF'
{
  "file_format_version": "1.0.1",
  "ICD": {
    "library_path": "/usr/lib/x86_64-linux-gnu/libGLX_nvidia.so.0",
    "api_version": "1.4.312"
  }
}
EOF
if [ ! -e "$icd" ]; then
  install -Dm644 "$testdir/nvidia_icd.json" "$icd"
fi

cat > "$testdir/10_nvidia.json" <<'EOF'
{
  "file_format_version": "1.0.0",
  "ICD": { "library_path": "libEGL_nvidia.so.0" }
}
EOF

# 对照组与实验组只改变 EGL 厂商选择
VK_ICD_FILENAMES="$icd" vulkaninfo --summary
__EGL_VENDOR_LIBRARY_FILENAMES="$testdir/10_nvidia.json" \
  VK_ICD_FILENAMES="$icd" vulkaninfo --summary
```

上面的 API 版本来自本次宿主机 ICD。换节点或升级驱动后应核对宿主机清单。第二次测试成功后，在容器中安装 EGL 配置并验证默认发现机制。

```bash
install -Dm644 "$testdir/10_nvidia.json" /usr/share/glvnd/egl_vendor.d/10_nvidia.json
vulkaninfo --summary 2>&1 | grep -E 'deviceName|driverName|driverInfo'
```

可同时出现 NVIDIA、Intel 和 llvmpipe，枚举顺序会变化。无头环境中本次出现的 DISPLAY 和 XDG_RUNTIME_DIR 提示未影响离屏绘制。

### 3. 验证实际绘制和像素读回

使用单独保留的 `vk4090.cpp` 测试程序，在源码所在目录运行。该文件未随本记录提交。程序仅接受 NVIDIA RTX 4090，在 128 × 128 的 RGBA8 图像上绘制蓝底红色三角形，复制到主机可读取的缓冲区后检查中心、角落和像素统计。

```bash
g++ -std=c++17 vk4090.cpp -lvulkan -o /tmp/vk4090
VK_ICD_FILENAMES=/usr/share/vulkan/icd.d/nvidia_icd.x86_64.json /tmp/vk4090
echo "Exit code: $?"
```

实测结果

```text
Found NVIDIA GeForce RTX 4090
Red pixels: 5202, blue pixels: 11182
PASS: Vulkan offscreen triangle
Exit code: 0
```

红蓝像素合计 16,384，覆盖整幅图像。该测试未验证 VNC 桌面的 OpenGL 加速。

## 保存与后续验证

本次实例位于节点临时目录。以下为待验证的保存步骤，记录时尚未确认导出和重新加载成功。退出容器后，在同一计算节点、同一作业内使用新文件名导出，保留原始镜像。

```bash
exit
enroot list
enroot export -o "$HOME/ros2-gui/ros2-humble-vulkan.sqsh" ros2-gui
```

- 在新作业中从新镜像创建独立实例，重新传入图形能力参数，复测设备枚举和三角形。宿主机驱动库仍依赖启动时挂载。
- 使用普通用户运行 CARLA 0.9.15 的 `./CarlaUE4.sh -RenderOffScreen`，核对渲染设备和 RGB 相机有效帧。避免使用会禁用相机渲染的 no-rendering 模式。
- 再检查 ROS 2 的 LiDAR、IMU、时间戳、坐标系和逐点时间字段，最后验证 FAST-LIO2 轨迹。
