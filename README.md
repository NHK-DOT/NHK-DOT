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

## Resume / 个人简历

- [中文简历 PDF](resume/Han_Juncheng_Resume.pdf)
- **教育：** 河海大学人工智能与自动化学院，自动化本科，2024.09 至预计 2028.06。
- **方向：** 机器人全栈、嵌入式全栈。
- **当前经历：** 河海大学智泽实验室领队、RoboMaster 战队机械队员。
- **竞赛：** 人工智能精英算法大赛国二、嵌入式竞赛国二、物联网杯省二、MCM/ICM H 奖、服务外包大赛国三，均担任项目队长。

## Featured Work / 代表项目

### 78Car: 智慧社区视觉导航小车 / Smart Community Robot Car

[`roscar-second`](https://github.com/NHK-DOT/roscar-second)

- **CN:** 基于 ROS 1/catkin 的多任务巡检小车，使用 AMCL、Dijkstra、DWA 和代价地图完成定位与路径规划，通过 FIFO 状态机与 ROS Action 串行调度 35 个航点，并结合 EKF/TF、梯形速度规划、ONNX Runtime、PaddleOCR、HSV 识别和离线 Kokoro TTS 完成底盘控制与到点任务。
- **EN:** A ROS 1/catkin multi-task inspection robot using AMCL, Dijkstra, DWA, and costmaps for navigation; a FIFO state machine and ROS Action for 35-waypoint scheduling; and EKF/TF, trapezoidal velocity planning, ONNX Runtime, PaddleOCR, HSV perception, and offline Kokoro TTS for chassis control and waypoint tasks.

### 78Arm: Delta arm for UAV / 无人机挂载 Delta 机械臂

[`delta_on_quadrotorUAV`](https://github.com/NHK-DOT/delta_on_quadrotorUAV)

- **CN:** 为无人机设计的轻量 Delta 机械臂，包括结构设计和 3D 打印、LX 总线舵机控制、G-code 运动、手柄控制、AprilTag/IMU 定位以及 Jetson 视觉程序。
- **EN:** A lightweight Delta arm for a UAV, with custom mechanical parts, LX bus-servo control, G-code motion, gamepad control, AprilTag/IMU positioning, and Jetson vision software.

### <img src="assets/pixel-matrix-studio.png" width="28" alt="78Matrix icon"> 78Matrix: Waveshare PixelMatrixStudio / 微雪像素矩阵

[`Waveshare_PixelMatrixStudio`](https://github.com/NHK-DOT/Waveshare_PixelMatrixStudio)

- **CN:** 使用浏览器或 Windows 工具编辑图片和 GIF，保存为项目自定义的 `PMX1`（Pixel Matrix eXchange）动画文件（不是 MMD 的 PMX 模型），再通过局域网 HTTPS 发给 ESP32；ESP32 将动画写入单独的 Flash 分区并从 RAM 播放。
- **EN:** Browser and Windows tools for editing images and GIFs, saving them in the project-specific `PMX1` (Pixel Matrix eXchange) content format (not MikuMikuDance's PMX model), sending them to an ESP32 over LAN HTTPS, and playing them on a 64x64 HUB75 matrix.
- **状态 / Status:** 当前 RAM 缓存先按 26 帧预留，受经典 ESP32 的可用内存影响；后续会继续优化。这里的 26 是缓存帧数，不是固定的 26 FPS。

## Project Index / 项目索引

| Project | Contents | Link |
| --- | --- | --- |
| **78Arm / UAV Delta arm** | Delta arm hardware, printed parts, LX bus servos, G-code control, AprilTag/IMU positioning and Jetson vision | [`delta_on_quadrotorUAV`](https://github.com/NHK-DOT/delta_on_quadrotorUAV) |
| **78Car / Smart community robot car** | ROS 1/catkin, AMCL/Dijkstra/DWA navigation, FIFO/Action waypoint scheduling, EKF/TF chassis control, ONNX/OCR/HSV perception and offline Kokoro TTS | [`roscar-second`](https://github.com/NHK-DOT/roscar-second) |
| **78Matrix / Waveshare PixelMatrixStudio** | ESP32 HUB75 firmware, browser and Windows editors, PMX animations, HTTPS upload and RAM playback | [`Waveshare_PixelMatrixStudio`](https://github.com/NHK-DOT/Waveshare_PixelMatrixStudio) |
| **Go web server** | Go web server, setup notes and personal website | [`Go-based-web-server-personal-blog`](https://github.com/NHK-DOT/Go-based-web-server-personal-blog), [`hjc78big.top`](https://hjc78big.top) |
| **Rokid glasses development** | Kotlin/Android controller input tests and Rokid UI notes | [`rokid-deploy-record`](https://github.com/NHK-DOT/rokid-deploy-record) |
| **Service outsourcing competition** | ROS/Gazebo competition code, setup scripts and technical reports | [`service_outsourcing`](https://github.com/NHK-DOT/service_outsourcing) |
| **Backlog projects** | PS5 adaptive triggers, mecanum-wheel chassis, robot-dog experiments, UAV tooling, embedded board notes | To be cleaned and split into public repositories |

## Lab & Team Experience / 实验室与团队经历

- **Hohai University Zhize Lab / 河海大学智泽实验室:** involved in lab organization, hardware resource coordination, project documentation, and day-to-day technical support.
- **RoboMaster:** participated as a mechanical group member and electrical-control group member, working across mechanical structure, hardware bring-up, and control-related tasks.
- **Lab photo wall:** planned. I will add selected lab and project photos here after the images are cleaned up and uploaded to the profile repository.

## GitHub Activity / GitHub 动态

<p align="center">
  <img src="profile-3d-contrib/profile-night-green.svg" alt="3D GitHub contribution profile">
</p>

## For New Visitors / 给新访问者

If you are interested in robotics, embedded control, machine vision, or real hardware debugging, start from:

- [`delta_on_quadrotorUAV`](https://github.com/NHK-DOT/delta_on_quadrotorUAV): 78Arm, my UAV Delta-arm project.
- [`roscar-second`](https://github.com/NHK-DOT/roscar-second): 78Car, my ROS navigation car.
- [`Waveshare_PixelMatrixStudio`](https://github.com/NHK-DOT/Waveshare_PixelMatrixStudio): 78Matrix, my ESP32 HUB75 display project.
- [`hjc78big.top`](https://hjc78big.top): my personal site and future project notes.

如果你关注机器人、嵌入式控制、机器视觉或实机调试，可以先看：

- [`delta_on_quadrotorUAV`](https://github.com/NHK-DOT/delta_on_quadrotorUAV)：78Arm，无人机 Delta 机械臂。
- [`roscar-second`](https://github.com/NHK-DOT/roscar-second)：78Car，ROS 导航小车。
- [`Waveshare_PixelMatrixStudio`](https://github.com/NHK-DOT/Waveshare_PixelMatrixStudio)：78Matrix，ESP32 HUB75 像素矩阵。
- [`hjc78big.top`](https://hjc78big.top)：个人站点，后续会整理更多项目记录。
