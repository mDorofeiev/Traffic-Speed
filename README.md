# Traffic Speed Analytics

## Key Features

- **Fully Automatic Camera Calibration** — Recovers road vanishing point, camera height, pitch, and focal length directly from traffic flow and lane markings (no manual GCPs or homography clicks).
- **Metric Bird's-Eye View (BEV) Projection** — Maps 2D bounding boxes onto the road plane in meters for perspective-invariant distance and speed measurement.
- **Lane & Trajectory Analytics** — Automatically extracts individual lanes, driving directions (`towards` / `away`), and lane-change events (e.g., `1→2`).
- **Automated Violation Capture** — Flags speeding vehicles using a robust sliding-window estimator and saves cropped evidence frames alongside an annotated video with a live BEV minimap.

## Pipeline Overview

1. **Detection & Multi-Object Tracking** — `YOLO11s` (`imgsz=1280`) + `ByteTrack` track COCO vehicle classes (`car`, `motorcycle`, `bus`, `truck`). Bottom-center box coordinates serve as road-contact points; edge-clipped boxes are filtered out.
2. **Vanishing Point Estimation** — Clean vehicle trajectories are fitted via SVD and intersected using iterative outlier-rejected least squares to locate the road vanishing point.
3. **Self-Calibration & Planar Homography** — Iteratively solves for:
   - **Camera height (`h`)** by projecting an average passenger car 3D prior (`1.8 × 4.5 × 1.5 m`) against observed 2D car widths.
   - **Focal length (`f`)** by warping a median background frame into BEV and matching the detected dashed lane-marking period to standard highway geometry (`18 m` for 6/12 m markings).
4. **Lane Extraction** — Identifies solid and dashed markings on the calibrated BEV image, filters valid lanes (`2.8–4.5 m`), and assigns traffic direction from median longitudinal velocity.
5. **Speed Estimation & Alerting** — Computes instantaneous speed via 1-second sliding-window linear regression over `(X, Y)` road coordinates, tracks running median speed + IQR, and triggers a violation once speed exceeds `limit + tolerance` for at least 1 second.

## Sample Results (4K Highway Footage)

Evaluated on a `3840×2160`, 25 FPS highway clip (`21.5 s`, 538 frames) with a `130 km/h` speed limit (`+3 km/h` tolerance):

| Metric | Value | Notes / Sanity Check |
| :--- | :--- | :--- |
| **Tracking Throughput** | `24.6 FPS` | 2,455 detections, 23 unique tracks |
| **Calibration Convergence** | `3 iterations` | `HFOV = 17.4°`, `f = 12518 px`, `h = 7.85 m`, `pitch = 2.7°` |
| **Measurement Zone** | `59–196 m` | From 30% below horizon to frame bottom |
| **Detected Lanes** | `4 lanes` | Mean width `3.68 m` (EU highway standard: `3.50–3.75 m`) |
| **Measured Vehicles** | `10 vehicles` | Trucks measured at `88.5–89.8 km/h`; 4 speeding cars flagged (up to `154.2 km/h`) |
