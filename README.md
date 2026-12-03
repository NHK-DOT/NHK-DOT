<div align="center">

<img src="assets/avatar.jpg" width="128" height="128" alt="NHK-DOT avatar">

# NHK-DOT / XDXD

**Hohai University Automation 2024 | Robotics & Embedded Systems**<br>
**河海大学 2024 级自动化 | 机器人、嵌入式与机械设计**

[![Website](https://img.shields.io/badge/Website-hjc78big.top-0A66C2?style=flat-square&logo=google-chrome&logoColor=white)](https://hjc78big.top)
[![QQ](https://img.shields.io/badge/QQ-2856463157-12B7F5?style=flat-square&logo=tencentqq&logoColor=white)](mailto:2856463157@qq.com)
[![Email](https://img.shields.io/badge/Email-2856463157%40qq.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:2856463157@qq.com)
[![Outlook](https://img.shields.io/badge/Outlook-h4a6n%40outlook.com-0078D4?style=flat-square&logo=microsoft-outlook&logoColor=white)](mailto:h4a6n@outlook.com)
[![Profile views](https://komarev.com/ghpvc/?username=NHK-DOT&label=Profile%20views&color=0e75b6&style=flat-square)](https://github.com/NHK-DOT)

</div>

---

## Resume

[中文简历 PDF](resume/Han_Juncheng_Resume.pdf) · [English résumé (PDF)](resume/Juncheng_Han_Resume_EN.pdf)

- **Education** — Automation undergraduate at Hohai University's College of Artificial Intelligence and Automation. Enrolled in September 2024 and expect to graduate in June 2028.
- **Focus** — Robotics.
- **Experience** — Team lead at Hohai University's Zhize Laboratory and mechanical team captain for the ZZDynamic RoboCon team.
- **Competitions** — As team lead, I earned national first prize in the Intelligent Elite Algorithm Competition, national second prize in the Embedded Chip and System Design Competition, and national third prize in the Service Outsourcing Competition. I also led teams that earned provincial second prize in the Internet of Things Cup and an Honorable Mention in MCM/ICM.

## Featured Work / 代表项目

### 78Car: 智慧社区视觉导航小车 / Smart Community Robot Car

[`roscar-second`](https://github.com/NHK-DOT/roscar-second)

- **CN:** 基于 ROS 1/catkin 的多任务巡检小车，使用 AMCL、Dijkstra、DWA 和代价地图完成定位与路径规划，通过 FIFO 状态机与 ROS Action 串行调度 35 个航点，并结合 EKF/TF、梯形速度规划、ONNX Runtime、PaddleOCR、HSV 识别和离线 Kokoro TTS 完成底盘控制与到点任务。
- **EN:** A ROS 1/catkin multi-task inspection robot using AMCL, Dijkstra, DWA, and costmaps for navigation; a FIFO state machine and ROS Action for 35-waypoint scheduling; and EKF/TF, trapezoidal velocity planning, ONNX Runtime, PaddleOCR, HSV perception, and offline Kokoro TTS for chassis control and waypoint tasks.

### 78Arm: Delta arm for UAV / 无人机挂载 Delta 机械臂

[`delta_on_quadrotorUAV`](https://github.com/NHK-DOT/delta_on_quadrotorUAV)

- **CN:** 为无人机设计的轻量 Delta 机械臂，包括结构设计和 3D 打印、LX 总线舵机控制、G-code 运动、手柄控制、AprilTag/IMU 定位以及 Jetson 视觉程序。
- **EN:** A lightweight Delta arm for a UAV, with custom mechanical parts, LX bus-servo control, G-code motion, gamepad control, AprilTag/IMU positioning, and Jetson vision software.

### 78Dog: RoboCon 四轮腿机器人 / RoboCon Wheeled Quadruped

[`78dog`](https://github.com/NHK-DOT/78dog)

- **CN:** 为 RoboCon 2027 设计的四轮腿机器人。仓库包含整机 CAD、URDF 模型和 MuJoCo 仿真。在 48 V 仿真中，机器人能以 75° 膝角滚动，原地起跳时四轮同时离地 0.244 秒。
- **EN:** A wheeled quadruped designed for RoboCon 2027. The repository includes the CAD assembly, URDF model, and MuJoCo simulations. In the 48 V simulation, the robot rolls with its knees at 75° and jumps from a standstill with all four wheels airborne for 0.244 seconds.

### <img src="assets/pixel-matrix-studio.png" width="28" alt="78Matrix icon"> 78Matrix: Waveshare PixelMatrixStudio / 微雪像素矩阵

[`Waveshare_PixelMatrixStudio`](https://github.com/NHK-DOT/Waveshare_PixelMatrixStudio)

- **CN:** 使用浏览器或 Windows 工具编辑图片和 GIF，保存为项目自定义的 `PMX1`（Pixel Matrix eXchange）动画文件（不是 MMD 的 PMX 模型），再通过局域网 HTTPS 发给 ESP32；ESP32 将动画写入单独的 Flash 分区并从 RAM 播放。
- **EN:** Browser and Windows tools for editing images and GIFs, saving them in the project-specific `PMX1` (Pixel Matrix eXchange) content format (not MikuMikuDance's PMX model), sending them to an ESP32 over LAN HTTPS, and playing them on a 64x64 HUB75 matrix.
- **状态 / Status:** 当前 RAM 缓存先按 26 帧预留，受经典 ESP32 的可用内存影响；后续会继续优化。这里的 26 是缓存帧数，不是固定的 26 FPS。

## Project Index / 项目索引

| Project | Contents | Link |
| --- | --- | --- |
| **78Arm / UAV Delta arm** | Delta arm hardware, printed parts, LX bus servos, G-code control, AprilTag/IMU positioning and Jetson vision | [`delta_on_quadrotorUAV`](https://github.com/NHK-DOT/delta_on_quadrotorUAV) |
| **78Dog / RoboCon wheeled quadruped** | Mechanical CAD, URDF model, and MuJoCo simulations of rolling and jumping | [`78dog`](https://github.com/NHK-DOT/78dog) |
| **78Car / Smart community robot car** | ROS 1/catkin, AMCL/Dijkstra/DWA navigation, FIFO/Action waypoint scheduling, EKF/TF chassis control, ONNX/OCR/HSV perception and offline Kokoro TTS | [`roscar-second`](https://github.com/NHK-DOT/roscar-second) |
| **78Matrix / Waveshare PixelMatrixStudio** | ESP32 HUB75 firmware, browser and Windows editors, PMX animations, HTTPS upload and RAM playback | [`Waveshare_PixelMatrixStudio`](https://github.com/NHK-DOT/Waveshare_PixelMatrixStudio) |
| **Rokid glasses development** | Kotlin/Android controller input tests and Rokid UI notes | [`rokid-deploy-record`](https://github.com/NHK-DOT/rokid-deploy-record) |
| **Service outsourcing competition** | ROS/Gazebo competition code, setup scripts and technical reports | [`service_outsourcing`](https://github.com/NHK-DOT/service_outsourcing) |

## Lab & Team Experience / 实验室与团队经历

- **Hohai University Zhize Lab / 河海大学智泽实验室:** involved in lab organization, hardware resource coordination, project documentation, and day-to-day technical support.
- **RoboCon:** participated as a mechanical group leader and electrical-control group member, working across mechanical structure, hardware bring-up, and control-related tasks.
- **Lab photo wall:** planned. I will add selected lab and project photos here after the images are cleaned up and uploaded to the profile repository.

## GitHub Activity / GitHub 动态

<p align="center">
  <img src="profile-3d-contrib/profile-night-green.svg" alt="3D GitHub contribution profile">
</p>
