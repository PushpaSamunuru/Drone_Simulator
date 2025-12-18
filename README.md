# 🚁 Gesture-Driven 3D Drone Simulator

A real-time **gesture-controlled drone simulator** built using **Computer Vision**.  
Hand gestures captured via webcam are interpreted using **MediaPipe Hands** and mapped to drone movements inside a pseudo-3D simulated environment rendered with **OpenCV**.
# DEMO Screenshot

<img width="1920" height="1080" alt="Screenshot 2025-12-18 220332" src="https://github.com/user-attachments/assets/ebdd575f-a436-4906-b854-b21a018df601" />


## ✨ Features

- 🖐️ Real-time hand landmark detection using **MediaPipe**
- 🎮 Gesture-based drone control (no keyboard)
- 🧠 Gesture smoothing to reduce noise
- 🛩️ Drone state management (LANDED, HOVERING, FLYING)
- 🌐 Pseudo-3D ground grid simulation
- 📡 Animated radar HUD
- 📷 Live webcam feed with hand skeleton overlay

---

## 🎮 Gesture Controls

| Gesture | Fingers | Action |
|------|--------|--------|
| ✊ Rock | 0 fingers | LAND |
| ✋ Open Palm | 4 fingers | HOVER |
| ✌️ Scissors | Index + Middle | MOVE FORWARD |
| ☝️ Index Only | Index | MOVE BACKWARD |
| 🤟 Three Fingers | Index + Middle + Ring | MOVE LEFT |

> ⚠️ Hold a gesture steady for ~1 second for reliable detection.

---

## 🧠 How It Works

1. Webcam captures real-time video frames
2. Frames are processed by **MediaPipe Hands**
3. Finger states are extracted from hand landmarks
4. Gestures are classified and stabilized over multiple frames
5. Drone position and state are updated
6. Simulator renders drone, grid, HUD, and radar view

---

## 🛠️ Tech Stack

- **Python 3.10**
- **OpenCV**
- **MediaPipe**
- **NumPy**
- **Math & Time libraries**

---

## 📂 Project Structure

Drone_Simulator/
│
├── drone_simulator.py
├── README.md
└── .gitignore


## ▶️ How to Run

### 1️⃣ Create Environment
conda create -n droneenv python=3.10 -y
conda activate droneenv
2️⃣ Install Dependencies
pip install opencv-python mediapipe numpy
3️⃣ Run the Simulator
python drone_simulator.py
📌 Requirements
Webcam

Good lighting for hand detection

Windows / macOS / Linux

🚀 Future Enhancements
Vertical movement (altitude control)

Right / rotate gestures

Streamlit web version

Voice + gesture hybrid control

Real drone integration (DJI Tello / ROS)

👩‍💻 Author
Pushpa Samunuru
Master’s in Computer Science
Focus: AI • Computer Vision • Machine Learning

🔗 GitHub: https://github.com/PushpaSamunuru
🔗 LinkedIn: https://www.linkedin.com/in/pushpa-samunuru

