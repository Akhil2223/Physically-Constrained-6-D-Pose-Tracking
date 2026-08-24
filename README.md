# Physically Constrained 6-DoF Pose Tracking

A computer-vision pipeline for estimating and smoothing the six-degree-of-freedom (6-DoF) pose of a pendulum from video. The project combines image-based tracking with a nonlinear pendulum motion model and an Extended Kalman Filter (EKF) to produce a physically consistent pose trajectory.

The implementation is provided as a Google Colab/Jupyter notebook and was developed for a synthetic Blender pendulum sequence.

## Project Overview

Purely image-based tracking can be noisy or temporarily fail because of blur, occlusion, or imperfect detections. This project constrains the estimated motion using pendulum dynamics:

```text
Video -> 2D keypoint detection -> Bob tracking -> Angle estimation
      -> Physics-based EKF -> 6-DoF pose -> CSV and annotated video
```

For every video frame, the pipeline:

1. Detects the fixed pendulum pivot.
2. Detects the pendulum bob and initializes a CSRT tracker.
3. Tracks the bob center in image coordinates.
4. Computes the pendulum angle from the pivot-to-bob vector.
5. Filters the measured angle with a physics-based EKF.
6. Converts the filtered state into rotation and translation.
7. Exports pose data and renders an annotated output video.

## Features

- Camera intrinsic matrix generation from Blender camera parameters
- OBJ mesh loading and bounds inspection
- Automatic pivot detection using Canny edges and the probabilistic Hough transform
- Automatic initial bob-region detection using thresholding and contours
- Frame-by-frame bob tracking with OpenCV CSRT
- Image-coordinate-to-pendulum-angle conversion
- Nonlinear pendulum dynamics with damping
- Extended Kalman Filter estimation of angle and angular velocity
- 6-DoF pose representation as:
  - Translation vector
  - Rotation matrix
  - Quaternion
  - ZYX Euler angles
- CSV export of detected keypoints and estimated poses
- Annotated MP4 output with measured and EKF-filtered motion

## Repository Contents

| File | Description |
| --- | --- |
| `final_pendulum.ipynb` | Main implementation notebook |
| `Pendulum .ipynn - Colab.pdf` | PDF export of the Colab notebook |
| `pendulum.pptx` | Project presentation |

## Method

### 1. Camera model

The notebook constructs the intrinsic camera matrix

```text
K = [[fx,  0, cx],
     [ 0, fy, cy],
     [ 0,  0,  1]]
```

using the Blender render resolution, focal length, and sensor width. Lens distortion is set to zero because the input is synthetically rendered.

### 2. Pendulum geometry

The simplified model uses two 3D keypoints:

- Pivot: `(0, 0, 0)`
- Bob center: `(0, 0, -L)`

The default rope length is `L = 4.0` world units.

### 3. Image-based tracking

The pivot is estimated from line segments found in the first frame. The initial bob region is detected using Otsu thresholding and contour analysis, then tracked throughout the sequence with OpenCV's CSRT tracker.

The measured angle is computed from the pixel displacement between the pivot and bob:

```text
theta = atan2(u_bob - u_pivot, v_bob - v_pivot)
```

Vertical downward motion corresponds to zero angle.

### 4. Physics-constrained EKF

The EKF state is

```text
x = [theta, theta_dot]
```

and the nonlinear damped-pendulum model is

```text
theta_ddot = -(g/L) sin(theta) - c theta_dot
```

where `g = 9.81 m/s²` and the default damping coefficient is `c = 0.02`. The filter combines model predictions with measured angles and continues predicting through missing tracker measurements.

### 5. Pose construction

The filtered angle is converted into:

- Translation: `t = [L sin(theta), 0, -L cos(theta)]`
- Rotation about the Y-axis
- Quaternion `[qw, qx, qy, qz]`
- Euler angles `[yaw, pitch, roll]`

## Requirements

- Python 3
- Google Colab or Jupyter Notebook
- OpenCV with contrib modules
- NumPy
- pandas
- trimesh

Install the dependencies with:

```bash
pip install numpy pandas trimesh opencv-contrib-python
```

> The CSRT tracker requires the OpenCV contrib package. In some OpenCV versions it is available as `cv2.legacy.TrackerCSRT_create()`.

## Required Input Files

Place these files in the notebook's working directory before running it:

| Input | Default filename | Purpose |
| --- | --- | --- |
| Pendulum video | `pendulum_realistic_20sec.mp4` | Video used for tracking and pose estimation |
| 3D model | `final.obj` | Pendulum scene/model used for mesh inspection |

These input assets are referenced by the notebook but are not currently included in this repository. If your files use different names, update `VIDEO_PATH` and `OBJ_PATH` in the configuration section.

The current camera parameters assume:

- Resolution: 1920 x 1080
- Frame rate: 60 FPS in the sample run
- Focal length: 28 mm
- Sensor width: 36 mm

Update the camera and pendulum parameters when using a different video or Blender scene.

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/Akhil2223/Physically-Constrained-6-D-Pose-Tracking.git
cd Physically-Constrained-6-D-Pose-Tracking
```

2. Add `pendulum_realistic_20sec.mp4` and `final.obj` to the project directory.

3. Open `final_pendulum.ipynb` in Google Colab or Jupyter Notebook.

4. Run all cells in order.

5. Download or inspect the generated CSV, NumPy, NPZ, and MP4 files.

## Generated Outputs

| Output file | Description |
| --- | --- |
| `camera_intrinsics.npz` | Intrinsic matrix, focal lengths, principal point, and distortion coefficients |
| `keypoints_3d.npy` | Simplified pivot and bob 3D keypoints |
| `keypoints_2d.csv` | Measured pivot and bob image coordinates for each frame |
| `pose_6d.csv` | Filtered pose, angle, angular velocity, translation, quaternion, Euler angles, and rotation matrix |
| `pendulum_annotated_full.mp4` | Video with pivot, measured bob position, filtered bob position, rope, and angle labels |

## Pose CSV Fields

The pose table contains:

- `frame`, `theta`, and `omega`
- Translation: `tx`, `ty`, `tz`
- Quaternion: `qw`, `qx`, `qy`, `qz`
- Euler angles: `yaw`, `pitch`, `roll`
- Rotation-matrix elements: `R00` through `R22`

Angles are stored in radians.

## Limitations

- The motion is constrained to a single pendulum rotation axis; it is not an unconstrained general-purpose 6-DoF object tracker.
- The camera model assumes a fixed synthetic camera with zero lens distortion.
- Pivot detection is performed only on the first frame.
- Tracking accuracy depends on correct initialization of the bob region.
- The model assumes known rope length and gravitational acceleration.
- The current implementation derives pose from pendulum geometry rather than solving a general Perspective-n-Point problem from multiple non-collinear correspondences.

## Future Improvements

- Add the Blender scene, OBJ model, and sample video
- Replace threshold-based initialization with a trained object detector
- Reinitialize tracking automatically after failures
- Estimate camera parameters through calibration
- Add quantitative ground-truth error metrics
- Support out-of-plane motion and unconstrained 6-DoF tracking
- Package the notebook as reusable Python modules and a command-line interface

## Applications

The same physics-constrained estimation approach can be extended to:

- Robotics and motion tracking
- Industrial monitoring
- Mechanical-system state estimation
- Augmented reality
- Digital twins
- Video-based system identification

## License

No license has been added yet. Add a license file before redistributing or reusing the project outside its intended academic context.

## Author

[Akhil2223](https://github.com/Akhil2223)
