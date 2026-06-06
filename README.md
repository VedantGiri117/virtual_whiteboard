#  Virtual Whiteboard Using Computer Vision

A real-time virtual whiteboard built with **Python**, **OpenCV**, and **NumPy** that allows users to draw on a digital canvas using a colored object and a webcam. The project tracks the movement of a blue-colored marker in real time and converts those movements into drawings without requiring a mouse, touchscreen, or graphics tablet.

---

##  Project Overview

Traditional drawing applications require direct physical interaction through a mouse, stylus, or touchscreen. This project demonstrates how **Computer Vision** can be used to create a touchless drawing experience.

Using a webcam, the system detects a blue-colored object, tracks its position frame by frame, and plots the movement on a virtual canvas. Users can also switch between multiple colors and clear the drawing area using on-screen controls.

---

##  Features

✅ Real-time object tracking using webcam

✅ Touchless drawing system

✅ Multiple drawing colors

* Blue
* Green
* Red
* Yellow

✅ Interactive color selection panel

✅ Clear All functionality

✅ Live canvas rendering

✅ Noise reduction using image processing techniques

✅ Contour-based object detection

✅ Continuous stroke tracking

✅ Lightweight and beginner-friendly implementation

---

## 🛠️ Tech Stack

### Programming Language

* Python

### Libraries

* OpenCV
* NumPy
* Collections (Deque)

### Concepts Used

* Computer Vision
* Image Processing
* Object Tracking
* Contour Detection
* Morphological Operations
* Real-Time Video Processing

---

## 📂 Project Structure

```bash
Virtual-Whiteboard/
│
├── virtual_whiteboard.py
├── README.md
└── screenshots/
    ├── tracking_window.png
    └── demo.png
```

---

## ⚙️ How It Works

### Step 1: Capture Webcam Feed

The application continuously captures frames from the webcam.

```python
camera = cv2.VideoCapture(0)
```

---

### Step 2: Convert Image to HSV

The captured frame is converted from BGR to HSV color space for easier color detection.

```python
hsv = cv2.cvtColor(frame, cv2.COLOR_BGR2HSV)
```

---

### Step 3: Detect Blue Object

The system identifies pixels that fall within the predefined blue color range.

```python
blueMask = cv2.inRange(hsv, blueLower, blueUpper)
```

---

### Step 4: Remove Noise

Morphological operations are applied to improve detection accuracy.

* Erosion
* Opening
* Dilation

---

### Step 5: Find Contours

The largest detected contour is assumed to be the drawing object.

```python
cnt = sorted(cnts,
             key=cv2.contourArea,
             reverse=True)[0]
```

---

### Step 6: Track Center Position

The center point of the detected object is calculated using image moments.

```python
M = cv2.moments(cnt)
```

---

### Step 7: Draw on Canvas

The detected positions are stored and connected using lines to create a drawing effect.

```python
cv2.line(...)
```

---

## 🏗️ System Architecture

```text
Webcam Feed
      │
      ▼
Frame Capture
      │
      ▼
HSV Conversion
      │
      ▼
Blue Color Detection
      │
      ▼
Noise Removal
      │
      ▼
Contour Detection
      │
      ▼
Center Point Extraction
      │
      ▼
Drawing Logic
      │
      ▼
Virtual Whiteboard Output
```

---

## 📸 Screenshots

### Tracking Window

Displays the webcam feed and tracked object.

<img width="986" height="866" alt="image" src="https://github.com/user-attachments/assets/eaf75660-5795-4fc5-a84c-3498cedbdcbb" />


---

### Full Application

<img width="1457" height="866" alt="image" src="https://github.com/user-attachments/assets/3e4960a3-f05e-4ae5-a57a-4d18beb4c53d" />


---

## 💻 Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/virtual_whiteboard.git
```

### Move Into Project Directory

```bash
cd virtual_whiteboard
```

### Install Dependencies

```bash
pip install opencv-python numpy
```

### Run Application

```bash
python virtual_whiteboard.py
```

---

## 🎯 Usage

1. Launch the application.
2. Hold a blue-colored object in front of the webcam.
3. Move the object to draw on the canvas.
4. Select colors from the top menu.
5. Use "CLEAR ALL" to erase the canvas.
6. Press **Q** to exit the application.

---

## 📈 Learning Outcomes

Through this project, I learned:

* Real-time image processing
* Color-based object tracking
* OpenCV fundamentals
* Contour detection techniques
* Morphological operations
* Coordinate tracking
* Human-computer interaction using vision systems

---

## 🧩 Challenges Faced

### Accurate Color Detection

Different lighting conditions affected object recognition.

### Noise in Webcam Feed

Small unwanted detections created false drawings.

### Real-Time Performance

Maintaining smooth tracking while processing video frames continuously.

### Stroke Continuity

Managing drawing paths when the object temporarily disappeared from view.

---

## 🔮 Future Improvements

* Hand Gesture Recognition using MediaPipe
* Finger Tracking Instead of Colored Object
* Save Drawing as Image
* Adjustable Brush Size
* Eraser Tool
* Shape Drawing Tools
* Multi-User Collaboration
* Web-Based Version
* AI-Powered Gesture Commands

---

## 📊 Skills Demonstrated

* Python Programming
* OpenCV
* NumPy
* Computer Vision
* Image Processing
* Real-Time Systems
* Algorithm Design
* Software Development

---

## 📝 Resume Description

Developed a Computer Vision based Virtual Whiteboard using Python and OpenCV that enables real-time touchless drawing through color object tracking, contour detection, and image processing techniques.

---

## 👨‍💻 Author

**Vedant Giri**

CSE Student | Java | Python | DSA | PostgreSQL

GitHub: https://github.com/VedantGiri117

---

## ⭐ If you found this project interesting, consider giving it a star!
