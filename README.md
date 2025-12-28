# 🚗 Driver Drowsiness Detection System (Multi-Feature Fusion)

## 📌 Overview
Driver drowsiness is one of the major causes of road accidents worldwide.  
This project presents a **real-time Driver Drowsiness Detection System** that detects fatigue by **fusing multiple visual and behavioral features** instead of relying on a single indicator.

By combining eye behavior, blink patterns, and yawning detection, the system achieves **more robust and reliable drowsiness detection** under real-world driving conditions.

---

## 🎯 Problem Statement
Single-feature drowsiness detection methods (only eye closure or only yawning) often produce false alarms due to:
- Normal blinking
- Lighting variations
- Head movement
- Camera noise

The goal of this project is to **reduce false positives** and **improve detection accuracy** using a **multi-feature fusion approach**.

---

## 💡 Key Idea: Multi-Feature Fusion
Instead of making decisions based on a single cue, this system:
- Extracts multiple complementary features
- Tracks them over time
- Combines them to make a final drowsiness decision

This approach better reflects real human fatigue behavior.

---

## 🧠 Methodology

### 1️⃣ Face Detection
- The driver’s face is detected from live video input using OpenCV.
- Facial landmarks are extracted for eye and mouth regions.

---

### 2️⃣ Eye Aspect Ratio (EAR)
- Eye landmarks are used to compute the **Eye Aspect Ratio (EAR)**.
- EAR decreases when eyes close.
- Prolonged low EAR over consecutive frames indicates drowsiness.

**Purpose:** Detect sustained eye closure, not normal blinking.

---

### 3️⃣ Blink Duration and Frequency
- The system tracks:
  - Number of consecutive frames with closed eyes
  - Duration of eye closure
- Normal blinks are filtered out using temporal thresholds.

**Purpose:** Differentiate between normal blinking and fatigue-related eye closure.

---

### 4️⃣ Yawning Detection (Mouth Aspect Ratio – MAR)
- Mouth landmarks are used to compute the **Mouth Aspect Ratio (MAR)**.
- A high MAR sustained over multiple frames indicates yawning.
- Frequent yawning is a strong indicator of drowsiness.

**Purpose:** Capture behavioral signs of fatigue beyond eye features.

---

### 5️⃣ Multi-Feature Fusion Strategy
All extracted features are **combined temporally**:

- Eye closure duration
- Blink frequency
- Yawning events
- Frame-level consistency

A driver is classified as **drowsy** only when **multiple features consistently indicate fatigue** over time.

This fusion strategy:
- Reduces false alarms
- Improves robustness in real driving conditions
- Handles momentary distractions or blinks gracefully

---

### 6️⃣ Drowsiness Decision and Alert
- When drowsiness is detected continuously beyond a threshold:
  - An alarm sound is triggered
  - Visual warning is displayed on the video feed

---

## 🛠 Technologies Used
- Python
- OpenCV
- NumPy
- Dlib
- Imutils
- SciPy
- Scikit-learn / TensorFlow (depending on model)
- Playsound

---

## 📂 Project Structure
driver-drowsiness-detection/
│── README.md
│── requirements.txt
│── src/
│ ├── main.py
│── models/
│ └── model.h5
│── screenshots/
│── .gitignore


---

## ▶️ How to Run

### 1️⃣ Clone the repository
```bash
git clone https://github.com/yourusername/driver-drowsiness-detection.git
cd driver-drowsiness-detection

2️⃣ Install dependencies
pip install -r requirements.txt

3️⃣ Run the application
python src/main.py


Ensure your webcam is connected before running

📊 Results

Successfully detects drowsiness in real time

Reduces false positives compared to single-feature methods

Performs reliably under varying lighting and facial movements

🚀 Future Enhancements

Improve performance in low-light conditions

Integrate head-pose estimation

Use deep learning models for improved generalization

Deploy on embedded systems for in-vehicle use

🧾 Learning Outcomes

Practical understanding of computer vision

Real-time video processing

Feature extraction using facial landmarks

Multi-feature fusion techniques

Git & GitHub project management