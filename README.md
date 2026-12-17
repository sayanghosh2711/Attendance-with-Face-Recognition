# Face Recognition Attendance System

A real-time webcam attendance system built with Python, OpenCV, and `face_recognition`. It loads reference face images from a folder, computes face encodings at startup, matches live webcam detections against known faces, and logs first-seen timestamps into `Attendance.csv`.

## Features

- Loads reference photos from `ImagesAttendance/` and derives names from filenames.
- Generates 128-d face encodings via `face_recognition` (`dlib` backend).
- Captures live webcam video using OpenCV (`VideoCapture(0)`).
- Matches detected faces using Euclidean face distance (`face_distance` + `compare_faces`).
- Draws bounding boxes and labels recognized faces in real time.
- Appends `NAME,HH:MM:SS` to `Attendance.csv` once per person per file state.

## Project Structure

```text
.
├── attendance.py            # Main script
├── Attendance.csv           # Output CSV log (must exist before running)
└── ImagesAttendance/        # Reference images (e.g., Virat_Kohli.jpg)
```

## Prerequisites

- Python 3.8+
- A working webcam
- C++ build tools / `cmake` and `dlib` system dependencies (required by `face_recognition`)

## Installation

```bash
git clone <repository-url>
cd <project-directory>
python -m venv .venv
source .venv/bin/activate   # On Windows: .venv\Scripts\activate
pip install opencv-python numpy face-recognition
```

## Setup & Usage

1. Create the reference image folder and add clear, front-facing photos (one face per image):

   ```bash
   mkdir -p ImagesAttendance
   # Add files like ImagesAttendance/Rohan_Sharma.jpg
   ```

2. Create `Attendance.csv` (the script opens it with `'r+'`, so the file must already exist):

   ```text
   Name,Time
   ```

3. Run the script:

   ```bash
   python attendance.py
   ```

## Known Bugs & Caveats

- **Unused downscaled frame:** `imgS` is resized to `0.25x`, then immediately overwritten with `cv2.cvtColor(img, cv2.COLOR_BGR2RGB)`—so detection/encoding runs at full resolution and slows down FPS.
- **Box coordinates vs. scale:** Bounding boxes `(y1, x2, y2, x1)` are drawn directly onto `img` without scaling back up if you switch detection to `imgS`.
- **Missing `Attendance.csv` crashes:** `open('Attendance.csv', 'r+')` raises `FileNotFoundError` if the file does not exist yet.
- **No exit key or `cap.release()`:** `cv2.waitKey(1)` does not check for a quit key (e.g., `q`), and camera/window cleanup is missing.
- **Encoding & image edge cases:** `face_encodings(img)[0]` can raise `IndexError` if no face is found in a reference image, and `os.listdir(path)` can include non-image files like `.DS_Store`.
- **Daily reset:** `markAttendance` checks `name` (uppercased) against existing rows in `Attendance.csv`, so entries are not automatically scoped by date.

