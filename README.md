<div align="center">

# Hi, I'm Federico 👋

**Robotics · Perception · Control · Autonomous systems**

M.Sc. student in Artificial Intelligence and Robotics at Sapienza University of Rome.<br>
I build robots that see, decide and act safely around people: from a gripper tested at ESA<br>
to robot arms that hand objects to a human and bend around obstacles in real time.

<a href="https://www.linkedin.com/in/federico-urbini-6b3b2a308/"><img src="https://img.shields.io/badge/LinkedIn-Federico_Urbini-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>

![ROS 2](https://img.shields.io/badge/ROS_2-22314E?logo=ros&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?logo=cplusplus&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Gazebo](https://img.shields.io/badge/Gazebo-F58113)
![MoveIt 2](https://img.shields.io/badge/MoveIt_2-1E88E5)
![Nav2](https://img.shields.io/badge/Nav2-2E7D32)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

</div>

---

## 🚀 Featured projects

<table>
<tr>
<td width="380" align="center"><a href="https://github.com/Federico010/kuka-iisy-handover"><img src="assets/kuka.gif" width="260" alt="KUKA iisy taking a roll of tape from an open hand and giving it back"/></a></td>
<td>

### 🤝 [Human-to-robot handover](https://github.com/Federico010/kuka-iisy-handover)
**M.Sc. thesis · Thales Alenia Space.** A robot arm that takes an object from a person's hand and gives it back: hand and object tracking on two RealSense cameras, a 3D-printed passive snap gripper, voice commands and smooth hand following. KUKA iisy code: [kuka-iisy-handover](https://github.com/Federico010/kuka-iisy-handover); the Franka FR3 version is coming.

</td>
</tr>
<tr>
<td width="380"><a href="https://github.com/Federico010/ESA_GRASP"><img src="assets/grasp.gif" width="360" alt="Gecko-adhesive tentacle gripper capturing a floating target"/></a></td>
<td>

### 🛰️ [ESA GRASP](https://github.com/Federico010/ESA_GRASP)
**ESA Orbital Robotics Lab.** Capturing a floating target with a gecko-adhesive tentacle gripper on a 3-DoF arm we built from scratch: stereo vision, drift-compensated trajectories, tested on air-bearing platforms.

</td>
</tr>
<tr>
<td width="380"><a href="https://github.com/Federico010/fr3-cbf-collision-avoidance"><img src="assets/cbf.gif" width="360" alt="Franka FR3 bending around an obstacle while tracking its trajectory"/></a></td>
<td>

### 🛡️ [Collision avoidance on a Franka FR3](https://github.com/Federico010/fr3-cbf-collision-avoidance)
**Sponsored by Thales Alenia Space.** A depth camera measures the distance of every link to the obstacles, and a Control Barrier Function reshapes the motion in real time instead of stopping the robot.

</td>
</tr>
<tr>
<td width="380"><a href="https://github.com/Federico010/tiago-mobile-manipulation"><img src="assets/tiago.gif" width="360" alt="TIAGo grasping a bottle in a simulated laboratory"/></a></td>
<td>

### 🤖 [L.E.A., a TIAGo lab assistant](https://github.com/Federico010/tiago-mobile-manipulation)
**Human-robot interaction.** Spoken requests, a 3D scene graph and a vision-language model that plans; role-aware safety checks, Nav2 navigation and point-cloud grasping.

</td>
</tr>
<tr>
<td width="380"><a href="https://github.com/Federico010/road-obstacle-identification"><img src="assets/road.png" width="360" alt="Uncertainty heatmap on a street scene"/></a></td>
<td>

### 🚗 [Road obstacle identification](https://github.com/Federico010/road-obstacle-identification)
**Computer vision.** Segmentation networks that flag obstacles of unknown classes on the road, with conformal prediction to attach a statistical guarantee to every pixel.

</td>
</tr>
<tr>
<td width="380" align="center"><a href="https://github.com/Federico010/collrob-swarm-robotics"><img src="assets/swarm.gif" width="360" alt="20 simulated robots forming clusters"/></a></td>
<td>

### 🐝 [Swarm robotics](https://github.com/Federico010/collrob-swarm-robotics)
**Collective robotics.** Collision avoidance, wall following, room cleaning and a 20-robot aggregation swarm in ROS 2 and Gazebo, re-tested headless in simulation: the blind swarm lidar and the other bugs found are fixed.

</td>
</tr>
<tr>
<td width="380" align="center"><a href="https://github.com/Federico010/breast-cancer-hypercomplex"><img src="assets/breast.gif" width="360" alt="Mammography validation cases with the biopsy result and two networks' malignancy probabilities"/></a></td>
<td>

### 🩺 [Breast cancer risk with hypercomplex networks](https://github.com/Federico010/breast-cancer-hypercomplex)
**Medical imaging.** Hypercomplex networks read the CC and MLO views of a breast together. Re-measured honestly: the old test set was part of the training set, the explanations came from an untrained network, and part of the AUC came from film labels and borders; trained on the breast only, Grad-CAM moves into the tissue.

</td>
</tr>
<tr>
<td width="380" align="center"><a href="https://github.com/Federico010/multilingual-nlp"><img src="assets/nlp.gif" width="360" alt="Pizza, caponata and potato as graphs of Wikipedia editions"/></a></td>
<td>

### 🌍 [Multilingual NLP](https://github.com/Federico010/multilingual-nlp)
**NLP.** A graph network over 10 Wikipedia editions against ELECTRA to tell how cultural an item is, and archaic-to-modern Italian with MT pivots, LoRA and 4-bit LLMs, judged by LLMs checked against our own scores.

</td>
</tr>
<tr>
<td width="380" align="center"><a href="https://github.com/Federico010/flood-mapping-sar"><img src="assets/flood.gif" width="300" alt="Sentinel-1 radar before and after a flood, flood mask and risk map"/></a></td>
<td>

### 🌊 [Flood mapping with Sentinel-1 SAR](https://github.com/Federico010/flood-mapping-sar)
**Remote sensing.** The 2024 Emilia-Romagna floods mapped from radar in Google Earth Engine (Otsu on the backscatter drop, several indicators voting), cross-checked with Sentinel-2 and turned into hazard x vulnerability risk maps. Re-run end to end for both events.

</td>
</tr>
<tr>
<td width="380" align="center"><a href="https://github.com/Federico010/unicycle-controller-obstacle-avoidance"><img src="assets/controller.gif" width="360" alt="Unicycle robot following a path and avoiding obstacles"/></a></td>
<td>

### 🧭 [Path following and obstacle avoidance in C++](https://github.com/Federico010/unicycle-controller-obstacle-avoidance)
**C++ / ROS 2.** A unicycle controller that follows a planner's path and avoids, with the laser, obstacles the planner does not know about. Both evaluation tests reach the goal with no collision.

</td>
</tr>
</table>

## 🧭 Technical focus

👁️ RGB-D and stereo perception · 📍 State estimation · 🦾 Motion planning and control · 🛡️ Safe human-robot interaction · 🗺️ Autonomous navigation
