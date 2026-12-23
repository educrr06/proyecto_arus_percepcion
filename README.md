# LiDAR ground removal for cone detection

Removes the ground from a LiDAR point cloud so that the cones marking a Formula Student track stand out. Written in C++ with the [Point Cloud Library](https://pointclouds.org) as my admission task for the Perception department at ARUS, the University of Seville's Formula Student team.

| Before: 27,530 points | After: 2,357 points |
|---|---|
| ![Point cloud before filtering](images/antes.png) | ![Point cloud after filtering](images/resultado.png) |

On the included scan, the filter discards 91% of the points.

## How it works

```mermaid
flowchart LR
    A[Full cloud] --> B[Keep lower rings<br>and low intensity]
    B --> C[Fit ground plane<br>with RANSAC]
    C --> D[Filter full cloud by<br>distance and intensity]
    D --> E[objetos.pcd]
```

1. **Pick likely ground points.** The lower LiDAR rings mostly hit the ground, and asphalt reflects less than cones. Searching only those points gives RANSAC less work.
2. **Fit the plane.** RANSAC proposes planes from random groups of three points and keeps the one that matches the most points.
3. **Filter the full cloud.** A point stays only if it is far enough from the plane *and* reflective enough.

### Why two criteria

Distance alone wasn't enough. A high threshold cut off the base of the cones, and a low one left noise from the uneven asphalt. Adding intensity removes that noise without raising the threshold.

| Parameter | Value |
|---|---|
| Rings used to fit the plane | 0 to 10 |
| Maximum intensity to fit the plane | 40 |
| RANSAC distance threshold | 0.2 m |
| Minimum distance to the ground | 0.4 m |
| Minimum intensity to keep a point | 30 |

## Build and run

On Ubuntu:

```bash
sudo apt install build-essential cmake git libpcl-dev
git clone https://github.com/educrr06/proyecto_arus_percepcion.git
cd proyecto_arus_percepcion
mkdir build && cd build
cmake .. && make
./eliminar_suelo ../saved_pointcloud.pcd
```

The result is saved as `objetos.pcd`. You can open it with CloudCompare or `pcl_viewer`.

## Limitations and next steps

- The thresholds are fixed and tuned on one scan. The next step is to take the intensity threshold from the points on the fitted plane.
- It separates objects from the ground but doesn't identify cones yet. Some walls and barriers remain.
