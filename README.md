# PX v4.0 — DeepTrack

> **Archived.** This is an early version of the PX tracking system, kept as a development log.
> The current version is **[PX v4.4 — Jetson Tracker](https://github.com/madara-tribe/PX-v4.4-JetsonTracker)**.

PX v4.0 is the first prototype of PX. A USB camera, YOLOv7-tiny and a monocular depth model
([Midas-Depth-Estimater](https://github.com/madara-tribe/Midas-Depth-Estimater)) find a
target and estimate how far away it is. A ROS 2 node then turns one servo (pan only) to point at it.
Everything runs in C++ with ONNX Runtime, inside Docker.

## What this version achieved

- Built the first end-to-end pipeline, from camera to detection to servo. It became the base of every later PX version.
- Ran two models in one C++ node: YOLOv7-tiny for detection and MiDaS DPT-Large (384) for depth.
- Converted the target's x-position and depth into a servo angle, using geometry plus a lookup table measured on the hardware.
- Split the system into ROS 2 packages (camera / inference / servo / messages / launch). Later versions kept this layout.
- Prototyped smoother bounding-box tracking in Python (`prototype/`): single-target and group modes, and the box stays active through short frame losses. This became the starting point of v4.1.

## How it works

```
my_camera_pkg ──image──▶ px2 (YOLOv7-tiny + MiDaS) ──AbsResult──▶ hw_px3 ──serial──▶ Arduino ──▶ servo
                          distance + bbox x-center                 angle from x and depth
```

| Folder | Role |
|---|---|
| `DeepTrack/my_camera_pkg` | Publishes USB camera frames |
| `DeepTrack/px2` | YOLO detection and MiDaS depth (C++, ONNX Runtime). Publishes distance and bbox x-center |
| `DeepTrack/hw_px3` | Converts x-center and depth into a servo angle and sends it to the Arduino |
| `DeepTrack/custom_msgs` | `AbsResult` message |
| `DeepTrack/system_launch` | Starts the whole system |
| `prototype/` | Python prototype for smoother bounding-box tracking (see [prototype/README.md](prototype/README.md)) |
| `Docker/` | Build and run environment (Ubuntu + ROS 2) |
| `docs/` | Links collected during development ([docs/references.md](docs/references.md)) |

Model files are not included. Export them as ONNX and put them in `DeepTrack/px2/weights/`
(`yolov7Tiny_640_640.onnx`, MiDaS `dpt_large_384.onnx`).

## Run (for reference)

```bash
cd Docker && docker build -t test .   # run.sh uses the image test:latest
PX_WORKSPACE=/path/to/ros2_ws ./run.sh
# inside the container
ros2 launch system_launch bringup.launch.py device_path:=/dev/video4 arduino_path:=/dev/ttyACM0
```

Test video (development log): https://youtu.be/hsB3fRaMJ7k

## PX evolution

| Version | What changed | Hardware |
|---|---|---|
| **v4.0 DeepTrack (this repo)** | First end-to-end pipeline: YOLOv7-tiny + MiDaS depth → 1-axis servo | PC, USB camera, Arduino |
| v4.1 SmoothTrack | Pixel-to-angle control (no depth model), SORT tracker, ACK handshake | PC, Logitech Brio, Arduino |
| v4.2 SeamlessTrack | 2-axis pan-tilt, servo node rewritten in C++, WATCH ↔ DETECT_TRACK state machine | PC, Logitech Brio, Arduino |
| v4.3 SensorField | PIR wake-up, day/night patterns (A/B/C), CI and simulation tests | PC, Brio or IR camera, Arduino, PIR |
| v4.4 Jetson Tracker | Runs on Jetson Orin Nano, TensorRT FP16 (about 10 ms per frame) | Jetson Orin Nano, IR camera, Arduino, PIR |

## License

MIT. See [LICENSE](LICENSE).
