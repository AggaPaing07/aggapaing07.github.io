---
permalink: /
title: "About me"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

I'm a **Robotics and Artificial Intelligence** undergraduate at [King Mongkut's Institute of Technology Ladkrabang (KMITL)](https://www.kmitl.ac.th/), Thailand, studying on a 75% merit-based tuition fee scholarship. My research focuses on **vision-language models (VLMs)** and how well they perceive the physical world. I'm currently building a benchmark that tests VLMs on counting, ordering and localizing electronic components.

I also like getting my hands on real hardware: programming ABB industrial robot arms, wiring relay safety circuits and control panels, and building drone systems. Alongside my studies I work as a part-time teaching assistant for General Physics Laboratory and Engineering Drawing at KMITL.

**Interests:** computer vision · vision-language models · robot perception · ABB robot arms · indoor localization

<a href="/files/Agga_Paing_CV.pdf" class="btn btn--primary">Download CV (PDF)</a>

Research
======

**ElectroSight: Benchmarking Visual Perception of Electronic Components in Vision-Language Models**<br>
**Agga Paing**, Aye Pyae Pyae Khin, Thura Aung · *In progress (since 11/2026)*

A benchmark for evaluating how well vision-language models perceive electronic components: **counting** them, **ordering** them, and **localizing** them in images.

Projects
======

**Safe Mini UPS** · *11/2026 · team of 4*<br>
Analog 5 V USB backup supply that switches from a 12 V main source to a 7 V Li-ion pack with no output gap. A comparator-driven MOSFET "ideal diode" cut battery-path loss about 60× compared with a standard diode (0.012 V vs 0.74 V drop).<br>
*Contribution:* circuit wiring, concept design and technical documentation.

**Lost and Found Tracker** · *11/2026 · team of 4*<br>
Campus lost-item matching system in Python built on hand-written data structures and algorithms.<br>
*Contribution:* grouping and sorting algorithms (hash table, insertion and merge sort) and the Business Intelligence & Admin Analytics backend.

**Tello Follow-Me Drone** · *09/2026 · team of 5*<br>
Python program (OpenCV, MediaPipe, djitellopy) that makes a DJI Tello follow a person, climb when it sees red, obey hand-sign commands (rotate, flip, land), recover after flips, and record every flight.<br>
*Contribution:* control software development and system concept design.

**Industrial Control Panel & Relay Safety Circuit** · *08/2026 · team of 4*<br>
24 V DC control panel with a fail-safe relay safety chain (Emergency Stop, light curtain, seal-in start, status lamps) and an interlocked relay H-bridge for DC motor direction, integrated with a cobot's Safe Stop inputs and a conveyor for a pick-and-place task.<br>
*Contribution:* panel and safety-circuit wiring.

**Indoor Drone Positioning System** · *03/2026 · team of 4*<br>
UWB real-time locating system (DWM1001, ESP32, ROS 2) that tracks a drone indoors without GPS. Kalman filtering reduced the X-axis position error to 0.14 m.<br>
*Contribution:* ROS 2/RViz2 visualization and distance/position estimation simulation.

**Pneumatic Systems Lab** · *03/2026*<br>
Built pneumatic circuits from schematics (cylinders, valves, sensors) and programmed PLC ladder logic to automate sequenced actuator operations.

**ABB Robotic Arm Precision Control** · *02/2026*<br>
Programmed an ABB industrial robot in RAPID (FlexPendant) for suction-cup pick-and-place and stacking, and for drawing precise paths with a custom 3D-printed pencil end effector.

Experience
======

* **Teaching Assistant** (Part-time), General Physics Lab 2, KMITL · *12/2026 – present*
* **Teaching Assistant** (Part-time), Engineering Drawing Course, KMITL · *07/2026 – present*
* **Mobile Robot Workshop Head** (Seasonal), Robotics and AI Camp, KMITL · *12/2025 – 01/2026*
* **Inventory Maintenance** (Volunteer), Robotics and AI, KMITL · *06/2025 – present*

Skills
======

* **Software:** Python, OpenCV, MediaPipe, ROS 2/RViz2, ABB RAPID, PLC ladder logic
* **Hardware:** analog and relay safety circuits, pneumatics, ESP32, CAD, 3D printing
