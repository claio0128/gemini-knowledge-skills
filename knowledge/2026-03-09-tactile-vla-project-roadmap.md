---
date: 2026-03-09
topic: tactile-vla-project-roadmap
type: Research Summary
---

## Project Roadmap: Tactile-VLA for CoRL 2026

**Objective**: Develop a ROS2-based modular system to evaluate and improve VLA grasping robustness through tactile-fusion and stereo vision.

### Phase 1: Architecture & Integration
1. **ROS2 Transition**: Migrate the MuJoCo simulation and VLA bridge into a modular ROS2 architecture (Jazzy Jalisco). 
    - : Physics and rendering.
    - : High-level reasoning.
    - : Low-level control.
2. **OpenVLA Module**: Formalize the OpenVLA inference server, likely running on a remote GPU with a gRPC/ROS2 bridge to handle latency.
3. **IK Implementation**: Execute VLA 'Delta' commands using a Differential Inverse Kinematics solver to translate Cartesian goals to Franka Panda joint velocities.

### Phase 2: Perception & Baseline
4. **Stereo Vision Setup**: Implement a dual-camera system (Stereo RGB) in MuJoCo to provide depth estimation, establishing a high-performance 'Vision-Only' baseline.
5. **Testing & Validation**: Benchmark the vision-only system across the 1,000+ Google Scanned Objects to ensure a high success rate in non-occluded scenarios.

### Phase 3: Research & Training (The Paper Angle)
6. **Occlusion & Challenge Scenarios**: 
    - Simulate 'Blind' phases (Wrist camera blackout) during the final 5cm of approach.
    - Create 'Contact-Rich' challenges where vision is ambiguous (e.g., transparent or reflective objects).
7. **Tactile Fusion Training**: 
    - Collect a multimodal dataset (Stereo + Tactile).
    - Train a lightweight 'Tactile Adapter' for OpenVLA.
    - Demonstrate that Tactile-Fusion maintains success rates where Vision-only fails.

### Phase 4: Publication
8. **Paper Submission**: Draft the 'Tactile-VLA' paper for CoRL 2026 (Deadline: May 29, 2026).
