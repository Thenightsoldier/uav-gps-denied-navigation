# UAV GPS-Denied Navigation

## Indoor obstacle detection and avoidance

On **27 December 2026**, the quadrotor flew past a vertical pole, moved sideways, turned and flew back toward the starting area. The recording starts with the aircraft already airborne.

[![The quadrotor beside the pole during the indoor obstacle test](docs/obstacle-flight-2026-12-27.jpg)](videos/hardware/obstacle-flight-2026-12-27.mp4)

**[Watch the obstacle flight](videos/hardware/obstacle-flight-2026-12-27.mp4)** · [Download MP4](https://github.com/Thenightsoldier/uav-gps-denied-navigation/raw/refs/heads/main/videos/hardware/obstacle-flight-2026-12-27.mp4) · 2 min 36 s · 12.9 MB

| Video time | What to watch for |
| --- | --- |
| 0:00 | The quadrotor approaches the pole, then hovers. |
| 0:29 | It resumes the outbound flight. |
| 1:27 | The quadrotor moves sideways and turns. |
| 2:09 | It flies back past the pole toward the starting area. |
| 2:27 | The aircraft descends to land. |

The video shows the flight from a single camera angle. It does not measure the distance between the quadrotor and the pole.

## Indoor square flight

On **22 December 2026**, a quadrotor successfully followed **eight text commands** indoors without GPS. It flew a square, climbed before the final turn and completed the last leg at the higher altitude. OptiTrack motion capture supplied position and orientation throughout the flight.

[![Watch the square flight. The quadrotor is airborne in the netted indoor test area.](docs/indoor-flight-2026-12-22.jpg)](videos/hardware/indoor-flight-2026-12-22.mp4)

**[Watch the square flight](videos/hardware/indoor-flight-2026-12-22.mp4)** · [Download MP4](https://github.com/Thenightsoldier/uav-gps-denied-navigation/raw/refs/heads/main/videos/hardware/indoor-flight-2026-12-22.mp4) · 3 min 13 s · 22.8 MB

Skip to **1:35** for takeoff, **2:23** for the climb or **3:05** for the landing sequence.

### From text commands to flight

The pilot established a hover and switched to PX4 Offboard mode. A language model converted each instruction into a motion target. The ROS 2 controller then sent setpoints to PX4.

Each “move forward” command requested **0.40 m along the current heading**. Three 90° left turns changed the direction of travel. After the third leg, the operator requested a 0.30 m climb before the last turn.

![Commanded flight plan showing four forward moves, three left turns and a climb before the final turn](docs/square-flight.svg)

### Square flight results

During **82.6 seconds in Offboard mode**, the language node published targets for all eight commands. PX4 recorded four forward moves, three left turns and one climb.

| Measurement | Result |
| --- | ---: |
| Median time from command to target publication | 1.13 s |
| Closest horizontal distance to each forward target, in order | 4.4, 0.7, 3.0 and 0.3 cm |
| Horizontal distance to the final target at Offboard exit | 7.9 cm |
| Horizontal distance to the starting point at Offboard exit | 16.7 cm |

The distances come from PX4 local position estimates. Each command used the UAV’s current pose, so the final target was 15.8 cm from the starting point. The UAV was still airborne when Offboard mode ended.

### Comparison with Gazebo

On **24 December 2026**, three Gazebo flights repeated the hardware command sequence with the same navigation software. The two setups differed in how they supplied position and orientation to PX4.

| Component | Indoor flight | Gazebo flights |
| --- | --- | --- |
| Flight controller | Cube Orange+ running PX4 | PX4 software-in-the-loop |
| External pose | OptiTrack motion capture via VRPN | Ideal Gazebo model pose |
| Route | Open room without pillars | Central area clear of the pillars |

#### Quantitative comparison

The 22 December hardware flight and 24 December Gazebo Flight 1
used the same eight commands and navigation software. All motion
measurements come from PX4 local estimates.

| Measurement | Hardware | Gazebo Flight 1 |
| --- | ---: | ---: |
| Targets published | 8/8 | 8/8 |
| Peak horizontal speed | 0.312 m/s | 0.306 m/s |
| Horizontal distance from start, 9.70 s after the final request | 0.141 m | 0.041 m |

Peak horizontal speeds differed by 0.006 m/s. At the matched
cutoff, both vehicles were airborne and the hardware vehicle
was 10.0 cm farther from its starting point. The hardware
distance later reached 16.7 cm at Offboard exit.

**Limitations.** This comparison covers one hardware flight
and one simulation run. Gazebo Flights 2 and 3 had already
reached floor level at the cutoff. Position sampling rates
differed (approximately 5 Hz on hardware and 50 Hz in Gazebo),
as did pose inputs and camera configurations. These snapshots
cannot establish sustained position hold or isolate controller
performance.

All four square flights used a clear route. The obstacle test shown above was a separate experiment.

## Earlier Gazebo recordings

| Recording | File size |
| --- | ---: |
| [Gazebo flight test](videos/successful-flight.mp4) | 106 MB |
| [Velocity test](videos/velocity-test.mp4) | 96 MB |

The two Gazebo recordings use Git LFS. This repository shares project milestones and demonstrations. The flight software, raw logs and launch instructions remain unpublished.

## Research contact

**[Yahya Yousfi](https://github.com/Thenightsoldier)** · Robotics and UAV systems research
