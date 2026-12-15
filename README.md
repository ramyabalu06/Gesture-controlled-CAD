# Gesture-controlled-CAD
A real-time gesture-controlled CAD-inspired drawing system built with Python, OpenCV, MediaPipe Hands, and NumPy

# Features

- Real-time hand tracking with 21 landmarks
- Free sketch mode and orthographic CAD-style line drawing
- Toolbar actions for `DRAW`, `ROTATE`, `ERASE`, `ORTHO`, `R-ORTHO`
- Zoom in / zoom out
- Undo / redo
- Save / load projects
- Project browser with thumbnails
- Dimension labels and dimension edit dialog
- DXF export
- Tutorial overlay and settings panel
- CAD-inspired endpoint anchoring, ortho locking, and guide lines

## Tech Stack

- Python
- OpenCV
- MediaPipe Hands
- NumPy
- Tkinter

## Project Structure

```text
gesture-cad-system/
├── cad_gestures.py
├── hand_landmarker.task
├── requirements.txt
├── run_windows.bat
├── .gitignore
├── README.md
├── assets/
│   └── screenshots/
└── projects/
```

## How To Run

1. Create and activate a virtual environment.
2. Install dependencies:

```powershell
pip install -r requirements.txt
```

3. Run the app:

```powershell
python cad_gestures.py
```

Or double-click:

- `run_windows.bat`

## Notes

- Keep `hand_landmarker.task` in the same folder as `cad_gestures.py`.
- Saved projects and thumbnails are stored in the `projects/` folder.
- The app uses your webcam, so camera permission must be available on your machine.

## Sample Assets

- `assets/screenshots/` contains example visuals
- `projects/` contains sample saved project files
