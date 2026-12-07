---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

## Education

* **Ph.D. Student in Computer Science**, University of Freiburg *(Jun 2026 – Present)*
  * [Robot Learning Lab](https://rl.uni-freiburg.de/) (ELLIS PhD Program) — Advisor: [Prof. Dr. Abhinav Valada](https://rl.uni-freiburg.de/people/valada)
  * **Research Interests**: Generalist Robot Policies, World Models, Continual Learning

* **M.Sc. in Computer Vision**, [MBZUAI](https://mbzuai.ac.ae/) — Abu Dhabi, UAE *(Aug 2024 – May 2026)*
  * Advisor: [Prof. Ian Reid](https://mbzuai.ac.ae/academics/faculty-directory/ian-reid)
  * **GPA**: 3.95/4.0 (Highest in cohort)
  * **Thesis**: *Robot Learning Through World Models*

* **B.Sc. in Electrical Engineering**, Alexandria University — Alexandria, Egypt *(Sep 2016 – Jun 2021)*
  * **Grade**: 81/100 (Honors, Top 5%)
  * **Thesis**: *End-to-End Learning for Self-Driving Cars*

## Publications

<ul class="cv-pub-list">
{% for post in site.publications reversed %}
  {% include archive-single-cv.html %}
{% endfor %}
</ul>

## Experience

* **Research Intern**, Czech Technical University in Prague — Prague, Czech Republic *(May 2025 – Aug 2025)*
  * Conducted research in the Visual Recognition Group under Prof. Giorgos Tolias on adapting Multimodal Large Language Models (MLLMs) such as Qwen-VL and InternVL for large-scale instance-level image retrieval.
  * Introduced MLLM indexing and retrieval methods, resulting in a first-author paper at CVPR Findings 2026.

* **Deep Learning Engineer**, [Valeo](https://www.valeo.com/) — Cairo, Egypt *(Jun 2023 – Aug 2024)*
  * Developed multi-camera, multi-task perception models for Bird’s-Eye-View (BEV) detection and segmentation targeting production ADAS systems for major automotive OEMs, including BMW.
  * Built experimentation, evaluation, and monitoring pipelines for training and deployment workflows.
  * Analyzed and visualized large-scale driving datasets to diagnose failure modes and long-tail data gaps.

* **Machine Learning Engineer**, Driver Technologies — Remote *(Mar 2021 – Jun 2023)*
  * Developed perception models for detection, tracking, trajectory prediction, and segmentation, deploying real-time on-device models for collision warning and driver monitoring alongside cloud pipelines.
  * Built a fleet-scale data engine using self-supervised and human-in-the-loop active learning to detect and curate rare objects (e.g., emergency vehicles) for autonomous driving.

* **Simulation Intern**, Brightskies — Alexandria, Egypt *(Jun 2020 – Oct 2020)*
  * Built a real-to-sim pipeline using camera and LiDAR perception models to extract road topology (lanes, width, junctions) from real-world data and export OpenDRIVE maps for CARLA simulation environments.

* **Perception Intern**, Autotronics Research Lab — Cairo, Egypt *(May 2020 – Aug 2020)*
  * Trained a custom YOLO object detector, implemented multi-object tracking (SORT, DeepSORT) using motion and appearance cues, and optimized inference speed by 40% via TensorRT quantization.

* **Student Robotics Engineer**, MIA Robotics — Alexandria, Egypt *(Sep 2018 – May 2020)*
  * Contributed to an underwater vision system estimating objects’ shape and length for the MATE ROV competition.
  * Led a 10-student team developing autonomous UGV software for the Minesweepers competition, implementing ROS-based localization and control modules using a Kalman filter, IMU, and odometry.

## Selected Projects

* **Diffusion World Model** — Developed an interactive neural driving simulator using the DIAMOND diffusion world model trained on real-world comma.ai driving data, enabling autonomous driving policy training in imagination.
* **LLM-Based Robot Navigation** — Evaluated state-of-the-art LLMs (GPT-4o mini, Llama 3, Phi-3) within the NavGPT framework for zero-shot Vision-and-Language Navigation (VLN) and high-level spatial planning on the Room-to-Room (R2R) benchmark.
* **End-to-End Imitation Learning** — Implemented an end-to-end imitation learning model predicting lane-keeping trajectory waypoints from real-world driving data on the comma.ai dataset.

## Honors & Awards

* **Best Poster Award, ISST 2026** *(Oct 2026)* — Awarded for the paper *Dream to Remember*
* **Academic Excellence Award, MBZUAI** *(May 2026)* — Highest GPA and thesis recognition in the MSc cohort
* **MSc Scholarship, MBZUAI** *(Aug 2024)* — Selective merit scholarship (2.5% acceptance rate)
* **MATE ROV Competition, MIA Robotics** *(Apr 2019)* — 1st place regionally (Egypt), 7th internationally (USA), and *Best Programming and Image Processing Award* in underwater robotics

## Academic Service

* **Reviewer**: ICLR 2027, CoRL 2026, ICRA 2026
* **Teaching**: Co-organizer, Robot Learning Seminar, University of Freiburg (Winter 2026)
* **Mentoring**: Co-mentoring two MSc students at the Robot Learning Lab, University of Freiburg

## Technical Skills

* **Robot Learning & ML**: Vision-Language-Action Models (OpenVLA, π₀), World Models, Diffusion & Flow Matching, Reinforcement Learning, Self-Supervised Learning
* **Robotics & Simulation**: ROS, LIBERO, CALVIN, CARLA
* **Languages & Frameworks**: Python, C, PyTorch, Hugging Face, OpenCV, PCL, NumPy, TensorRT, ONNX
* **Infrastructure & Tools**: Linux, Docker, Git, SLURM, Weights & Biases, Hydra
