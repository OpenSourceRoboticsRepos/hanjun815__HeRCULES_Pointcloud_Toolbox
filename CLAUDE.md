# CLAUDE.md

## What this is

HeRCULES Pointcloud Toolbox: two small Python utilities released with the ICRA 2025 paper
"HeRCULES: Heterogeneous Radar Dataset in Complex Urban Environment for Multi-Session Radar SLAM"
(Kim et al.). The paper's contribution is the dataset (Continental ARS548 4D radar, Navtech
spinning radar, Aeva FMCW LiDAR, stereo camera, GT poses); this repository only reads its
point-cloud `.bin` files. The dataset is distributed through a request form at
https://sites.google.com/view/herculesdataset (download links are e-mailed).

## Files

- `bin2pcd.py <input.bin> <output.pcd> <sensor_type>`: parses a `.bin` file and writes an ASCII
  PCD v0.7 with all per-point fields, then reads it back with Open3D.
- `binVisualizer.py`: asks for a `.bin` path and sensor type on stdin (`input()`), then opens an
  interactive Open3D window (`draw_geometries`). Runs at import time (no `__main__` guard).

Record layouts (little endian, packed), as decoded by both scripts:

| sensor_type | bytes | fields |
|---|---|---|
| `Continental` (4D radar points) | 29 | x, y, z, velocity, range (float32), RCS (uint8), azimuth, elevation (float32) |
| `ContinentalObject` (radar object list) | 20 | x, y, z, vx, vy (float32) |
| `Aeva` (FMCW LiDAR) | 29 | x, y, z, reflectivity, velocity (float32), time_offset_ns (uint32), line_index (uint8), intensity (float32) |

Dependencies: Python >= 3.8 (walrus operator in `bin2pcd.py`), numpy, open3d. No build step.

## Docker (replication)

- `Dockerfile`: `python:3.10-slim-bookworm`, `open3d==0.18.0`, `numpy<2`, Xvfb + Mesa for
  off-screen rendering; runs as non-root user `hercules`.
- `docker/demo/run_demo.sh`: starts a private Xvfb (not `xvfb-run`, which hangs as PID 1) and runs
  `docker/demo/run_demo.py`.
- `docker/demo/run_demo.py`: writes synthetic `.bin` files for the three layouts with its own
  encoder (500 records each, `DEMO_POINTS`, `DEMO_SEED`), converts them with the unmodified
  `bin2pcd.py` (subprocess), checks the PCD header and every field value plus the Open3D read-back,
  then runs the unmodified `binVisualizer.py` via `runpy` with the prompts answered and
  `draw_geometries` replaced by an off-screen render to `<sensor>_view.png`. Prints
  `[demo] RESULT: PASS|FAIL`. `HERCULES_BIN` + `HERCULES_SENSOR` switch to a real dataset file;
  `DEMO_OUT` keeps the outputs (default: a fresh temporary directory).

```bash
docker build --progress=plain -t osrr/hanjun815__hercules_pointcloud_toolbox:demo .
docker run --rm --cpus=3 -e NVIDIA_VISIBLE_DEVICES=void --name osrr_hercules \
  osrr/hanjun815__hercules_pointcloud_toolbox:demo
```

CPU only; no GPU is needed.
