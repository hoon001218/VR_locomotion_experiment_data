# Path-Guided VR Locomotion Dataset

This repository contains the raw recordings for *Path-Guided Flight-Like VR Locomotion Method Using Hand Gestures for Seamless Viewpoint Maneuvering* by Jaehoon Jeong, Haneul Jeon, Donggyu Min, Haegyeom Choi, and Donghun Lee.

Thirty seated participants used a Meta Quest 2 to compare three hand gesture–based locomotion methods across two tasks. The proposed method uses a quadratic Bézier curve to guide both viewpoint translation and rotation.

## Recordings

The [data/](data/) directory contains one folder per participant. Each folder includes recordings from both locomotion tasks and a separate set of hand gestures.

| Folder | Recordings |
| --- | --- |
| `single_waypoint_targeting/` | Eight trials, each starting from the same position and targeting a different spherical waypoint. |
| `sequential_navigation/` | Navigation through a sequence of ten ring-shaped waypoints. |
| `gesture_recordings/` | Pointing (`pointing/`) and closed-fist (`non_pointing_fist/`) gestures. |

Both task folders group recordings by method in `proposed/` (path-guided locomotion), `deictic_pointing/`, and `wrist_based/` (Gauntlet).

Each recording contains a ROS 2 bag (`.db3`) and `metadata.yaml`. Most also include CSV files for individual ROS topics, such as headset and index fingertip poses.
