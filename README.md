# 👁 Guardian Eye v2.1
> Real-time spatial intelligence & accessibility system — TSA Software Development

A multi-model computer vision system that detects objects, estimates distances, tracks movement, predicts collisions, and delivers priority voice alerts to help visually impaired users navigate their environment.

> ⚠️ **macOS only.** Voice alerts rely on the built-in `say` command, called from Python via `subprocess`. The app will run on other operating systems but voice output will not work.

---

## Stack

- **Detection:** YOLO-World v2s (open-vocabulary) → YOLOv8s fallback
- **Backend:** Python 3, Flask
- **Vision:** OpenCV, NumPy
- **Frontend:** HTML/CSS/JS (embedded in Python, served by Flask — single file project)
- **TTS:** macOS `say` via Python `subprocess`

---

## Requirements

- macOS
- Python 3.9+
- Chrome (recommended for WebRTC)
- A webcam
- The following Python packages:

```bash
pip install flask ultralytics opencv-python numpy
```

---

## Setup

```bash
python guardian_eye.py
```

Open `http://localhost:5001` in Chrome and allow camera access.

---

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `S` | Force scene description |
| `M` | Toggle mute |

---

## How It Works

Webcam frames are captured via WebRTC, sent to Flask for YOLO inference, and returned as annotated JPEGs alongside JSON detection data. Each detected object gets:

- **Distance estimation** via monocular focal-length model (`dist = real_height × focal_px / pixel_height`)
- **Zone classification** mapped onto a 3×3 spatial grid (e.g. "straight ahead", "to your left")
- **Movement analysis** using area growth rate over a sliding window of frames
- **Collision detection** when an object is on-course and within 3 ft, or point-blank (≤ 1 ft)

Voice alerts fire with distance milestones and cooldown management to avoid alert fatigue.

---

Built for **Virginia TSA Technosphere** — Software Development event.
