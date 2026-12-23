# Guardian Eye v2.1

Guardian Eye is a webcam-based computer vision prototype developed as a team project for the 2025–2026 TSA Software Development competition. The competition challenged students to remove barriers and improve accessibility for people with vision or hearing disabilities. Our project focuses on spatial awareness for people with visual impairments.

## Features

- Object detection using YOLO-World, with YOLOv8 fallback models.
- Approximate distance estimation from bounding-box height and assumed object dimensions.
- A nine-zone spatial grid for describing object locations.
- Sliding-window motion analysis and heuristic collision and projectile warnings.
- Prioritized spoken alerts, scene descriptions, and live detection statistics.
- Browser-based camera interface served by Flask.

## Getting started

**Platform requirement: macOS for full functionality.** Guardian Eye uses the native macOS `say` command for spoken alerts. The visual interface may run on Windows or Linux, but audio alerts are not supported there and those platforms have not been verified.

Use Python 3.10 or 3.11, a webcam, and a modern browser such as Chrome.

Clone the repository and install dependencies in a virtual environment:

```bash
git clone https://github.com/aditdev1/TSA-Software-Development.git
cd TSA-Software-Development
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python new_spatial_awareness.py
```

Open http://localhost:5001 and grant camera permission. The first launch may download pretrained model weights and require an internet connection.

| Key | Action |
| --- | --- |
| S | Request a scene description |
| M | Toggle audio alerts |

Run this prototype locally on a trusted network; the development server binds to all interfaces and is not intended for public deployment.

## Technology

Python, Flask, Ultralytics YOLO, OpenCV, NumPy, HTML, CSS, JavaScript, and macOS text-to-speech.

## Development and contributions

This was a collaborative student project developed with AI-assisted programming. Adithya Kandasamy contributed to prototype development, including work on distance estimation and reducing excessive audio warnings. This repository contains a project version retained for portfolio reference, not necessarily the final competition submission.

## Limitations

Distance estimates are approximate and depend on camera calibration, object size, framing, and detection quality. Motion and collision warnings are heuristic and may miss hazards or produce false alerts. Performance depends on hardware and lighting. No validated accuracy or latency benchmark is claimed.

Guardian Eye is an educational prototype, not a certified assistive device or a replacement for established mobility aids.

Built for Virginia TSA Technosphere.

## Repository guide

| File | Purpose |
| --- | --- |
| `new_spatial_awareness.py` | Current prototype entry point |
| `spatial_awareness.py` | Earlier implementation retained for reference |
| `requirements.txt` | Python dependencies |

## Evaluation checklist

For future experiments, record the model, hardware, lighting and test conditions. Compare estimated distances with measured distances and record missed detections, false alerts and alert latency. These are proposed tests, not completed benchmarks. Use controlled scenes rather than relying on the prototype for navigation.
