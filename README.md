# Sign Language Detection

A real-time, webcam-based sign language detection application. It tracks one hand, identifies a small set of supported gestures, and displays the detected sign on the live video stream.

## Problem Statement

Communication can be difficult when people do not share a common spoken language or sign-language knowledge. This project demonstrates an accessible, browser-based way to recognize common hand signs in real time. A webcam feed is processed locally by the application, which detects hand landmarks and maps their positions to supported gestures.

> **Note:** This is a gesture-recognition prototype, not a complete sign-language translation system. Sign languages use motion, context, facial expressions, and grammar in addition to hand shapes.

## Architecture

```mermaid
flowchart LR
    U[User webcam] --> W[Streamlit + streamlit-webrtc]
    W --> C[VideoProcessor]
    C --> P[process_frame]
    P --> M[MediaPipe Hand Landmarker]
    M --> G[Rule-based gesture detection]
    G --> D[OpenCV drawing utilities]
    D --> W
    T[models/hand_landmarker.task] --> M
```

## Tech Stack

- **Python** — application and recognition logic
- **Streamlit** — web interface
- **streamlit-webrtc** and **PyAV** — browser webcam streaming and video frames
- **MediaPipe Tasks** — hand landmark detection
- **OpenCV** — landmark and text overlays
- **pyttsx3** — optional text-to-speech support

## Features

- Live webcam input in a Streamlit web app
- Single-hand landmark tracking using MediaPipe
- On-screen hand skeleton and landmark visualization
- Real-time recognition of these hand gestures:
  - FIST
  - FIVE
  - ONE
  - VICTORY
  - THUMBS UP
  - LOVE YOU
  - L
- Unknown-gesture fallback
- Optional text-to-speech helper included in the backend (currently disabled in the video pipeline)

## Workflow

1. The user allows browser access to the webcam.
2. `streamlit-webrtc` sends each video frame to `VideoProcessor`.
3. The frame is converted from BGR to RGB.
4. MediaPipe detects the 21 hand landmarks.
5. The gesture rules determine which fingers are raised.
6. The matching gesture label is drawn on the frame with the landmark skeleton.
7. The annotated frame is returned to the browser.

## Screenshots

Add screenshots to a `screenshots/` folder and reference them here. For example:

```markdown
![Live gesture detection](screenshots/live-detection.png)
```

Suggested screenshots:

- The Streamlit home screen before starting the camera
- A detected gesture with landmarks and label visible
- A second supported gesture, such as `LOVE YOU` or `VICTORY`

## Installation

### Prerequisites

- Python 3.10 or later
- A webcam
- A modern browser that supports camera access

### Set up the project

```bash
git clone <your-repository-url>
cd Sign_Language_app

python -m venv env
```

Activate the virtual environment:

**Windows PowerShell**

```powershell
.\env\Scripts\Activate.ps1
```

**macOS/Linux**

```bash
source env/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

The MediaPipe model is included at `models/hand_landmarker.task`. Keep this file in place; the application loads it using that relative path.

## How to Run

From the project root, with the virtual environment activated:

```bash
streamlit run app.py
```

Open the local URL shown in the terminal (usually `http://localhost:8501`). Start the webcam stream and allow camera permissions when prompted.

To stop the application, press `Ctrl+C` in the terminal.

## Results

The application can recognize the supported static hand shapes in real time when the hand is clearly visible to the camera. It overlays the detected landmarks, hand connections, and a predicted label on the video feed.

Recognition quality depends on lighting, camera position, hand orientation, and how closely the gesture matches the rule definitions. The current logic is optimized for a limited set of simple, static poses and may return `UNKNOWN` for other signs or ambiguous positions.

## Future Improvements

- Train a classifier on a larger and more diverse sign-language dataset
- Support both hands and dynamic, motion-based signs
- Improve orientation handling, including left-hand detection
- Add confidence scores and prediction smoothing across frames
- Enable configurable text-to-speech output without blocking video processing
- Add sentence building, saved phrases, and a translation history
- Add automated tests for gesture rules and camera-frame processing
- Improve accessibility with instructions, keyboard controls, and visual feedback

## Project Structure

```text
Sign_Language_app/
├── app.py                       # Streamlit application entry point
├── backend/
│   ├── camera_stream.py          # Frame processing pipeline
│   ├── hand_landmarker.py        # MediaPipe model configuration
│   ├── gesture_rules.py          # Rule-based gesture recognition
│   ├── drawing_utils.py          # Landmark and label overlays
│   └── speaker.py                # Optional text-to-speech helper
├── models/
│   └── hand_landmarker.task      # MediaPipe hand-landmark model
└── requirements.txt              # Python dependencies
```
