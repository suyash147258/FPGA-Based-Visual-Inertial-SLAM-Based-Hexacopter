# FPGA-Based Visual-Inertial SLAM for Drones
### A Low-Cost Front End on the Tang Nano 20K

[![FPGA](https://img.shields.io/badge/FPGA-Gowin%20GW2AR--18C-blue)]()
[![Platform](https://img.shields.io/badge/Board-Tang%20Nano%2020K-orange)]()
[![Application](https://img.shields.io/badge/Application-Drone%20Navigation-green)]()
[![Domain](https://img.shields.io/badge/Domain-Embedded%20Vision-purple)]()

## Overview

This project presents a low-cost FPGA-based Visual-Inertial Simultaneous Localization and Mapping (SLAM) system designed for resource-constrained drones and robotic platforms.

In GPS-denied environments such as indoor spaces, tunnels, warehouses, and urban areas, drones require alternative navigation techniques to estimate their position and understand their surroundings.

The proposed system uses a **Sipeed Tang Nano 20K FPGA** to implement the computationally intensive visual front end. It combines camera-based feature extraction with inertial measurements from an IMU and sends compact sensor data to a host computer for visual-inertial fusion and 3D map generation.

Unlike conventional approaches that rely on powerful FPGA-SoC platforms, this implementation demonstrates that essential SLAM front-end operations can run on a low-cost FPGA without an embedded processor.

## Project Objectives

- Develop a lightweight visual-inertial SLAM front end using a low-cost FPGA.
- Implement real-time feature detection and description using FAST-9 and BRIEF-256.
- Integrate camera and IMU measurements using a shared hardware timestamp.
- Reduce communication bandwidth by transmitting only selected keypoints and IMU samples.
- Perform sensor fusion on a host computer to estimate metric position and generate a 3D map.
- Evaluate FPGA resource utilization, processing performance, and localization accuracy.

## System Architecture

The proposed architecture consists of three main stages:

1. **Sensor Head:** An OV5640 camera captures visual information while an MPU-6500 IMU measures acceleration and angular velocity.
2. **FPGA Front End:** The Tang Nano 20K performs image preprocessing, FAST-9 feature detection, BRIEF-256 description, spatial feature selection, sensor timestamping, and packet generation.
3. **Host Computer:** Receives the extracted features and IMU measurements, performs feature matching and visual-inertial fusion, and generates position estimates and a 3D map.

The complete image is processed on the FPGA. Only compact feature information and inertial measurements are transmitted to the host.

## Hardware Components

| Component | Purpose |
|---|---|
| Sipeed Tang Nano 20K | FPGA processing platform |
| Gowin GW2AR-18C | FPGA device |
| OV5640 Camera | Visual data acquisition |
| MPU-6500 IMU | Acceleration and angular velocity measurements |
| USB-C Interface | Power, programming and serial communication |
| Host Computer | SLAM back-end processing and visualization |
| F550 Hexacopter | Demonstration platform |

## Technologies and Algorithms

**FPGA and Digital Design**
- Gowin GW2AR-18C FPGA
- RTL design and hardware verification
- Streaming image-processing pipeline
- Hardware timestamp synchronization
- USB serial communication

**Computer Vision**
- FAST-9 corner detection
- BRIEF-256 feature descriptors
- Non-Maximum Suppression
- Spatial feature selection using a 5 × 4 grid

**Sensor Fusion and SLAM**
- Visual-Inertial Odometry (VIO)
- Error-State Kalman Filter (ESKF)
- IMU pre-integration
- Feature matching and triangulation
- Local bundle adjustment
- 3D map generation

**Software and Verification Tools**
- Icarus Verilog
- openFPGALoader
- NumPy
- SciPy
- OpenCV

## FPGA Processing Pipeline

The FPGA implements a streaming pipeline consisting of:

1. Camera pixel acquisition.
2. Luminance extraction.
3. 3 × 3 image smoothing.
4. Sliding-window processing.
5. FAST-9 corner detection.
6. BRIEF-256 descriptor generation.
7. Non-Maximum Suppression.
8. Spatial feature selection.
9. Feature storage and packet generation.

A 5 × 4 image grid retains the six strongest corners in each cell, providing spatially distributed features for subsequent tracking.

The FPGA also reads the IMU and timestamps camera frames and inertial samples using a common counter.

## Experimental Results

The following results were obtained from hardware measurements, recorded-data replay, and simulation.

| Parameter | Achieved Result |
|---|---:|
| FPGA Logic Utilization | 10,185 cells (50%) |
| Block RAM Utilization | 26/46 |
| Camera Resolution | 320 × 240 |
| Front-End Frame Rate | 15.7 FPS |
| IMU Update Rate | 200.3 Hz |
| Data Transmitted per Frame | Approximately 2.9 KB |
| Raw Image Size | 76.8 KB |
| Estimated FPGA Power | 0.422 W |
| Host Pose Update Rate | Approximately 200 Hz |

### Visual-Inertial Performance

Simulation results demonstrate the improvement obtained by incorporating inertial measurements.

| Parameter | Camera Only | Camera + IMU |
|---|---|---|
| Map Scale | Arbitrary | Metric |
| Pose Updates | Per Frame | 200 Hz |
| RMS Position Error | 7.9–14.4 cm | 1.7–6.0 cm |

The integration of the IMU significantly improves position estimation and helps maintain tracking during blurred frames.

*Note: Localization accuracy figures are simulation results, not measurements from autonomous drone flight.*

## Key Contributions

- Implementation of a complete visual feature-extraction front end on a low-cost FPGA without an embedded processor.
- Hardware-based synchronization of camera and IMU measurements.
- Bandwidth-efficient communication through compact feature and sensor packets.
- Spatially distributed feature selection to improve feature repeatability.
- Evaluation of resource utilization, frame processing performance, and visual-inertial localization accuracy.

## Limitations and Future Scope

Current limitations include:

- Reduced feature availability during rapid rotational motion.
- The need for sufficient physical acceleration to recover metric scale.
- Sensitivity to camera-IMU mounting alignment.
- Timing closure improvements required for the visual-inertial FPGA build.
- Further optimization of initialization and tracking reliability.

Future development will focus on:

- Improving FPGA timing closure and pipeline efficiency.
- Optimizing feature extraction for faster camera motion.
- Improving camera-IMU calibration and initialization.
- Integrating the system with ROS 2.
- Further testing on an actual drone platform.
- Exploring autonomous navigation in GPS-denied environments.

## Team Members

| Name | Roll Number | Responsibility |
|---|---|---|
| Aryan Saini | 102322056 | FPGA Design and SLAM Front End |
| Devansh Gaira | 102306239 | Electronics and System Integration |
| Suyash Shah | 102306237 | Protocol Layers |
| Rishabh Berry | 102322018 | Testing and Calibration |
| Ojas Kumar | 102306162 | Testing and Calibration |

**Institution:** Thapar Institute of Engineering & Technology, Patiala

**Department:** Electronics and Communication Engineering

**Project Supervisors:**
- Dr. Bharat Garg
- Dr. Ravi Kumar

## References

The project is based on research in visual-inertial SLAM, FPGA-based image processing, and embedded navigation systems.

Key references include:
- ORB-SLAM3
- VINS-Mono
- FAST: Features from Accelerated Segment Test
- BRIEF: Binary Robust Independent Elementary Features
- IMU Preintegration on Manifold

For the detailed literature review, mathematical formulation, experimental methodology, and complete bibliography, refer to the project report and accompanying research paper.

## License

This repository is intended for academic and research purposes. Please contact the project contributors before reusing project-specific source code or hardware designs.

---

**Keywords:** FPGA, Visual-Inertial SLAM, Drone Navigation, Tang Nano 20K, Gowin FPGA, FAST-9, BRIEF-256, IMU, Sensor Fusion, Embedded Vision, VIO, GPS-Denied Navigation.
