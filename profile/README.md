<div align="center">

# Distributed Hybrid Systems Group

**Division of Decision and Control Systems · KTH Royal Institute of Technology · Stockholm, Sweden**

PI: [Prof. Dimos V. Dimarogonas](https://people.kth.se/~dimos/)

<br/>

![Nonlinear Control](https://img.shields.io/badge/Nonlinear_Control-1954A6?style=for-the-badge)
![Hybrid Systems](https://img.shields.io/badge/Hybrid_Systems-24A0D8?style=for-the-badge)
![Robotics](https://img.shields.io/badge/Robotics-D85497?style=for-the-badge)
![Formal Methods](https://img.shields.io/badge/Formal_Methods-62922E?style=for-the-badge)

[![Website](https://img.shields.io/badge/Website-people.kth.se/~dimos-555555?style=flat-square&logo=googlechrome&logoColor=white)](https://people.kth.se/~dimos/)
[![Publications](https://img.shields.io/badge/Publications-list-555555?style=flat-square&logo=googlescholar&logoColor=white)](https://people.kth.se/~dimos/publication.html)
[![Projects](https://img.shields.io/badge/Projects-overview-555555?style=flat-square)](https://people.kth.se/~dimos/project.html)
[![YouTube](https://img.shields.io/badge/YouTube-Watch_our_videos-FF0000?style=flat-square&logo=youtube&logoColor=white)](https://www.youtube.com/channel/UCHhdi5wft8ujoIq7xmEV3xQ)

</div>

---

## About us

We develop the theory and algorithms that let teams of autonomous robots carry out complex tasks safely, with guarantees. Our work sits at the intersection of control theory, formal verification and robotics: we take high-level specifications written in temporal logics, and turn them into provably correct feedback controllers for single robots and multi-agent systems, on the ground, in the air and underwater.

This organization hosts the open-source code that accompanies our papers, together with the software stack we use on our experimental platforms.

## Research highlights

### Formal methods for control

Planning and control under Linear Temporal Logic (LTL) and Signal Temporal Logic (STL) specifications: task decomposition across agents, reactive replanning, and controllers that satisfy spatio-temporal tasks with quantified robustness.

- [`Operator-Based-STL`](https://github.com/KTH-DHSG/Operator-Based-STL): an operator-based approach to signal temporal logics
- [`ltl_automaton_core`](https://github.com/KTH-DHSG/ltl_automaton_core): LTL planning and execution for ROS robots
- [`ros_ltl2ba`](https://github.com/KTH-DHSG/ros_ltl2ba): ROS wrapper for the LTL2BA translator

### Safety-critical and nonlinear control

Control barrier functions, model predictive control and data-driven methods for nonlinear systems with hard safety constraints.

- [`Predictive-CBF-Synthesis-Toolbox`](https://github.com/KTH-DHSG/Predictive-CBF-Synthesis-Toolbox): predictive synthesis of control barrier functions
- [`Equivariance_Based_CBF_Synthesis`](https://github.com/KTH-DHSG/Equivariance_Based_CBF_Synthesis): CBF synthesis exploiting equivariance
- [`corridor_mpc`](https://github.com/KTH-DHSG/corridor_mpc): safe and optimal trajectory tracking
- [`koopman_ioc`](https://github.com/KTH-DHSG/koopman_ioc): bilinear Koopman-based inverse optimal control

### Multi-agent and hybrid systems

Distributed coordination, formation control and networked control for teams whose members, tasks and communication links change over time.

- [`constrained_omrs`](https://github.com/KTH-DHSG/constrained_omrs): safe formation control of open multi-robot systems (ROS 2 / Gazebo multi-UAV simulations)
- [`epic`](https://github.com/KTH-DHSG/epic): epipolar coordination for vision-based formation control
- [`Platooning_Simulator`](https://github.com/KTH-DHSG/Platooning_Simulator): modular platooning and vehicle coordination simulator

### Robotic platforms

The software behind our experiments with ground robots, manipulators, aerial vehicles and underwater vehicles.

- **Underwater:** [`bluerov2_control`](https://github.com/KTH-DHSG/bluerov2_control) · [`BlueROV-ROS-Modules`](https://github.com/KTH-DHSG/BlueROV-ROS-Modules) · [`BlueROV-Setup`](https://github.com/KTH-DHSG/BlueROV-Setup)
- **Ground and manipulation:** [`sml_nexus`](https://github.com/KTH-DHSG/sml_nexus) · [`ltl_automaton_turtlebot`](https://github.com/KTH-DHSG/ltl_automaton_turtlebot) · [`ltl_automaton_6dof_hebi_arm`](https://github.com/KTH-DHSG/ltl_automaton_6dof_hebi_arm)
- **Motion capture:** [`motion_capture_system_r2`](https://github.com/KTH-DHSG/motion_capture_system_r2) (ROS 2) · [`motion_capture_system`](https://github.com/KTH-DHSG/motion_capture_system) · [`motion_capture_simulator`](https://github.com/KTH-DHSG/motion_capture_simulator)

## Videos

Experiments and simulations from our recent papers. Click a thumbnail to watch, or browse everything on our [YouTube channel](https://www.youtube.com/channel/UCHhdi5wft8ujoIq7xmEV3xQ).

<table>
  <tr>
    <td align="center" width="33%" valign="top">
      <a href="https://www.youtube.com/watch?v=n3sPo5NFHVQ"><img src="https://img.youtube.com/vi/n3sPo5NFHVQ/mqdefault.jpg" width="100%" alt="Vision-based Underwater Formation Control With Input Saturations via Barrier Lyapunov Functions"/></a><br/>
      <sub><a href="https://www.youtube.com/watch?v=n3sPo5NFHVQ">Vision-based Underwater Formation Control With Input Saturations via Barrier Lyapunov Functions</a></sub>
    </td>
    <td align="center" width="33%" valign="top">
      <a href="https://www.youtube.com/watch?v=Hw5_Zn0FGao"><img src="https://img.youtube.com/vi/Hw5_Zn0FGao/mqdefault.jpg" width="100%" alt="Safe Formation Control of Open Multi-Robot Systems with Connectivity-Preserving Reconfiguration"/></a><br/>
      <sub><a href="https://www.youtube.com/watch?v=Hw5_Zn0FGao">Safe Formation Control of Open Multi-Robot Systems with Connectivity-Preserving Reconfiguration</a></sub>
    </td>
    <td align="center" width="33%" valign="top">
      <a href="https://www.youtube.com/watch?v=91igQ92yEVk"><img src="https://img.youtube.com/vi/91igQ92yEVk/mqdefault.jpg" width="100%" alt="Demonstration of Space Robot Teleoperation over a Lossy and Delayed Network using ATMOS"/></a><br/>
      <sub><a href="https://www.youtube.com/watch?v=91igQ92yEVk">Demonstration of Space Robot Teleoperation over a Lossy and Delayed Network using ATMOS</a></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%" valign="top">
      <a href="https://www.youtube.com/watch?v=LopFVNe-SU0"><img src="https://img.youtube.com/vi/LopFVNe-SU0/mqdefault.jpg" width="100%" alt="Predictive Synthesis of Control Barrier Functions and its Application to Time-Varying Constraints"/></a><br/>
      <sub><a href="https://www.youtube.com/watch?v=LopFVNe-SU0">Predictive Synthesis of Control Barrier Functions and its Application to Time-Varying Constraints</a></sub>
    </td>
    <td align="center" width="33%" valign="top">
      <a href="https://www.youtube.com/watch?v=1f_e7tTwWNI"><img src="https://img.youtube.com/vi/1f_e7tTwWNI/mqdefault.jpg" width="100%" alt="Decoupled Design of Time-Varying Control Barrier Functions via Equivariances"/></a><br/>
      <sub><a href="https://www.youtube.com/watch?v=1f_e7tTwWNI">Decoupled Design of Time-Varying Control Barrier Functions via Equivariances</a></sub>
    </td>
    <td align="center" width="33%" valign="top">
      <a href="https://www.youtube.com/watch?v=nS6SIh3PU3U"><img src="https://img.youtube.com/vi/nS6SIh3PU3U/mqdefault.jpg" width="100%" alt="A Redistribution Mechanism for STL Tasks in Multi-Agent Systems Under Time-Varying Communication"/></a><br/>
      <sub><a href="https://www.youtube.com/watch?v=nS6SIh3PU3U">A Redistribution Mechanism for STL Tasks in Multi-Agent Systems Under Time-Varying Communication</a></sub>
    </td>
  </tr>
</table>

<div align="center">

[![More videos on YouTube](https://img.shields.io/badge/More_videos_on_YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/channel/UCHhdi5wft8ujoIq7xmEV3xQ)

</div>

<!--
## Gallery

Add figures to `profile/assets/` in this repository, then uncomment this block.
Use absolute URLs: relative paths do not always resolve on the organization page.

<table>
  <tr>
    <td align="center" width="33%">
      <img src="https://raw.githubusercontent.com/KTH-DHSG/.github/main/profile/assets/figure1.png" width="100%"/><br/>
      <sub><b>Caption 1.</b> From <a href="LINK_TO_PAPER">Paper title</a></sub>
    </td>
    <td align="center" width="33%">
      <img src="https://raw.githubusercontent.com/KTH-DHSG/.github/main/profile/assets/figure2.png" width="100%"/><br/>
      <sub><b>Caption 2.</b> From <a href="LINK_TO_PAPER">Paper title</a></sub>
    </td>
    <td align="center" width="33%">
      <img src="https://raw.githubusercontent.com/KTH-DHSG/.github/main/profile/assets/figure3.gif" width="100%"/><br/>
      <sub><b>Caption 3.</b> From <a href="LINK_TO_PAPER">Paper title</a></sub>
    </td>
  </tr>
</table>
-->

## Contact

Interested in our work or in joining the group? See the [group website](https://people.kth.se/~dimos/) or write to [dimos@kth.se](mailto:dimos@kth.se).

If you use code from this organization in your research, please cite the corresponding paper listed in each repository.
