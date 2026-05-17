# 🎯 Motion-Aware Smart Surveillance System

> A real-time intelligent surveillance system built with **pure Classical Computer Vision** — no deep learning, no pretrained models.  
> Detects, tracks, and classifies moving objects (Cars 🚗 & People 🚶) across a live video feed using OpenCV.

---

![Smart Surveillance Demo](demo.png)

---

## 📌 Project Description

This system processes a video feed frame by frame, isolates moving objects using background subtraction, and uses a custom multi-feature scoring classifier to distinguish between **cars and people** — all without YOLO, DeepSORT, or any neural network.

It counts how many vehicles and pedestrians **enter** or **exit** a scene by crossing a virtual counting line, and tracks each object individually across frames using a **centroid-based tracker**.

---

## ✨ Features

| Feature | Details |
|---|---|
| 🎥 Real-Time Motion Detection | MOG2 Background Subtraction on each frame |
| 🟩 Object Tracking | Custom Centroid-Based Tracker with stable 1-to-1 ID matching |
| 🚗 Object Classification | Scores Cars vs People using size, shape, speed & structure |
| 📏 Speed Estimation | Per-object speed calculated frame-to-frame |
| 🔢 Entry/Exit Counting | Virtual counting line for In/Out counting |
| 🔵 Hough Line Detection | Structural edge features extracted per object |
| 🟡 Hough Circle Detection | Wheel-like circular feature detection |
| 🖼️ Safe ROI Handling | Prevents out-of-bounds crashes on edge detections |

---

## 🧠 How It Works

```
Video Frame
    │
    ▼
Grayscale + GaussianBlur
    │
    ▼
MOG2 Background Subtraction  ──►  Binary Mask
    │
    ▼
Morphological Operations (Close → Dilate → Open)
    │
    ▼
Contour Detection  ──►  Bounding Boxes
    │
    ▼
Per-Object: Canny Edges → Hough Lines & Circles
    │
    ▼
Centroid Tracker (1-to-1 ID Matching)
    │
    ▼
Scoring Classifier (Car vs Person)
    │
    ▼
Counting Line Logic (In / Out)
    │
    ▼
Annotated Output Frame
```

---

## 🔧 Tech Stack

- **Language:** Python 3.x
- **Core Library:** OpenCV (`cv2`)
- **Numerical:** NumPy
- **Math:** Python `math` (for distance calculations)

---

## 🗂️ Classification Logic

The classifier uses a **score-based voting system** combining 5 features:

| Feature | Car Signal | Person Signal |
|---|---|---|
| **Area** | Large (≥ 600px²) | Small (< 600px²) |
| **Aspect Ratio** | Wide (> 1.2) | Tall (< 0.7) |
| **Speed** | Fast (> 3.0 px/frame) | Slow (0.5–3.0 px/frame) |
| **Hough Lines** | Many (> 5 lines) | Few lines |
| **Hough Circles** | Present (> 1) | Absent |

If `car_score ≥ person_score + 2` → **Car**  
If `person_score ≥ car_score + 2` → **Person**  
Otherwise → **Keep previous label**

---

## 🚀 Getting Started

### Prerequisites

```bash
pip install opencv-python numpy
```

### Run

1. Clone the repo:
```bash
git clone https://github.com/your-username/motion-aware-surveillance.git
cd motion-aware-surveillance
```

2. Open the notebook:
```bash
jupyter notebook "Motion-Aware Smart Surveillance System.ipynb"
```

3. Update the video path in Cell 2:
```python
video_path = r"path/to/your/video.mp4"
```

4. Run all cells and watch the magic 🎉

---

## 📁 Project Structure

```
motion-aware-surveillance/
│
├── Motion-Aware Smart Surveillance System.ipynb   # Main notebook
├── demo.png                                        # Output screenshot
└── README.md
```

---

## 🎯 Parameters You Can Tune

| Parameter | Location | Effect |
|---|---|---|
| `history=300` | MOG2 init | How many frames the background model remembers |
| `varThreshold=45` | MOG2 init | Sensitivity to motion (lower = more sensitive) |
| `min_dist = 120` | Tracker | Max distance to consider same object |
| `area > 500` | Contour filter | Minimum object size to track |
| `line_y = 300` | Counting line | Vertical position of the counting line |
| Kernel sizes | Morphology | Controls noise removal aggressiveness |

---

## 📸 Output Preview

The system renders two windows in real time:

- **Smart Surveillance System** — annotated video with bounding boxes, IDs, labels, speed, Hough features, and counters
- **Motion Mask** — binary foreground mask after morphological processing

---

## 💡 Key Insight

> You don't always need a neural network to solve a real-world vision problem.  
> Sometimes **Classical CV + good reasoning = smarter, faster, and more explainable** results.

---

## 🎓 About

This project was built as a **Computer Vision Final Project** (Semester 6).  
It demonstrates that fundamental CV techniques — when combined thoughtfully — can produce robust, interpretable systems without relying on black-box models.

---

## 📜 License

This project is open-source and available under the [MIT License](LICENSE).

---

## 🌟 Star this repo if you found it useful!
