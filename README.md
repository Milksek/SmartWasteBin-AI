# Smart Waste Bin AI

An intelligent waste classification system built with **Computer Vision (YOLOv8)** and **IoT (ESP32-CAM)**.
It detects an object, classifies it as organic or non-organic, and drives a sorting bin in real time.

> Custom-trained YOLOv8 with a full end-to-end pipeline: detection, servo control, and CSV logging.

## Tech Stack

| Layer | Technology |
|-------|------------|
| Vision | YOLOv8 (Ultralytics), custom-trained weights |
| Hardware | ESP32-CAM (AI Thinker), servo, ultrasonic sensor, I2C LCD |
| Communication | HTTP over WiFi (stream on port 81, control on port 80) |
| Language | Python 3.11, C++ (Arduino firmware) |
| Data | Kaggle-format image dataset, CSV event log |

## Key Features

- **Robust detection:** single-object focus with anti-flicker smoothing.
- **Smart filtering:** ignores the `person` class so people walking past do not trigger a sort.
- **Wireless control:** the Python host talks to the ESP32 over HTTP, no USB tether at runtime.
- **Event logging:** every confirmed detection is appended to `logs/history.csv`.
- **Simulation mode:** run the full vision pipeline from a laptop webcam with `--source 0 --no-send`.

---

## Repository Contents

This repository ships **source code only**. Two kinds of artefacts are deliberately excluded:

| Excluded | Why | How to obtain |
|---|---|---|
| `DATASET/`, `data/` | ~430 MB of raw and prepared images | Download the organic/non-organic image set from Kaggle and run `scripts/prepare_kaggle_cls.py` |
| `models/*.pt`, `yolov8n*.pt` | Binary weights, reproducible by training | Train with `scripts/train_cls.py`, or let Ultralytics download the base `yolov8n.pt` on first run |

The training scripts regenerate everything the system needs. Clone is under 1 MB.

---

## Quick Start

Tested on Windows with Python 3.11.

### 1. Prerequisites

- **Python 3.11** on `PATH`
- **Git**

### 2. Environment

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### 3. Run

**Option A, with hardware.** Connects to the ESP32-CAM for video (port 81) and control (port 80).
Use the same IP for both arguments.

```powershell
python main.py --cam-ip 192.168.1.100 --devkit-ip 192.168.1.100
```

Replace `192.168.1.100` with the address printed on the Serial Monitor.

**Option B, simulation.** No hardware required.

```powershell
python main.py --source 0 --devkit-ip 0.0.0.0 --no-send
```

---

## Project Structure

- `main.py`: detection and control loop
- `esp32cam/SmartWasteBin_ESP32CAM_StreamPlusController.ino`: firmware for the single-board build
- `scripts/`: dataset preparation and training
- `docs/`: wiring walkthroughs and presentation notes
- `logs/`: detection history, created at runtime

---

## Runtime Arguments (`main.py`)

| Argument      | Default            | Description                                         |
| :------------ | :----------------- | :-------------------------------------------------- |
| `--source`    | `None`             | Camera index (0, 1) or stream URL                   |
| `--cam-ip`    | `None`             | Builds the stream URL `http://<IP>:81/stream`       |
| `--devkit-ip` | `Required`         | Address for control commands (port 80)              |
| `--det-model` | `yolov8n.pt`       | Detection model                                     |
| `--conf`      | `0.3`              | Confidence threshold                                |
| `--no-send`   | `False`            | Disable HTTP commands, simulation only              |
| `--log-csv`   | `logs/history.csv` | Path to the event log                               |

Using the custom model after training:

```powershell
python main.py --cam-ip 10.10.10.1 --devkit-ip 10.10.10.1 --det-model models/best_custom.pt
```

---

## Firmware

- **Board:** AI Thinker ESP32-CAM
- **Path:** `esp32cam/SmartWasteBin_ESP32CAM_StreamPlusController.ino`
- **Features:** MJPEG stream on port 81, servo control, ultrasonic distance, I2C LCD
- **Credentials:** `ssid` and `password` at the top of the sketch are placeholders, set them before flashing

Wiring:

- **Servo:** GPIO 12, external 5 V supply
- **Trigger:** GPIO 13
- **Echo:** GPIO 2, use a voltage divider
- **SDA:** GPIO 14
- **SCL:** GPIO 15

---

## Training

1. **Prepare the dataset.** Point `scripts/prepare_kaggle_cls.py` at the Kaggle download, then run it:

   ```powershell
   python scripts/prepare_kaggle_cls.py
   ```

2. **Train the classifier:**

   ```powershell
   python scripts/train_cls.py
   ```

   The best checkpoint lands in `models/best_custom.pt`.

Steps 1 and 2 produce everything listed under Repository Contents, so a clean clone can rebuild the excluded artefacts.

---

## Troubleshooting

**Stream timeout.** Confirm the host and the ESP32 are on the same network, and close any browser tab
streaming from the same board. The ESP32 serves one client at a time.

**Access denied on the COM port.** Another serial monitor is holding the port. Close it and replug the board.

**No log entries.** Only confirmed detections, stable for more than two seconds, are written to
`logs/history.csv`. Transient objects are filtered out on purpose.

---

## Licence

All rights reserved. Published as a portfolio project.
