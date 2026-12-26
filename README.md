# UAV GPS-Denied Navigation

This project studies how a UAV can follow natural-language instructions indoors without GPS. A language model converts each instruction into a motion target. The ROS 2 navigation and control software then sends setpoints to PX4.

**[Watch the indoor flight · 22 December 2026](videos/hardware/indoor-flight-2026-12-22.mp4)** · [Download MP4](https://github.com/Thenightsoldier/uav-gps-denied-navigation/raw/refs/heads/main/videos/hardware/indoor-flight-2026-12-22.mp4) · 3 min 13 s · 22.8 MB

The recording shows the quadrotor taking off, maneuvering inside the netted test area and landing. Skip to **1:35** for takeoff.

## Indoor flight on hardware

On **22 December 2026**, a quadrotor flew a square with a climb using eight text commands. The pilot established a hover before switching to PX4 Offboard mode. The UAV flew three sides of the square, climbed, then turned left to fly the last leg at the higher altitude.

![Commanded flight plan showing four forward moves, three left turns and a climb before the final turn](docs/square-flight.svg)

The UAV interpreted “move forward” relative to its heading. Each left turn changed the direction of the next leg, so the operator could describe the route without entering room coordinates.

## Hardware and simulation

On **24 December 2026**, three Gazebo flights repeated the hardware command sequence with the same navigation software. The two setups differed in how they supplied position and orientation to PX4.

| Component | Indoor flight | Gazebo flights |
| --- | --- | --- |
| Flight controller | Cube Orange+ running PX4 | PX4 software-in-the-loop |
| External pose | OptiTrack motion capture via VRPN | Gazebo model pose |
| Route | Open room without pillars | Central area clear of the pillars |

The hardware flight demonstrated language-guided motion with external tracking. Neither setup required a detour on this route. **Hardware obstacle avoidance remains a separate validation step.**

## Earlier Gazebo recordings

| Recording | File size |
| --- | ---: |
| [Gazebo flight test](videos/successful-flight.mp4) | 106 MB |
| [Velocity test](videos/velocity-test.mp4) | 96 MB |

The two Gazebo recordings use Git LFS. This repository shares project milestones and demonstrations. The flight software, raw logs and launch instructions remain unpublished.

## Research contact

**[Yahya Yousfi](https://github.com/Thenightsoldier)** · Robotics and UAV systems research
