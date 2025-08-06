# Object Tracking with OpenCV

This project demonstrates how to use OpenCV's object tracking APIs to track objects in a video. It uses Python and OpenCV to load a sample video, lets you select a tracker, and visualizes the tracking process.

---

## Features

- Downloads required video assets from Dropbox.
- Plays a YouTube video demo of object tracking.
- Loads a race car video for local processing.
- Uses OpenCV's tracking algorithms (e.g., KCF, MIL, CSRT).
- Displays bounding boxes and tracker output frame-by-frame.

---

## Technologies Used

- Python 3.x
- OpenCV
- NumPy
- Matplotlib
- IPython (for notebook display)

---

## Getting Started

### 1. Clone the repository

```
git clone https://github.com/pereruannabaala/opencv-object-tracking.git
cd opencv-object-tracking
```

### 2. Install required libraries
Make sure Python 3 is installed. Then install the dependencies:

```
pip install opencv-contrib-python numpy matplotlib
```

### 3. Run code
You can switch the tracker by changing the ``tracker_type`` variable:
```
tracker_types = [
    "BOOSTING",
    "MIL",
    "KCF",
    "CSRT",
    "TLD",
    "MEDIANFLOW",
    "GOTURN",
    "MOSSE",
]
tracker_type = tracker_types[2]  # Change this to use a different tracker
```
**Note**:Not all OpenCV installations include every tracker. If you get an AttributeError like:
```
AttributeError: module 'cv2' has no attribute 'TrackerKCF'
```
You likely installed ``opencv-python`` instead of ``opencv-contrib-python``.
To fix this:
```
pip uninstall opencv-python
pip install opencv-contrib-python
```
### Author
- Pereruan Nabaala
- pereruannabaala@gmail.com



