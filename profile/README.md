### **Hi there 👋**

We are **Inha-United**, a multi-lab research group (RCV Lab, SPARO Lab, ARTEMIS Lab, and RILS Lab).

<p align="center">
  <img src="https://github.com/inha-united-athome/.github/raw/main/profile/inha-united_2.png" width="300" />
  <img src="https://github.com/inha-united-athome/.github/raw/main/profile/inha_united.jpeg" width="300" /><br/>
  <b>Inha-United@home</b>
</p>

## About Inha-United
**Inha-United** is a multidisciplinary research powerhouse at **Inha University**, South Korea. We represent a strategic alliance of four leading laboratories specializing in Robotics, Computer Vision, and Autonomous Systems.


| Category | Link |
|---|---|
| **🌐 Website** | <a href="https://inha-united-athome.github.io/Home/"><img src="https://img.shields.io/badge/Official_Website-00529B?style=flat" height="24"/></a> |
| **📄 Team Description Paper 2027** | <a href="https://github.com/inha-united-athome/.github/raw/main/profile/Inha_United_Team_Description_Paper.pdf"><img src="https://img.shields.io/badge/Team_Description_Paper-FFA500?style=flat" height="24"/></a> |
| **📺 YouTube** | <a href="https://www.youtube.com/@Inha-United_Home"><img src="https://img.shields.io/badge/YouTube_Channel-FF0000?style=flat" height="24"/></a> |

## **System Overview**
<p align="center">
  <img src="https://github.com/inha-united-athome/.github/raw/main/profile/system_overview.png" width="500" /><br/>
  <b>System Overview</b></sub>
</p>

## **Hardware Setup**

### DURUMI (2027 Platform)

<p align="center">
  <img src="https://github.com/inha-united-athome/.github/raw/main/profile/durumi_cad.webp" width="245" />
  <img src="https://github.com/inha-united-athome/.github/raw/main/profile/durumi_proto.webp" width="245" />
  <br/>
  <b>DURUMI</b> (CAD design · lab prototype)
</p>

- **Robot Platform:** Dual-arm mobile manipulator with a holonomic base (3 omni-wheels, up to 1.0 m/s)  
- **Arms:** 2× AgileX PiPER, each on its own vertical lift (floor to about 1.5 m)  
- **Computing:** NVIDIA Jetson Thor (VLA · LLM), NUC 15 Pro (sensing · navigation · BT), NUCLEO-G474RE (base control)  
- **Cameras:** Intel RealSense D455 (head), D405 (wrists)  
- **LiDAR:** Livox MID-360 (3D), LakiBeam (2D)  
- **Power:** Swappable Greenworks 24 V packs (96 Wh each)

### RB-Y1 (2026 Platform)

<p align="center">
  <img src="https://github.com/inha-united-athome/.github/raw/main/profile/inha-united-hardware.png" width="500" />
  <br/>
  <b>RB-Y1</b>
</p>

- **Robot Platform:** RB-Y1 humanoid robot  
- **Main Computer:** Jetson AGX Orin  
- **Perception Computer:** Jetson Thor  
- **Cameras:** Intel RealSense D435f (head), D405 (arms)  
- **LiDAR:** Livox MID-360 (3D), LakiBeam (2D)  
- **Actuators:** Dual arms with grippers, differential-drive mobile base


## **Our Packages**

