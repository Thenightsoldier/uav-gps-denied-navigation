# UAV GPS-Denied Navigation

## Captioned hardware flights

These four videos show three indoor flights without GPS. The two videos from 29 December show the same flight. Select a video to download the captioned MP4.

| Video | What to watch for | Duration | Size |
| --- | --- | ---: | ---: |
| [Square flight](https://github.com/Thenightsoldier/uav-gps-denied-navigation/raw/refs/heads/main/videos/hardware/indoor-flight-2026-12-22-captioned.mp4) · 22 Dec 2026 | Eight commands trace a square, with a climb before the final turn. | 1:40 | 22.2 MB |
| [Obstacle avoidance](https://github.com/Thenightsoldier/uav-gps-denied-navigation/raw/refs/heads/main/videos/hardware/obstacle-flight-2026-12-27-captioned.mp4) · 27 Dec 2026 | Four goals guide the flight. The onboard planner chooses how to pass the pole. | 0:47 | 20.7 MB |
| [Large obstacle highlight](https://github.com/Thenightsoldier/uav-gps-denied-navigation/raw/refs/heads/main/videos/hardware/large-obstacle-2026-12-29-highlight.mp4) · 29 Dec 2026 | The quadrotor flies past two stacked boxes, hovers, turns 180° and returns toward the takeoff area. The highlight skips most of the hover. | 0:59 | 32.8 MB |
| [Waypoint and return with commands](https://github.com/Thenightsoldier/uav-gps-denied-navigation/raw/refs/heads/main/videos/hardware/waypoint-return-2026-12-29-captioned.mp4) · 29 Dec 2026 | The full flight pairs the camera view with the terminal. Watch the `goto` and `home` commands alongside the drone’s response. | 2:20 | 41.9 MB |

## Hardware system architecture

The hardware implementation separates language-model inference,
onboard navigation and low-level flight control.

| Component | Execution responsibility |
| --- | --- |
| External PC | Runs Phi-3 inference to interpret natural-language motion commands. |
| Onboard NVIDIA Jetson | Hosts the ROS 2 LLM node, which interfaces with the PC-hosted model and publishes motion targets for the navigation stack. |
| PX4 flight controller | Estimates the vehicle state and executes flight-control setpoints received through PX4 Offboard mode. |
| OptiTrack motion capture | Supplies external position and orientation measurements for GPS-denied state estimation. |

The Jetson receives OptiTrack measurements, transforms them into
the required coordinate frame and forwards them to PX4 for
external-vision fusion. The navigation software uses the
resulting PX4 state estimate.

### From language commands to flight control

Phi-3 interprets the operator's instructions at the motion-goal
level. The ROS 2 navigation and control software generates
setpoints for PX4, which handles low-level flight control and
vehicle stabilization.

### Onboard obstacle avoidance

During the **27 December 2026 obstacle-avoidance experiment**,
the onboard navigation stack used observations from a
forward-facing depth camera to detect obstacles and plan
detours. The operator specified the motion goals, while the
onboard planner selected the routes around the obstacle.

The **22 December 2026 square flight** demonstrated
language-guided navigation along a clear route. Obstacle
avoidance was evaluated separately on 27 December.

## Indoor obstacle detection and avoidance

On **27 December 2026**, the quadrotor performed an
indoor obstacle-avoidance manoeuvre without GPS.
The operator specified motion goals, while the onboard
planner selected detours using observations from a
forward-facing depth camera. OptiTrack supplied the
vehicle pose.

The 47-second highlight shows **Flight 7**. The quadrotor
approaches a vertical pole, pauses, resumes its
outbound flight, moves sideways, turns left and
returns past the obstacle toward the starting area.
The clip starts in midair and cuts out most of a 20-second hold.

[![Download the captioned obstacle flight. The quadrotor flies beside the pole.](docs/obstacle-flight-2026-12-27.jpg)](https://github.com/Thenightsoldier/uav-gps-denied-navigation/raw/refs/heads/main/videos/hardware/obstacle-flight-2026-12-27-captioned.mp4)

**[Download captioned highlight](https://github.com/Thenightsoldier/uav-gps-denied-navigation/raw/refs/heads/main/videos/hardware/obstacle-flight-2026-12-27-captioned.mp4)** · [View on GitHub](videos/hardware/obstacle-flight-2026-12-27-captioned.mp4) · 0:47

[Original obstacle flight](https://github.com/Thenightsoldier/uav-gps-denied-navigation/raw/refs/heads/main/videos/hardware/obstacle-flight-2026-12-27.mp4) · 2:36 · 12.9 MB

| Highlight | Original | What to watch for |
| --- | --- | --- |
| 0:01 | 0:03 | The quadrotor approaches the pole and pauses. |
| 0:09 | 0:29 | It resumes the first command after the hold. |
| 0:17 | 1:27 | The operator requests a 0.40 m move to the right. |
| 0:22 | 1:32 | The operator requests a 135° left turn. |
| 0:31 | 2:09 | It returns past the pole toward the starting area. |
| 0:43 | 2:27 | It descends to land. |

### Obstacle flight results

The Flight 7 hardware logs show that the quadrotor
entered both target regions, defined by a horizontal
distance of 0.15 m or less from each published target.

| Measurement | Outbound | Return |
| --- | ---: | ---: |
| Time to first target entry | 29.11 s | 8.37 s |
| Distinct detour routes | 1 | 2 |
| MPC-to-PID handovers | 2 | 2 |
| Minimum detector range | 0.772 m | 1.004 m |
| Minimum CBF margin | −0.0786 m | +0.0941 m |

**Safety limitations.** The outbound control barrier
function (CBF) margin became negative for 24 consecutive
reports, reaching −0.0786 m. The PX4 position estimate
later exceeded the measured room limit by 0.030 m in
a separate event.

The CBF margin and detector range are separate
quantities. Neither measures physical clearance
directly. The obstacle position was not independently
measured, so the actual minimum physical clearance
remains unknown. Neither event establishes contact.

This experiment demonstrates onboard obstacle detection,
autonomous route planning and target-region entry.
Continuous satisfaction of the safety margin was
not achieved.

## Indoor square flight

On **22 December 2026**, a quadrotor successfully followed **eight text commands** indoors without GPS. It flew a square, climbed before the final turn and completed the last leg at the higher altitude. OptiTrack motion capture supplied position and orientation throughout the flight.

[![Download the captioned square flight. The quadrotor hovers inside the netted test area.](docs/indoor-flight-2026-12-22.jpg)](https://github.com/Thenightsoldier/uav-gps-denied-navigation/raw/refs/heads/main/videos/hardware/indoor-flight-2026-12-22-captioned.mp4)

**[Download captioned square flight](https://github.com/Thenightsoldier/uav-gps-denied-navigation/raw/refs/heads/main/videos/hardware/indoor-flight-2026-12-22-captioned.mp4)** · [View on GitHub](videos/hardware/indoor-flight-2026-12-22-captioned.mp4) · 1:40

[Original square flight](https://github.com/Thenightsoldier/uav-gps-denied-navigation/raw/refs/heads/main/videos/hardware/indoor-flight-2026-12-22.mp4) · 3:13 · 22.8 MB

In the captioned cut, the first command appears at **0:12**, the climb at **0:52** and the final forward move at **1:09**. The clip includes takeoff and landing.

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
