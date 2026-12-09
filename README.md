<div align="center" markdown>

# Multi-Lidar Urban Drive (Simulated)

A simulated urban drive by 6 lidars and 6 cameras, merged into one 360° point cloud per frame, lidar mounts refined and points colored from the cameras.

[![GitHub release](https://img.shields.io/github/v/release/supervisely-ecosystem/multi-lidar-fusion-urban-drive)](https://github.com/supervisely-ecosystem/multi-lidar-fusion-urban-drive/releases)
[![views](https://app.supervisely.com/img/badges/views/supervisely-ecosystem/multi-lidar-fusion-urban-drive.png)](https://supervisely.com)
[![downloads](https://app.supervisely.com/img/badges/downloads/supervisely-ecosystem/multi-lidar-fusion-urban-drive.png)](https://supervisely.com)

![Merged multi-lidar frame in the 3D point cloud episodes labeling tool](https://raw.githubusercontent.com/supervisely-ecosystem/multi-lidar-fusion-urban-drive/master/cover.png)

</div>

## Overview

This sample project contains one point cloud episode: 30 frames (3 seconds) of a simulated urban drive, recorded by six lidars and six cameras on one car. The six lidars are a 64-beam 360° lidar on the roof, a 32-beam lidar on the front bumper and four 32-beam lidars on the corners. Each frame is one merged 360° point cloud of about 207,000 points, in the vehicle frame, with the fields `x`, `y`, `z`, `intensity` and `rgb`. The six camera photos of the same moment (1280×720, with their calibration) are attached to every frame. The project has no classes and no labels.

The episode is what Supervisely's multi-lidar import makes of a raw recording with `merge_lidars`, `refine_calibration` and `colorize_from_cameras` turned on: the lidars merged into one cloud per frame with the car's motion compensated, the lidar mounts corrected from the data (three of them were offset on purpose in the simulation), and the points colored from the cameras.

Use it to:

- look at a merged 360° multi-lidar frame in the 3D point cloud episodes labeling tool, colored from the cameras;
- check objects in the cloud against the camera photos, and view the cloud from a camera's position;
- label cars and other objects with cuboids, by hand or with the 3D AI Assistant, and track them across frames with AI Track.

## How to Use This Project

1. Click **Get project** in the Supervisely Ecosystem and choose a team and a workspace.
2. Open the `urban_drive_6_lidars` dataset in the 3D point cloud episodes labeling tool.
3. Add the classes you need (for example, `car` with the **Cuboid** shape) and label the drive.

See the complete workflow in [Multi-Lidar Fusion](https://docs.supervisely.com/use-cases/automotive/multi-lidar-fusion).

## Download

Download the project in Supervisely format: [project.zip](https://github.com/supervisely-ecosystem/multi-lidar-fusion-urban-drive/releases/download/v1.0.0/project.zip).

## Dataset Source and License

The drive was rendered by Supervisely with the open-source [CARLA simulator](https://carla.org/) 0.9.16, map Town10HD. CARLA's code is distributed under the MIT License and its assets under the CC-BY License, as the [CARLA repository](https://github.com/carla-simulator/carla#licenses) states. This sample project is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), with credit to CARLA.

Citation:

> Dosovitskiy, A., Ros, G., Codevilla, F., Lopez, A., Koltun, V. (2017). CARLA: An Open Urban Driving Simulator. Proceedings of the 1st Annual Conference on Robot Learning, 1–16. arXiv:1711.03938.

Changes:

- The recording is 199 frames (about 20 seconds). Only frames 120–149 are included, to keep the project small; the file names keep the original frame numbers.
- The six lidars were merged into one point cloud per frame, the lidar mounts were refined from the data, and the points were colored from the cameras, by Supervisely's multi-lidar import.
- The project has no classes and no labels.
