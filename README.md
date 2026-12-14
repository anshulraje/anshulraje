# Hi, I'm Anshul 👋

I'm a robotics engineer pursuing my MS in Robotics Engineering at WPI, based in Worcester, MA. I've spent the last five years building things that move, from legged inspection robots to autonomous race cars and Mars rovers, and my focus now is robotic perception and computer vision.

🌐 **Portfolio, with project reports and videos: [anshulraje.github.io](https://anshulraje.github.io)**

---

## This semester at WPI

| Project | What it does | Links |
|---------|--------------|-------|
| **Perception-Guided RL for Quadrotor Window Racing** | A PPO policy that races a quadrotor through windows using tracked window beliefs from corner detections and depth, flown hardware-in-the-loop on a Crazyflie in 11.33 s on the fastest lap | [Report](https://anshulraje.github.io/assets/rl-window-racing/rl-window-racing-report.pdf) · [Video](https://youtu.be/TrGzKU0yAQ4) |
| **Autonomous Refueling of Lunar Vehicles with a Mobile Manipulator** | A vision-only connect-and-disconnect refueling cycle on a Kinova Gen3 Lite, using hand-eye calibration, RANSAC plane fitting and position-based visual servoing to insert into a 2.5 mm clearance | [Report](https://anshulraje.github.io/assets/lunar-refueling/lunar-refueling-report.pdf) · [Video](https://youtu.be/4AloveAzeEw) |
| **Monocular Optical-Flow Gap Detection for Quadrotor Flight** | Finds a gap of unknown shape from stacked RAFT optical flow with a single RGB camera, then triangulates an aim point and flies through it | [Report](https://anshulraje.github.io/assets/gap-detection/gap-detection-report.pdf) · [Video](https://youtu.be/nCMqNOmZ01E) |
| **Perception-Driven Window Racing on a Quadrotor** | A YOLO26n-pose detector fine-tuned on 25000 synthetic Blender images, with PnP for window pose and RRT* to plan through each gate | [Report](https://anshulraje.github.io/assets/window-racing/window-racing-report.pdf) · [Video](https://youtu.be/Sn3VnQbZygQ) |
| **Multi-View Point Cloud Grasping on a Kinova Gen3 Lite** | Eye-in-hand calibration, multi-view point cloud fusion, segmentation and antipodal grasp selection, executed through MoveIt | [Report](https://anshulraje.github.io/assets/kinova-grasping/kinova-grasping-report.pdf) · [Video](https://youtube.com/shorts/jVF-mhXjs1w?feature=share) |
| **Quadrotor Navigation with RRT\* Planning and Quintic Trajectories** | RRT* paths and snap-continuous quintic trajectories, flown on a Crazyflie through physical boxes under Vicon with a 2.9 cm mean path error | [Report](https://anshulraje.github.io/assets/quadrotor/quadrotor-navigation-report.pdf) · [Video](https://youtu.be/7_CTK82YpS0) |
| **Attitude Estimation using a 6-DoF IMU** | A quaternion unscented Kalman filter, benchmarked against four other methods on Vicon ground truth | [Report](https://anshulraje.github.io/assets/attitude/attitude-estimation-report.pdf) · [Video](https://youtu.be/cGSoPlDG6GQ) |

---

## Before WPI

**@ [Strider Robotics](https://www.strider-robotics.in/)** (2024–2026). I built the perception stack for legged robots doing autonomous industrial inspection, deployed in production at two industrial clients. That included reading analog gauges with YOLOv12 detectors running on TensorRT on a Jetson, visual servoing a PTZ camera onto each asset, and a modular ROS 2 perception architecture with behavior tree orchestration. I also wrote C++ ROS 2 nodes, including a ros2_control hardware interface over CAN-FD, and built the CI/CD pipeline the team used to ship Docker images to the robots remotely.

**@ [HiPeRT Lab, University of Modena and Reggio Emilia](https://hipert.unimore.it/)** (2023). I spent six months in Italy on an autonomous race car that only had LiDAR perception. I built a synthetic dataset pipeline with Segment Anything and CAD compositing, then trained a YOLOv4 detector on it that reached a 97% detection rate on live on-track video.

**@ [Project Kratos](https://kratos-the-rover.github.io/)** (2021–2023). I was controls lead for BITS Goa's Mars rover team. I implemented a Stanley controller for path following, built forward and inverse kinematics for the arm, and competed internationally. We placed 2nd globally at the Anatolian Rover Challenge 2022.

---

## What's here

Most of my industry code lives in private company repos, and my WPI course code stays private under course policy, so the reports and videos above are the best place to see that work.

| Repo | What it is |
|------|------------|
| [Stanley-Controller](https://github.com/anshulraje/Stanley-Controller) | Stanley controller for path following, used on the Kratos Mars rover |
| [follow-the-gap](https://github.com/anshulraje/follow-the-gap) | Follow-the-gap reactive obstacle avoidance for F1tenth autonomous racing |
| [claude-command-center](https://github.com/anshulraje/claude-command-center) | Claude Code plugin for multi-repo project orchestration, which generates a file-based command center with skills, subagents and hooks |

---

## Stack

`Python` `C++` `PyTorch` `OpenCV` `TensorRT` `ROS 2` `MoveIt` `PCL` `Docker` `NVIDIA Jetson` `Linux`

---

## Get in touch

- 📧 arraje@wpi.edu
- 💼 [linkedin.com/in/anshulraje](https://linkedin.com/in/anshulraje)
