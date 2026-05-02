# Guardian Eye v2.1
Real-time object detection and accessibility system built for TSA Technosphere - Software Development.

It uses your webcam to detect objects around you, figure out how far away they are, and warn you out loud if something is getting too close. We built it with visually impaired users in mind.

**This only works on macOS.** The voice alerts use the built-in `say` command which is a Mac-only feature. Everything else will still run on other systems but there won't be any audio.

---

## Requirements

- macOS
- Python 3.9 or higher
- Chrome (works best for the camera)
- A webcam
- Python packages:

```bash
pip install flask ultralytics opencv-python numpy
```

---

## How to run it

```bash
python guardian_eye.py
```

Then go to `http://localhost:5001` in Chrome and allow camera access when it asks.

---

## What it does

- Detects 80+ types of objects using YOLO
- Estimates how far away each object is using the size of its bounding box
- Divides the camera view into a 3x3 grid so it knows where things are (left, right, ahead, etc.)
- Tracks whether objects are moving toward you or away
- Speaks out loud when something is getting close or is about to collide
- Shows a live feed with labels, distances, and a zone map

---

## Keyboard shortcuts

| Key | What it does |
|-----|--------|
| S | Describes the current scene out loud |
| M | Mutes/unmutes voice alerts |

---

## Stack

- Python / Flask - backend and serving the app
- Ultralytics YOLO - object detection
- OpenCV - drawing on the video frames
- HTML, CSS, JS - the frontend UI (all inside the Python file, Flask serves it)
- macOS `say` - text to speech, called through Python's subprocess module

---

Built for Virginia TSA Technosphere.
