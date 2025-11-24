# Object-Detection-For-Blind

**Author:** Likhitha Umesh

An assistive AI system that identifies real-time objects from the user’s surroundings and announces them using speech output. This repository packages the exact code provided for object detection using YOLOv8 and pyttsx3.

## Features
- Real-time object detection using YOLOv8 (pretrained yolov8n)
- Voice announcements of new objects detected
- Visual bounding boxes for debugging
- Simple-to-run script for immediate demo

## Contents
- model/ – (place yolov8n.pt here if you want to run offline)
- src/detection.py – Main detection script (exact code you provided)
- app/ – Place for a backend (optional)
- mobile-app/ – Placeholder for React Native app code
- docs/ – Architecture diagrams and notes
- requirements.txt – Python dependencies

## How to run (local)
1. Create a Python environment (Python 3.8+)
2. Install requirements:
   pip install -r requirements.txt
3. Place yolov8n.pt inside model/ or ensure internet access for model download.
4. Run:
   python src/detection.py
5. Press q in the window to quit.

## Notes & Assumptions
- The script uses your exact original code (no behavior changes).
- Requires a working camera and audio output for TTS.
- Model is pretrained on COCO dataset (80 classes).

## Demo
Add demo screenshots or a short demo video in docs/ or demo_images/.

## License
MIT License — see LICENSE file.
