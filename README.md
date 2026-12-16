<p align="center"><img src="assets/banner.svg" width="100%" alt="Sensors for Autonomous Vehicles: Lidar, radar, cameras and RTK GPS, compared for a small robot car"></p>

Notes and datasheets from a talk I gave on Engineer's Day about choosing sensors for a small autonomous vehicle: what each sensor sees, where it fails, and what it costs.

### The sensors compared

| Sensor | What it gives you | Watch out for |
|---|---|---|
| 3D lidar (Velodyne VLP-16) | 360° point cloud, 16 beams, about 100 m | Price; sparse vertically |
| 2D lidar (RPLIDAR A2) | One 360° scan plane, cheap and light | Misses anything above or below the plane |
| Radar | Range and closing speed, works in rain and fog | Coarse angle, little shape |
| Depth camera (RealSense D435) | Dense depth up to about 10 m | Struggles in direct sunlight |
| Stereo camera | Depth from two views, plus colour | Needs texture and good calibration |
| RTK GPS (Emlid Reach) | Centimetre position outdoors | Needs a base station and open sky |
| Flight controller (Pixhawk) | IMU, compass and a real-time controller in one board | Built for drones, needs adapting |

```mermaid
flowchart LR
    subgraph Where am I
      G["RTK GPS"]
      I["IMU / Pixhawk"]
    end
    subgraph What is around me
      L["Lidar"]
      R["Radar"]
      C["Depth and stereo cameras"]
    end
    G & I --> F(("Fusion"))
    L & R & C --> F
```

### Slides and datasheets

<table>
<tr><td width="50%" align="center"><img src="lidar-mounting.jpg" width="100%" alt="Mounting a lidar on the car"><br><sub>Mounting a lidar on the car</sub></td><td width="50%" align="center"><img src="realsense_compare.png" width="100%" alt="RealSense models compared"><br><sub>RealSense models compared</sub></td></tr>
<tr><td width="50%" align="center"><img src="Radar-Explain.PNG" width="100%" alt="How radar measures range and speed"><br><sub>How radar measures range and speed</sub></td><td width="50%" align="center"><img src="rplidar-a2-pixhawk.jpg" width="100%" alt="2D lidar wired to a Pixhawk"><br><sub>2D lidar wired to a Pixhawk</sub></td></tr>
</table>

The vendor datasheets ([`Velodyne_VLP-16-Puck.pdf`](Velodyne_VLP-16-Puck.pdf), [`rpk-02-datasheet.pdf`](rpk-02-datasheet.pdf)) and spec images belong to their manufacturers and are here for reference.

---

<sub>By <a href="https://github.com/sharathsrini">Sharath Srinivasan</a> · more work at <a href="https://sharathsrini.github.io">sharathsrini.github.io</a></sub>