- 🎮 **Simulation & Training**
  - [rby1-isaacsim-ros2](https://github.com/inha-united-athome/rby1-isaacsim-ros2) - Custom-built simulation stage for competition-ready autonomous robots
  - [rby1-mujoco-ros2](https://github.com/inha-united-athome/rby1-mujoco-ros2) - MuJoCo simulation environments configured for RB-Y1 robot
  - [rby1_LIBERO](https://github.com/inha-united-athome/rby1_LIBERO) - LIBERO benchmark integration for RB-Y1

- 📊 **Datasets**
  - [rby1-lerobot_dataset](https://github.com/inha-united-athome/rby1-lerobot_dataset) - LeRobot compatible dataset for RB-Y1
  - [inha-rby1-dataset](https://github.com/inha-united-athome/inha-rby1-dataset) - Real-world RB-Y1 humanoid demonstration dataset for diverse manipulation tasks

- 🦾 **Manipulation**
  - [rby1_inha_moveit](https://github.com/inha-united-athome/rby1_inha_moveit) - RBY1 a.1.1 model MoveIt config
  - [anyplace](https://github.com/inha-united-athome/anyplace) - AnyPlace: Learning Generalized Object Placement for Robot Manipulation
  - [GrasGen_inha](https://github.com/inha-united-athome/GraspGen_inha) - GraspGen integration for Inha-United (grasp generation module)
  - [inha_control_client](https://github.com/inha-united-athome/inha_control_client) - ROS 2 package for dual-arm grasp execution
  - [inha_rby1_moveit](https://github.com/inha-united-athome/inha_rby1_moveit) - MoveIt 2 configuration package for RBY1 robot.
  - [inha_dual_arm_allocation](https://github.com/inha-united-athome/inha_dual_arm_allocation) - intelligent arm selection in dual-arm robotic systems 


- 🗺️ **Navigation**
  - [rby1_inha_nav2](https://github.com/inha-united-athome/rby1_inha_nav2) - Navigation stack for RB-Y1
  - [frontier_exploration_ros2](https://github.com/inha-united-athome/frontier_exploration_ros2) - ROS2 package for frontier exploration based on explore_lite

- 👁️ **Perception & Vision**
  - [FoundationPoseROS2](https://github.com/inha-united-athome/FoundationPoseROS2) - RTX 50xx (Blackwell) GPU support with CUDA 12.8 & PyTorch 2.7+ for ROS2 Humble
  - [inha_perception](https://github.com/inha-united-athome/inha_perception) - Perception modules for inha-united

- 🗣️ **Human-Robot Interaction**
  - [inha_audio](https://github.com/inha-united-athome/inha_audio) - Audio processing and speech recognition
  - [inha_face](https://github.com/inha-united-athome/inha_face) - Face recognition and processing

- 🛠️ **Utilities & Tools**
  - [easy_handeye2](https://github.com/inha-united-athome/easy_handeye2) - Automated, hardware-independent Hand-Eye Calibration for ROS2
  - [inha_bt](https://github.com/inha-united-athome/inha_bt) - Behavior Tree implementation for task planning
  - [RobotUI](https://github.com/inha-united-athome/RobotUI) - WebUI for checking robot and sensors condition
  
## Research Team

### Principal Investigators
<p align="left">
  <code><b>Younggun Cho</b></code> &nbsp; <code><b>Inwook Shim</b></code> &nbsp; <code><b>Junwoo Jang</b></code> &nbsp; <code><b>Woojin Ahn</b></code>
</p>

### Core Members
`Dongjin Cho`  `Minho Lee`  `Minho Lee`  `Wonhyuk Jung`  `Jihyun Han`  `Jungtae Kim`  `Sanghyun Lee`  `Changhyeon Son`  `Sohee Kim`  `Doyeon Lee`  `Seoneum Kim`  `Tahira Baylarova`

<br/>

## Participating Institutions

<table align="center">
  <tr>
    <td align="center">
      <a href="https://sparolab.github.io" target="_blank">
        <img src="/profile/lab_sparo.png" width="160" height="80" alt="SPARO Lab"/><br />
        <b>SPARO Lab</b>
      </a>
    </td>
    <td align="center">
      <a href="https://rcv-inha.notion.site/webhome" target="_blank">
        <img src="/profile/lab_rcv.png" width="160" height="80" alt="RCV Lab"/><br />
        <b>RCV Lab</b>
      </a>
    </td>
    <td align="center">
      <a href="https://artemis-inha.github.io/" target="_blank">
        <img src="/profile/lab_artemis.png" width="160" height="80" alt="ARTEMIS Lab"/><br />
        <b>ARTEMIS Lab</b>
      </a>
    </td>
    <td align="center">
      <a href="https://rils.inha.ac.kr/" target="_blank">
        <img src="/profile/lab_rils.png" width="160" height="80" alt="RILS Lab"/><br />
        <b>RILS Lab</b>
      </a>
    </td>
  </tr>
</table>

---
<div align="center">
<img width="240" height="" alt="image" src="https://github.com/user-attachments/assets/16d3267a-6113-45da-9731-bf422aa9eaa5" />
</div>

<div align="center"> Copyright © 2026 Inha-United. <br>
  Repositories under this organization are released under the Apache License 2.0. </div>
